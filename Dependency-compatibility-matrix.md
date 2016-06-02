Dependency matrix for various lettuce versions:


| Dependency  | netty           | rxjava          | Google Guava   | LatencyUtils           | Apache `commons-pool2`   |
|-------------|-----------------|-----------------|----------------|------------------------|--------------------------|
| lettuce 3.3 | `[4.0.20, 4.1]` | not required    | `[15.0, *]`    | -                      | `[2.0, 2.*]`             |
| lettuce 3.4 | `[4.0.20, 4.1]` | `[1.0.14, 1.1]` | `[15.0, *]`    | `[2.0, *]`             | `[2.0, 2.*]`, _optional  |
| lettuce 3.5 | `[4.0.20, 4.1]` | `[1.0.14, 1.1]` | `[15.0, *]`    | `[2.0, *]`, _optional_ | `[2.0, 2.*]`, _optional_ |
| lettuce 4.1 | `[4.0.20, 4.1]` | `[1.0.14, 1.1]` | `[15.0, *]`    | `[2.0, *]`             | `[2.0, 2.*]`, _optional_ |
| lettuce 4.2 | `[4.0.20, 4.1]` | `[1.0.14, 1.1]` | `[15.0, *]`    | `[2.0, *]`, _optional_ | `[2.0, 2.*]`, _optional_ |

_Notes_

* netty versions before `4.0.20` might work but do not contain SSL support that is used in lettuce.
* rxjava is required for the internal `EventBus` and in 4.x version for the reactive API. So even if not using the reactive API it's required.