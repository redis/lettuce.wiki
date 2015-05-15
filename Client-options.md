Client options
==============

Client options allow to control behavior on a fine-grained base. It is now possible to turn off auto-reconnect, validate the connection with a PING before activating the connection for client usage and many more.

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

Enables initial `PING` barrier before any connection is usable. If `true`, every connection and reconnect will issue a `PING` command and awaits its response before the connection is activated and enabled for use. If the check fails, the connect/reconnect is treated as failure. Failed `PING`'s on reconnect are handled as protocol errors and can suspend reconnection if `suspendReconnectOnProtocolFailure` is enabled.

The `PING` will validate whether the other end of the connected socket is a service which behaves like a Redis server. 

Auto-Reconnect
-------------------------------
Default value: `true`

Controls auto-reconnect behavior on connections. As soon as a connection gets closed/reset without the intention to close it, the client will try to reconnect, activate the connection and re-issue any queued commands.

This flag has also the effect that disconnected connections will refuse commands and cancel these with an exception.

Cancel commands on reconnect failure
-------------------------------
Default value: `false`

If this flag is `true` any queued commands will be canceled when a reconnect fails within the activation sequence. The reconnect itself has two phases: Socket connection and protocol/connection activation. In case a connect timeout occurs, a connection reset, host lookup fails, this does not affect the cancellation of commands. In contrast, where the protocol/connection activation fails due to SSL errors or PING before activate connection failure, queued commands are canceled.

Suspend reconnect on protocol failure
-------------------------------
Default value: `false` (was introduced in 3.1 with default `true`)

If this flag is `true` the reconnect will be suspended on protocol errors. The reconnect itself has two phases: Socket connection and protocol/connection activation. In case a connect timeout occurs, a connection reset, host lookup fails, this does not affect the cancellation of commands. In contrast, where the protocol/connection activation fails due to SSL errors or PING before activate connection failure, queued commands are canceled.

Reconnection can be activated again but there is no public API to obtain the `ConnectionWatchdog` instance. 

```java
 RedisAsyncConnectionImpl<String, String> connection = (RedisAsyncConnectionImpl) client.connectAsync(redisUri);

Channel channel = (Channel) ReflectionTestUtils.getField(connection.getChannelWriter(), "channel");
ConnectionWatchdog connectionWatchdog = channel.pipeline().get(ConnectionWatchdog.class);

connectionWatchdog.setReconnectSuspended(false);
connectionWatchdog.scheduleReconnect();
```
