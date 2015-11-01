Transactions allow the execution of a group of commands in a single step. Transactions can be controlled  using `WATCH`, `UNWATCH`, `EXEC`, `MULTI` and `DISCARD` commands. Synchronous, asynchronous, reactive and cluster API's allow the use of transactions.

Redis responds to commands invoked during a transaction with a with `QUEUED` response. The response related to the execution of the command is received at the moment the `EXEC` command is processed, and the transaction is executed. The particular APIs behave in different ways:

* Synchronous: Invocations to the commands return `null` while they are invoked within a transaction. The `MULTI` command carries the response of the particular commands.
* Asynchronous: The futures receive their response at the moment the `EXEC` command is processed. This happens while the `EXEC` response is received.
* Reactive: An `Obvervable<T>` triggers `onNext`/`onCompleted` at the moment the `EXEC` command is processed. This happens while the `EXEC` response is received.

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

## Transactions using the reactive API

The reactive API can be used to execute multiple commands in a single step. The nature of the reactive API encourages nesting of commands. It is essential to understand the time at which an `Observable<T>` emits a value when working with transactions. Redis responds with `QUEUED` to commands invoked during a transaction. The response related to the execution of the command is received at the moment the `EXEC` command is processed, and the transaction is executed. Subsequent calls in the processing chain are executed after the transactional end. The following code starts a transaction, executes two commands within the transaction and finally executes the transaction.

```java
RedisReactiveCommands<String, String> reactive = client.connect().reactive();
reactive.multi().subscribe(multiResponse -> {
    reactive.set("key", "1").subscribe();
    reactive.incr("key").subscribe();
    reactive.exec().subscribe();
});
```

## Transactions on clustered connections

Clustered connections perform a routing by default. This means, that you can't be really sure, on which host your command is executed. So if you are working in a clustered environment, use rather a regular connection to your node, since then you'll bound to that node knowing which hash slots are handled by it.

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