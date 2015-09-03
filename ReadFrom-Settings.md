The ReadFrom setting describes how lettuce routes read operations to the members of a Redis Cluster. 

By default, lettuce routes its read operations to the master node. Reading from the master returns the most recent version of the data because write operations are issued to the single master node. Reading from masters guarantees strong consistency.

You can reduce latency or improve read throughput by distributing reads to slave members of the Redis cluster for applications that do not require fully up-to-date data.

Be careful if using other ReadFrom settings than `MASTER`. Settings other than `MASTER` may return stale data because the replication is asynchronous. Data in the slaves may not hold the most recent data.

## Use Cases for non-master reads

The following use cases are common for using non-master read settings and encourage eventual consistency:

* Providing local reads for geographically distributed applications.
If you have Redis and application servers in multiple data centers, you may consider having a geographically distributed cluster. Using the `NEAREST` setting allows the client to read from the lowest-latency members, rather than always reading from the master node.
* Maintaining availability during a failover.
Use `MASTER_PREFERRED` if you want an application to read from the master by default, but to allow stale reads from slaves when the master node is unavailable. `MASTER_PREFERRED` allows a "read-only mode" for your application during a failover.
* Increase read throughput by allowing stale reads
If you want to increase your read throughput by adding additional slave nodes to your cluster
Use `SLAVE` to read explicitly from slaves and reduce read load on the master node. Using slave reads can highly lead to stale reads.

## Read from settings

All `ReadFrom` settings except `MASTER` may return stale data because slaves replication is asynchronous and requires some delay. You need to ensure that your application can tolerate stale data.

| Setting            | Description              |
|--------------------|--------------------------|
|MASTER              | Default mode. Read from the current master node.|
|MASTER_PREFERRED    | Read from the master, but if it is unavailable, read from slave nodes.|
|SLAVE               | Read from slave nodes.|
|NEAREST             | Read from any node of the cluster with the lowest latency.|

*Hint:* The latency of the nodes is determined upon cluster topology refresh. If the topology view is never refreshed, values from the initial cluster nodes read are used.

Custom read settings can be implemented by extending the `com.lambdaworks.redis.ReadFrom` class.
