Spring support
==============

lettuce provides a factory bean in order to construct the `RedisClient` and the `RedisClusterClient`.
You need to specify a redisUri or a URI string in order to create the client. 

You can use lettuce standalone this way (until it's available via [Spring Data Redis](https://github.com/spring-projects/spring-data-redis/)).


Redis Client
------------
```xml
<bean id="redisClient" class="com.lambdaworks.redis.support.RedisClientFactoryBean">
    <property name="password" value="mypassword"/>
    <!-- Redis URI Format: redis://host[:port]/database -->
    <!-- Redis URI: Specify Database as Path -->
    <property name="uri" value="redis://localhost/12"/>

    <!-- Redis Sentinel URI Format: redis-sentinel://host[:port][,host[:port][,host[:port]]/database#masterId -->
    <!-- Redis Sentinel URI: You can specify multiple sentinels. Specify Database as Path, Master Id as Fragment. -->
    <property name="uri" value="redis-sentinel://localhost,localhost2,localhost3/1#myMaster"/>
</bean>
```

Redis Cluster Client
------------
```xml
<bean id="redisClient" class="com.lambdaworks.redis.support.RedisClusterClientFactoryBean">
    <property name="password" value="mypassword"/>
    <!-- Redis URI Format: redis://host[:port]/database -->
    <!-- Redis URI: Specify Database as Path -->
    <property name="uri" value="redis://localhost/12"/>
</bean>
```