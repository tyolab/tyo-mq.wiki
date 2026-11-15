# Management Commands

All management writes go over the socket as **signed commands**: the caller
proves possession of the admin token (or a realm manager key) with an
HMAC-SHA256 signature over `action + timestamp + nonce + body`. The secret
itself never crosses the wire; nonces are single-use (cluster-wide when
clustering is enabled) and proofs expire after 5 minutes.

```javascript
const { Authorization } = require('tyo-mq');
const response = await Authorization.authManagementCommand(adminToken, {
    command: '...', /* fields */
}, { host, port, protocol });
```

The interactive CLI (`npm run manager`) and the web UI wrap all of these —
see [[Manager Tools]]. A single command can also be sent from a shell:

```
node scripts/admin-command.js <command> --json '{"realm":"…"}'     # admin token read from .env, never printed
node scripts/admin-command.js set_realm_key --json-file body.json   # secret-bearing bodies: file or `--json -` (stdin), never argv
```

The ack is printed with key / token / secret fields redacted.

## Settings commands

| Command | Fields | Effect |
|---------|--------|--------|
| `get` | — | current auth + persistence settings (tokens masked to hashes, keys masked to `*_configured` flags) |
| `set_global_auth` | `enabled` | toggle auth globally |
| `add_realm` | `realm`, `required?`, `manager_key?`, `key?`, `require_acceptance?`, `ephemeral?`, `ttl?` | create a realm — permanent, or ephemeral/disposable with `ephemeral: true` + `ttl` ([[Ephemeral Realms]]) |
| `rename_realm` | `from`, `to` | rename a realm (tokens and live state follow) |
| `remove_realm` | `realm` | full disposal: config, scoped tokens, runtime state, connected sockets, stored messages + DLQ |
| `set_realm_lifetime` | `realm`, `ephemeral`, `ttl?` | convert between permanent and ephemeral; a fresh `ttl` extends the expiry ([[Ephemeral Realms]]) |
| `set_realm_auth` | `realm`, `required` | open/close a realm |
| `set_realm_manager_key` | `realm`, `manager_key` (empty clears), `grace?` | realm operator credential; with `grace` (e.g. `"24h"`) the previous key keeps verifying proofs and user JWTs until the window lapses ([[Secrets and Key Rotation]]) |
| `set_realm_key` | `realm`, `key?`, `require_key?`, `grace?` | the realm's pre-shared key (stored hashed); `grace` keeps the previous key accepted for the window; `require_key: true` with no key = tokens-only realm |
| `set_realm_e2ee` | `realm`, `e2ee: off \| opportunistic \| required` | payload-encryption policy; anything but `off` enables sealed sender ([[E2EE Payloads]]) |
| `set_realm_push` | `realm`, `default_wake: silent \| alert`, `alert?: { title, body, collapse_id, thread_id, extra }` | push-wake default for hint-less messages + the generic alert copy ([[Sealed Sender and Push Wake]]) |
| `set_realm_routing` | `realm`, `direct: true \| false` | **direct routing** (1.7.0): a message carrying `to` is delivered, enqueued and woken only for the consumer named by `to`; SSE fan-out/history skip it. Off: `to` is pass-through and the message fans out to every subscriber ([[Producers]]) |
| `add_management_token` | `token`, `realm_prefix`, `ephemeral_only?`, `max_ttl?` | prefix-scoped bearer for `POST /api/realms`; stored as `token_hash` |
| `revoke_management_token` | `token_hash` | the hash `get` shows |
| `set_realm_key` | `realm`, `key` (empty clears), `require_key?` | consumer pre-shared key |
| `set_realm_acceptance` | `realm`, `required` | producer admission requirement |
| `set_external_auth` | `auth_url` (empty clears), `auth_secret?`, `realm?` \| `realm_prefix?` | external token validator — global, or scoped to one realm / a realm prefix (0.14.2; see [[Authentication and Realms]]) |
| `revoke_token` | `token` \| `token_hash` \| `realm`+`client_id`, `allow_admin?` | revoke issued tokens (admin tokens protected unless `allow_admin`) |
| `set_persistence` | `storage`, `storage_options` | hot-swap the storage backend |

