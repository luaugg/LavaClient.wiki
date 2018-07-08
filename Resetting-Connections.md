As of LavaClient v3.0.0, connection logic is handled very safely. Upon sudden disconnection from the server, where the close code is not 1000 (successful) or 1001 (going away/sent when exiting the server), LavaClient will start a reconnect loop (which is entirely asynchronous).

Essentially, the interval to wait starts off at `baseInterval` (which is 0 by default), and expands according to the provided expander (at a rate of `2^n` where `n` is the amount of reconnect attempts by default), capped at a maximum limit (15 by default). The interval is in seconds by default too, so LavaClient will keep scheduling new reconnect tasks at the provided intervals until it connects again. Upon connecting again, the amount of attempts is set to 0 and the interval is set back to `baseInterval`.

Also, upon connecting and disconnecting, LavaClient will set the node of every `LavaPlayer` to the best, available node. This ensures a decent amount of load balancing among groups of nodes.

# Manually Resetting Connections

When the WebSocket connection to a node is closed by the client, no loop is performed. To actually open and close connections to an `AudioNode` via LavaClient manually, you must use the `openConnection` and `closeConnection` methods in the `AudioNode` class which is all nice and dandy if that's all you want to do, but in almost all cases you need to perform logic after the connection is successfully opened/closed.

To satisfy this need, LavaClient allows you to set a `SocketConnectionHandler` in both of the aforementioned methods. The `SocketConnectionHandler` class, just like the `ReconnectIntervalFunction`, is a functional interface, meaning you can use the special lambda/reference syntax introduced in Java 8. It accepts an `AudioNode` and a `WebSocket` which you can use however you wish.

However, due to the asynchronous connections between LavaClient and Lavalink Nodes, after 2 seconds of not being used and reset, the callbacks will be set back to `null`. This is a very lazy approach to counteract old callbacks being referenced and should be improved upon in future versions of LavaClient, however it serves its purpose pretty well right now. The callbacks, chronologically speaking, are executed right after all the connection and disconnection logic -- they're last in line.

A very important thing to note once again though, is that opening a connection to the node again won't also send a `voiceUpdate` -- you have to connect the player to the node once more for each successful reconnect. Another important thing is that if you're disconnecting LavaClient from a node, you must either destroy the player or stop it to prevent Lavalink Server itself from glitching out. You can ignore this step if you're closing the connection server-side.

> Destroying a player **does NOT** remove it from the client's cache. Use the `LavaClient#removePlayer(long guild_id, boolean shouldDestroy)` method if you want to destroy the player and remove it from the cache as well.