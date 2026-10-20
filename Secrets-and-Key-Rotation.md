# Secrets and Key Rotation

What the broker holds, how it holds it, and how to replace any of it without a
flag day. *Hashing at rest and `grace` rotation: master after 1.4.0.*

## What is stored, and how

| Secret | Where | At rest | Why |
|--------|-------|---------|-----|
| Realm pre-shared key (`key`) | settings file / auth store | **SHA-256 hash** (`key_hash`) | only ever equality-compared, so the raw value is never needed |
| Prefix-scoped management token | settings / auth store | **SHA-256 hash** (`token_hash`) | same; the bearer is hashed on presentation |
| Realm `manager_key` | settings / auth store | raw | an HMAC secret — the broker must hold it to verify proofs; protect it by rotating |
| Admin token (`TYO_MQ_ADMIN_TOKEN`) | `.env` | raw | same reason |
| Sealed server cert + key | `.env` | raw | the root *private* key is never on the broker |
| Prekey bundles, UAKs, push endpoints | `tyo-mq.prekeys.sqlite`, `tyo-mq.push.sqlite` | public material / opaque tokens | files are created owner-only (`0600`), as is `tyo-mq.auth.sqlite` |

Raw keys and tokens already present in an older settings file or auth store
are migrated to hashes **one-way** on the next load; no step to run. The
manager `get` view never shows a hash or a previous secret — only
`*_configured` flags and the (non-secret) rotation deadlines.

## Rotating without a flag day

Replacing a realm secret used to be instant: the old value stopped working the
moment the new one landed, so every holder had to switch atomically. Pass a
grace window instead:

```js
{ command: 'set_realm_key',         realm, key,         grace: '24h' }
{ command: 'set_realm_manager_key', realm, manager_key, grace: '24h' }
// or, for a prefix-scoped service:
POST /api/realms  { realm, manager_key, grace: '24h' }     Authorization: Bearer <prefix token>
```

Inside the window the broker accepts **both** the new and the previous secret
everywhere that secret is checked — the pre-shared key at `AUTHENTICATION`,
realm-scoped management proofs, authorization-request proofs, **and per-realm
HS256 user JWTs minted with the manager key** (so a rotation does not log every
user out). Every use of the previous secret is logged, so old-key use can be
watched down to zero; it is dropped at the deadline (max 30 days) or on the
next rotation. Rotating again without `grace` ends the window immediately.

`set_realm_key { realm, require_key: true }` with **no key** makes a realm
**tokens-only**: token-less consumer connects are always refused.

Management tokens rotate by pairing: `add_management_token { token, realm_prefix }`
for the new one, `revoke_management_token { token_hash }` for the old (the hash
is what `get` shows). JWKS-validated realms rotate their signing keys by `kid`
upstream; the broker's validator follows ([[Authentication and Realms]]).

## Sealed-sender trust root

The root private key stays offline; `scripts/sealed-mint-server-cert.js`
prints the root **public** key exactly once at mint time — record it, because
the broker never holds it and it cannot be recovered from the server cert.
Apps pin a *list* of roots, so a rotation is: mint under the new root → ship
apps pinning `[current, next]` → swap `TYO_MQ_SEALED_SERVER_CERT/_KEY` and
restart → drop the old root a release later. Never pin the `server_cert` the
broker returns. ([[Sealed Sender and Push Wake]])

## Operating rules

- Send secret-bearing management bodies from a file or stdin, never argv:
  `node scripts/admin-command.js set_realm_key --json-file body.json` (or
  `--json -`). `argv` is visible in `ps` and shell history.
- Never read a store with `SELECT *` on a production box — select the
  non-secret columns you need (`json_extract(config, '$.e2ee')`, …).
- Delegate: a product's realm belongs to the service that issues its tokens.
  Give it a prefix-scoped management token, let it mint its **own** manager key
  via `POST /api/realms`, and it signs the realm-scoped commands
  (`set_realm_key`, `set_realm_acceptance`, `set_realm_e2ee`,
  `set_realm_lifetime`, `set_realm_push`) without the broker admin ever
  touching that realm again ([[Management Commands]]).
