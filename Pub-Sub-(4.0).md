lettuce provides support for Publish/Subscribe on Redis Standalone and Redis Cluster connections. The connection is notified on message/subscribed/unsubscribed events after subscribing to channels or patterns. Sync, async and reactive API's are available to operate on the connection.

## Subscribing
A connection can notify multiple listeners that implement `RedisPubSubListener` (lettuce provides a `RedisPubSubAdapter` for convenience). All listener registrations are kept within the `StatefulRedisPubSubConnection`/`StatefulRedisClusterConnection`.

## Synchronous example
```java
StatefulRedisPubSubConnection<String, String> connection = client.connectPubSub()
connection.addListener(new RedisPubSubListener<String, String>() { ... })

RedisPubSubCommands<String, String> sync = connection.sync();
sync.subscribe("channel");
```

## Asynchronous example
```java
StatefulRedisPubSubConnection<String, String> connection = client.connectPubSub()
connection.addListener(new RedisPubSubListener<String, String>() { ... })

RedisPubSubAsyncCommands<String, String> async = connection.async();
RedisFuture<Void> future = async.subscribe("channel");
```

## Reactive API

The reactive API provides two hot `Observable`s to listen on `ChannelMessage`s and `PatternMessage`s. The `Observable`s receive all inbound messages. You can do filtering using the observable chain if you need to filter out the interesting ones,  The `Observable` stops triggering events when the subscriber unsubscribes from it.

```java
StatefulRedisPubSubConnection<String, String> connection = client.connectPubSub()

RedisPubSubReactiveCommands<String, String> reactive = connection.reactive();
reactive.subscribe("channel").subscribe();

reactive.observePatterns().doOnNext(patternMessage -> {...}).subscribe()
```

## Redis Cluster example
```java
StatefulRedisClusterConnection<String, String> connection = clusterClient.connectPubSub()
connection.addListener(new RedisPubSubListener<String, String>() { ... })

RedisPubSubCommands<String, String> sync = connection.sync();
sync.subscribe("channel");
```