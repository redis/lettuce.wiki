lettuce has a dedicated client for Redis Cluster (since 3.0) 

The clustering support covers:

  * Support of all `CLUSTER` commands
  * Cluster node selection based on key hash-slot
  * `MOVED` and `ASK` redirection handling
  * Obtaining direct connections to cluster nodes by slot and host/port (since 3.3)
  * Node authentication
  * Regular cluster topology updates

To connect a Redis Cluster, one or more initial nodes are needed to obtain the cluster topology view (partitions).
Lettuce holds multiple connections, which are opened on demand. You are free to operate on these connections. Connections can be bound to specific hosts or nodeIds. Connections bound to a nodeId will always stick to the nodeId, even if the nodeId is handled by a different host. Requests to unknown nodeId's or host/ports that are not part of the cluster are rejected. Do not close the connections. Otherwise, unpredictable behavior will occur. 
Keep also in mind that the node connections are used by the cluster connection itself to perform cluster operations: If you block one connection all other users of the cluster connection might be affected.

## Refreshing the cluster topology view

The Redis Cluster configuration may change at runtime. New nodes can be added, the master for a specific slot can change. Lettuce handles `MOVED` and `ASK` redirects transparently but in case too many commands run into redirects, you should refresh the cluster topology view. The topology is bound to a `RedisClusterClient` instance. All cluster connections that are created by one `RedisClusterClient` instance share the same cluster topology view. The view can be updated in two ways: 

1. Either by calling `RedisClusterClient.reloadPartitions``
2. Regular updates in the background.

By default, commands are executed up to 5 times (up to 4 redirects) until the command execution is considered to be failed.

## Client-options

See [[Cluster-specific Client options|Client-options#cluster-specific-options]]

### Examples

**Connecting to a Redis Cluster**

```java
RedisURI redisUri = RedisURI.Builder.redis("localhost").withPassword("authentication").build();

RedisClusterClient client = new RedisClusterClient(rediUri);
RedisAdvancedClusterAsyncConnection<String, String> connection = clusterClient.connectClusterAsync();
```

**Enabling regular cluster topology view updates**
```java
RedisClusterClient client = new RedisClusterClient(RedisURI.Builder.redis("localhost").build());
clusterClient.setOptions(new ClusterClientOptions.Builder()
                                           .refreshClusterView(true)
                                           .refreshPeriod(1, TimeUnit.MINUTE)
                                           .build());

RedisClusterConnection<String, String> connection = clusterClient.connectCluster();
```

**Obtaining a node connection**

```java
RedisURI redisUri = RedisURI.Builder.redis("localhost").withPassword("authentication").build();

RedisClusterClient client = new RedisClusterClient(rediUri);
RedisAdvancedClusterConnection<String, String> connection = clusterClient.connectCluster();
RedisClusterConnection<String, String> node1 = connection.getConnection("host", 7379);
```

### Internals

Redis connections are pooled to maintain a connection to each cluster node. The cluster topology can change during runtime. As soon as a redirect (`MOVED`) is replied, the client itself either looks up
the connection to the host (distinguished by host and port) or creates a new connection, even if the host
was not part of the initial cluster nodes. **Note** lettuce validates by default that the connection point is part of the Redis Cluster. If a connection point (identified by nodeId or host and port) is not within the cluster topology view (`Partitions`), the connection attempt is rejected, and the command fails. The validation can be disabled within the `ClusterClientOptions`.

The connection returned to the caller of `connectClusterAsync()` is considered as control and router connection. Every request, which incorporates at least one key is routed based on its hash (slot) to the corresponding server. Only requests without key (such as `PING`) are dispatched without routing. This means that that control connection is a dispatcher only. The control connection does not use itself for requests, which could fit into the node's responsibility because of the changing topology.The control connection creates a second connection (because of the command's hash) to the same host and dispatches the command to the same node but over a different connection.