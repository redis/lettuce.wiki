Unix Domain Sockets
===================

lettuce supports since version 3.2 Unix Domain Sockets for connecting to Redis. 

**Connecting to Redis using RedisURI**

```java
RedisURI redisUri = RedisURI.Builder
                             .socket("/tmp/redis")
                             .withPassword("authentication")
                             .withDatabase(2)
                             .build();

RedisClient client = new RedisClient(redisUri);
```

**Connecting to Redis using String RedisURI**

```java
RedisURI redisUri = RedisURI.create("redis-socket:///tmp/redis");
RedisClient client = new RedisClient(redisUri);
```

Unix Domain Sockets are inter-process communication channels on POSIX compliant systems. They allow to exchange data between processes on the same host operating system. When using Redis, which is usually a network service, Unix Domain Sockets are usable only if connecting locally to a single instance. Redis Sentinel and Redis Cluster, maintain tables of remote or local nodes and act therefore as registry. Unix Domain Sockets are not beneficial with Redis Sentinel and Redis Cluster.

Using RedisClusterClient with Unix Domain Sockets would connect to the local node using a socket and then open TCP connection to all the other hosts. A good example is connecting locally to a standalone or a single cluster node
to gain performance.

Unix Domain Socket connections are currently limited to Linux x86_64 systems with a minimum netty version of 4.0.26.Final. You can, however, port the native library to your system. The netty guys would appreciate. You can check [here](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22io.netty%22%20AND%20a%3A%22netty-transport-native-epoll%22) whether there is a new platform binary available.