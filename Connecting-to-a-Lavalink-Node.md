As easy as LavaClient is, at the end of the day it is abstract. It has no dependencies on JDA, Discord4J, etc. and so it cannot possibly implement its own rate limiting or Gateway connections. As a result, one of the hardest things to do in LavaClient if you're using it without a library like I do is the initial connection process.

> Note: If you are implementing LavaClient on top of a Discord Library, take advantage of the library's internal rate limiting/shards. It's so much easier than writing your own connection process.

To actually do anything with Lavalink in general, you first **must** send an OP 4 Voice State Update to Discord, with a Guild ID, Channel ID and `self_deaf`/`self_mute` fields. This alone is something you must rate-limit for big bots. Each shard you have can send 120 events in 60 seconds, and sending a voice update counts as an event. If you go over that limit Discord suddenly invalidates your session and tells you to back off a bit, so an example of how to rate limit events properly [can be found here.](https://gist.github.com/SamOphis/766c62d6fb91bac77ea9f2dea0edb330)

Then, once the update is sent, you must wait for a `VOICE_STATE_UPDATE` and `VOICE_SERVER_UPDATE` event from Discord. The problem is that Discord can be... weird, to say the least. Sometimes it may send only one event, sometimes it can send more than one, other times it may not send events at all, ordering is a joke and sometimes (although very rarely), Discord corrupts event/response data or does "undocumented behavior".

Due to the order issue, you also need to check the `user_id` in the `VOICE_STATE_UPDATE` payload to see if it matches that of your bot user.

### The EventWaiter

To help alleviate some of the problems posed, LavaClient has an `EventWaiter` class which uses simple conditional logic so that connection attempts are only made if the required state/information has been filled out. It does this without pausing any threads or relying on order, however something it does rely on is the input it receives.

It has three methods:
* `setSessionIdAndTryConnect`
* `setServerAndTryConnect`
* `tryConnect`

The last one (`tryConnect`) is very dangerous to use. It sends a voice update regardless of current state, meaning information could easily be missing. In all cases, users only need to use the first two.

```java
EventWaiter waiter = EventWaiter.from(client, guild_id); // creates an eventwaiter using the node with the least load
waiter.setSessionIdAndTryConnect(session_id); // set session id from voice_state_update IF USER_ID MATCHES
waiter.setServerAndTryConnect(token, endpoint) // set token and endpoint FROM VOICE SERVER UPDATE

// the waiter will now send a voice update to the node you specified
// if you don't specify one in the `EventWaiter.from` method, it'll use the best available node
```

It's important that when waiting for your events, you keep track of an `EventWaiter` for each Guild your bot streams audio to (create when connect, possibly remove later? up to you, this part isnt necessary). Another thing that you must take from this is that LavaClient **still relies on you sending an OP 4 Voice State Update to Discord first, and relies on you rate limiting.**

You can also specify a callback in the overloads of the static `from` method as of v1.3 which allows you to run follow-up code right after the `EventWaiter` sends a `voiceUpdate` event to Lavalink. This means code used in the callback preserves the right order without blocking threads due to synchronization.