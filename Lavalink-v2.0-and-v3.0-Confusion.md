As of the 8th June 2018, the latest *stable* version of Lavalink (not LavaClient) is v2.1, and the latest unfinished version is v3, however due to v3 not being public yet, certain builds of Lavalink v3 are missing features from other builds which also share the same v3 version.

LavaClient supports v2 and v3 entirely, however earlier versions of Lavalink v3 are missing the [change that adds a major version header to Lavalink](https://github.com/Frederikam/Lavalink/pull/111). This change was merged on June 5th 2018, so if your v3 build is older than that, LavaClient will **treat it as if it runs Lavalink v2** because it does not report its version.

If one of your nodes does not send a `Lavalink-Major-Version` header with the value of `3` back to LavaClient during the initial handshake/connection, LavaClient will automatically assume it runs v2. This is a problem because the loading of tracks has a different structure in v2 and v3, so if the version is different from what it actually is, LavaClient will be unable to load tracks until you re-open the connection running the correct version.

## About LavaClient Releases

A general thing to take note is that LavaClient is built for the very latest versions of Lavalink v3, however it maintains backwards compatibility with v2.x without having to change any code at all in most cases. Due to this, some newer features of LavaClient, such as the `LoadType` and most of the methods in the `AudioWrapper` class either return default or unknown values simply because earlier versions of v3/v2 do not expose the information.

For example, [the change that added load types to v3](https://github.com/Frederikam/Lavalink/pull/116) was merged on June 19th 2018, so LavaClient will return `LoadType.UNKNOWN` instead of an actual `LoadType` when fetching the type of response.