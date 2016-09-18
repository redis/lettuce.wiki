You can get started with lettuce in various ways.


# 1. Get it
### For Maven users:

Add these lines to file pom.xml:

```xml
<dependency>
    <groupId>biz.paluch.redis</groupId>
    <artifactId>lettuce</artifactId>
    <version>4.2.2.Final</version>
</dependency>
```

### For Ivy users:

Add these lines to file ivy.xml:

```xml
<ivy-module>
  <dependencies>
    <dependency org="biz.paluch.redis" name="lettuce" rev="4.2.2.Final"/>
  </dependencies>
</ivy-module>
```

### For Gradle users:

Add these lines to file build.gradle:

```
dependencies {
  compile 'biz.paluch.redis:lettuce:4.2.2.Final'
}
```

### Plain Java

Download the latest binary package from https://github.com/mp911de/lettuce/releases and extract the archive

## 2. Start coding
So easy! No more boring routines, we can start.

Import required classes:

```java
import com.lambdaworks.redis.*;
```

and now, write your code:

```java
RedisClient redisClient = RedisClient.create("redis://password@localhost:6379/0");
StatefulRedisConnection<String, String> connection = redisClient.connect();
RedisCommands<String, String> syncCommands = connection.sync();

syncCommands.set("key", "Hello, Redis!");

connection.close();
redisClient.shutdown();
```

Done!

Do you want to see working examples?

* [Standalone Redis](https://github.com/mp911de/lettuce/blob/master/src/test/java/com/lambdaworks/examples/ConnectToRedis.java)
* [Standalone Redis with SSL](https://github.com/mp911de/lettuce/blob/master/src/test/java/com/lambdaworks/examples/ConnectToRedisSSL.java)
* [Redis Sentinel](https://github.com/mp911de/lettuce/blob/master/src/test/java/com/lambdaworks/examples/ConnectToRedisUsingRedisSentinel.java)
* [Redis Cluster](https://github.com/mp911de/lettuce/blob/master/src/test/java/com/lambdaworks/examples/ConnectToRedisCluster.java)
* [Connecting to a ElastiCache Master](https://github.com/mp911de/lettuce/blob/master/src/test/java/com/lambdaworks/examples/ConnectToElastiCacheMaster.java)
* [Connecting to ElastiCache with Master/Slave](https://github.com/mp911de/lettuce/blob/master/src/test/java/com/lambdaworks/examples/ConnectToMasterSlaveUsingElastiCacheCluster.java)
* [Connecting to Azure Redis Cluster](https://github.com/mp911de/lettuce/blob/master/src/test/java/com/lambdaworks/examples/ConnectToRedisClusterSSL.java)
* [lettuce with Spring](https://github.com/mp911de/lettuce/blob/master/src/test/java/com/lambdaworks/examples/SpringExample.java)