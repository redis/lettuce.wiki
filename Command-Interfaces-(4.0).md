Redis supports 400+ commands. These commands are grouped within multiple interfaces.

## API Matrix

| Type             | Stateful           | Sync               | Async              | Reactive           |
| ---------------- |:------------------:|:------------------:|:------------------:|:------------------:|
| Redis Standalone | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Redis Pub/Sub    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Redis Sentinel   | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Redis Master/Slave     | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Redis Cluster          | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Redis Cluster Pub/Sub  | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Redis Advanced Cluster | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Cluster Node-Selection | :no_entry: | :white_check_mark: | :white_check_mark: | :clock1: |

**Legend**

* :white_check_mark: Available
* :no_entry: No/Not applicable
* :clock1: Not yet


## Synchronous

### Complete API
* [RedisCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/sync/RedisCommands.html)

### Segregated API
* [BaseRedisCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/sync/BaseRedisCommands.html)
* [RedisClusterCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/cluster/api/sync/RedisClusterCommands.html)
* [RedisCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/sync/RedisCommands.html)
* [RedisHashCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/sync/RedisHashCommands.html)
* [RedisHLLCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/sync/RedisHLLCommands.html)
* [RedisKeyCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/sync/RedisKeyCommands.html)
* [RedisListCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/sync/RedisListCommands.html)
* [RedisPubSubCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/pubsub/api/sync/RedisPubSubCommands.html)
* [RedisScriptingCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/sync/RedisScriptingCommands.html)
* [RedisSentinelCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/sync/RedisSentinelCommands.html)
* [RedisServerCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/sync/RedisServerCommands.html)
* [RedisSetCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/sync/RedisSetCommands.html)
* [RedisSortedSetCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/sync/RedisSortedSetCommands.html)
* [RedisStringCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/sync/RedisStringCommands.html)
* [RedisTransactionalCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/sync/RedisTransactionalCommands.html)

## Asynchronous
### Complete API
* [RedisAsyncCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/async/RedisAsyncCommands.html)

### Segregated API
* [BaseRedisAsyncCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/async/BaseRedisAsyncCommands.html)
* [RedisClusterAsyncCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/cluster/api/async/RedisClusterAsyncCommands.html)
* [RedisAsyncCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/async/RedisAsyncCommands.html)
* [RedisHashAsyncCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/async/RedisHashAsyncCommands.html)
* [RedisHLLAsyncCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/async/RedisHLLAsyncCommands.html)
* [RedisKeyAsyncCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/async/RedisKeyAsyncCommands.html)
* [RedisListAsyncCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/async/RedisListAsyncCommands.html)
* [RedisPubSubAsyncCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/pubsub/api/async/RedisPubSubAsyncCommands.html)
* [RedisScriptingAsyncCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/async/RedisScriptingAsyncCommands.html)
* [RedisSentinelAsyncCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/async/RedisSentinelAsyncCommands.html)
* [RedisServerAsyncCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/async/RedisServerAsyncCommands.html)
* [RedisSetAsyncCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/async/RedisSetAsyncCommands.html)
* [RedisSortedSetAsyncCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/async/RedisSortedSetAsyncCommands.html)
* [RedisStringAsyncCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/async/RedisStringAsyncCommands.html)
* [RedisTransactionalAsyncCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/async/RedisTransactionalAsyncCommands.html)

## Reactive
### Complete API
* [RedisReactiveCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/rx/RedisReactiveCommands.html)

### Segregated API
* [BaseRedisReactiveCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/rx/BaseRedisReactiveCommands.html)
* [RedisClusterReactiveCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/cluster/api/rx/RedisClusterReactiveCommands.html)
* [RedisReactiveCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/rx/RedisReactiveCommands.html)
* [RedisHashReactiveCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/rx/RedisHashReactiveCommands.html)
* [RedisHLLReactiveCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/rx/RedisHLLReactiveCommands.html)
* [RedisKeyReactiveCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/rx/RedisKeyReactiveCommands.html)
* [RedisListReactiveCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/rx/RedisListReactiveCommands.html)
* [RedisPubSubReactiveCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/pubsub/api/rx/RedisPubSubReactiveCommands.html)
* [RedisScriptingReactiveCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/rx/RedisScriptingReactiveCommands.html)
* [RedisSentinelReactiveCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/rx/RedisSentinelReactiveCommands.html)
* [RedisServerReactiveCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/rx/RedisServerReactiveCommands.html)
* [RedisSetReactiveCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/rx/RedisSetReactiveCommands.html)
* [RedisSortedSetReactiveCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/rx/RedisSortedSetReactiveCommands.html)
* [RedisStringReactiveCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/rx/RedisStringReactiveCommands.html)
* [RedisTransactionalReactiveCommands](http://redis.paluch.biz/docs/api/snapshots/latest/com/lambdaworks/redis/api/rx/RedisTransactionalReactiveCommands.html)


The grouping is similar to the Redis command grouping.
All interfaces operate on a [Stateful Connection](Stateful-connections-(4.0)). You can obtain a different API for the same physical connection without the need to create a new connection Call `getStatefulConnection().sync()` to obtain the sync API or `getStatefulConnection().async()` (except pooled connections). 