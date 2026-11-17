# Protocol Reference

tyo-mq speaks plain socket.io events — any socket.io client in any language
can implement the protocol. System events are ALL-CAPS; payloads are JSON
objects (stringified JSON is also accepted on most events).

## Authentication

| Event | Direction | Payload |
|-------|-----------|---------|
| `AUTHENTICATION` | C→S | `{ token }` or `{ realm?, role?, key? }` |
| `AUTH_OK` | S→C | `{ realm, role }` |
| `AUTH_FAIL` | S→C | `{ code: 401\|403, message }` |

With auth enabled, every other event below requires a successful
`AUTH_OK` first (and the right role).

## Identity and lifecycle

| Event | Direction | Payload / notes |
|-------|-----------|-----------------|
| `PRODUCER` | C→S | `{ name, id?, default_ttl? }` — register/re-register a producer |
| `CONSUMER` | C→S | `{ name, id?, consumer_id? }` — register a consumer; duplicate live names are rejected with `ERROR` + disconnect |
| `HELLO` | C→S | `{ name, type }` — informational |
| `PING` | C→S (ack) | echoes back `{ ...payload, pong: "PONG", timestamp }` |
| `QUIT` | C→S | `{ id }` — server-side disconnect of own socket |
| `ERROR` | S→C | `{ message, code }` |
| `CONNECT-<clientId>` | S→C | a peer this client relates to came online (`{ event, socket, producer?\|consumer? }`) |
| `DISCONNECT-<clientId>` | S→C | a related peer went offline |
| `SUBSCRIBE-TO-<producerId>` | S→C | a consumer subscribed to this producer (`{ name, id, socket, events, online }`) |

## Producing

| Event | Direction | Payload |
|-------|-----------|---------|
| `PRODUCE` | C→S | `{ event, message, from, ttl?\|lifespan?, guaranteed?, method?: 'broadcast', broadcast?: 'realm'\|'group', group?, to? }` |
| `PRODUCE_CHUNK` | C→S | `{ transferId, index, total, data }` — ordered fragments of a stringified PRODUCE payload > 256 KB |

## Subscribing and consuming

| Event | Direction | Payload |
|-------|-----------|---------|
| `SUBSCRIBE` | C→S | `{ event, producer, consumer, id?, scope?, durable?, consumer_id?, ack?, manual_ack?, ack_timeout?, retry?, mode?: 'topic', group? }` — `producer: "TYO-MQ-ALL"` means any producer |
| `UNSUBSCRIBE` | C→S | `{ event, producer, consumer, scope? }` — the same addressing fields as `SUBSCRIBE`; the broker derives the event string. Socket.io ack: `{ ok: true, removed, event }` or `{ ok: false, reason: 'not_subscribed' \| 'bad_request' }`. Removes the subscription, drops the consumer→producer link when nothing else references it, frees the quota slot. Broker ≥ 1.5.0 — earlier brokers silently ignored UNSUBSCRIBE for named consumers (the raw-string form was keyed by socket id) |
| `CONSUME-<eventStr>` | S→C | `{ event, message, from, msgId?, msg_id?, delivery_attempt? }` — `eventStr` is the lowercased `producer-event` subscription string |
| `CONSUME_CHUNK` | S→C | `{ transferId, event, index, total, data }` — large outbound messages |
| `ACK` | C→S (ack) | `{ msgId }` |
| `ACK_OK` / `ACK_FAIL` | S→C | `{ ok, msgId }` / `{ ok:false, code, message }` |

Subscription event strings: `<producer>-<event>` lowercased;
`tyo-mq-all-<event>` for any-producer; `<producer>-tm-all` for all events
of one producer; topic patterns ride in the event position with
`mode: 'topic'`.

## Authorization flow

