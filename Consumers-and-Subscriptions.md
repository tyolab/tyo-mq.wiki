# Consumers and Subscriptions

A consumer is a named subscriber:

```javascript
const consumer = await mq.createConsumer('dashboard');

// stable identity for durable delivery (defaults to the name):
const worker = await mq.createConsumer('worker', { consumer_id: 'worker-7' });
```

Consumer names are unique per realm: a second live socket registering an
existing name is rejected with an error and disconnected (this protects you
from two instances accidentally sharing one `app_id`).

## Subscribe forms

```javascript
// 1. A specific event from a specific producer
consumer.subscribe('weather-station', 'temperature', handler);

// 2. A specific event from ANY producer (note the options argument)
consumer.subscribe('temperature', handler, {});

// 3. ALL events from one producer
consumer.subscribe('weather-station', handler);

// 4. An MQTT-style topic pattern — see [[Topics and Wildcards]]
consumer.subscribe('org/acme/machine/+/cmd', handler, { mode: 'topic' });
```

All forms take an options object as the last argument before/after the
callback (see below) and re-subscribe automatically on reconnect
(`subscribeOnce` opts out of that).

## The handler

```javascript
consumer.subscribe(producer, event, function (message, from, ack, raw) {
    // message — the payload
    // from    — producing client's name
    // ack     — function; call it for manual ACK (see reliability page)
    // raw     — full envelope: { event, message, from, msgId?, delivery_attempt? }
});
```

`raw.event` is useful in topic mode — it carries the concrete topic that
matched your pattern.

## Subscription options

| Option | Meaning |
|--------|---------|
| `durable: true` | queue messages while this consumer is offline — [[Persistence and Durable Delivery]] |
| `consumer_id` | stable identity for durable replay (defaults to the consumer's id/name) |
| `ack: true` | request ACK-tracked delivery (auto-ACK after the handler resolves) |
| `manual_ack: true` | ACK-tracked, but you call `ack()` yourself |
| `ack_timeout: '30s'` | how long the server waits for an ACK before retrying |
| `retry: { max_attempts, delay, backoff }` | retry policy — [[ACK, Retry and the Dead Letter Queue]] |
| `mode: 'topic'` | treat the event as an MQTT-style pattern — [[Topics and Wildcards]] |
| `group: 'name'` | join a consumer group — [[Consumer Groups]] |
| `reconnect: false` | do not re-subscribe automatically after reconnect |

## Connection state callbacks

Consumers learn when their producers come and go:

```javascript
consumer.setOnProducerOnlineListener('weather-station', () => { ... });
```

The server emits per-client `CONNECT-<id>` / `DISCONNECT-<id>` events as
producers/consumers go on- and offline; the client library wires these up
for you.

## Unsubscribing

```javascript
consumer.unsubscribe('temperature', 'weather-station', (err, ack) => {
  // ack: { ok: true, removed: 1, event: 'weather-station-temperature' }
  //   or { ok: false, reason: 'not_subscribed' }
});
consumer.clearSubscriptions();   // all LOCAL consume handlers only
```

`unsubscribe()` undoes everything `subscribe()` set up: the local handler,
the automatic re-subscribe on reconnect, **and the broker-side entry** (it
sends `UNSUBSCRIBE` with the same `{ event, producer, consumer }` the
subscription was made with). The broker removes the subscription, drops the
consumer→producer link when no other subscription of that consumer still
uses it, and frees the [[Rate Limits and Quotas|quota]] slot.

Requires broker ≥ 1.5.0 and client ≥ 0.2.2. Before that, `UNSUBSCRIBE` was
a silent no-op for named consumers (the broker keyed the delete by socket id
while subscriptions are stored by consumer name), so every ended
subscription stayed registered. Release short-lived per-topic subscriptions
explicitly — they are deliberately **not** removed on disconnect.

Losing the connection does **not** unsubscribe — subscriptions are part of
the server-side registry and survive disconnects by design, so a reconnecting
consumer gets its routing back without re-subscribing.

## Durable subscriptions (broker ≥ 1.6.0)

The routing table itself is persisted: every **named** consumer's
subscriptions (event, producer link, scope, durable/ack/group/mode options)
are written through to a SQLite file (`tyo-mq.subscriptions.sqlite` by
default, owner-only) and hydrated at boot with the consumer marked offline.
So after a broker restart, a `guaranteed` message to a consumer that has not
reconnected yet is still **enqueued for it and still wakes it** — before 1.6.0
the broker simply did not know such a consumer existed until it re-subscribed,
and the message was dropped with no trace. Anonymous (socket-id) consumers are
never persisted. Configure with `subscription_store: { filename }` or disable
with `subscription_store: false` ([[Server Configuration]]).

## Inspecting the routing table

`SUBSCRIPTIONS` is a read-only, acked diagnostic (same family as
`PREKEY_STATS`): any authenticated socket can ask for its own realm's live
subscription table — per consumer, whether it is online, which producers it is
linked to, and each subscription's event string and options. Filter with
`{ consumer: 'name' }` or `{ event: 'substring' }`. Use it to answer "is X
actually subscribed to Y right now?" without reading broker internals. Never
returns message content. Broker ≥ 1.5.1 ([[Protocol Reference]]).

## Authentication

With auth enabled, the subscribing socket needs the `consumer`, `both`,
`manager`, or `admin` role. How consumers get in (pre-shared realm keys,
automatic admission) is covered in [[Roles and Connection Authorization]].
