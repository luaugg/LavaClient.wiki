When creating an `AudioNode`, the normal way to do so is through an `AudioNodeEntryBuilder`, which builds an `AudioNodeEntry`, which is then used to create an actual `AudioNode`. LavaClient was designed for ease of use in mind. You might have noticed that in all the examples simply setting the address to `localhost` is enough to get a connection to a node running.

The way LavaClient handles this is that it has placeholder values. In the `LavaClient` interface you have the following six, hard-coded-into-the-library, constant values:

* `REST_PORT_DEFAULT`            = `2333`
* `WS_PORT_DEFAULT`              = `80`
* `PASSWORD_DEFAULT`             = `"youshallnotpass"`
* `DEFAULT_CACHE_EXPIRE_WRITE`   = `1200000`
* `DEFAULT_CACHE_EXPIRE_ACCESS`  = `900000`
* `VERSION_THREE_ENABLED`        = `false`

The first three are the important ones. They match the default server credentials in the Lavalink Server `application.yml` configuration. These values are the ones specified automatically in the examples, which is what makes the process of adding nodes so simple. However, LavaClient also allows you to set the default placeholder values as well as setting the values for specific nodes.

In the `LavaClientBuilder`, you can use methods like `setGlobalWebSocketPort` to change what LavaClient should default to (the equivalent of changing `WS_PORT_DEFAULT` if it was not a constant). Doing this means that any nodes added to that client (**remember to only create one!**) will use the values you personally specified if they don't already have their own, and they'll use the hard-coded defaults if you don't manually specify any.

Similarly, in the `AudioNodeEntryBuilder`, you can use the `setWsPort` method to change what port LavaClient will use to connect to that specific node. The names here are a little inconsistent and will be deprecated and replaced to preserve consistency later.

The order of values LavaClient uses:

`AudioNodeEntryBuilder` values -> `LavaClientBuilder` values -> LavaClient hard-coded values.

That's how you set the connection properties in LavaClient.

