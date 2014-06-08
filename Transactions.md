Transactions/Multi
==================

You can control transactions using `WATCH`, `UNWATCH`, `EXEC`, `MULTI` and `DISCARD` commands on
sync, async, pub/sub and even cluster connections (which I would not use for that).

As soon as you're within a transaction, you won't receive any responses on triggering the commands

```java
redis.multi() == "OK"
redis.set(key, value) == null
redis.exec() == list("OK")
```

You'll receive the transactional response when calling `exec()` on the end of your transaction.

```java
redis.multi() == "OK"
redis.set(key1, value) == null
redis.set(key2, value) == null
redis.exec() == list("OK", "OK")
```

## Transactions on clustered connections

Clustered connections perform a routing by default. This means, that you can't be really sure, on which host
your command is executed. So if you are working in a clustered environment, use rather a regular connection
to your node, since then you'll bound to that node knowing which hash slots are handled by it.

### Examples

**Multi with executing multiple commands**

```java
redis.multi();

redis.set("one", "1");
redis.set("two", "2");
redis.mget("one", "two");
redis.llen(key);

redis.exec(); // result: list("OK", "OK", list("1", "2"), 0L)
```

**Using WATCH**

```java
redis.watch(key));

RedisConnection<String, String> redis2 = client.connect();
redis2.set(key, value + "X");
redis2.close();

redis.multi();
redis.append(key, "foo");
redis.exec()); // result is a empty list because of the changed key
```
