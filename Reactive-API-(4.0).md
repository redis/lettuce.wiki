This guide helps you to understand the Observable pattern and aims to give you a general understanding of how to build reactive applications.

## Motivation
Asynchronous and reactive methodologies allow you to utilize better system resources, instead of wasting threads waiting for network or disk I/O. Threads can be fully utilized to perform other work instead.

A broad range of technologies exists to facilitate this style of programming, ranging from the very limited and less usable `java.util.concurrent.Future` to complete libraries and runtimes like Akka. One library, [RxJava](http://reactivex.io), has a very rich set of operators to compose asynchronous workflows, it has no further dependencies to other frameworks and supports the very mature Rx model. For more information about Reactive Extensions see http://reactivex.io

## Understanding observables

Asynchronous processing decouples I/O or computation from the thread that invoked the operation. A handle to the result is given back, usually a `java.util.concurrent.Future` or similar, that returns either a single object, a collection or an exception. Retrieving a result, that was fetched asynchronously is usually not the end of processing one flow. Once data is obtained, further requests can be issued, either always or conditionally. With Java 8 or the Promise pattern, linear chaining of futures can be set up so that subsequent asynchronous requests are issued. Once conditional processing is needed, the asynchronous flow has to be interrupted and synchronized. While this approach is possible, it does not fully utilize the advantage of asynchronous processing.

In contrast to the preceeding examples, `Observable` objects answer the multiplicity and asynchronous questions in a different fashion: By inverting the `Pull` pattern into a `Push` pattern.

**An Observable is the asynchronous/push “dual” to the synchronous/pull Iterable**

|event|Iterable (pull)|Observable (push)|
|-----|---------------|-----------------|
|retrieve data|T next()|onNext(T)|
|discover error|throws Exception|onError(Exception)|
|complete|!hasNext()|onCompleted()|

An `Observable<T>` support not just the emission of single scalar values (as Futures do), but also of sequences of values or even infinite streams which means an `Observable<T>` can emit `0` to `N` events. After you start to work on streams instead of single values, you will very much appreciate this fact.

An `Observable<T>` is not biased toward some particular source of concurrency or asynchronicity and how the underlying code is executed - synchronous or asynchronous, running within a `ThreadPool`. As a consumer of an `Observable<T>`, you leave the actual implementation to the supplier, who can change it later on without you having to adapt your code.

The last key point of an `Observable<T>` is that the underlying processing is not started at the time the `Observable<T>` is obtained, rather its started at the moment an observer subscribes to the `Observable<T>`. This is a crucial difference to a `java.util.concurrent.Future`, which is started somewhere at the time it is created/obtained. So if no observer ever subscribes to the `Observable<T>`, nothing ever will happen.

## A word on the lettuce Reactive API
All commands return an `Observable<T>` to which an Observer can subscribe to. That Observer reacts to whatever item or sequence of items the `Observable<T>` emits. This pattern facilitates concurrent operations because it does not need to block while waiting for the Observable to emit objects. Instead, it creates a sentry in the form of an Observer that stands ready to react appropriately at whatever future time the Observable does so.

## Consuming observables
The first thing you want to do when working with observables is to consume them. Consuming an observable means subscribing to it. Here is an example that subscribes and prints out all the items emitted:

```java
Observable.just("Ben", "Michael", "Mark").subscribe(new Action1<String>() {

    @Override
    public void call(String s) {
        System.out.println("Hello " + s + "!");
    }

    @Override
    public void onCompleted() {
        System.out.println("Completed");
    }
});
```

The example prints the following lines:

```
Hello Ben
Hello Michael
Hello Mark
Completed
```

You can see that the Subscriber (or Observer) gets notified of every event and also receives the completed event. An `Observable<T>` emits items until either an exception is raised or the `Observable<T>` finishes the emission calling `onCompleted`. No further elements are emitted after that time.

A call to the `subscribe` method returns a `Subscription` that allows to to unsubscribe and, therefore, do not receive further events. Observables can interoperate with the un-subscription and free resources once a subscriber unsubscribed from the `Observable<T>`.

You can control the elements that are processed by your `Subscriber` using operators. The `take()` operator limits the number of emitted items, if you are interested in the first `N` elements only.

```java
Observable.just("Ben", "Michael", "Mark").take(2).subscribe(new Action1<String>() {

    @Override
    public void call(String s) {
        System.out.println("Hello " + s + "!");
    }

    @Override
    public void onCompleted() {
        System.out.println("Completed");
    }
});
```

The example prints the following lines:

```
Hello Ben
Hello Michael
Completed
```

Note that the `take` operator implicitly unsubscribes from the `Observable<T>` once the expected count of elements was emitted.

A subscription to an `Observable<T>` can be done either by another `Observable` or a `Subscriber`. Unless you are implementing a custom Observer, always use `Subscriber`. The used subscriber `Action1` from the example above does not handle `Exception`s so once an `Exception` is thrown you will see a stack trace like this:

```
Exception in thread "main" rx.exceptions.OnErrorNotImplementedException: Example exception
    at rx.Observable$30.onError(Observable.java:7540)
    at rx.observers.SafeSubscriber._onError(SafeSubscriber.java:154)
    at rx.observers.SafeSubscriber.onError(SafeSubscriber.java:111)
    at rx.internal.operators.OperatorDoOnEach$1.onError(OperatorDoOnEach.java:70)
...
Caused by: java.lang.RuntimeException: Example exception
...
    at rx.Observable$10.onNext(Observable.java:4396)
    at rx.internal.operators.OperatorDoOnEach$1.onNext(OperatorDoOnEach.java:79)
Caused by: rx.exceptions.OnErrorThrowable$OnNextValue: OnError while emitting onNext value: 2
    at rx.exceptions.OnErrorThrowable.addValueAsLastCause(OnErrorThrowable.java:104)
    at rx.internal.operators.OperatorDoOnEach$1.onNext(OperatorDoOnEach.java:81)
```

It is recommended always to implement an error handler right from the beginning since things can and will go wrong at some point. It can come in handy though if you just want to try things out quickly or for illustrative purposes.

A fully implemented subscriber declares the `onCompleted` and `onError` methods allowing your to react on these events:

```java
Observable.just("Ben", "Michael", "Mark").subscribe(new Subscriber<String>() {
    @Override
    public void onCompleted() {
        System.out.println("Completed");
    }

    @Override
    public void onError(Throwable e) {
        System.out.println("onError: " + e);
    }

    @Override
    public void onNext(String s) {
        System.out.println("Hello " + s + "!");
    }
});
```

## From push to pull

The examples from above illustrated how observables can be set up in a not-opinionated style about blocking or non-blocking execution. An `Observable<T>` can be converted explicitly into a `BlockingObservable<T>`, which then behaves very much like an `Iterable<T>`.

```java
String last = Observable.just("Ben", "Michael", "Mark").toBlocking().last();
System.out.println(last);
```

The example prints the following line:

```
Mark
```

A blocking observable can be used to synchronize the observable chain and find back a way into the plain and well-known `Pull` pattern.

```java
List<String> list = Observable.just("Ben", "Michael", "Mark").toList().toBlocking().single();
System.out.println(list);
```
The `toList` operator collects all emitted elements and passes the list through the `BlockingObservable<T>`.

The example prints the following line:

```
[Ben, Michael, Mark]
```

## Creating observables using lettuce

There are many ways to establish observables. You have already seen `just()`, `take()` and `toList()`. Refer to the [RxJava documentation](http://reactivex.io/documentation/operators.html#creating) for many more methods that you can use to create observables.

lettuce observables can be used for initial and chaining operations. When using lettuce observables, you will notice the non-blocking behavior. This is because all I/O and command processing is handled asynchronously using the netty EventLoop.

lettuce exposes its observables on the Standalone, Sentinel, Publish/Subscribe and Cluster APIs.

Connecting to Redis is insanely simple:

```java
RedisClient client = new RedisClient("localhost", 6379);
RedisStringReactiveCommands<String, String> commands = client.connect().reactive();
```

In the next step, obtaining a value from a key requires the `GET` operation:

```java
commands.get("key").subscribe(new Action1<String>() {
        @Override
        public void call(String value) {
            System.out.println(value);

        }
    });
```

Alternatively, written in Java 8 lambdas:

```java
commands.get("key").subscribe(value -> {
            System.out.println(value);
        });
```

The execution is handled asynchronously, and the invoking Thread can be used to processed in processing while the operation is completed on the netty EventLoop threads. Due its decoupled nature, the calling method can be left before the execution of the `Observable<T>` is finished. You need to synchronize the execution of the `Observable<T>` if you wish to wait for the `Observable<T>` to finish.

lettuce observables can be used within the context of observable chaining to load multiple keys asynchronously:

```java
Observable.just("Ben", "Michael", "Mark").flatMap(new Func1<String, Observable<String>>() {
        @Override
        public Observable<String> call(String s) {
            return commands.get(s);
        }
    }).subscribe(new Action1<String>() {
        @Override
        public void call(String document) {
            System.out.println("Got value: " + document);
        }
    });
```

Alternatively, written in Java 8 lambdas:

```java
Observable.just("Ben", "Michael", "Mark").flatMap(commands::get).subscribe(document -> {
            System.out.println("Got value: " + document);
        });
```

## Hot and Cold Observables

There is a distinction between different observables that have not been covered yet:

* A cold Observable waits for a subscription until it emits values and does this freshly for every subscriber.
* A hot Observable begins emitting values upfront and presents them to every subscriber subsequently.

All Observables returned from the Redis Standalone, Redis Cluster, and Redis Sentinel API are [cold](https://github.com/ReactiveX/RxJava/wiki/Backpressure#hot-and-cold-observables-and-multicasted-observables), meaning that no I/O happens until they are subscribed to. As such an observer is guaranteed to see the whole sequence from the beginning. So just creating an Observable won’t cause any network I/O thus creating and discarding Observables is cheap. Observables created for a Publish/Subscribe emit `PatternMessage`s and `ChannelMessage`s once they are subscribed to. Observables guarantee however to emit all items from the beginning until their end. While this is true for Publish/Subscribe observables, the nature of subscribing to a Channel/Pattern allows missed messages due to its subscription nature and less to the Hot/Cold distinction of observables.

## Transforming observables
Observables can transform their values in various ways. One of the most basic ones is `flatMap()` which you have seen from the examples above that converts the incoming value into a different one. Another one is `map()`. The difference between `map()` and `flatMap()` is that `flatMap()` allows you to do those transformations with `Observable<T>` calls.

```java
Observable.just("Ben", "Michael", "Mark").flatMap(new Func1<String, Observable<String>>() {
    @Override
    public Observable<String> call(String key) {
        return commands.get(key);
    }
}).flatMap(new Func1<String, Observable<?>>() {
    @Override
    public Observable<?> call(String value) {
        return commands.rpush("result", value);
    }
}).subscribe();
```

The first `flatMap()` function is used to retrieve a value and the second `flatMap()` function appends the value to a Redis list named `result`. The `flatMap()` function returns an Observable<T> whereas the normal map just returns `<T>`. You will use `flatMap()` a lot when dealing with flows like this, you'll become good friends.

An aggregation of values can be achieved using the `scan()` transformation. It applies a function to each value emitted by an `Observable<T>`, sequentially and emits each successive value. We can use it to aggregate values, to count the number of elements in multiple Redis sets:

```java
Observable.just("Ben", "Michael", "Mark").flatMap(new Func1<String, Observable<Long>>() {
    @Override
    public Observable<Long> call(String key) {
        return commands.scard(key);
    }
}).scan(new Func2<Long, Long, Long>() {
    @Override
    public Long call(Long sum, Long current) {
        return sum + current;
    }
}).subscribe(new Action1<Long>() {
    @Override
    public void call(Long result) {
        System.out.println("Number of elements in sets: " + result);
    }
});
```

The aggregation function of `scan()` is applied on each emitted value, so three times in the example above. If you want to get the last value, which denotes the final result containing the number of elements in all Redis sets, apply the `last()` transformation:

```java
Observable.just("Ben", "Michael", "Mark").flatMap(new Func1<String, Observable<Long>>() {
    @Override
    public Observable<Long> call(String key) {
        return commands.scard(key);
    }
}).scan(new Func2<Long, Long, Long>() {
    @Override
    public Long call(Long sum, Long current) {
        return sum + current;
    }
}).last().subscribe(new Action1<Long>() {
    @Override
    public void call(Long result) {
        System.out.println("Number of elements in sets: " + result);
    }
});
```

Now let's take a look at grouping observables. The following example emits three observables and groups them by the beginning character.

```java
Observable.just("Ben", "Michael", "Mark").groupBy(new Func1<String, String>() {
    @Override
    public String call(String key) {
        return key.substring(0, 1);
    }
}).subscribe(new Action1<GroupedObservable<String, String>>() {
    @Override
    public void call(GroupedObservable<String, String> groupedObservable) {
        groupedObservable.toList().subscribe(

        new Action1<List<String>>() {
            @Override
            public void call(List<String> strings) {
                System.out.println("First character: " + groupedObservable.getKey() + ", elements: " + strings);
            }
        });
    }
});
```

Alternatively, written in Java 8 lambdas:

```java
Observable.just("Ben", "Michael", "Mark").groupBy(key -> key.substring(0, 1)).subscribe(groupedObservable -> {
    groupedObservable.toList().subscribe(
    strings -> {
        System.out.println("First character: " + groupedObservable.getKey() + ", elements: " + strings);
    });
});
```

The example prints the following lines:
```
First character: B, elements: [Ben]
First character: M, elements: [Michael, Mark]
```

## Filtering observables
The values emitted by an `Observable<T>` can be filtered in case you need only specific results. Filtering does not change the emitted values itself, but rather how much and at which point (and if at all) they are emitted.

For example, you can filter based on some criteria:

```java
Observable.just("Ben", "Michael", "Mark").filter(new Func1<String, Boolean>() {
    @Override
    public Boolean call(String s) {
        return s.startsWith("M");
    }
}).flatMap(new Func1<String, Observable<String>>() {
    @Override
    public Observable<String> call(String s) {
        return commands.get(s);
    }
}).subscribe(new Action1<String>() {
    @Override
    public void call(String document) {
        System.out.println("Got value: " + document);
    }
});
```

The code will fetch only the keys `Michael` and `Mark` but not `Ben`. The filter criteria are whether the `key` starts with a `M`.

You already met the `last()` filter to retrieve the last value:

```java
Observable.just("Ben", "Michael", "Mark").last().subscribe(new Action1<String>() {
    @Override
    public void call(String value) {
        System.out.println("Got value: " + value);
    }
});
```

the extended variant of `last()` allows you to take the last `N` values:

```java
Observable.just("Ben", "Michael", "Mark").takeLast(2).subscribe(new Action1<String>() {
    @Override
    public void call(String value) {
        System.out.println("Got value: " + value);
    }
});
```
The example from above takes the last `2` values.

The opposite to `last()` is the `first()` filter which is used to retrieve the first value:

```java
Observable.just("Ben", "Michael", "Mark").first().subscribe(new Action1<String>() {
    @Override
    public void call(String value) {
        System.out.println("Got value: " + value);
    }
});
```

## Error handling
Error handling is a vital component of every real world application and needs to be considered from the beginning on. RxJava provides sophisticated mechanisms to deal with errors that happen inevitably in your observable flows.

In general, you want to react in the following ways:

* Return a default value instead
* Use a backup observable
* Retry the observable (immediately or with backoff)

Returning a default value is a good idea if you cannot afford to retry or you just don't care (maybe because the flow is not crucial to your data flow). The following code throws an exception at the first emitted item but falls back to a default value:

```java
Observable.just("Ben", "Michael", "Mark").doOnNext(new Action1<String>() {
    @Override
    public void call(String s) {
        throw new IllegalStateException("Takes way too long");
    }
}).onErrorReturn(new Func1<Throwable, String>() {
    @Override
    public String call(Throwable throwable) {
        return "Default value";
    }
}).subscribe();
```

You can use a backup `Observable<T>` which will be called if the first one fails.

```java
Observable.just("Ben", "Michael", "Mark").doOnNext(new Action1<String>() {
    @Override
    public void call(String s) {
        throw new IllegalStateException("Takes way too long");
    }
}).onErrorResumeNext(commands.get("Default Key")).subscribe();
```

Finally, it is possible to retry the observable by re-subscribing. Re-subscribing can be done as quickly as possible, or with a wait interval, which is preferred when external resources are involved.

```java
Observable.just("Ben", "Michael", "Mark").flatMap(new Func1<String, Observable<String>>() {
    @Override
    public Observable<String> call(String key) {
        return commands.get(key);
    }
}).retry().subscribe();
```

If you want to retry with backoff, you can use a technique like this:

```java
Observable.just("Ben", "Michael", "Mark").flatMap(new Func1<String, Observable<?>>() {
    @Override
    public Observable<?> call(String key) {
        return commands.get(key);
    }
}).retryWhen(new Func1<Observable<? extends Throwable>, Observable<?>>() {
    @Override
    public Observable<?> call(Observable<? extends Throwable> attempts) {

        return attempts.zipWith(Observable.range(1, 3), new Func2<Throwable, Integer, Integer>() {
            @Override
            public Integer call(Throwable throwable, Integer integer) {
                return integer;
            }
        }).flatMap(new Func1<Integer, Observable<Long>>() {
            @Override
            public Observable<Long> call(Integer i) {
                {
                    System.out.println("delay retry by " + i + " second(s)");
                    return Observable.timer(i, TimeUnit.SECONDS);
                }
            }
        });
    }
}).subscribe();
```

Alternatively, written in Java 8 lambdas:

```java
Observable.just("Ben", "Michael", "Mark").flatMap(key -> commands.get(key))
    .retryWhen(attempts -> attempts.zipWith(Observable.range(1, 3), (throwable, integer) -> integer).flatMap(i -> {
        {
            System.out.println("delay retry by " + i + " second(s)");
            return Observable.timer(i, TimeUnit.SECONDS);
        }
    })).subscribe();
```

The attempts get passed into the `retryWhen()` method and zipped with the number of seconds to wait. The timer method is used to complete once its timer is done.

## Schedulers and threads
Schedulers in RxJava are used to manage and control concurrency. Some operators implicitly use one or allow you to pass in a custom one.

RxJava ships with a set of preconfigured Schedulers, which are all accessible through the `Schedulers` class:

* Schedulers.computation(): Event-loop style scheduler for purely computational work.
* Schedulers.immediate(): Executes the work immediately on the current thread.
* Schedulers.io(): Executes work on an Executor-backed pool that grows as needed.
* Schedulers.newThread(): Creates a new thread for each unit of work.
* Schedulers.trampoline(): Queues the work on the current thread and gets executed after the current work completes.
* Schedulers.from(): Create a scheduler from a `java.util.concurrent.Executor`
* Schedulers.test(): Test scheduler used for testing and debugging, which allows manual advancing of the clock.

As a rule of thumb, the computation scheduler should always be used for in-memory processing while the I/O scheduler should only be used for blocking-style I/O operations.

You can instruct an observable to be executed on such a scheduler in the following different ways:

* Implicitly by using an operator that makes use of one
* Explicitly by passing the Scheduler to such an operator
* By using `subscribeOn(Scheduler)`
* By using `observeOn(Scheduler)`

Operators like `buffer`, `replay`, `skip`, `delay`, `parallel`, and so forth use a Scheduler by default if not instructed otherwise. A list of default schedulers [can be found here](https://github.com/ReactiveX/RxJava/wiki/Scheduler#default-schedulers-for-rxjava-observable-operators)

All of those operators allow you to pass in a custom scheduler if needed, but most of the time sticking with the defaults is a good idea.

If you want the whole subscribe chain to be executed on a specific scheduler, you use the `subscribeOn()` operator. Without a scheduler set, the following code executes on the main thread:

```java
Observable.just("Ben", "Michael", "Mark").flatMap(new Func1<String, Observable<String>>() {
    @Override
    public Observable<String> call(String key) {
        System.out.println("Map 1: " + key + " (" + Thread.currentThread().getName() + ")");
        return Observable.just(key);
    }
}).flatMap(new Func1<String, Observable<String>>() {
    @Override
    public Observable<String> call(String value) {
        System.out.println("Map 2: " + value + " (" + Thread.currentThread().getName() + ")");
        return Observable.just(value);
    }
}).subscribe();
```

The example prints the following lines:

```
Map 1: Ben (main)
Map 2: Ben (main)
Map 1: Michael (main)
Map 2: Michael (main)
Map 1: Mark (main)
Map 2: Mark (main)
```

This example shows the `subscribeOn()` method added to the flow (it does not matter where you add it):

```java
Observable.just("Ben", "Michael", "Mark").flatMap(new Func1<String, Observable<String>>() {
    @Override
    public Observable<String> call(String key) {
        System.out.println("Map 1: " + key + " (" + Thread.currentThread().getName() + ")");
        return Observable.just(key);
    }
}).flatMap(new Func1<String, Observable<String>>() {
    @Override
    public Observable<String> call(String value) {
        System.out.println("Map 2: " + value + " (" + Thread.currentThread().getName() + ")");
        return Observable.just(value);
    }
}).subscribeOn(Schedulers.computation()).subscribe();
```

In the output of the example that uses `subscribeOn()`, you can see it is executed on the same thread, but on the computation thread pool:

```
Map 1: Ben (RxComputationThreadPool-1)
Map 2: Ben (RxComputationThreadPool-1)
Map 1: Michael (RxComputationThreadPool-1)
Map 2: Michael (RxComputationThreadPool-1)
Map 1: Mark (RxComputationThreadPool-1)
Map 2: Mark (RxComputationThreadPool-1)
```

If you apply the same code to lettuce, you'll notice a small difference:

```java
Observable.just("Ben", "Michael", "Mark").flatMap(new Func1<String, Observable<String>>() {
    @Override
    public Observable<String> call(String key) {
        System.out.println("Map 1: " + key + " (" + Thread.currentThread().getName() + ")");
        return commands.set(key, key);
    }
}).flatMap(new Func1<String, Observable<String>>() {
    @Override
    public Observable<String> call(String value) {
        System.out.println("Map 2: " + value + " (" + Thread.currentThread().getName() + ")");
        return Observable.just(value);
    }
}).subscribeOn(Schedulers.computation()).subscribe();
```

The example prints the following lines:
```
Map 1: Ben (RxComputationThreadPool-1)
Map 1: Michael (RxComputationThreadPool-1)
Map 1: Mark (RxComputationThreadPool-1)
Map 2: OK (nioEventLoopGroup-3-1)
Map 2: OK (nioEventLoopGroup-3-1)
Map 2: OK (nioEventLoopGroup-3-1)
```

Two things differ from the standalone examples:

1. The values are set rather concurrently than sequentially
2. The second `flatMap()` transformation prints the netty EventLoop thread name

This is because the lettuce observables are executed and completed on the netty EventLoop threads by default.

If you need tighter control regarding which parts are executed on what pool, use `observeOn()`. Here, the order matters:

```java
Observable.just("Ben", "Michael", "Mark").flatMap(new Func1<String, Observable<String>>() {
    @Override
    public Observable<String> call(String key) {
        System.out.println("Map 1: " + key + " (" + Thread.currentThread().getName() + ")");
        return commands.set(key, key);
    }
}).observeOn(Schedulers.computation()).flatMap(new Func1<String, Observable<String>>() {
    @Override
    public Observable<String> call(String value) {
        System.out.println("Map 2: " + value + " (" + Thread.currentThread().getName() + ")");
        return Observable.just(value);
    }
}).subscribe();
```

Everything before the `observeOn()` call is executed in main, everything below in the scheduler:

```
Map 1: Ben (main)
Map 1: Michael (main)
Map 1: Mark (main)
Map 2: OK (RxComputationThreadPool-3)
Map 2: OK (RxComputationThreadPool-3)
Map 2: OK (RxComputationThreadPool-3)
```

There is also a way to use schedulers directly to schedule operations. For more information about schedulers, refer to the [RxJava documentation about schedulers](https://github.com/ReactiveX/RxJava/wiki/Scheduler#using-schedulers).

### Other examples

**Blocking example**

```java
RedisStringReactiveCommands<String, String> reactive = client.connect().reactive();
Observable<String> set = reactive.set("key", "value");
set.toBlocking().first();
```

**Non-blocking example**

```java
RedisStringReactiveCommands<String, String> reactive = client.connect().reactive();
Observable<String> set = reactive.set("key", "value");
set.subscribe();
```
