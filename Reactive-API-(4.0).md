lettuce 4.0 provides support for ReactiveX (Reactive Extensions) by using the [RxJava library](https://github.com/ReactiveX/RxJava). All commands return an `Observable<T>` which an Observer can subscribe to. That Observer reacts to whatever item or sequence of items the `Observable<T>` emits. This pattern facilitates concurrent operations because it does not need to block while waiting for the Observable to emit objects. Instead, it creates a sentry in the form of an Observer that stands ready to react appropriately at whatever future time the Observable does so.

For more information about Reactive Extensions and Observables go to http://reactivex.io

The reactive API is part of the lettuce core and is integrated the same way natively as the asynchronous API. Both, the reactive and the asynchronous API operate using callbacks from the command decoding layer that utilizes netty.

In RxJava observables emit single elements instead of collection types. Lettuce follows this pattern for commands usually returning `List`s and `Set`s. `Map`s are not decomposed into single elements of Key-Value pairs, the types of commands returning `Map`s remain unchanged and are transported within `Observable<Map<K, V>>`. 

All `Observables` returned from the Redis Standalone, Redis Cluster, and Redis Sentinel API are [cold](https://github.com/ReactiveX/RxJava/wiki/Backpressure#hot-and-cold-observables-and-multicasted-observables), meaning that no I/O happens until they are subscribed to. As such an observer is guaranteed to see the whole sequence from the beginning. So just creating an Observable won’t cause any network IO thus creating and discarding Observables is cheap. `Observables` created for a Publish/Subscribe emit `PatternMessage`s and `ChannelMessage`s once they are subscribed to. 

Observables are completed on the netty `EventLoop`. While this is fine for most operations, no blocking operations must be made. Use rather a `Scheduler` if you need to invoke blocking or long-running operation once the `Observable` completes.

## Chaining
Multiple Observables [can be chained](https://github.com/ReactiveX/RxJava/wiki/Combining-Observables) in a non-blocking style so one observable can operate on the result of its predecessor.

## Exceptions
Exceptions are transported within the Observable flow. They can be handled using the `Subscriber.onError` for example. Exceptions complete the Observable, meaning that the Observable no longer emits further elements or exceptions once an exception is thrown.

### Examples

**Blocking example**

```java
RedisStringReactiveCommands<String, String> reactive = client.connect().reactive();
Observable<String> set = reactive.set("key", "value");
set.toBlocking().first();
```

**Non-blocking example**

```java
RedisStringReactiveCommands<String, String> reactive = client.connect().reactive();
Observable<String> set = reactive.set("key", "value");
set.subscribe();
```

**Chaining example**

```java
RedisStringReactiveCommands<String, String> reactive = client.connect().reactive();
List<String> values = reactive.keys("*").flatMap(reactive::get).toList().toList().toBlocking().first();
```