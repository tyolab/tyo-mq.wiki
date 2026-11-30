# TYO Notify

TYO Notify is tyo-mq's ntfy-compatible push-notification surface: an HTTP
publish/subscribe API at `/notify/{topic}`, phone push (FCM / APNs) with or
without content, private (claimed) topics, Status Boards, and — since 1.8.0 —
a code-delivery channel used by TYO ID for sign-in codes. Production broker: **`https://mq.tyo.com.au/notify/…`** (store-tw-vm, since
2026-11-16); `https://freemq.tyo.com.au/notify/…` is the trymq playground broker,
which hosted Notify from August to November 2026 and keeps serving existing
topics during the migration. The Notify apps support any broker per topic
(`base_url`), so a topic lives on exactly one broker. Enable with
`notify: { enabled: true }` in the broker settings.

## Publish

```
POST|PUT /notify/{topic}            body = message text; options in headers
POST     /notify                    JSON body: { topic, message, title?, priority?, tags?, click?, actions?, time?, expires?, push?, delivery? }
```

| header / field | meaning |
|---|---|
| `Title`, `Priority` (1–5), `Tags`, `Click`, `Markdown` | ntfy-compatible message fields |
| `X-Tyo-Time` / `time` | producer's generation time (unix seconds); otherwise receipt time |
| `X-Tyo-Push` / `push` | `wake` (default — contentless push, the app fetches on open), `content` (title/body in the push), `off` |
| `X-Tyo-Expires` / `expires` | **1.8.0** — seconds from now or absolute unix seconds; future, ≤ 7 days. Carried as `expires` on the message and the push payload; never replayed from `?since=` once past |
| `X-Tyo-Sender` / `sender` | **1.10.0** — the sender's display name (≤ 64 chars), e.g. `TYO ID`, `Queensland Children's Hospital`; carried on the message and on the push payload in both modes. Self-asserted today; a verified mark can later be derived from the publisher token that authenticated the publish |
| `X-Tyo-Delivery: wait` / `delivery=wait` | **1.8.0** — the 200 response waits (≤ 4 s) for the push fan-out and adds `delivery` (below) |
| `Cache: no` | deliver live, skip the `?since=` ring |
| `Authorization: Bearer <publish token>` | required once a topic is **claimed** |

The response is the published message object (ntfy shape: `id, time, event, topic, message, title?, priority?, tags?, expires?, sender?`), plus, with `delivery=wait`:

```json
"delivery": { "sse": 1,
              "push": { "targeted": 2, "accepted": 1, "failed": [{"transport":"apns","reason":"gone"}] },
              "timed_out": false }
