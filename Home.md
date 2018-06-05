## Welcome

Welcome to the LavaClient Wiki! You've probably already read the introduction, but if not [here it is](https://github.com/SamOphis/LavaClient). This Wiki is designed to build upon pre-established basic knowledge of LavaClient, allowing you to take full advantage of all the new features I don't already introduce. As a result, **a requirement before reading many pages here is some experience with LavaClient**, whether that be on your own or through reading documentation/guides.

## Confusion with Lavalink v2 and v3

Lavalink v3.0 is the latest major version of Lavalink, and it hasn't fully been finalized yet. The default server .jar provided on its GitHub Page is running v2.0, which LavaClient automatically supports. As of LavaClient v1.2, the client will treat nodes as if they're running Lavalink v3.0 if a `Lavalink-Major-Version` response header is found and its value is equal to `3`, [as specified in the merged pull request #111](https://github.com/Frederikam/Lavalink/pull/111).

However, since the header change is such a new change it's understood that almost every version of Lavalink (v3 or not) won't report their version. Due to this, LavaClient uses the **now-deprecated** (to be removed in v2) features established in v1.1 **as a fallback** allowing users to manually specify how LavaClient should treat nodes. So, if the header isn't found or doesn't have the right value, LavaClient then checks to see if the user specified the node as running Lavalink v3. If both checks are false, LavaClient treats the node in question as running Lavalink v2.0.

Due to this almost-entirely-automated behavior, LavaClient v1.2 should be a drop-in replacement for any previous v1.x version (as semantic versioning requires). This way, even if running a mixture of v2/v3 nodes, LavaClient will still run perfectly fine when communicating with any of the nodes. 