Welcome to the lettuce wiki! You can find topics in the sidebar on the right.


## Quick navigation

| Overview            | Getting started             | Downloads          | Technical Documentation              |
|---------------------|---------------------------------|--------------------|--------------------------------------|
| [[assets/lightbulb-o_969696_64.png]] | [[assets/fighter-jet_969696_64.png]] | [[assets/cloud-download_969696_64.png]] | [[assets/book_969696_64.png]] |
| [[About lettuce|About lettuce]] | [[Getting started|Getting-Started]]     | [[Download|Download]] | [[Technical Documentation|Technical Documentation]]|
| Introducing lettuce - why it's built and what it does | How to contribute | A step-by-step guide to use lettuce | Detailed technical documentation on lettuce |


Lettuce is a scalable thread-safe Redis client providing [synchronous](Basic-usage),
[asynchronous](Asynchronous-Connections) and [reactive](Reactive-API) APIs. Multiple threads may share one connection if they avoid blocking and transactional operations such as `BLPOP` and  `MULTI`/`EXEC`.
Multiple connections are efficiently managed by the excellent [netty](https://github.com/netty/netty) NIO
framework. Support for advanced Redis features such as Sentinel, Cluster, and Redis data models is included.