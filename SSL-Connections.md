lettuce supports SSL connections since version 3.1 on Redis Standalone connections and since version 4.2 on Redis Cluster. Redis has no native SSL support, SSL is implemented usually by using [stunnel](https://www.stunnel.org/index.html). 

An example stunnel configuration can look like:

```
cert=/etc/ssl/cert.pem
key=/etc/ssl/key.pem
capath=/etc/ssl/cert.pem
cafile=/etc/ssl/cert.pem
delay=yes
pid=/etc/ssl/stunnel.pid
foreground = no

[redis]
accept = 127.0.0.1:6443
connect = 127.0.0.1:6479
```

Next step is connecting lettuce over SSL to Redis.

**Connecting to Redis using RedisURI**

```java
RedisURI redisUri = RedisURI.Builder.redis("localhost").withSsl(true).withPassword("authentication").withDatabase(2).build();
RedisClient client = RedisClient.create(redisUri);
```

**Connecting to Redis using String RedisURI**

```java
RedisURI redisUri = RedisURI.create("rediss://authentication@localhost/2");
RedisClient client = RedisClient.create(redisUri);
```


**Connecting to Redis Cluster using RedisURI**

```java
RedisURI redisUri = RedisURI.Builder.redis("localhost").withSsl(true).withPassword("authentication").build();
RedisClusterClient client = RedisClusterClient.create(redisUri);
```

**Connecting to Redis using String RedisURI**

```java
RedisURI redisUri = RedisURI.create("rediss://authentication@localhost");
RedisClusterClient client = RedisClusterClient.create(redisUri);
```

Limitations
-----------
lettuce supports SSL only on Redis Standalone and Redis Cluster connections. Master resolution using Redis Sentinel or Redis Master/Slave are not supported since both strategies provide Redis addresses to the native port. Redis Sentinel and Redis Master/Slave cannot provide the SSL ports.

Connection Procedure and Reconnect
----------------------------------
When connecting using SSL, lettuce performs an SSL handshake before you can use the connection. Plain text connections do not perform a handshake. Errors during the handshake throw `RedisConnectionException`s.

Reconnection behavior is also different to plain text connections. If an SSL handshake fails on reconnect (because of peer/certification verification or peer does not talk SSL) reconnection will be disabled for the connection. You will also find  an error log entry within your logs.

Certificate Chains/Root Certificate/Self-Signed Certificates
------------------------------------
lettuce uses Java defaults for the trust store that is usually `cacerts` in your `jre/lib/security` directory. If you need to add you own root certificate, so you can import it either to `cacerts` or you provide an own trust store and set the necessary system properties:

```java
System.setProperty("javax.net.ssl.trustStore", "yourtruststore.jks");
System.setProperty("javax.net.ssl.trustStorePassword", "changeit");
```

Host/Peer Verification
-----------------
By default, lettuce verifies the certificate against validity and the common name (Name validation not supported on Java 1.6, only available on Java 1.7 and higher) of the Redis host you are connecting to. This behavior can be turned off:

```java
RedisURI redisUri = ...
redisUri.setVerifyPeer(false);
```

or 

```java
RedisURI redisUri = RedisURI.Builder.redis(host(), sslPort()).withSsl(true).withVerifyPeer(false).build();
```

StartTLS
-----------------
If you need to issue a StartTLS before you can use SSL, set the `startTLS` property of `RedisURI` to `true`. StartTLS is disabled by default.

```java
RedisURI redisUri = ...
redisUri.setStartTls(true);
```

or 

```java
RedisURI redisUri = RedisURI.Builder.redis(host(), sslPort()).withSsl(true).withStartTls(true).build();
```