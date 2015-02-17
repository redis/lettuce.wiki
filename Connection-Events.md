# Connection Events

lettuce can notify its users of certain events:

* Connected
* Disconnected
* Exceptions in the connection handler pipeline

You can subscribe to these events using `RedisClient#addListener()` and unsubscribe with `RedisClient.removeListener()`. Both methods accept a `RedisConnectionStateListener`.

`RedisConnectionStateListener`s receive as connection the async implementation of the connection. This means if you use a sync way (e. g. `RedisConnection`) you will receive the `RedisAsyncConnectionImpl` instance

**Example**
```java
RedisClient client = new RedisClient(host, port);
client.addListener(new RedisConnectionStateListener()
{
    @Override
    public void onRedisConnected(RedisChannelHandler<?, ?> connection)
    {

    }
    @Override
    public void onRedisDisconnected(RedisChannelHandler<?, ?> connection)
    {

    }
    @Override
    public void onRedisExceptionCaught(RedisChannelHandler<?, ?> connection, Throwable cause)
    {

    }
});
```


