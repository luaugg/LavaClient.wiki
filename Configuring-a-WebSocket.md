As of v3.0.0, LavaClient enables you to configure every part of creating a WebSocket Connection to your nodes. The two ways to do so are provided below, and both can be used either on their own or in conjunction with each other depending on the functionality needed:

## Providing a WebSocketFactory

LavaClient uses [nv-websocket-client](https://github.com/TakahikoKawasaki/nv-websocket-client) which allows you to create WebSockets in configurable ways via the `WebSocketFactory` class. LavaClient provides a default factory if one isn't specified, however you can specify your own by setting it when creating an `AudioNodeEntry` via the `AudioNodeEntryBuilder` class, using the method `setWebSocketFactory`.

LavaClient will then use that factory when creating a `WebSocket` to use when connecting to that specific node.

## Using a SocketInitializer

When creating a `WebSocket` through a `WebSocketFactory` class, you can still configure some options on the socket itself. To expose the remaining functionality to users, LavaClient has the `SocketInitializer` class. It's a functional interface essentially the equivalent to a `Function<WebSocket, WebSocket>`. This means you can use the special lambda syntax/references introduced in Java 8 for it. It accepts a `WebSocket` instance and it must return a `@Nonnull WebSocket`, meaning you cannot return `null`.

Same with the `WebSocketFactory`-based approach, you can set a `SocketInitializer` for a node when creating it through the `AudioNodeEntryBuilder`, with the method `setSocketInitializer`.
