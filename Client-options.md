Client options allow controlling behavior for some specific features.

Client options are immutable. Connections inherit the current options at the moment the connection is created. Changes to options will not affect existing connections.

```java
client.setOptions(ClientOptions.builder()
                       .autoReconnect(false)
                       .pingBeforeActivateConnection(true)
                       .build());
```

PING before activating the connection
-------------------------------
Default value: `false`
Since: 3.1, 4.0

Enables initial `PING` barrier before any connection is usable. If `true`, every connection and reconnect will issue a `PING` command and awaits its response before the connection is activated and enabled for use. If the check fails, the connect/reconnect is treated as a failure. Failed `PING`'s on reconnect are handled as protocol errors and can suspend reconnection if `suspendReconnectOnProtocolFailure` is enabled.

The `PING` will validate whether the other end of the connected socket is a service that behaves like a Redis server. 

Auto-Reconnect
-------------------------------
Default value: `true`
Since: 3.1, 4.0

Controls auto-reconnect behavior on connections. As soon as a connection gets closed/reset without the intention to close it, the client will try to reconnect, activate the connection and re-issue any queued commands.

This flag also has the effect that disconnected connections will refuse commands and cancel these with an exception.

Cancel commands on reconnect failure
-------------------------------
Default value: `false`
Since: 3.1, 4.0

If this flag is `true` any queued commands will be canceled when a reconnect fails within the activation sequence. The reconnect itself has two phases: Socket connection and protocol/connection activation. In case a connect timeout occurs, a connection reset, host lookup fails, this does not affect the cancelation of commands. In contrast, where the protocol/connection activation fails due to SSL errors or PING before activating connection failure, queued commands are canceled.

Suspend reconnect on protocol failure
-------------------------------
Default value: `false` (was introduced in 3.1 with default `true`)
Since: 3.1, 4.0

If this flag is `true` the reconnect will be suspended on protocol errors. The reconnect itself has two phases: Socket connection and protocol/connection activation. In case a connect timeout occurs, a connection reset, host lookup fails, this does not affect the cancellation of commands. In contrast, where the protocol/connection activation fails due to SSL errors or PING before activating connection failure, queued commands are canceled.

Reconnection can be activated again, but there is no public API to obtain the `ConnectionWatchdog` instance. 

```java
RedisAsyncConnectionImpl<String, String> connection = (RedisAsyncConnectionImpl) client.connectAsync(redisUri);

Channel channel = (Channel) ReflectionTestUtils.getField(connection.getChannelWriter(), "channel");
ConnectionWatchdog connectionWatchdog = channel.pipeline().get(ConnectionWatchdog.class);

connectionWatchdog.setReconnectSuspended(false);
connectionWatchdog.scheduleReconnect();
```

