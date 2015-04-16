![Miru](https://github.com/jivesoftware/miru/wiki/images/miru-logo.png)
---
#### Why we built it

There are several well known open source projects which provide sharding and replication on top of Lucene. Jive has used or is currently using SenseiDB, Solar, Katta, and ElasticSearch. They work, but none of them are a good fit for multi-tenant datasets. For example, adding multi-tenancy through use of a "tenant ID" field filter in every query has inherent performance implications. Our tenants range in size from from tens to hundreds of thousands of users, and by sharing the same indexes we find ourselves in a situation where searching the smallest tenant incurs the same cost as searching the largest tenant. By including a tenant field we force every search to traverse to the end of each field index, because the tenant always constitutes the longest index.

Put simply, current open source search solutions lack any notion of tenancy. This shortcoming adds to latency because a query is only complete when the last item in the shortest inverted index has been found in the longest inverted index.

![forced-to-end-of-posting-list](https://github.com/jivesoftware/miru/wiki/images/forced-to-end-of-posting-list.png)
---
Here is a short list of features that existing technologies do not support that Miru provides:
* Handle out of order updates (e.g. deletion received before creation) (per-document version order)
* Handle partial document updates
* Isolate tenants and scale them individually
* Expand or contract capacity to support additional or fewer queries per second on a per-tenant basis
* Expand or contract partitions for a given tenant
* Move a specific tenant off of an overloaded node
* Remove a tenant without having to rebuild the entire index
* Merge and split a given tenants partitions to adjust to node size
* Track index traits per tenant
* Support field by field updates
* Support document term frequency per tenant (Miru roadmap)

In the process of digging through Lucene and its index data structures it was immediately apparent how much of Lucene and other Lucene-backed technologies are built around scoring. Scoring makes a lot of sense when you have a large number of items that are intrinsically unordered. However, this is not the case with streams, where documents are always viewed in time-descending order.

If you remove all of the scoring concerns from Lucene you are left with bitsets and the ability to combine them using boolean operations (AND, OR, AND NOT, etc.). To mirror this capability, we found and focused our efforts on a pair of compressed bitmap libraries: [JavaEWAH](https://code.google.com/p/javaewah/) and [Roaring Bitmap](https://github.com/lemire/RoaringBitmap). With these libraries at our disposal, we had the necessary foundation to build a bit collider for inverted indexes. 
---
Here is a list of some of different bitset distinctions we have and the questions they allow us to answer. 

 * Followable Bitsets: Each followable entity gets its own bitset which has the bits on for the activities which contained the followable entity. In search parlance these bitsets are typically called inverted indexes. Using these bitset we can build custom streams by AND a bunch of followable bitsets together. The result bitset when walked backwards gives us the activity ids to build a custom stream.
 * AuthZ Bitsets: These associate a given authz tag with the applicable activities. Combining these bitsets with followable bitsets allows us to do permission checks at query time. This also mean counts are based on permissions as well.
 * Time Range Bitsets: These are created on the fly and the ability to build streams or search within a time range.
 * Unread Bitsets: These are used to track activities a user has not read. This is a huge win. This means we can track what a user has or has not read using very little space. If we had to store the fact that a user had not read 1,000,000 activities in an uncompressed form it costs ~122KB. Since un-reads are further constrained to what is in your inbox it will take a long time to get to 1,000,000 unreads. Even if it cost us ~122KB per user we are well within bounds of reasonable.
 * Inbox Bitsets: This keep track of which activities should be considered when building your inbox. Just like unreads this is per user state and again we win by only having to use a bitset to track what's in a given user's inbox. 

Now we have these distinctions and we know we can take ~10,000 bitset instances and join them in ~50 millis and that the result will be the stream of activities that we care about. This is awesome! Because this is so fast we can solve a problem that plagues most persistent per user subsetting of larger streams. The dreaded question. Do you update each users subset aka inbox at write time or read time? For Miru we can do it a read time. This is accomplished by keeping track of the last displayed activity in the inbox for a given user. By creating a Time Range Bitset from the most recently added to the last seen by a given user and combining it with all the applicable Followable Bitsets, we can catch a users inbox up to date in ~50 mills for each million unseen activities. The result bitset is conveniently in activity order which makes it directly append-able to the user Inbox Bitset and Unread Bitset. This means we do not have to build a system that figures out what to do at write time and what to defer until read time.

---
Now all that was left was to write something that manages partitioning and replication of all these bits sets. That something became Miru. When building Miru we additionally kept the following use cases in mind:

 * The ability to dynamically follow 100,000+ people, places, and/or content (aka followables). A grouping of followable things is called a stream. Streams have a further distinction of being either a “Custom Stream” or an “Inbox.”
 * The ability for each user to have an “Inbox” stream which durably records what has happened to its followable things.
 * The ability to maintain a per user record of what has or has not been read within a given user's “Inbox” stream.
 * The ability to aggregate all activities around a give followable down to one displayable entity.
 * The ability to filter streams by tags, author, type, etc.
 * The ability to count the number of aggregate activities on a followable that have happened since a point in time within a given stream.
 * The ability to only return results which a given user is authorized to see.
 * The ability to perform full-text searches of streams.
 * The ability to generate a waveform from the result set of any query looking back and across dynamic time ranges.