Client Resources are configuration settings for the client related to performance, concurrency, and events. A vast part of `ClientResources` are thread pools (`EventLoopGroup`s and `EventExecutorGroup`) that are used to feed the connection workers. In general, it is a good idea to reuse instances of `ClientResources` across multiple clients.

`ClientResources` are stateful and need to be shut down if they are supplied from outside the client.

## Creating `ClientResources`

Instances of `ClientResources` are required to be immutable. Instances can be created by different patterns.

**The `create()` factory method**

By using the `create()` method on `DefaultClientResources` you create `ClientResources` with default settings:

```java
ClientResources res = DefaultClientResources.create();
```

This approach fits the most needs.

**Resources builder**

You can build instances of `DefaultClientResources` by using the embedded builder. It is designed to apply the builder arguments in a fluent fashion and then create the ClientResources at the end:

```java
ClientResources res = new DefaultClientResources.Builder().
                        .ioThreadPoolSize(4)
                        .computationThreadPoolSize(4)
                        .build()
```

The builder accepts besides the thread pool sizes as well shared `EventLoopGroup`s and a shared `EventExecutorGroup`. These are advanced settings.

## Using and reusing `ClientResources`

A `RedisClient` and `RedisClusterClient` can be created without passing `ClientResources` upon creation. The resources are exclusive to the client and are managed by the client itself. Upon a `shutdown()` of the client instance `ClientResources` are shut down.

```java
RedisClient client = RedisClient.create();
...
client.shutdown();
```

If you need multiple instances of a client or you want to provide existing thread infrastructure, you can configure a shared `ClientResources` instance with the builder. The shared client resources are passed upon creation to the client:

```java
ClientResources res = DefaultClientResources.create();
RedisClient client = RedisClient.create(res);
...
client.shutdown();
res.shutdown();
```

Shared client resources are never shut down by the client. Same applies for shared `EventLoopGroupProvider`s that are an abstraction to provide `EventLoopGroup`s.


## Configuration settings

<table>
  <tr>
    <th>Name</th>
    <th>Method</th>
    <th>Default</th>
  </tr>
  <tr>
    <td><strong>I/O Thread Pool Size</strong></td>
    <td><code>ioThreadPoolSize</code></td>
    <td><code>Runtime#availableProcessors()</code></td>
  </tr>
  <tr>
    <td colspan="3">The number of threads in the I/O thread pools. The number defaults to the number of available processors that the runtime returns (which, as a well-known fact, sometimes does not represent the actual number of processors). Every thread represents an internal event loop where all I/O tasks are run. The number does not reflect the actual number of I/O threads because the client requires different thread pools for Network (NIO) and Unix Domain Socket (EPoll) connections. The minimum I/O threads are <code>3</code>. A pool with fewer threads can cause undefined behavior.</td>
  </tr>
  <tr>
    <td><strong>Computation Thread Pool Size</strong></td>
    <td><code>computationThreadPoolSize</code></td>
    <td><code>Runtime#availableProcessors()</code></td>
  </tr>
  <tr>
    <td colspan="3">The number of threads in the computation thread pool. The number defaults to the number of available processors that the runtime returns (which, as a well-known fact, sometimes does not represent the actual number of processors). Every thread represents an internal event loop where all computation tasks are run. The minimum I/O threads are <code>3</code>. A pool with fewer threads can cause undefined behavior.</td>
  </tr>
  <tr>
    <td><strong>Provider for EventLoopGroup</strong></td>
    <td><code>eventLoopGroupProvider</code></td>
    <td>none</td>
  </tr>
  <tr>
    <td colspan="3">For those who want to reuse existing netty infrastructure or the total control over the thread pools, the <code>EventLoopGroupProvider</code> API provides a way to do so. <code>EventLoopGroup</code>s are obtained and managed by an <code>EventLoopGroupProvider</code>. A provided <code>EventLoopGroupProvider</code> is not managed by the client/resources shut down and needs to be shutdown outside the client.</td>
  </tr>
  <tr>
    <td><strong>Provided EventExecutorGroup</strong></td>
    <td><code>eventExecutorGroup</code></td>
    <td>none</td>
  </tr>
  <tr>
    <td colspan="3">For those who want to reuse existing netty infrastructure or the total control over the thread pools can provide an existing <code>EventExecutorGroup</code> to the client resources. A provided <code>EventExecutorGroup</code> is not managed by the client/resources shut down and needs to be shutdown outside the client.</td>
  </tr>
</table>