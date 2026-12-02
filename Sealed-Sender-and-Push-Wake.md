# Sealed Sender and Push Wake

*Sealed sender since 1.0.0, hardened in 1.3.0; push wake since 1.1.0. Both are
off unless configured.*

Two features that together let a mobile secure-chat app receive messages
**without the broker learning who sent them, and without the app being open**.

## Sealed sender

On the plain path the broker sees `from` and `to` on every frame. Sealed
sender removes the sender: the client encrypts the whole message (including
its own identity, attested by a certificate the broker minted) and hands the
broker only a blob addressed to a recipient. The broker authorises delivery
with a per-recipient **Unidentified Access Key (UAK)** instead of a sender
identity, and emits the blob to the recipient with **no `from`** on the wire.

It is gated per realm: any `e2ee` policy other than `off` enables the sealed
commands ([[E2EE Payloads]]).

### Setup on the broker

The broker holds a **server certificate** signed by a **trust root** that the
apps pin. Mint once, offline:

```
node scripts/sealed-mint-server-cert.js      # prints the root PUBLIC key ONCE — record it, apps pin it
TYO_MQ_SEALED_SERVER_CERT=<b64>  TYO_MQ_SEALED_SERVER_KEY=<b64>    # the server cert + its key, in .env
```

The root **private** key stays offline (never on the broker). Apps must pin
the root public key from the mint output — **not** the `server_cert` the
broker returns on `SEALED_CERT_REQUEST`, which is signed *by* the root and does
not contain it (pinning what the broker hands you is circular). Rotation:
apps accept a list of roots, so ship `[current, next]`, switch the broker, drop
the old one a release later. See [[Secrets and Key Rotation]].

### Events

| Event | Payload | Ack / result |
|-------|---------|--------------|
| `SEALED_CERT_REQUEST` | `{ identity, identity_key, device_id }` | `{ sender_cert, server_cert }` (b64) — a short-lived sender certificate for an identity this socket registered |
| `SEALED_UAK_SET` | `{ identity, mode: "require-uak" \| "unrestricted", uak? }` (`uak` = 16 bytes b64 when require-uak) | `{ ok, mode, durable }` — register the key senders must present. The registry is **durable** (survives restarts); clients still re-send it on every connect |
| `SEALED_DELIVER` | `{ to: { realm, identity }, uak?, blob, msg_id?, wake? }` | `{ ok, delivered: "online" \| "queued" }`; `404` unknown recipient, `403` wrong UAK |
| `SEALED_MESSAGE` (S→C) | `{ blob, msg_id, queue_id? }` | the recipient's frame — no sender on the wire. Acked by the client when it declared ack mode |
| `SEALED_SUBSCRIBE` | `{ identity, ack?: true }` | drains the identity's offline inbox; with `ack: true` it is **guaranteed-once**: each blob is removed only when the client acks `{ ok: true }`; `{ ok: false }` dead-letters it (never requeue-loops); result `{ replayed, dead, pending, more }` |

Delivery rules worth knowing:

- **Online**: emitted directly to the recipient's live socket. For a client
  that declared ack mode the broker emits *with an ack*; if none arrives
  (`TYO_MQ_SEALED_ONLINE_ACK_TIMEOUT_MS`, default 10 s — a just-killed phone
  still looks connected until pingTimeout) the blob is requeued durably and a
  wake is fired. Older clients keep fire-and-forget.
- **Offline**: stored durably per recipient (`TYO_MQ_SEALED_INBOX_TTL_SECONDS`,
  default 7 days), capped per recipient and per realm
  ([[Rate Limits and Quotas]]), then a **push wake** is fired.
- A reconnect under the same name **displaces** the stale socket; only two
  genuinely distinct instance ids collide — the newcomer gets `ERROR` code
  `-3` and the live holder receives `DUPLICATE_REGISTRATION { name, realm,
  rejected_id, rejected_socket, at }` (the only broker-visible trace of an
  identity restored onto a second device).

### Honest limits

The broker still learns the **recipient** and the timing; the sender is hidden
only when both apps have exchanged UAKs. Clients should log every fallback to
the plain path — a silent downgrade is the failure mode to design against.

## Push wake

When a message is queued for an **offline** identity that has a registered
push endpoint, the broker sends a **contentless** push — no sender, no
content, no message id; only `{ type: "wake", v: 1 }` — so the app wakes,
reconnects and drains. Fires on the sealed path and on plain *guaranteed*
delivery to an offline consumer.

### Transports

`TYO_MQ_PUSH_TRANSPORT=fcm,apns,unifiedpush` (any subset; comma-separated).