```

`accepted` means the transport (APNs/FCM) took the message — **not** that the
device rendered it. A stale endpoint stays `accepted` until the transport
reports it `gone`, at which point the broker prunes it. The rule a publisher
should apply: fall back (e.g. to email) when `push.accepted == 0 && sse == 0`,
or on its own request timeout; `failed[].reason` ∈ `gone | transient | unsafe | error`;
`push.skipped` ∈ `no-endpoints | off | unconfigured`.

## Subscribe

```
GET /notify/{topic}/sse | /json | /raw      ?since=<id|30s|10m|2h|all>  ?poll=1
```

`since` replays the in-memory ring (12 h, 100 messages per topic, non-durable,
expired messages excluded). A bare `GET /notify/{topic}` from a browser serves a
"subscribe in the app" landing page instead of a hanging stream. Claimed topics
need a signed SSE ticket (`POST /notify/{topic}/sse-ticket`).

## Phone push

```
POST /notify/{topic}/register    { transport: fcm|apns|unifiedpush, token|endpoint, app_id?, env? }
POST /notify/{topic}/unregister  { transport, token|endpoint }
```

Registrations are durable (`tyo-mq.notify-push.sqlite`), bounded (5000
identities, 30-day idle TTL) and pruned when a transport reports the device
gone. The push payload is `{ type:'notify', v:'1', topic, id, expires?, sender? }` plus,
in `content` mode, `message, title, priority, tags, click, actions, time`; in
`wake` mode `wake:'1'`. A content push whose payload would exceed the FCM 4 KB
limit is downgraded to a wake rather than truncated.

## Private topics (claims)

```
POST /notify/{topic}/claim   { pubkey, transport, token, app_id?, env?, timestamp, nonce, signature }
```

First claim wins and binds the topic to a P-256 public key; the proof is a
self-signed ECDSA signature over `signatureBase(action, body, timestamp, nonce)`
(ASN.1/DER, base64), nonces single-use. A claimed topic requires a publish
token to publish and a signed ticket to read. The claim returns the topic's
own publish token (shown once).

### Publisher tokens for third parties (1.8.0)

The topic **owner** can authorise another service to publish to its topic by
minting it a labelled token — this is how a signed-in TYO Notify user lets
TYO ID send sign-in codes to their phone:

```
POST   /notify/{topic}/publishers        { label, timestamp, nonce, signature }   → { token_id, token (once), label, created_at }
GET    /notify/{topic}/publishers        proof in x-tyo-notify-timestamp/-nonce/-signature headers (action `publishers-list`, body {topic})
DELETE /notify/{topic}/publishers/{id}   proof in headers (action `publishers-revoke`, body {topic, token_id})
```

Signed with the claim key: action `publishers`, body `{ topic, label }`. The
broker stores only the token's hash. Consent is the mint, revocation is per
token, and nothing broker-held spans topics; the holder publishes with
`Authorization: Bearer <token>` like any other publisher. The pattern a code
channel uses: `X-Tyo-Push` per the user's preference (`content` SMS-style, or
`wake` to keep the code off the lock screen), `X-Tyo-Expires: 300`,
`X-Tyo-Delivery: wait`, `Tags: 2fa`.

## Status Boards

Compacted topics (latest message per `key`) with a watchdog (DOWN / RECOVERED
cards), per-watcher publish tokens minted by the service (`/tokens`,
service-token gated), a public directory activity endpoint, and board push.
See the Status Boards design in the private docs repo; endpoints:
`/notify/{topic}/board`, `/tokens`, `/verify-token`, `/push`,
`/notify/directory/activity`.

## Observability

Metrics: `tyo_mq_notify_published_total{push}`,
`tyo_mq_notify_publisher_minted_total`, `tyo_mq_notify_board_token_minted_total`,
push wake/failure counters ([[Observability HTTP API]]). Push failures log
`push wake failed: transport=… reason=…`.

### APNs content frame (iOS)

A content-mode push to an iOS registration is an `alert` push (priority 10, `mutable-content: 1`) whose
`aps.alert` carries the title (or topic) and the message. Alongside `aps` the frame forwards, when present,
the top-level keys `topic`, `id`, `priority`, `tags`, `click`, `time`, and since **1.12.1** `sender` and
`expires`, so the notification extension can render the `sender · topic` header line and drop an expired
message from history. When `expires` is set and still in the future it is also used as `apns-expiration`
(APNs stops retrying a delivery after the deadline); otherwise the header is `0`. `actions` is not
forwarded to iOS. Wake-mode pushes to iOS are `background` pushes with `content-available: 1` and nothing
else.

### Push registry idle TTL (`notify.registry_ttl`, 1.12.2)

Phone registrations (`POST /notify/{topic}/register`) live in a durable registry. A registration is
removed at once when the push provider reports the token gone, and refreshed by every successful push and
every re-register (the apps re-register on open). It is also dropped after an idle period with neither: this
was a fixed 30 days, which pruned the phone of a topic that receives about one message a month, so the next
message reached nobody. Since 1.12.2 the default is **365 days**, and `notify.registry_ttl` in the settings
file overrides it (`"90d"`, `"12h"`, `"30m"`, a number of milliseconds, or `0` to never idle-expire). Each
prune is logged with the realm and topic names.

### Non-ASCII titles, sender names and tags (1.12.4)

HTTP headers are ASCII on the wire. For a non-ASCII `Title`, `X-Tyo-Sender` or `Tags`, publish either an
RFC 2047 encoded word, for example `Title: =?UTF-8?B?6Ki65omA?=` or `=?UTF-8?Q?Caf=C3=A9?=` (charsets
`utf-8`, `iso-8859-1`, `us-ascii`; adjacent words are joined), or raw UTF-8 bytes as curl sends them. The
broker decodes both, including a value that a client or proxy has UTF-8-encoded a second time. An unknown
charset or an undecodable payload is left verbatim. Plain ASCII is unchanged, and the JSON publish body
(`POST /notify`) has always carried UTF-8 directly. `Click` is a URL and is not decoded.
