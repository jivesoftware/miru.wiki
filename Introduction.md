#### ![Miru](https://github.com/jivesoftware/miru/wiki/images/miru-logo.png) Why we built it

First of all, there are multiple well known open source projects which provide sharding and replication on top of Lucene. Jive has or is using SenseiDB, Solar, Katta, and ElasticSearch. They work, but the problem is that none of them fit our needs as well as we might like. For example, cramming multi-tenancy into them by using a "tenant ID" field as a filter in every search has inherent performance implications. Our tenants range in size from from tens to hundreds of thousands of users, and by sharing the same indexes we find ourselves in the situation where searching the smallest tenant is just as expensive as searching the largest tenant. Moreover, including a tenant field forces every search to traverse to the end of each field index because the tenant always constitutes the longest index.

Open source search solutions lack the concept of tenancy. This shortcoming adds to latency because a query is only complete when the last item in the shortest inverted index has been found in the longest inverted index.

![forced-to-end-of-posting-list](https://github.com/jivesoftware/miru/wiki/images/forced-to-end-of-posting-list.png)

Here is a short-list of some additional features that existing technologies do not support that Miru provides:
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