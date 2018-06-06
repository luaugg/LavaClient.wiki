## Initializing a WebSocket

LavaClient allows users to "initialize" or "set-up" a raw `WebSocket` instance before a connection is made with it, allowing socket listeners, timeouts, extra headers, etc. to be added. This was made to allow extra debugging or raw listening.

The `SocketInitializer` class is a "functional interface", meaning it only has one method you can override, and you can replace bulky instantiation with much cleaner lambda syntax. The method to override inside it looks like:

```java
@Nonnull WebSocket initialize(WebSocket socket);
```

This means that when specifying an initializer, you take an already-provided `WebSocket` instance and return a **not-null** WebSocket instance, possibly modified. LavaClient then uses that instance to open a connection automatically, meaning it is possible to cause some severe connection glitches if you so desired.

To actually add the `SocketInitializer`, you have to specify it in a `AudioNodeEntryBuilder`, specifically with the method `setSocketInitializer`. So, if I was making a normal `AudioNodeEntry` with a `SocketInitializer` allowing me to print out any text message sent from the node to the client, I could do this for example:

```java
LavaClient client = new LavaClientBuilder(true)
        .setShardCount(1)
        .setUserId(some_user_id)
        .build();
client.addEntry(new AudioNodeEntryBuilder(client)
        .setAddress("localhost")
        .setSocketInitializer(socket -> {
            WebSocketAdapter adapter = new WebSocketAdapter() {
                @Override
                public void onTextMessage(WebSocket websocket, String text) throws Exception {
                   System.out.println(text);
                }
            };
            return socket.addListener(adapter);
        })
        .build());
```

This is just a very basic example, but anything you can do to modify a `WebSocket` instance can be done in that block of code. Additionally, even when the `WebSocket` is recreated, it maintains its set properties, meaning this example where I created an adapter inside the block of code is fine since it only gets run once, and the socket maintains any set properties (in this case adding a listener).