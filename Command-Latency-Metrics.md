Command latency metrics give insight about command execution and latencies. Metrics are collected for every completed command and are enabled by default.

Each command is tracked with:

* Execution count
* Latency to first response (min, max, percentiles)
* Latency to complete (min, max, percentiles)

Command latencies are tracked on remote endpoint (distinction by host and port or socket path) and command type level (`GET`, `SET`, ...). It is possible to track command latencies on a per-connection level (see `DefaultCommandLatencyCollectorOptions`).
 
Command latencies are transported using Events on the `EventBus`. The `EventBus` can be obtained from 
the [[ClientResources|Configuring Client resources]] of the client instance. Please keep in mind that the `EventBus` is used for various 
event types. Filter on the event type if you're interested only in particular event types.

```java
RedisClient client = RedisClient.create();
EventBus eventBus = client.getResources().eventBus();

Subscription subscription = eventBus.get()
                .filter(redisEvent -> redisEvent instanceof CommandLatencyEvent)
                .cast(CommandLatencyEvent.class)
                .subscribe(e -> System.out.println(e.getLatencies()));
```

The `EventBus` uses rx-java to publish events. This example prints the received latencies to `stdout`. The interval and the collection of command latency metrics can be configured in the `ClientResources`.

### Disabling command latency metrics

To disable metrics collection, use own `ClientResources` with a disabled `DefaultCommandLatencyCollectorOptions`:

```java
ClientResources res = new DefaultClientResources
        .Builder()
        .commandLatencyCollectorOptions(DefaultCommandLatencyCollectorOptions.disabled())
        .build();
        
RedisClient client = RedisClient.create(res);
```

## CommandLatencyCollector Options

The following settings are available to configure from `DefaultCommandLatencyCollectorOptions`:

<table>
  <tr>
    <th>Name</th>
    <th>Method</th>
    <th>Default</th>
  </tr>
  <tr>
    <td><strong>Disable metrics tracking</strong></td>
    <td><code>disable</code></td>
    <td><code>false</code></td>
  </tr>
  <tr>
    <td colspan="3">Disables tracking of command latency metrics.</td>
  </tr>
  <tr>
    <td><strong>Latency time unit</strong></td>
    <td><code>targetUnit</code></td>
    <td><code>MICROSECONDS</code></td>
  </tr>
  <tr>
    <td colspan="3">The target unit for command latency values. All values in the <code>CommandLatencyEvent</code> and a <code>CommandMetrics</code> instance are <code>long</code> values scaled to the <code>targetUnit</code>.</td>
  </tr>
  <tr>
    <td><strong>Latency percentiles</strong></td>
    <td><code>targetPercentiles</code></td>
    <td><code>50.0, 90.0, 95.0, 99.0, 99.9</code></td>
  </tr>
  <tr>
    <td colspan="3">An <code>double</code>-array of percentiles for latency metrics. The <code>CommandMetrics</code> contains a map that holds the percentile value and the latency value according to the percentile.</td>
  </tr>
  <tr>
    <td><strong>Reset latencies after publish</strong></td>
    <td><code>resetLatenciesAfterEvent</code></td>
    <td><code>true</code></td>
  </tr>
  <tr>
    <td colspan="3">Allows to control whether the latency metrics are reset to zero one they were published. Setting <code>resetLatenciesAfterEvent</code> allows to accumulate metrics over a long period for long-term analytics.</td>
  </tr>
  <tr>
    <td><strong>Local socket distinction</strong></td>
    <td><code>localDistinction</code></td>
    <td><code>false</code></td>
  </tr>
  <tr>
    <td colspan="3">Enables per connection metrics tracking instead of per host/port. If <code>true</code>, multiple connections to the same
    host/connection point will be recorded separately which allows to inspect every connection individually. If
    <code>false</code>, multiple connections to the same host/connection point will be recorded together. This allows a
   consolidated view on one particular service.</td>
  </tr>
</table>


## EventPublisher Options

The following settings are available to configure from `DefaultEventPublisherOptions`:

<table>
  <tr>
    <th>Name</th>
    <th>Method</th>
    <th>Default</th>
  </tr>
  <tr>
    <td><strong>Disable event publisher</strong></td>
    <td><code>disable</code></td>
    <td><code>false</code></td>
  </tr>
  <tr>
    <td colspan="3">Disables event publishing.</td>
  </tr>
  <tr>
    <td><strong>Event publishing time unit</strong></td>
    <td><code>eventEmitIntervalUnit</code></td>
    <td><code>MINUTES</code></td>
  </tr>
  <tr>
    <td colspan="3">The <code>TimeUnit</code> for the event publishing interval.</td>
  </tr>
  <tr>
    <td><strong>Event publishing interval</strong></td>
    <td><code>eventEmitInterval</code></td>
    <td><code>10</code></td>
  </tr>
  <tr>
    <td colspan="3">The interval for the event publishing.</td>
  </tr>
</table>







