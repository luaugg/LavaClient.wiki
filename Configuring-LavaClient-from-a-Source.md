LavaClient has to be configured in order to work properly, and while it does hold default placeholder values, some things (such as the addresses of nodes) must be set manually by the user. The typical way to do this is to just use a `LavaClientBuilder` normally, which you can do like so:

```java
LavaClient client = new LavaClientBuilder()
        .setUserId(user_id_of_bot)
        .setShardCount(number_of_bot_shards)
        .build();
AudioNodeEntry entry = new AudioNodeEntryBuilder()
        .setAddress("localhost")
        .build();
client.addEntry(entry);
```

Now, while this is a safe, fast approach, it can get pretty messy real quick. So as of `v2.4.2`, you can now initially setup a `LavaClientBuilder` based on a configuration format specified by a `File`, an `URL`, `String` content or `byte[]` content. Many fields are still optional, and the ones that **are optional** are marked with a question mark (`?`) in a comment.

Nested maps below (such as the `global` one) that are marked with a question mark, yet have **not-null** fields (like `userId`) mean that you can either ignore the entire map or specify it as well as every not-null field.

The `nodes` map relies on the `global` map, so to add nodes via a configuration source you must have a `global` map setup as well.

```yml
global: # ?
  expireWriteMs: 900000 # ?
  expireAccessMs: 1200000 # ?
  restPort: 2333 # ?
  wsPort: 80 # ?
  shardCount: 1
  userId: some_id
  password: youshallnotpass # ?
  baseInterval: 0 # ?
  maxInterval: 15 # ?

nodes: # ?
  - node1: # ?
    serverAddress: localhost
    password: youshallnotpass # ?
    restPort: 2333 # ?
    wsPort: 80 # ?
    baseInterval: 0 # ?
    maxInterval # ?
```

> Note: Since entries cannot be edited after creation (without casting to the internal `AudioNodeEntryImpl` class), it's better to add `AudioNode`s programmatically if you need to take advantage of `SocketInitializer`s or `SocketHandler`s.

Another important thing to take from this is that even if you initialize a `LavaClientBuilder` with a `File`, `URL`, `String` or `byte[]`, you can still set things programmatically afterwards. The only exception to this rule as of July 2nd 2018 (`v2.4.2`) is with `AudioNodeEntry`s, which must be created either entirely, individually, from code or from a configuration source.

Initializing the `LavaClientBuilder` can be done by passing a valid configuration source as a parameter to a suitable constructor. A `ConfigurationFormatException` will be thrown if an error occurs while attempting to load a configuration.