| Event | Direction | Payload |
|-------|-----------|---------|
| `AUTHORIZATION_REQUEST` | C→S (ack) | `{ realm, role, client_id, client_name, client_token, challenge_response? }` → `{ ok, request_id, status }` |
| `AUTHORIZATION_NEXT` | C→S (ack) | `{ body: { realm? }, proof }` → `{ ok, request }` |
| `AUTHORIZATION_DECIDE` | C→S (ack) | `{ body: { request_id, approved, role?, reason? }, proof }` → `{ ok, request }` |
| `AUTHORIZATION_APPROVED` | S→C | `{ request_id, realm, role }` (to the requester) |
| `AUTHORIZATION_REJECTED` | S→C | `{ request_id, reason }` |
| `AUTH_MANAGEMENT_COMMAND` | C→S (ack) | `{ body: { command, ... }, proof }` → command result ([[Management Commands]]) |

`proof` = `{ timestamp, nonce, signature }` where `signature` is
HMAC-SHA256(secret, `action \n timestamp \n nonce \n stableJson(body)`).
Nonces are single-use; timestamps valid for ±5 minutes.

## Remote namespace (`/remote`)

| Event | Direction | Payload |
|-------|-----------|---------|
| `REMOTE_TICKET_REQUEST` | C→S main ns (ack) | `{ session_id?, machine_id?, role: 'agent'\|'viewer' }` → `{ ok, session_id, ticket, role, expires_in }` |
| `auth` | C→S /remote | `{ ticket, session_id }` → `auth_ok` / `auth_error` |
| `frame` | agent→viewers | binary frame |
| `input.mouse`, `input.keyboard` | viewer→agent | input event objects |

## Encryption, sealed sender, push wake (opt-in)

Full semantics in [[E2EE Payloads]] and [[Sealed Sender and Push Wake]].

| Event | Dir | Payload |
|-------|-----|---------|
| `PRODUCE` (`enc`) | C→S | `{ …, enc: { v, alg, epk, iv, kid }, message: <b64> }` — encrypted payload; `wake?: "alert" \| "silent" \| false` push-wake hint |
| `KEY_PUBLISH` | C→S | `{ identity, key_id, alg, public_key }` |
| `KEY_LOOKUP` | C→S | `{ identity }` → `{ keys: [...] }` |
| `PREKEY_PUBLISH` | C→S | `{ identity, identity_key, registration_id, device_id, signed_prekey(_id,_sig), kyber_prekey(_id,_sig), one_time_prekeys }` → `{ ok, one_time_available }` |
| `PREKEY_TAKE` | C→S | `{ identity }` → bundle + one consumed one-time prekey, `one_time_remaining` |
| `DEVICE_CHALLENGE` | C→S | **1.12.0** — `{ account, device }` → `{ ok, nonce, expires_ms }`: a single-use, socket-bound nonce (32 random bytes, base64, 60 s) that a linked device signs to register `<account>.N` |
| `DEVICES_PUBLISH` | C→S | **1.11.0** — `{ record, sig }`: the account's phone-signed device list (canonical JSON `{account, devices:[{id,reg,label?,added?}], secrets, seq, v:1}`, XEdDSA over `"tyo-devlist-v1\n" ‖ record` by the device-1 identity key). Only the socket registered as the bare account may publish; `seq` must increase. → `{ ok, account, seq, unchanged? }` |
| `DEVICES_FETCH` | C→S | **1.11.0** — `{ account }` → `{ ok, account, seq, devices: {record, sig} \| null }` (null = never published; clients treat as `[1]`) |
| `PREKEY_STATS` | C→S | `{ identity? }` → `{ has_bundle, pool_size, updated_at }` per identity |
| `SEALED_CERT_REQUEST` | C→S | `{ identity, identity_key, device_id }` → `{ sender_cert, server_cert }` |
| `SEALED_UAK_SET` | C→S | `{ identity, mode, uak? }` → `{ ok, mode, durable }` |
| `SEALED_DELIVER` | C→S | `{ to: { realm, identity }, uak?, blob, msg_id?, wake? }` → `{ ok, delivered }` |
| `SEALED_MESSAGE` | S→C | `{ blob, msg_id, queue_id? }` — acked by the client in ack mode |
| `SEALED_DELIVER` (1.11.0 addition) | C→S | optional `devices_seq`: when older than the recipient account's stored list, the ack adds `{ stale_devices:true, devices_seq, devices:{record,sig} }` so the sender re-fans |
| `SEALED_SUBSCRIBE` | C→S | `{ identity, ack?: true }` → `{ replayed, dead, pending, more }` |
| `PUSH_REGISTER` / `PUSH_UNREGISTER` | C→S | `{ identity, transport, token \| endpoint, app_id?, env? }` → `{ ok, transport, count }` |
| `PUSH_WAKE_STATS` | C→S | `{ identity? }` → per-recipient / per-sender wake tally |
| `SUBSCRIPTIONS` | C→S | `{ consumer?, event? }` → the caller's realm's live routing table: per consumer `online`, `linked_producers`, and each subscription's `event`, `producers`, `durable`, `ack_required`, `group`, `mode`, `topic_pattern`; plus `limits` when quotas are on. Metadata only, acked. Broker ≥ 1.5.1 |
| `DUPLICATE_REGISTRATION` | S→C | `{ name, realm, rejected_id, rejected_socket, at }` — to the live holder when a distinct instance tried its name |

