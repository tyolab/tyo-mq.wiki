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

Three validation modes, checked in this order:

1. **Custom validator** — `auth.validator: (token) => ({realm, role}) | null`
2. **External endpoint** — `auth.auth_url`: the server POSTs `{token}` and
   expects `{realm, role}` back (any 2xx without `valid:false`).
3. **HS256 JWT** — `auth.jwt_secret`: accepts signed JWTs carrying `realm`
   and `role` claims; `exp`/`nbf` are honored.
4. **Opaque token list** — `auth.tokens: [{token, realm, role}, ...]`
   (the default; this list is also where runtime-approved tokens land).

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

Realms are created implicitly on first use, or explicitly via the
`add_realm` management command. All of this hot-reloads via the settings
file and is manageable at runtime — see [[Management Commands]].
