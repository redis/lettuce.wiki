Spring support
==============

Lettuce provides a factory for the RedisClient. You need to specify a redisUri or a URI string in order to
create the client.


```xml
<bean id="redisClient" class="com.lambdaworks.redis.support.RedisClientFactoryBean">
    <property name="password" value="mypassword"/>
    <!-- Redis Uri Format: redis://host[:port]/database -->
    <!-- Redis Uri: Specify Database as Path -->
    <property name="uri" value="redis://localhost/12"/>

    <!-- Redis Sentinel Uri Format: redis-sentinel://host[:port][,host[:port][,host[:port]]/database#masterId -->
    <!-- Redis Sentinel Uri: You can specify multiple sentinels. Specify Database as Path, Master Id as Fragment. -->
    <property name="uri" value="redis-sentinel://localhost,localhost2,localhost3/1#myMaster"/>
</bean>
```
