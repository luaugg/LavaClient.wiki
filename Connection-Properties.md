When running Lavalink Server, you can choose the properties you want to run it with. Some of these properties as well as things like the address of the node are needed to connect properly to Lavalink, however it gets pretty tiresome having to repeatedly, explicitly configure LavaClient to use certain properties, so by default LavaClient has hardcoded, default "placeholder" values that match the default ones in the Lavalink Server Configuration File.

While it is ***strongly recommended*** to change your configuration values for extra security and better practice, in some cases where you just want to test certain stuff on `localhost`, for example, the placeholder values come in great handy.
In LavaClient, the general "order of precedence" for hardcoded values goes as follows:

* LavaClient's Hardcoded Values
  * `LavaClient` Getters return hardcoded OR custom ones if provided in the `LavaClientBuilder`
* `AudioNode`s take some properties, such as the password, from the `LavaClient` instance
  * `AudioNodeEntry` Getters return the values from the `LavaClient` OR custom ones if provided in the `AudioNodeEntryBuilder`

Placeholders are preserved even when initializing the `LavaClientBuilder` from a configuration source, such as a file.
<br>Check out the [Wiki Article on Configuration via a Source here.](https://github.com/SamOphis/LavaClient/wiki/Configuring-LavaClient-from-a-Source)

List of all Hardcoded Values in LavaClient:

| Constant Name | Getter | Type | Value |
|---------------|--------|------|-------|
| `DEFAULT_REST_PORT` | `getGlobalRestPort()` | `int` | 2333 |
| `DEFAULT_WS_PORT` | `getGlobalWebSocketPort()` | `int` | 80 |
| `DEFAULT_PASSWORD` | `getGlobalServerPassword()` | `String` | youshallnotpass |
| `DEFAULT_CACHE_EXPIRE_WRITE` | `getCacheExpireAfterWriteMs()` | `long` | 1200000 |
| `DEFAULT_CACHE_EXPIRE_ACCESS` | `getCacheExpireAfterAccessMs()` | `long` | 900000 |
| `DEFAULT_BASE_INTERVAL` | `getGlobalBaseReconnectInterval()` | `long` | 0 |
| `DEFAULT_MAX_INTERVAL` | `getGlobalMaximumReconnectInterval()` | `long` | 15 |
| `DEFAULT_INTERVAL_UNIT` | `getGlobalIntervalTimeUnit()` | `TimeUnit` | `TimeUnit.SECONDS` |
| `DEFAULT_INTERVAL_EXPANDER` | `getGlobalIntervalExpander()` | `ReconnectIntervalFunction` | `2^n`* |

* In code: `(node, old) -> (long) Math.pow(2, node.getReconnectAttempts())` (where `node` is the `AudioNode` and `n` is the amount of reconnect attempts).

# Setting Properties
First off, good choice on turning away from the default values.
<br>There are two types of properties that can be set, and the majority of either can be set both via configuration sources or programmatically. The first type are those that are set through the `LavaClientBuilder`, and the others are on instances of the `AudioNodeEntry` class, which can be set through the `AudioNodeEntryBuilder`.

Most of the properties for instances of the `AudioNodeEntry` class, when set through a configuration source, have to be included as part of the same configuration source that configures the `LavaClient`. In summary, to set those properties through a source, you have to feed the source into a `LavaClientBuilder`. The AudioNodeEntry properties are setup under the `nodes` section and rely on values from the `global` section, but this reliance should be fixed in future versions of LavaClient.

Another limitation of setting `AudioNodeEntry` properties and even the newer properties from v3.0.0 is that things that are programmatic (such as the `ReconnectIntervalFunction` expander, and the `TimeUnit`, as well as setting a `WebSocketFactory` or a `SocketInitializer`) cannot be represented in YAML. As a result, if you need to use those properties, it's better to add them programmatically.