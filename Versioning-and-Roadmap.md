# Versioning and Roadmap

tyo-mq grew through six planned phases
([PLAN.md](https://github.com/tyolab/tyo-mq/blob/master/PLAN.md)), each
released as a backwards-compatible minor version:

| Version | Milestone |
|---------|-----------|
| 0.4.x | Phase 1 — token auth + realm isolation (opt-in) |
| 0.5.x | Phase 2 — persistence, durable queues, TTL (opt-in per subscription) |
| 0.6.x | Phase 3 — ACK, retry, dead-letter queue (ACK negotiated per subscription) |
| 0.7.x | Roles rework — `manager` role, pre-shared keys, producer acceptance |
| 0.8.x | Phase 4 — topic wildcards, consumer groups, broadcast (opt-in) |
| 0.9.x | Phase 6 tier 1 — cluster settings sync over shared Redis (opt-in) |
| 0.10.x | Phase 5 — opt-in HTTP observability (health, Prometheus metrics, stats, DLQ) |
| 0.11.x | Phase 6 complete — live cross-node routing, shared authorization requests, DLQ tooling; relicensed MIT → Apache-2.0 |
| 0.14.x | [[Ephemeral Realms]] (disposable, TTL-swept realm form); opt-in SQLite auth store for realms/tokens ([[Server Configuration]]); realm-/prefix-scoped external auth validators ([[Authentication and Realms]]); config-driven [[Remote Namespace]] relay with WebRTC signaling + catch-all |
| 0.15.x | [[Custom Namespaces]] — pluggable socket.io namespaces from operator modules; `/remote` refactored onto the same contract |
| 0.16.x | [[Rate Limits and Quotas]] — opt-in abuse protection: per-socket/per-IP token buckets, registration/subscription/queue quotas, per-realm overrides |
| 0.17.x | Realm-scoped management commands — a realm's own manager key can sign `set_realm_lifetime`, `set_realm_key`, `set_realm_acceptance` for its own realm (extend its lifespan, rotate its key, toggle approval) without the global admin token; realm-signed lifetime changes are capped by the provisioning token's `ephemeral_only` / `max_ttl` ([[Management Commands]], [[Ephemeral Realms]]) |
| 1.0.x | All phases stable; semantic versioning from here. [[E2EE Payloads]] — client-library payload encryption (`ecdh-es-p256-a256gcm`, broker-blind, cross-language vectors) + broker key directory; Signal **prekey directory** (`PREKEY_PUBLISH` / `PREKEY_TAKE`); **sealed sender** (certificate minting, per-recipient UAK, `SEALED_DELIVER`, offline store-and-forward) ([[Sealed Sender and Push Wake]]); error-tolerant Redis with SQLite fallback |
| 1.1.x | **Push wake** — contentless FCM / APNs / UnifiedPush wake for offline recipients, SSRF-guarded, multi-transport, multi-project; opt-in ntfy-style HTTP pub/sub surface (`POST /pub`, SSE `GET /sub` with resume) |
| 1.2.x | **TYO Notify** — ntfy-compatible push notification service (`/notify/{topic}` publish/subscribe, phone push with content or wake delivery) |
| 1.3.x | Sealed hardening — guaranteed-once `SEALED_SUBSCRIBE` drain (ack mode), per-recipient inbound cap |
| 1.4.x | Offline **JWKS** validator mode for prefix-scoped external validators; connection identity bound to the token's identity claim ([[Authentication and Realms]]) |
| 1.5.x | `UNSUBSCRIBE` object form (`{ event, producer, consumer, scope? }`, acked) with full server-side cleanup — previously a silent no-op for named consumers ([[Consumers and Subscriptions]], [[Protocol Reference]]) |
| 1.6.x | **Durable subscriptions** — the plaintext routing table persists across restarts, so guaranteed delivery and push wake reach consumers that have not reconnected since a deploy ([[Consumers and Subscriptions]]); `SUBSCRIPTIONS` diagnostic (1.5.1) |
| 1.7.x | Per-realm **direct routing** for `to`-addressed messages (`set_realm_routing`) — addressee-only delivery, enqueue and wake; stable durable-queue key for named consumers that omit `consumer_id`; client IPs from X-Forwarded-For behind a loopback proxy ([[Producers]], [[Management Commands]]) |
| 1.8.x | [[TYO Notify]] as a code-delivery channel — owner-minted **publisher tokens** (`/notify/{topic}/publishers`), message **`expires`**, publish **delivery result** (`X-Tyo-Delivery: wait`) |
| 1.9.x | Per-app **APNs provider keys** (`TYO_MQ_PUSH_APNS_KEYS`) so one broker pushes to several iOS apps; TYO Notify production moves to mq.tyo.com.au ([[TYO Notify]]) |
| 1.9.1–1.9.2 | Notify push registry: a successful push refreshes the registration (idle TTL means idle); **unauthenticated-socket grace** (`auth.unauthenticated_grace_ms`) cuts zombie reconnects ([[Authentication and Realms]]) |
| 1.10.x | Notify `sender` display name on messages and push payloads ([[TYO Notify]]) |
| 1.11.x | **Multi-device Phase 1** — per-device prekey bundles, phone-signed device lists (`DEVICES_PUBLISH`/`FETCH`), `<account>.N` identities, per-device sealed certs, `stale_devices` ack; **1.11.1** refuses a `.N` absent from the stored list at registration / bundle publish / cert request; **1.11.2** pins sealed certs to the account's published identity key; **1.12.0** proof of possession at linked-device registration (`DEVICE_CHALLENGE` + `device_proof`); **1.12.1** Notify APNs frame carries `sender`/`expires` + `apns-expiration` ([[TYO Notify]]); **1.12.2** Notify push-registry idle TTL 30d → 365d default, `notify.registry_ttl`, prunes logged; **1.12.3** PRODUCE_CHUNK reassembly bounded per socket (8 transfers / 32 MB / idle 60 s / total ≤ 256 / part ≤ 1 MB) and a produced message without `event` is refused 400 (used to crash the broker); **1.12.4** Notify `Title`/`X-Tyo-Sender`/`Tags` decode RFC 2047 and raw UTF-8 ([[TYO Notify]]); **1.12.5–1.12.7** cluster mode fixes — a cluster block from the settings file starts the sync, a late-started cluster gets the message relay, a node keeps its own `cluster` block on settings sync ([[Clustering]]); **1.12.8** every wake decision logged, admin `realm` on `PUSH_WAKE_STATS`/`SUBSCRIPTIONS` ([[Protocol Reference]]) |
| master (post-1.11.0) | Notify private topics, actions, status boards and the `tyo-notify` CLI; durable prekey directory, UAK registry and push registry; `DUPLICATE_REGISTRATION` holder signal; per-message `wake` kinds + `set_realm_push`; lost-ack requeue for online sealed delivery; pre-shared keys and management tokens **hashed at rest**, `grace` rotation for realm and manager keys ([[Secrets and Key Rotation]]); `set_realm_push` realm-scoped; `PUSH_WAKE_STATS`; `scripts/admin-command.js`; `TYO_MQ_LOG_LEVEL` |

## Compatibility promises

- `new Server()`, `createProducer()`, `createConsumer()` — stable API.
- Every major feature is **opt-in**: auth (`auth.enabled`), durability
  (`durable` per subscription), ACK (per subscription), topics
  (`mode: 'topic'`), groups (`group`), broadcast (produce option), HTTP API
  (`http_api.enabled`), clustering (`cluster.enabled`), the SQLite auth
  store (`auth_store`), ephemeral realms (`ephemeral` per realm),
  scoped external validators (per realm/prefix), payload encryption (per
  produce / per-realm `e2ee` policy), sealed sender (`TYO_MQ_SEALED_*`), push
  wake (`TYO_MQ_PUSH_TRANSPORT`), the HTTP pub/sub and Notify surfaces
  (`TYO_MQ_HTTP_PUBLISH_ENABLED`, `TYO_MQ_NOTIFY`). A configuration
  that doesn't mention them behaves like the original broker.
- Default port `17352`, socket.io transport, and the npm package name don't
  change.

## What does not change

- socket.io as the transport (browser compatibility, wide client support)
- JavaScript / Node.js
- Apache-2.0 license (relicensed from MIT in 0.11.x)

## Use cases the feature set unlocks

| Use case | Features |
|----------|----------|
| Fleet control — commands to remote agents across orgs | realms + durability + ACK + topics + broadcast |
| Multi-tenant SaaS event bus | auth + realms + pre-shared keys |
| Microservice bus with load-balanced workers | consumer groups |
| Reliable task queue surviving worker restarts | durable + ACK + retry + DLQ |
| Real-time dashboards | topic wildcards + metrics |
| Remote screen/control sessions | `/remote` ticket streaming |
