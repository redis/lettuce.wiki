Client options allow to control behavior for some specific features.

Client options are immutable. Connections inherit the current options at the moment the connection is created. Changes to options will not affect existing connections.

```java
client.setOptions(new ClientOptions.Builder()
                       .autoReconnect(false)
                       .pingBeforeActivateConnection(true)
                       .build());
```

PING before activate connection
-------------------------------
Default value: `false`

Enables initial `PING` barrier before any connection is usable. If `true`, every connection and reconnect will issue a `PING` command and awaits its response before the connection is activated and enabled for use. If the check fails, the connect/reconnect is treated as a failure. Failed `PING`'s on reconnect are handled as protocol errors and can suspend reconnection if `suspendReconnectOnProtocolFailure` is enabled.

The `PING` will validate whether the other end of the connected socket is a service that behaves like a Redis server. 

Auto-Reconnect
-------------------------------
Default value: `true`

Controls auto-reconnect behavior on connections. As soon as a connection gets closed/reset without the intention to close it, the client will try to reconnect, activate the connection and re-issue any queued commands.

This flag also has  the effect that disconnected connections will refuse commands and cancel these with an exception.

Cancel commands on reconnect failure
-------------------------------
Default value: `false`

If this flag is `true` any queued commands will be canceled when a reconnect fails within the activation sequence. The reconnect itself has two phases: Socket connection and protocol/connection activation. In case a connect timeout occurs, a connection reset, host lookup fails, this does not affect the cancelation of commands. In contrast, where the protocol/connection activation fails due to SSL errors or PING before activating connection failure, queued commands are canceled.

Suspend reconnect on protocol failure
-------------------------------
Default value: `false` (was introduced in 3.1 with default `true`)

If this flag is `true` the reconnect will be suspended on protocol errors. The reconnect itself has two phases: Socket connection and protocol/connection activation. In case a connect timeout occurs, a connection reset, host lookup fails, this does not affect the cancelation of commands. In contrast, where the protocol/connection activation fails due to SSL errors or PING before activating connection failure, queued commands are canceled.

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
Default value: `2,147,483,647 (Integer#MAX_VALUE)`

Controls the per-connection request queue size. The command invocation will lead to a {@link RedisException} if the queue size is exceeded. Setting the `requestQueueSize` to a lower value will lead earlier to exceptions during overload or while the connection is in a disconnected state. A higher value means hitting the boundary will take longer to occur, but more requests will potentially be queued up and more heap space is used.

## Cluster-specific options

Cluster client options extend the regular client options by some cluster specifics. For now it's the cluster topology refresh option.

Cluster client options are immutable. Connections inherit the current options at the moment the connection is created. Changes to options will not affect existing connections.

```java
client.setOptions(new ClusterClientOptions.Builder()
                       .refreshClusterView(true)
                       .refreshPeriod(60, SECONDS)
                       .build());
```

Cluster topology refresh
-------------------------------
Default value: `false`

Enables or disables cluster topology refresh. The refresh is handled in the background. Partitions, the view on the Redis cluster topology, are valid for a whole `RedisClusterClient` instance, not a connection. All connections created by this client operate on the one cluster topology.

The refresh job is regularly executed, the period between the runs can be set with `refreshPeriod`. The refresh job starts after either opening the first connection with the job enabled or by calling `reloadPartitions`. The job can be disabled without discarding the full client by setting new client options. 

Cluster topology refresh period
-------------------------------
Default value: `60 SECONDS`

Set the period between the refresh job runs. The effective period cannot be changed once the refresh job is active. Changes to the value will be ignored.

Request queue size and cluster
------------------
Clustered operations use multiple connections. The resulting overall-queue limit is `requestQueueSize * ((number of cluster nodes * 2) + 1)`.