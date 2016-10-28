Dependency matrix for various lettuce versions:


|             | netty          | rxjava        | Project Reactor | Google<br/>`guava`| LatencyUtils               | Apache<br/>`commons-pool2`  |
|-------------|----------------|---------------|-----------------|-------------------|----------------------------|-----------------------------|
| lettuce 3.3 | `4.0.20 - 4.1` | not required  | not required    | `15.0 -`          | -                          | `2.0 - 2.*`                 |
| lettuce 3.4 | `4.0.20 - 4.1` | `1.0.8 - 1.*` | not required    | `15.0 -`          | `2.0 - 2.*`                | `2.0 - 2.*`<br/>_optional_  |
| lettuce 3.5 | `4.0.20 - 4.1` | `1.0.8 - 1.*` | not required    | `15.0 -`          | `2.0 - 2.*`<br/>_optional_ | `2.0 - 2.*`<br/>_optional_  |
| lettuce 4.1 | `4.0.20 - 4.1` | `1.0.8 - 1.*` | not required    | `15.0 -`          | `2.0 - 2.*`                | `2.0 - 2.*`<br/>_optional_  |
| lettuce 4.2 | `4.0.20 - 4.1` | `1.0.8 - 1.*` | not required    | `15.0 -`          | `2.0 - 2.*`<br/>_optional_ | `2.0 - 2.*`<br/>_optional_  |
| lettuce 4.3 | `4.0.20 - 4.1` | `1.0.8 - 1.*` | not required    | `15.0 -`          | `2.0 - 2.*`<br/>_optional_ | `2.0 - 2.*`<br/>_optional_  |
| lettuce 5.0 | `4.0.20 - 4.1` | not required  | `3.0 -`         | not required      | `2.0 - 2.*`<br/>_optional_ | `2.0 - 2.*`<br/>_optional_  |

_Notes_

* netty versions before `4.0.20` might work but do not contain SSL support that is used in lettuce. Required netty modules are `netty-common`, `netty-transport`, `netty-handler`. Adding `netty-transport-native-epoll` enables Unix Domain Sockets.
* rxjava is required for the internal `EventBus` and in 4.x version for the reactive API. So even if not using the reactive API it's required.
* Project Reactor is required for the internal `EventBus` and in 5.x version for the reactive API. So even if not using the reactive API it's required.