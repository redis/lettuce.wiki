ifndef::version[]
:version: 4.4.4.Final
endif::[]

You can get started with lettuce in various ways.

[[getting-started.get-it]]
== 1. Get it

=== For Maven users:


Add these lines to file pom.xml:

[source,xml,subs="verbatim,quotes,attributes"]
----
<dependency>
    <groupId>biz.paluch.redis</groupId>
    <artifactId>lettuce</artifactId>
    <version>{version}</version>
</dependency>
----

=== For Ivy users:


Add these lines to file ivy.xml:

[source,xml,subs="verbatim,quotes,attributes"]
----
<ivy-module>
  <dependencies>
    <dependency org="biz.paluch.redis" name="lettuce" rev="{version}"/>
  </dependencies>
</ivy-module>
----

=== For Gradle users:

Add these lines to file build.gradle:

[source,groovy,subs="verbatim,quotes,attributes"]
----
dependencies {
  compile 'biz.paluch.redis:lettuce:{version}'
}
----

[[getting-started.plain-java]]
=== Plain Java

Download the latest binary package from
https://github.com/mp911de/lettuce/releases and extract the archive.

[[getting-started.start-coding]]
== 2. Start coding


So easy! No more boring routines, we can start.

Import required classes:

[source,java]
----
import com.lambdaworks.redis.*;
----

and now, write your code:

[source,java]
----
RedisClient redisClient = RedisClient.create("redis://password@localhost:6379/0");
StatefulRedisConnection<String, String> connection = redisClient.connect();
RedisCommands<String, String> syncCommands = connection.sync();

syncCommands.set("key", "Hello, Redis!");

connection.close();
redisClient.shutdown();
----

Done!

Do you want to see working examples?

* https://github.com/mp911de/lettuce/blob/master/src/test/java/com/lambdaworks/examples/ConnectToRedis.java[Standalone Redis]
* https://github.com/mp911de/lettuce/blob/master/src/test/java/com/lambdaworks/examples/ConnectToRedisSSL.java[Standalone Redis with SSL]
* https://github.com/mp911de/lettuce/blob/master/src/test/java/com/lambdaworks/examples/ConnectToRedisUsingRedisSentinel.java[Redis Sentinel]
* https://github.com/mp911de/lettuce/blob/master/src/test/java/com/lambdaworks/examples/ConnectToRedisCluster.java[Redis Cluster]
* https://github.com/mp911de/lettuce/blob/master/src/test/java/com/lambdaworks/examples/ConnectToElastiCacheMaster.java[Connecting to a ElastiCache Master]
* https://github.com/mp911de/lettuce/blob/master/src/test/java/com/lambdaworks/examples/ConnectToMasterSlaveUsingElastiCacheCluster.java[Connecting to ElastiCache with Master/Slave]
* https://github.com/mp911de/lettuce/blob/master/src/test/java/com/lambdaworks/examples/ConnectToRedisClusterSSL.java[Connecting to Azure Redis Cluster]
* https://github.com/mp911de/lettuce/blob/master/src/test/java/com/lambdaworks/examples/SpringExample.java[lettuce
with Spring]