Settings changes persist to the loaded settings file and propagate to all
cluster nodes. With the SQLite auth store enabled ([[Server
Configuration]]), realms/tokens persist as row-level transactions instead
of file rewrites.

## Observability commands

| Command | Fields | Returns |
|---------|--------|---------|
| `stats` | — | live realm state: producers/consumers (total + online), subscription counts, current connections |
| `dlq_list` | `realm?` | dead-letter queue entries (all realms when omitted) |
| `dlq_replay` | `msg_id`, `realm?` | re-enqueues the message for its consumer, removes it from the DLQ, and delivers immediately if the consumer is online |
| `dlq_discard` | `msg_id`, `realm?` | drops the entry permanently |

## Authorization commands

These use their own socket events (same signing scheme):

- `AUTHORIZATION_NEXT { body: { realm? }, proof }` — oldest pending request
- `AUTHORIZATION_DECIDE { body: { request_id, approved, role?, reason? }, proof }`

Library wrappers: `Authorization.nextAuthorizationRequest`,
`decideAuthorizationRequest`, `nextRealmAuthorizationRequest`,
`decideRealmAuthorizationRequest` (the `Realm` variants sign with a realm
manager key instead of the admin token). See [[Authorization Requests]].

## Scope rules

- **Admin token** — everything, every realm; never rate- or TTL-capped.
- **Realm manager key** — signs, **for its own realm only**:
  - `AUTHORIZATION_NEXT` / `AUTHORIZATION_DECIDE` (approve publishers), and
  - since **0.17.0**, a whitelisted subset of `AUTH_MANAGEMENT_COMMAND`:
    `set_realm_lifetime`, `set_realm_key`, `set_realm_acceptance`.

  Every other command, and any attempt to name `default`, `*`, or another
  realm, is refused (`401`). This lets a realm owner run their own realm from
  their own tooling — extend its lifespan, rotate its pre-shared key, toggle
  producer approval — without ever holding the global admin token.

### Realm-scoped management commands (0.17.0; extended since)

The broker tries a realm-signed proof only **after** the admin proof fails,
and only for a whitelisted command: `set_realm_lifetime`, `set_realm_key`,
`set_realm_acceptance`, `set_realm_e2ee`, `set_realm_push`, `set_realm_routing`. Sign with the realm's manager key instead
of the admin token — the same `authManagementCommand` wrapper:

```javascript
await Authorization.authManagementCommand(realmManagerKey, {
    command: 'set_realm_lifetime', realm: 'trymq:acme:staging', ttl: '7d'
}, { host, port, protocol });
```

Two guarantees keep a realm owner inside their lane:

- **Scoped response** — a realm-signed call gets back only its own realm's
  settings (`{ ok, realm, settings: { realms: { <that realm>: … } } }`), never
  the whole broker's realm list.
- **Capped lifetime** — a realm-signed `set_realm_lifetime` is clamped to the
  limits of the management token that provisioned the realm's prefix: an
  `ephemeral_only` prefix forbids converting the realm to permanent, and
  `max_ttl` caps how far the expiry may be pushed out ([[Ephemeral Realms]]).
  Admin-signed calls are never capped.

### Read-only diagnostics (any authenticated socket, own realm)

Not management commands — no proof needed, scoped to the caller's realm, and
they never return key material: `PREKEY_STATS` (prekey directory: bundle
present, pool size per identity — [[E2EE Payloads]]), `SUBSCRIPTIONS` (the realm's
live pub/sub routing table — who is subscribed to what, with what options, and
whether the consumer is online; [[Consumers and Subscriptions]]) and `PUSH_WAKE_STATS`
(push-wake decisions per recipient and per sender — [[Sealed Sender and Push Wake]]).

## Errors

Failed commands resolve with `{ ok: false, code, message }` (the library
wrappers reject with `err.response` carrying the same object):
`400` bad fields · `401` invalid proof / reused nonce · `404` not found ·
`409` already exists · `501` backend lacks the capability.