## HTTP (opt-in)

`GET /health`, `GET /api/metrics`, `GET /api/stats`,
`GET /api/realms/{realm}/dlq` — see [[Observability HTTP API]].

## Multi-device (1.11.0)

A linked device N (2..5) is a named identity of its account: `<account>.N`. The account's token may
register it (identity binding accepts the suffix); it registers its own consumer name, push endpoint
and UAK, and its prekey bundle lives in the directory under that name (`PREKEY_PUBLISH`/`PREKEY_TAKE`
with `device`, absent = 1). The phone (device 1) publishes the signed device list (`DEVICES_PUBLISH`);
anyone fetches it (`DEVICES_FETCH`, also returned inside `PREKEY_TAKE`). Sealed-sender certificates for
(account, N) are minted only for the socket registered as `<account>.N`. Senders may put the `seq` they
fanned out against in `devices_seq` on `SEALED_DELIVER` and get the current list back in the ack when
they are behind. Design: secure-chat `docs/superpowers/specs/2026-11-16-multi-device-design.md`.

**Enforcement (1.11.1).** Once an account has published a device list, a linked device `N` that is not on
the current list is refused with `403 "device N is not on the account's device list (seq S)"` at three
points: consumer/producer registration (an `ERROR` frame), `PREKEY_PUBLISH` for that device, and
`SEALED_CERT_REQUEST` for that device. Device 1 is never refused, and accounts that have never published a
list behave as before. Publish the list before a linked device first connects; a list that omits a live
device locks it out until the phone republishes. A removed device's stale bundle stays in the directory until
replaced — peers drop its messages by list, as before.

**Proof of possession (1.12.0).** The token is per account (or anonymous), so what binds `<account>.N` to
its owner is the account identity key that every device holds. To register a linked device: call
`DEVICE_CHALLENGE { account, device }`, sign the UTF-8 bytes `"tyo-devreg-v1\n" + account + "\n" + N +
"\n" + nonce` (the base64 nonce string exactly as received) with the identity key (XEdDSA, as for the
device list), and put `device_proof: { nonce, sig }` on the `CONSUMER` or `PRODUCER` frame. The broker
verifies it against the account's device-1 published bundle `identity_key`. Required for every linked
device whatever the token; for device 1 (the bare name) a proof is verified when offered and not required.
Refusals arrive as `ERROR` frames: `403 device proof required`, `403 device proof invalid`, `409 device
challenge expired or unknown` (also a consumed nonce or a challenge for another account/device), `409
publish the device-1 prekey bundle first`. The device-list check runs first.
