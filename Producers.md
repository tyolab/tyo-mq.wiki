# Producers

A producer is a named publisher. Create one through the Factory:

```javascript
const producer = await mq.createProducer('weather-station');

// optional: a default event name and per-producer default TTL
const producer2 = await mq.createProducer('tasks', { default_ttl: 3600 });
```

## Producing

```javascript
producer.produce('temperature', { celsius: 21.5 });

// with options
producer.produce('command', payload, {
    ttl: 3600,                 // seconds this message may wait in a durable queue
    guaranteed: true,          // enqueue for offline subscribers even if their
                               // subscription is not durable
    broadcast: 'realm',        // see [[Broadcast]]
    // broadcast: 'group', group: 'workers'
});

// legacy positional form: produce(event, data, lifespanSeconds)
```

If a default event name was configured, `produce(data)` works too.

### TTL

Effective TTL for a durably queued message, in priority order:

1. `ttl` in the produce options
2. the producer's `default_ttl`
3. the storage backend's `default_ttl` (24 h out of the box)

Expired messages are purged without delivery. See
[[Persistence and Durable Delivery]].

### Guaranteed delivery

`guaranteed: true` (aliases: `guaranteed_delivery`, `delivery: 'guaranteed'`)
makes the broker enqueue the message for **any** matching subscriber that is
currently offline — even subscribers that did not opt into `durable`
subscriptions. Use it for messages that must not be lost regardless of how
the consumer subscribed.

### Direct addressing (`to`)

`produce(event, data, options, to)` puts the recipient's consumer name in the
frame as `to`. By default the broker treats `to` as **pass-through metadata**:
the message still fans out to every subscriber of the event (each consumer
filters client-side), and with `guaranteed` every offline subscriber gets a
durable copy and a push wake. For a realm whose messages are private between
two parties that is the wrong shape — every device sees who is messaging whom.

Turn on **direct routing** for the realm (`set_realm_routing { realm, direct:
true }`, broker ≥ 1.7.0 — [[Management Commands]]) and a `to`-addressed message
reaches **only** the consumer whose name equals `to`: live if it is connected,
durably enqueued (and woken) if not — including after a broker restart, via
the durable subscription table — and never recorded for HTTP-SSE catch-up. An
unknown `to` reaches no one. Messages without `to` are unaffected, and so are
realms that have not opted in. No client flag: sending `to` is the opt-in.

## Subscription awareness

Producers are told who listens to them:

```javascript
producer.setOnSubscriptionListener((subscriber) => {
    // { name, id, socket, events: [...], online: true }
});
```

The server also notifies producers when their subscribers connect,
disconnect, and reconnect.

## Large messages

`produce()` transparently splits payloads larger than 256 KB into ordered
`PRODUCE_CHUNK` frames; the server reassembles before routing, and does the
same on the way out to consumers. Nothing to configure.

## Names and identity

- Producer names are scoped to the realm — `weather-station` in realm
  `acme` and in realm `beta` are unrelated.
- If a second connection registers an existing producer name, the previous
  holder receives an error notice and subscription state is re-sent —
  intentional for producer fail-over, but avoid running two live producers
  with one name.

## Authentication

With auth enabled, the producing socket must hold the `producer`, `both`,
`manager`, or `admin` role; see [[Roles and Connection Authorization]] for
how producers are *accepted* into a realm.
