LavaClient v3.0.0 introduced a better way to reconnect to nodes which can almost entirely be configured either [via Source](https://github.com/SamOphis/LavaClient/wiki/Configuring-LavaClient-from-a-Source) [or programmatically.](https://github.com/SamOphis/LavaClient/wiki/Connection-Properties#setting-properties)

You can specify four useful properties related to reconnect intervals (the time LavaClient will schedule a reconnect for):

| Property Name | Type | Default Value | Can be set through a Source? |
|---------------|------|---------------|------------------------------|
| Base Interval | `long` | 0 | Yes |
| Maximum Interval | `long` | 15 | Yes |
| Interval Time Unit | `TimeUnit` | `TimeUnit.SECONDS` | No |
| Interval Expander | `ReconnectIntervalFunction` | `2^n`* | No |

&ast; `2^n` refers to the code `(node, old) -> (long) Math.pow(2, node.getReconnectAttempts())`, where `n` = number of reconnect attempts at that point.

* Base Interval = The interval to start off from, the default value, etc.
* Maximum Interval = The maximum value the interval can be.
* Interval Time Unit = The unit of time to wait the interval in.
* Interval Expander = The function used to grow the interval, in this raising 2 to number of reconnect attempts.

# Setting the Properties

All of these values have hardcoded defaults, which can be overridden by custom values in the `LavaClientBuilder`, which apply to all nodes attached to that client by default, or you can override both of them by setting the values inside the `AudioNodeEntryBuilder`. See the [main article for setting connection properties here.](https://github.com/SamOphis/LavaClient/wiki/Connection-Properties#setting-properties)