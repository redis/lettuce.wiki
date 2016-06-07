Lettuce connections are designed to be long-lived and feature [auto-reconnection](Client-options#auto-reconnect). 
While connection pooling is not necessary in most cases it can be helpful in certain use cases.
lettuce provides connection pooling for Redis Standalone and Redis Sentinel-managed connections, but it's a _[deprecated feature](#rationale-for-deprecating-connection-pooling)_ with currently no replacement. You should rather use own pooling mechanisms if you require pooling.

## Prerequisites

Lettuce requires Apache's [common-pool2](https://commons.apache.org/proper/commons-pool/) dependency (at least 2.2) to provide connection pooling. Make sure to include that dependency on your classpath. Otherwise you won't be able using connection pooling.

If using Maven, add the following dependency to your `pom.xml`:

```
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-pool2</artifactId>
    <version>2.4.2</version>
</dependency>
```

## Pooling for Redis Standalone and Redis Sentinel-managed connections
lettuce provides connection pooling for Redis Standalone and Redis Sentinel-managed connections. The connection pool allows to create connections and use them as you require. Used connections can be returned to the pool and can be reused. Connection pooling is available for sync and async APIs.

**Basic usage**
```
RedisConnectionPool<RedisConnection<String, String>> pool = client.pool();
try(RedisConnection<String, String> connection = pool.allocateConnection()){
    connection.multi();
    connection.set("key", "value");
    connection.set("key2", "value2");
    connection.exec();
}

// when terminating
pool.close();
```

**Async usage**
```
RedisConnectionPool<RedisAsyncConnection<String, String>> pool = client.asyncPool();
try(RedisConnection<String, String> connection = pool.allocateConnection()){
    connection.multi();
    connection.set("key", "value");
    connection.set("key2", "value2");
    connection.exec().get();
}

// when terminating
pool.close();
```

Pooled connections implement `AutoCloseable` to support try-with-resources notion. Calling `close()` on a pooled instance will redirect the call to release the connection back to the pool. Pooled connections are only useful if:

* You use blocking calls such as `BLPOP`, `BRPOP`, ... to not block the whole connection. Once a connection is blocked by a blocking command, it will stay in this state until Redis responds with the result
* You use transactions (`MULTI`/`EXEC`). Transactions will switch your connection in a transactional state. Other threads which share the connection would fall unintentionally into the transaction.

The connection pool can be configured with `maxIdle` and `maxActive` parameters which default to `5` and `20`.

## Pooling for Redis Cluster

Pooling for Redis Cluster connections is not supported. The main reason is that cluster connections do not allow global transactions at all and connection pooling was deprecated with lettuce 4.0.

## Rationale for deprecating connection pooling

Lettuce is thread-safe by design which is sufficient for most cases. All Redis user operations are executed single-threaded. Using multiple connections does not impact the performance of an application in a positive way. The use of blocking operations usually goes hand in hand with worker threads that get their dedicated connection. The use of Redis Transactions is the typical use case for dynamic connection pooling as the number of threads requiring a dedicated connection tends to be dynamic. That said, the requirement for dynamic connection pooling is limited. Connection pooling always comes with issues. Configuration or default settings do not fit the targeted use and raise questions. That's the reason to deprecated connection pooling like it's implemented today.