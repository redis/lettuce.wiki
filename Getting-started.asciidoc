ifndef::version[]
:version: 6.1.0.RELEASE
endif::[]

You can get started with Lettuce in various ways.

[[getting-started.get-it]]
== 1. Get it

=== For Maven users

Add these lines to file pom.xml:

[source,xml,subs="verbatim,quotes,attributes"]
----
<dependency>
    <groupId>io.lettuce</groupId>
    <artifactId>lettuce-core</artifactId>
    <version>{version}</version>
</dependency>
----

=== For Ivy users

Add these lines to file ivy.xml:

[source,xml,subs="verbatim,quotes,attributes"]
----
<ivy-module>
  <dependencies>
    <dependency org="io.lettuce" name="lettuce-core" rev="{version}"/>
  </dependencies>
</ivy-module>
----

=== For Gradle users

Add these lines to file build.gradle:

[source,groovy,subs="verbatim,quotes,attributes"]
----
dependencies {
  compile 'io.lettuce:lettuce-core:{version}'
}
----

[[getting-started.plain-java]]
=== Plain Java

Download the latest binary package from
https://github.com/lettuce-io/lettuce-core/releases and extract the archive.

[[getting-started.start-coding]]
== 2. Start coding

So easy! No more boring routines, we can start.

Import required classes:

[source,java]
----
import io.lettuce.core.*;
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

* https://github.com/lettuce-io/lettuce-core/blob/{version}/src/test/java/io/lettuce/examples/ConnectToRedis.java[Standalone Redis]
* https://github.com/lettuce-io/lettuce-core/blob/{version}/src/test/java/io/lettuce/examples/ConnectToRedisSSL.java[Standalone Redis with SSL]
* https://github.com/lettuce-io/lettuce-core/blob/{version}/src/test/java/io/lettuce/examples/ConnectToRedisUsingRedisSentinel.java[Redis Sentinel]
* https://github.com/lettuce-io/lettuce-core/blob/{version}/src/test/java/io/lettuce/examples/ConnectToRedisCluster.java[Redis Cluster]
* https://github.com/lettuce-io/lettuce-core/blob/{version}/src/test/java/io/lettuce/examples/ConnectToElastiCacheMaster.java[Connecting to a ElastiCache Master]
* https://github.com/lettuce-io/lettuce-core/blob/{version}/src/test/java/io/lettuce/examples/ConnectToMasterSlaveUsingElastiCacheCluster.java[Connecting to ElastiCache with Master/Replica]
* https://github.com/lettuce-io/lettuce-core/blob/{version}/src/test/java/io/lettuce/examples/ConnectToRedisClusterSSL.java[Connecting to Azure Redis Cluster]
* https://github.com/lettuce-io/lettuce-core/blob/{version}/src/test/java/io/lettuce/examples/SpringExample.java[Lettuce
with Spring]
