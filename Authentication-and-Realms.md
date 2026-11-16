# Authentication and Realms

Authentication is **disabled by default** (fully backwards compatible).
Enable it with:

```javascript
new Server({ auth: { enabled: true } })
```

or `"auth": { "enabled": true }` in the settings file, or
`TYO_MQ_AUTH_ENABLED=true` with the stock entry point.

## The handshake

Once auth is on, a socket must authenticate before any protocol event:

```
client → server: AUTHENTICATION { token | realm + role [+ key] }
server → client: AUTH_OK   { realm, role }
               | AUTH_FAIL { code: 401|403, message }
```

The client libraries do this automatically from the Factory's `auth` option:

```javascript
// token-based
new Factory({ host, port, protocol, auth: { token: 'secret-acme-prod' } });

// role-declared (token-less) — see [[Roles and Connection Authorization]]
new Factory({ host, port, protocol, auth: { realm: 'acme', role: 'consumer', key: 'acme-psk' } });
```

After connecting, `client.authInfo` holds `{ realm, role }`.

## Token formats

Validation modes, checked in this order (local credentials first, so
enabling an external validator can never break configured tokens):

1. **Custom validator** — `auth.validator: (token) => ({realm, role}) | null`
   (replaces all other modes when set)
2. **Per-realm HS256 JWT** — verified against the realm's own
   `manager_key`, looked up from the token's `realm` claim; realms stay
   isolated because one realm's key can't verify another's tokens.
3. **Global HS256 JWT** — `auth.jwt_secret`; `exp`/`nbf` are honored.
4. **Opaque token list** — `auth.tokens: [{token, realm, role}, ...]`
   (also where runtime-approved tokens land).
5. **External endpoint** (fallback, since 0.14.2 scopable) — the server
   POSTs `{token, realm}` with an `X-MQ-Auth-Secret` header and expects
   `{realm, role}` back. The validator is picked by scope, most specific
   first:
   - `auth.realms[r].auth_url` (+ `auth_secret`) — that realm only
   - `auth.external_validators: [{realm_prefix, auth_url, auth_secret}]`
     — realms under the prefix, longest match wins
   - `auth.auth_url` — global fallback (original behavior)

   Scoped validators are an **isolation boundary**: one bound to a realm or
   prefix can only authorize tokens into its own realm(s) — responses
   naming any other realm are discarded. The scope is chosen from the realm
   the client declared, falling back to the token's JWT `realm` claim.

## The admin token

When auth is enabled and no `realm: "*", role: "admin"` token exists, the
server generates one and appends it to `.env` as `TYO_MQ_ADMIN_TOKEN`
(disable with `auth.auto_admin_token: false`). The admin token signs
management commands — it is never sent over the wire. Verify it works:

```bash
npm run auth:admin
```

## Realms

A **realm** is a named isolation boundary — tyo-mq's multi-tenancy unit.

- Every authenticated socket is tagged with its realm; all routing and
  subscription lookups are realm-scoped.
- The same producer/consumer names can exist independently in different
  realms; messages never cross realms.
- `realm: "*"` is the admin realm: its subscribers observe messages across
  **all** realms — for monitoring and management only.

Per-realm settings live under `auth.realms`:

```json
"realms": {
  "acme":   { "required": true,
              "manager_key": "realm-operator-secret",
              "key": "consumer-pre-shared-key",
              "require_acceptance": true },
  "public": { "required": false }
}
```

| Field | Meaning |
|-------|---------|
| `required: false` | the realm is fully open — no token or key needed |
| `key` / `require_key` | consumer pre-shared key — [[Roles and Connection Authorization]] |
| `require_acceptance` | producer admission — [[Roles and Connection Authorization]] |
| `manager_key` | lets a realm operator approve requests scoped to this realm — [[Authorization Requests]] |
| `auth_url` / `auth_secret` | realm-scoped external validator (see Token formats above) |
| `ephemeral` / `expires_at` | disposable realm form — [[Ephemeral Realms]] |

Realms are created implicitly on first use, or explicitly via the
`add_realm` management command — in **permanent** or **ephemeral
(disposable)** form; see [[Ephemeral Realms]]. All of this hot-reloads via
the settings file and is manageable at runtime — see [[Management
Commands]]. Once realm/token data grows, move it to the crash-safe SQLite
auth store ([[Server Configuration]]).

## Unauthenticated-socket grace (1.9.2)

A socket that connects but does not authenticate into a realm that requires a
token — or is refused a guarded event — is cut off after
`auth.unauthenticated_grace_ms` (default 120000; `0` disables): it receives a
final `AUTH_FAIL { code: 401, message: "authentication grace expired …" }` and a
server-side disconnect (socket.io reports `io server disconnect`, which stops
that client's automatic reconnection). Honest clients authenticate in well
under a second and the AUTH_FAIL → re-mint/rebuild path fires first; an idle
socket in an open realm is left alone. The broker logs one
`AUTH GRACE: disconnecting unauthenticated socket …` line per client address
per minute and counts `tyo_mq_auth_grace_disconnect_total`. Introduced after a
web client whose `disconnect()` never reached socket.io accumulated 20 zombie
sockets, each re-presenting an expired token on every broker restart
(tyo-mq-client ≥ 0.2.3 fixes the client side).
