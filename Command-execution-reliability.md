Lettuce is a thread-safe and scalable Redis client that allows multiple independent connections to Redis.

## General

lettuce provides two levels of consistency; these are the rules for Redis command sends:

Depending on the chosen consistency level:
* **at-most-once execution**, i. e. no guaranteed execution
* **at-least-once execution**, i. e. guaranteed execution

Always:
* command ordering in the order of invocations


## What does *at-most-once* mean?

When it comes to describing the semantics of an execution mechanism, there are three basic categories:

**at-most-once** execution means that for each command handed to the mechanism, that command is execution zero or one time; in more casual terms it means that commands may be lost.

**at-least-once** execution means that for each command handed to the mechanism potentially multiple attempts are made at execution it, such that at least one succeeds; again, in more casual terms this means that commands may be duplicated but not lost.

**exactly-once** execution means that for each command handed to the mechanism exactly one execution is made; the command can neither be lost nor duplicated.

The first one is the cheapest - the highest performance, least implementation overhead - because it can be done without tracking whether the command was sent or got lost within the transport mechanism. The second one requires retries to counter transport losses, which means keeping the state at the sending end and having an acknowledgment mechanism at the receiving end. The third is most expensive—and has consequently worst performance—because also to the second it requires a state to be kept at the receiving end to filter out duplicate executions.

## Why No Guaranteed Delivery?
At the core of the problem lies the question what exactly this guarantee shall mean:

1. The command is sent out on the network?
2. The command is received by the other host?
3. The command is processed by Redis?
4. The command response is sent by the other host?
5. The command response is received by the network?
6. The command response is processed successfully?


Each one of these have different challenges and costs, and it is obvious that there are conditions under which any command sending library would be unable to comply; think for example about how a network partition would affect point three, or even what it would mean to decide upon the “successfully” part of point six.

The only meaningful way for a client to know whether an interaction was successful is by receiving a business-level acknowledgment command, which is not something lettuce could make up on its own.

lettuce allows two levels of consistency; each one has its costs and benefits, and therefore it does not try to lie and emulate a leaky abstraction.

## Message Ordering
The rule more specifically is that commands sent will not be executed out-of-order.

The guarantee is illustrated in the following:

* Thread `T1` sends commands `C1`, `C2`, `C3` to Redis
* Thread `T2` sends commands `C4`, `C5`, `C6` to Redis

This means that:

* If `C1` is executed, it must be executed before `C2` and `C3`
* If `C2` is executed, it must be executed before `C3`
* If `C4` is executed, it must be executed before `C5` and `C6`
* If `C5` is executed, it must be executed before `C6`
* Redis executes commands from `T1` interleaved with commands from `T2`
* If there is no guaranteed delivery, any of the commands may be dropped, i.e. not arrive at Redis


## Failures and *at-least-once* execution

lettuce's *at-least-once* execution is scoped to the lifecycle of a logical connection. Redis commands are not persisted to be executed after a JVM restart or client restart. All Redis command state is held in memory. If a network failure occurs, commands that were not successfully completed, are retried. In more casual terms, as soon as the connection recovers from network errors, disconnections and Redis is available again, the retry mechanism fires all queued commands. Commands that are issued as long as the failure persists are buffered.

*at-least-once* execution ensures a higher consistency level than *at-least-once* but comes with some caveats:

* Commands can be executed more than once
* Higher usage of resources since commands are buffered and sent again after reconnect

Executing commands more than once

In terms of consistency, Redis commands can be grouped into two categories:

* Idempotent commands
* Non-idempotent commands

Idempotent commands are commands that lead to the same state if they are executed more than once. Read commands are a good example for idempotency since they do not change the state of data. Another set of idempotent commands are commands that write a whole data structure/entry at once such as `SET`, `DEL` or `CLIENT SETNAME`. Those commands change the data to the desired state. Subsequent executions of the same command leave the data in the same state.

Non-idempotent commands change the state with every execution. This means, if you execute a command twice, each resulting state is different in comparison to the previous. Examples for non-idempotent Redis commands are such as `LPUSH`, `PUBLISH` or `INCR`. 

Note: When using master-slave replication, different rules apply to *at-least-once* consistency. Replication between Redis nodes works asynchronously. A command can be processed successfully from lettuce's client perspective, but the result is not necessarily replicated to the slave yet. If a failover occurs at that moment, a slave takes over, and the not yet replicated data is lost. Replication behavior is Redis-specific. Further documentation about failover and consistency from Redis perspective is available within the Redis docs: http://redis.io/topics/replication


## Switching between *at-least-once* and *at-most-once* operations

lettuce's consistency levels are bound to retries on reconnects and the connection state. By default, lettuce operates in the *at-least-once* mode. Auto-reconnect is enabled and as soon as the connection is re-established, queued commands are re-sent for execution. While a connection failure persists, issued commands are buffered.

To change into *at-most-once* consistency level, disable auto-reconnect mode. Connections cannot be longer reconnected and thus no retries will be issued. Not successfully commands are canceled. New commands are rejected.

## Clustered operations

lettuce sticks in clustered operations to the same rules as for standalone operations but with one exception:

Command execution on master nodes, which is rejected by a `MOVED` response are tried to re-execute with the appropriate connection. `MOVED` errors occur on master nodes when a slot's responsibility is moved from one cluster node to another node. Afterward *at-least-once* and *at-most-once* rules apply.

When the cluster topology changes, generally spoken, the cluster slots or master/slave state is reconfigured, following rules apply:
 * at-most-once: If the connection is disconnected, queued commands are canceled and buffered commands, which were not sent, are executed by using the new cluster view
 * at-least-once: If the connection is disconnected, queued and buffered commands, which were not sent, are executed by using the new cluster view
 * If the connection is not disconnected, queued commands are finished and buffered commands, which were not sent, are executed by using the new cluster view