Request queue size
------------------
Default value: `2147483647` (Integer#MAX_VALUE)
Since: 3.4, 4.1

Controls the per-connection request queue size. The command invocation will lead to a `RedisException` if the queue size is exceeded. Setting the `requestQueueSize` to a lower value will lead earlier to exceptions during overload or while the connection is in a disconnected state. A higher value means hitting the boundary will take longer to occur, but more requests will potentially be queued, and more heap space is used.

Disconnected behavior
------------------
Default value: `DEFAULT`
Since: 3.4, 4.1

A connection can behave in a disconnected state in various ways. The auto-connect feature allows in particular to retrigger commands that have been queued while a connection is disconnected. The disconnected behavior setting allows fine-grained control over the behavior. Following settings are available:

* `DEFAULT`: Accept commands when auto-reconnect is enabled, reject commands when auto-reconnect is disabled.
* `ACCEPT_COMMANDS`: Accept commands in disconnected state.
* `REJECT_COMMANDS`: Reject commands in disconnected state.


## Cluster-specific options

Cluster client options extend the regular client options by some cluster specifics.

Cluster client options are immutable. Connections inherit the current options at the moment the connection is created. Changes to options will not affect existing connections.

```java
ClusterTopologyRefreshOptions topologyRefreshOptions = ClusterTopologyRefreshOptions.builder()
                .enablePeriodicRefresh(refreshPeriod(10, TimeUnit.MINUTES))
                .enableAllAdaptiveRefreshTriggers()
                .build();

client.setOptions(ClusterClientOptions.builder()
                       .topologyRefreshOptions(topologyRefreshOptions)
                       .build());
```

Periodic cluster topology refresh
-------------------------------
Default value: `false`
Since: 3.1, 4.0

Enables or disables periodic cluster topology refresh. The refresh is handled in the background. Partitions, the view on the Redis cluster topology, are valid for a whole `RedisClusterClient` instance, not a connection. All connections created by this client operate on the one cluster topology.

The refresh job is regularly executed, the period between the runs can be set with `refreshPeriod`. The refresh job starts after either opening the first connection with the job enabled or by calling `reloadPartitions`. The job can be disabled without discarding the full client by setting new client options. 

Cluster topology refresh period
-------------------------------
Default value: `60 SECONDS`
Since: 3.1, 4.0

Set the period between the refresh job runs. The effective interval cannot be changed once the refresh job is active. Changes to the value will be ignored.

Adaptive cluster topology refresh
-------------------------------
Default value: (none)
Since: 4.2

Enables selectively adaptive topology refresh triggers. Adaptive refresh triggers initiate topology view updates based on events happened during Redis Cluster operations. Adaptive triggers lead to an immediate topology refresh. These refreshes are rate-limited using a timeout since events can happen on a large scale. Adaptive refresh triggers are disabled by default. Following triggers can be enabled:

* `MOVED_REDIRECT`
* `ASK_REDIRECT`
* `PERSISTENT_RECONNECTS` (see also reconnect attempts for the reconnect trigger)

Adaptive refresh triggers timeout
-------------------------------
Default value: `30 SECONDS`
Since: 4.2

Set the timeout between the adaptive refresh job runs. Multiple triggers within the timeout will be ignored, only the first enabled trigger leads to a topology refresh. The effective period cannot be changed once the refresh job is active. Changes to the value will be ignored.

Reconnect attempts (Adaptive topology refresh trigger)
-------------------------------
Default value: `5`
Since: 4.2

Set the threshold for the `PERSISTENT_RECONNECTS` refresh trigger. Topology updates based on persistent reconnects lead only to a refresh if the reconnect process tries at least the number of specified attempts. The first reconnect attempt starts with `1`.

Dynamic topology refresh sources
-------------------------------
Default value: `true`
Since: 4.2

Discover cluster nodes from topology and use the discovered nodes as the source for the cluster topology. Using dynamic refresh will query all discovered nodes for the cluster topology and calculate the number of clients for each node. If set to `false`, only the initial seed nodes will be used as sources for topology discovery and the number of clients will be obtained only for the initial seed nodes. This can be useful when using Redis Cluster with many nodes.

Close stale connections
-------------------------------
Default value: `true`
Since: 3.3, 4.1

Stale connections are existing connections to nodes which are no longer part of the Redis Cluster. If this flag is set to `true`, then stale connections are closed upon topology refreshes. It's strongly advised to close stale connections as open connections will attempt to reconnect nodes if the node is no longer available and open connections require system resources.

Limitation of cluster redirects
-------------------------------
Default value: `5`
Since: 3.1, 4.0

When the assignment of a slot-hash is moved in a Redis Cluster and a client requests a key that is located on the moved slot-hash, the Cluster node responds with a `-MOVED` response. In this case, the client follows the redirection and queries the cluster specified within the redirection. Under some circumstances, the redirection can be endless. To protect the client and also the Cluster, a limit of max redirects can be configured. Once the limit is reached, the `-MOVED` error is returned to the caller. This limit also applies for `-ASK` redirections in case a slot is set to `MIGRATING` state.

Validate cluster node membership
--------------------------------
Default value: `true`
Since: 3.3, 4.0

Validate the cluster node membership before allowing connections to that node. The current implementation performs redirects using `MOVED` and `ASK` and allows obtaining connections to the particular cluster nodes. The validation was introduced during the development of version 3.3 to prevent security breaches and only allow connections to the known hosts of the `CLUSTER NODES` output. 

There are some scenarios, where the strict validation is an obstruction: 
* `MOVED`/`ASK` redirection but the cluster topology view is stale Connecting to cluster nodes using different IP's/hostnames (e.g. private/public IP's)
* Connecting to non-cluster members to reconfigure those while using the RedisClusterClient connection.

Request queue size and cluster
------------------------------
Clustered operations use multiple connections. The resulting overall-queue limit is `requestQueueSize * ((number of cluster nodes * 2) + 1)`.
