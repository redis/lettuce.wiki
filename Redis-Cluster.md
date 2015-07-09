lettuce has a dedicated client for Redis Cluster (since 3.0) 

The clustering support covers:

  * Support of all CLUSTER commands
  * Cluster node selection (initial) based on key hash-slot
  * MOVED redirection handling
  * Obtaining direct connections to cluster nodes by slot and host/port (since 3.3)
  * Node authentication

The clustering needs one or more initial nodes in order to resolve the cluster topology (partitions).
The client maintains multiple connections, which are selected basing on the topology and hash.
In case too many of your requests run into MOVED errors (because of slot imports/migrations), you can reload the partitions using

    RedisClusterClient.reloadPartitions

By default, commands are executed up to 5 times (up to 4 redirects) until the command execution is considered to be failed.

### Examples

**Obtaining a connection**

```java
RedisURI redisUri = RedisURI.Builder.redis("localhost").withPassword("authentication").build();

RedisClusterClient client = new RedisClusterClient(rediUri);
RedisClusterAsyncConnection<String, String> client = clusterClient.connectClusterAsync()
```

### Internals

Redis connections are pooled in order to maintain a connection to each cluster node. The cluster topology can change while runtime. As soon as a redirect (MOVED) is replied, the client itself either looks up
the connection to the host (distinguished by host and port) or creates a new connection, even if the host
was not part of the initial cluster nodes.

The connection returned to the caller of `connectClusterAsync()` is considered as control and router connection. Every request, which incorporates at least one key is routed based on its hash (slot) to the corresponding server. Only requests without key (such as PING) are dispatched without routing. This means, that that control connection is a dispatcher only. The control connection does not use itself for requests, which could fit into the node's responsibility because of the changing topology.The control connection creates a second connection (because of the command's hash) to the same host and dispatches the command to the same node but over a different connection.
