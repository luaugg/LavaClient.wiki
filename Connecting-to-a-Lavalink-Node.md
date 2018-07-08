LavaClient is a pretty easy library to use. It's documented, has guides, etc. however one big concern is that it's abstract. This means that there is no built-in support for [JDA](https://github.com/DV8FromTheWorld/JDA), [Discord4J](https://github.com/austinv11/Discord4J] or any other Java Discord API Library.

For JDA, you can use the [LavaClient-JDA](https://github.com/SamOphis/LavaClient-JDA) project which takes away the pain of implementing LavaClient yourself with JDA. However, for people who don't use JDA, or JDA users who don't want to use that project, there are a couple things you *must* do to use LavaClient safely:

* Firstly, you need to implement proper Gateway Rate Limiting (1 identify per account, per 5 seconds + 120 events per shard per 60 seconds).
* Secondly, you need a way to send an OP 4 Voice State Update event to the shard (basically a way to join a Voice Channel).
* Thirdly, you need to be able to receive events from Discord reliably so that you can combine the information and connect LavaClient to your nodes. The important thing here is that Discord sometimes will not send certain events, mainly because of previous events (if it's already sent it closely before), or because of its structure (events can be sent more than once, only once or never at all). In almost all cases Discord behaves correctly, however.

LavaClient helps a tiny bit with this by providing the `EventWaiter` class to connect once it has the correct state. Additionally, each `LavaPlayer` instance for a provided Guild will store the last Session ID, Voice Token and Endpoint it used to connect (the three things needed to connect.)

These three variables come from the `VOICE_STATE_UPDATE` and the `VOICE_SERVER_UPDATE` events. Another thing to note is that in cases where Discord has already sent a `VOICE_SERVER_UPDATE` to you earlier on (think over the span of a minute or two, maybe more, might be dependent on your connection to Discord too or the Guild itself), it won't send it again for a short while. Consequently, a new Voice Token and Server Endpoint won't be provided, so LavaClient automatically stores the Session ID, Voice Token and Server Endpoint it last used to connect the `LavaPlayer` instance to an `AudioNode`, which you can retrieve again via the getters (i.e `LavaPlayer#getSessionId`). If Discord doesn't send a `VOICE_SERVER_UPDATE`, you can assume no change in the Voice Token or Server Endpoint.

# Connecting
 * ## Using the EventWaiter class
    You can build an `EventWaiter` using the static method `EventWaiter.from`, which, among other overloads, accepts `@Nonnull LavaClient` instance, a `@Nonnull AudioNode` and a `@Nonnegative long` (Guild ID). It has two (useful) methods: `setServerAndTryConnect(String token, String endpoint)` as well as `setSessionIdAndTryConnect(String session_id)`, which
don't block or start new threads. They just rely on their own state (if all three required fields are set) before attempting to connect.

  * ## Connecting via the LavaPlayer class itself
    If an `EventWaiter` doesn't work, you can always simply create a new player via the method `LavaClient#newPlayer`. This method will return a cached player or a new one if it doesn't exist, which you can then connect yourself so long as you provide a `sessionId`, a `token` and an `endpoint` to the `LavaPlayer#connect` method. If all checks pass, the three variables you use will be saved for that player, meaning you can then access the same variables again via the getters in the same class for re-connecting.
