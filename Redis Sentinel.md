Redis Sentinel
==============


There are two ways, how to use Redis sentinel with Lettuce.

  1. Direct connection to sentinel, for issuing sentinel commands
  2. Redis discovery using sentinel.

In both cases you've to supply a RedisURI since the Redis Sentinel integration supports multiple Sentinel hosts to
provide a high availability.

Please note: Redis Sentinel integration provides only async connections and no connection pooling until now.


### Examples


***Sentinel connection**

```java
RedisURI redisUri = RedisURI.Builder.sentinel("sentinelhost1", "mymaster").withSentinel("sentinelhost2").build();
RedisClient client = new RedisClient(redisUri);

RedisSentinelAsyncConnection<String, String>  connection = client.connectSentinelAsync();

Map<String, String> map = connection.master("mymaster").get();
```

**Redis master discovery**

```java
RedisURI redisUri = RedisURI.Builder.sentinel("sentinelhost1", "mymaster").withSentinel("sentinelhost2").build();
RedisClient client = new RedisClient(redisUri);

RedisConnection<String, String> connection = client.connect();
```

Please note: Every time you connect to redis using sentinel, the redis master is discovered using a new connection to a sentinel. This
can be time consuming, especially when multiple sentinels are tried and run perhaps into timeouts.
