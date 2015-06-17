Redis supports 400+ commands. These commands are grouped within multiple interfaces.

## Synchronous

### Complete API
* RedisCommands

### Segregated API
* BaseRedisCommands
* RedisClusterCommands
* RedisCommands
* RedisHashCommands
* RedisHLLCommands
* RedisKeyCommands
* RedisListCommands
* RedisPubSubCommands
* RedisScriptingCommands
* RedisSentinelCommands
* RedisServerCommands
* RedisSetCommands
* RedisSortedSetCommands
* RedisStringCommands
* RedisTransactionalCommands

## Asynchronous
### Complete API
* RedisAsyncCommands

### Segregated API
* BaseRedisAsyncCommands
* RedisClusterAsyncCommands
* RedisAsyncCommands
* RedisHashAsyncCommands
* RedisHLLAsyncCommands
* RedisKeyAsyncCommands
* RedisListAsyncCommands
* RedisPubSubAsyncCommands
* RedisScriptingAsyncCommands
* RedisSentinelAsyncCommands
* RedisServerAsyncCommands
* RedisSetAsyncCommands
* RedisSortedSetAsyncCommands
* RedisStringAsyncCommands
* RedisTransactionalAsyncCommands

## Reactive
### Complete API
* RedisReactiveCommands

### Segregated API
* BaseRedisReactiveCommands
* RedisClusterReactiveCommands
* RedisReactiveCommands
* RedisHashReactiveCommands
* RedisHLLReactiveCommands
* RedisKeyReactiveCommands
* RedisListReactiveCommands
* RedisPubSubReactiveCommands
* RedisScriptingReactiveCommands
* RedisSentinelReactiveCommands
* RedisServerReactiveCommands
* RedisSetReactiveCommands
* RedisSortedSetReactiveCommands
* RedisStringReactiveCommands
* RedisTransactionalReactiveCommands

The grouping is similar to the Redis command grouping.
All interfaces operate on a [Stateful Connection](Stateful-connections-(4.0)). You can obtain a different API for the same physical connection without the need to create a new connection Call `getStatefulConnection().sync()` to obtain the sync API or `getStatefulConnection().async()` (except pooled connections). 
