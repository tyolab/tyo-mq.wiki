# E2EE Payloads

*Since 1.0.0 (designed as "0.18"). Spec: [docs/E2EE.md](https://github.com/tyolab/tyo-mq/blob/master/docs/E2EE.md).*

End-to-end encryption of the **message payload**, done by the client library:
the broker relays ciphertext and routes on the cleartext `event` / `to` / `from`
exactly as before. Opt-in per produce; nothing changes for clients that don't
ask for it.

## The suite

`ecdh-es-p256-a256gcm` (ECIES): ephemeral-static ECDH on P-256 → HKDF-SHA256
(empty salt, info `tyo-mq-e2ee-v1:<alg>:<kid>`) → AES-256-GCM. Forward-secret
per message; the sender needs only the recipient's static public key. The
ciphertext is bound to its routing (`event\nto\nfrom` as AAD), so a sealed
payload cannot be cut-and-pasted onto a different envelope.

The wire envelope rides on the normal `PRODUCE` frame:

```json
{ "event": "command", "to": "dev-1", "from": "op-console",
  "enc": { "v": 1, "alg": "ecdh-es-p256-a256gcm", "epk": "<b64 65B>", "iv": "<b64 12B>", "kid": "dev-1-enc" },
  "message": "<b64 ciphertext||tag>" }
```

Every client language implements the same bytes; conformance is pinned by
[tests/e2ee-vectors.json](https://github.com/tyolab/tyo-mq/blob/master/tests/e2ee-vectors.json).

## Client API (tyo-mq-client)

```js
const factory = new Factory({ host, port, protocol, e2ee: { resolver, policy: 'opportunistic' } });

producer.produce('command', data, { encryptTo: 'dev-1' });   // seals to dev-1's key
consumer.subscribe('op-console', 'command', (message, from, ack, raw) => { /* plaintext */ });
```

- The **resolver** is app-owned: `publicKey(identity) → { publicKey, kid }` and
  `privateKey(kid) → key`. Where keys come from — and whom to trust — is the
  application's decision; the broker-hosted directory below is *discovery, not
  a trust anchor*.
- **Consume is automatic**: a delivered frame carrying *this suite's* envelope
  is opened with the resolver's private key and the handler receives
  plaintext. Undecryptable ⇒ dropped with a warning; ciphertext is never handed
  to the application.
- **Other `enc` values pass through.** A frame whose `enc` is a bare `true`, or
  another scheme's descriptor, is not the library's to decrypt: it is delivered
  untouched and the raw frame (with `enc`) is the handler's 4th argument.
  (tyo-mq-client < 0.2.1 dropped every `enc`-carrying frame it could not open.)
- **Browsers**: the bundle uses `lib/e2ee-browser.js` — the same suite on
  WebCrypto, byte-for-byte compatible. WebCrypto is asynchronous, so in a
  browser `produce()` returns a Promise when it encrypts, and a private key is a
  `CryptoKey`, a JWK, or `{ privateKey, publicKey }`. See [[Browser Client]].

## Realm policy

Per realm: `e2ee: "off" | "opportunistic" | "required"` (set with
`set_realm_e2ee`, or `add_realm { e2ee }` — [[Management Commands]]).

- `opportunistic`: encrypt when the recipient's key is known, else cleartext.
- `required`: the broker refuses a `PRODUCE` with no `enc` field (error code
  `-6`), and enables the sealed-sender commands ([[Sealed Sender and Push Wake]]).

`required` is an **honour-system declaration, not verification**: the broker
checks that `enc` is *present* and routes anything that has one — it cannot
verify encryption it cannot read. A client that does its own cryptography
satisfies the realm with a bare `enc: true`. The policy is where a deployment
says "nothing cleartext here", never where an application's privacy guarantee
comes from.

## Key directory (optional, broker-hosted)

A realm-scoped directory of **public** keys so peers can find each other's
encryption key without a side channel. Cluster-wide when clustering is on.

| Event | Payload | Notes |
|-------|---------|-------|
| `KEY_PUBLISH` | `{ identity, key_id, alg, public_key }` | only under an identity this socket registered as; a handful of `key_id`s per identity (rotation), then `429` |
| `KEY_LOOKUP` | `{ identity }` → `{ keys: [{ key_id, alg, public_key }] }` | discovery only — pin or verify out of band |

### Signal prekey directory

For Signal-protocol clients (the secure-chat core) the broker also hosts a
**prekey directory**: `PREKEY_PUBLISH` stores an identity's X3DH/PQXDH bundle
(identity key, signed prekey, Kyber prekey, one-time prekeys — public material
only), `PREKEY_TAKE` hands a peer the bundle and consumes one one-time prekey,
and `PREKEY_STATS` is a read-only diagnostic (`has_bundle`, `pool_size`,
`updated_at` per identity in the caller's realm; a sender also sees
`one_time_remaining` on every take). The directory is **durable**
(`tyo-mq.prekeys.sqlite`, hydrated on boot), so a published bundle survives a
broker restart.

## What the broker never sees

Private keys, plaintext, or — with sealed sender — the sender. It keeps
routing metadata (`event`, `to`, `from` on the plain path) and the ciphertext.
