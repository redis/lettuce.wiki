lettuce provides connection pooling for Redis Standalone and Redis Sentinel-managed connections. While pooling is not necessary when using lettuce it can be handy for some certain scenarios. Lettuce connections are designed to be long-lived and feature [auto-reconnection](Client-options#auto-reconnect). Multiple threads can use one connection concurrently.

_Connection pooling in lettuce is a deprecated feature. You should rather use own pooling mechanisms if you require pooling._

## Prerequisites

Lettuce requires Apache's [common-pool2](https://commons.apache.org/proper/commons-pool/) dependency (at least 2.2) to provide connection pooling. Make sure to include that dependency on your classpath, otherwise you won't be able using connection pooling.

If using Maven, add following dependency to your `pom.xml`:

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