| Transport | Config | Notes |
|-----------|--------|-------|
| `fcm` | `TYO_MQ_PUSH_FCM_CREDENTIALS` (service-account JSON path), optional `TYO_MQ_PUSH_FCM_PROJECTS` (per-`app_id` project map) | FCM HTTP v1, high-priority data message |
| `apns` | `TYO_MQ_PUSH_APNS_KEY` (.p8), `_KEY_ID`, `_TEAM_ID`, `_TOPIC` (default bundle id) or `_TOPICS` (per-`app_id`), `_ENV` (`production` \| `sandbox` default) | HTTP/2, ES256 provider JWT; each registration carries its own `env` |
| `unifiedpush` | `TYO_MQ_PUSH_ALLOW_LOCAL` (dev only) | credential-free self-hosted wake: the client registers a URL; SSRF-guarded (private/loopback/metadata addresses refused at registration *and* at send, DNS-rebind safe) |

### Per-app APNs keys (1.9.0)

`TYO_MQ_PUSH_APNS_KEYS='{"notify":{"key":"/path/AuthKey_XXXX.p8","key_id":"XXXX"}}'` gives an `app_id` its own APNs provider key — an auth key may be restricted to one app's topic, and one broker now pushes to several iOS apps. The provider JWT for that app is signed with that key (`kid` = its id) and cached per key; app_ids without an entry use `TYO_MQ_PUSH_APNS_KEY`. Pair it with `TYO_MQ_PUSH_APNS_TOPICS` for the bundle id. mq.tyo.com.au uses this to push to both Hilia (`au.com.tyo.hilia`) and TYO Notify (`au.com.tyo.notify`).


### Events

| Event | Payload | Ack |
|-------|---------|-----|
| `PUSH_REGISTER` | `{ identity, transport, token \| endpoint, app_id?, env? }` | `{ ok, transport, count }` — only for an identity this socket registered; a handful of endpoints per identity |
| `PUSH_UNREGISTER` | `{ identity, transport, token }` | `{ ok, removed }` |
| `PUSH_WAKE_STATS` | `{}` or `{ identity }` | since-boot tally of wake decisions (below) |

The registry is **durable** (`tyo-mq.push.sqlite`, hydrated on boot). Clients
should nonetheless re-send `PUSH_REGISTER` on every *transport* reconnect, not
only from their app-level connect path — a socket.io reconnect after a broker
restart re-identifies the consumer but sends nothing app-owned by itself.

### Wake kinds — the sender's per-message hint

The broker cannot tell a chat message from a receipt (both are ciphertext), so
the **sender** says what a queued message deserves, with a top-level `wake`
field on `SEALED_DELIVER` and `PRODUCE`:

| `wake` | Effect |
|--------|--------|
| `"alert"` | a visible **generic** notification (APNs push-type `alert`, priority 10, `apns-collapse-id`, still `content-available`) — never throttled by Apple |
| `"silent"` | a background nudge (APNs `content-available`, priority 5 — Apple throttles these to a few per hour) |
| `false` | queue durably, send **no** push (receipts, key exchange, capability probes) |

A message with no hint gets the **realm default**, set with `set_realm_push`
([[Management Commands]]) together with the generic alert copy — title, body,
collapse/thread id, extra marker keys — which is realm configuration, never
message content, and the broker hardcodes no product name. FCM and UnifiedPush
treat `alert`/`silent` alike (data wake; the app renders its own notification).

Wakes are **coalesced** per identity for 10 s and the window **resets whenever
the identity re-registers**, so a device that came back and was killed again
gets its own wake. Every skipped wake logs its reason at debug.

### Counting what happened

`PUSH_WAKE_STATS` returns, for the caller's realm and since boot, per recipient
`{ total, alert, silent, suppressed, sent, skipped: { coalesced, "no-endpoints", … }, last_at, last_suppressed_at }`
plus a **pair-free** per-sender `{ total, suppressed }` — so a client that is
accidentally marking real messages `wake: false` shows up as a spike. The same
counts export as `tyo_mq_push_wake_total{realm,kind,outcome}`
([[Observability HTTP API]]).

### Cert key pin (1.11.2)

Once an account has published a prekey bundle, `SEALED_CERT_REQUEST` mints a sender certificate only for
that bundle's `identity_key` — for device 1 and for every linked device, since all of an account's devices
share one identity key. A different key is refused with `403 "identity_key does not match the account's
published bundle"`. Accounts with no bundle yet are unchanged. Together with the 1.11.1 device-list
enforcement this means a socket that merely holds a name (for example an anonymous-token holder squatting an
offline device's slot) cannot obtain a server-signed certificate under its own key.

### Wake decision log and diagnostics (1.12.8)

Every push-wake decision writes one journal line at the default level:
`push wake: realm='…' identity='…' kind=alert|silent|suppressed outcome=sent|<skip reason> sent=N from='…'`.
Skip reasons include `coalesced` (another wake went out inside the coalesce window) and `no-endpoints` (the
identity has no registered push endpoint). The line carries the recipient identity only, never a token or
payload. `PUSH_WAKE_STATS` and `SUBSCRIPTIONS` remain scoped to the caller's realm; a wildcard-realm (admin)
token may pass `realm` in the payload to read another realm's tally or routing table.
