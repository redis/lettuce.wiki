CDI Support
===============

CDI support for lettuce is available for `RedisClient` and `RedisClusterClient`. You have to provide a RedisURI in order to
obtain such a dependency. 


RedisURI producer
-----------------

Just implement a simple producer (either field producer or producer method) of `RedisURI`

```java
@Produces
public RedisURI redisURI() {
    return RedisURI.Builder.redis("localhost").build();
}
```

lettuce also supports qualified RedisURIs:

```java
@Produces
@PersonDB
public RedisURI redisURI() {
    return RedisURI.Builder.redis("localhost").build();
}
```


Injection
----------------

After declaring your `RedisURI`'s you can start using lettuce in your classes:

```java
public class InjectedClient {

    @Inject
    private RedisClient redisClient;

    @Inject
    private RedisClusterClient redisClusterClient;
    
    @Inject
    @PersonDB
    private RedisClient redisClient;
    
    private RedisConnection<String, String> connection;

    @PostConstruct
    public void postConstruct() {
        connection = redisClient.connect();
    }
	
	public void pingRedis() {
		connection.ping();
	}

    @PreDestroy
    public void preDestroy() {
        if (connection != null) {
            connection.close();
        }
    }
}
```


Activating lettuce's CDI extension
----------------------------------

By default, you just drop lettuce on your class path and declare at least one `RedisURI` bean. That's all.

The CDI extension registers one bean pair (`RedisClient` and `RedisClusterClient`) per disovered `RedisURI`. This means, 
if you do not declare any `RedisURI` producers, the CDI extension won't be activated at all. This way you can use
lettuce in CDI-capable containers without even activating the CDI extension.

All produced beans (`RedisClient` and `RedisClusterClient`) remain active as long as your application is running, 
since the beans are `@ApplicationScoped`.
