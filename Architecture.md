#### ![Miru](https://github.com/jivesoftware/miru/wiki/images/miru-logo.png)

#### Services
![architecture](https://github.com/jivesoftware/miru/wiki/images/arch.png)

* miru-wal

  The system of record for ingressed activities. The WAL stores activity per tenant partition in time ascending order. The typical backing implementation is HBase.
 
* miru-manage

  The system of record for cluster layout, replica sets, and topology (replication status). Backing implementations include HBase as well as [Amza](https://github.com/jivesoftware/amza).

* miru-writer

  The point of ingress for clients. The writer is responsible for recording activities in the WAL and attempting delivery to the reader.

* miru-reader

  The point of egress for clients. The reader maintains up-to-date indexes for any replica sets it has been assigned, and serves queries on behalf of any tenant for which it holds a replica.

### Ingress: Step by step
![architecture](https://github.com/jivesoftware/miru/wiki/images/arch-ingress.png)

1. The client delivers a batch of activity for a specific tenant to *miru-writer* in a single HTTP request.
2. The cursor (active partition) for the ingress tenant is retrieved from *miru-manage* by *miru-writer*.
  * This cursor is cached for a short period.
  * When any *miru-writer* detects that a partition needs to roll over (due to capacity or age), it advances its cursor to a new partition.
  * The *miru-writer* which performs the partition rollover elects an initial replica set and notifies *miru-manage*.
  * Any sibling *miru-writers* detect and align themselves to the new partition after the short cache period has elapsed.
3. The batch of activity is partitioned according to the cursor and written to *miru-wal*, where it is time-ordered within each tenant partition.
4. An attempt is made to deliver the partitioned activity to the *miru-readers* in the replica set. Failure during this leg is considered acceptable since *miru-readers* can repair from the WAL (see below).

### Query: Step by step
![architecture](https://github.com/jivesoftware/miru/wiki/images/arch-query.png)

1. A client queries *miru-reader* for a specific tenant using a query plugin (see [Plugins](/jivesoftware/miru/wiki/Plugins)).
2. A plugin receiver in *miru-reader* constructs a "solvable" and delegates to the internal query service.
3. The tenant topology is fetched from *miru-manage* in order to route the query. Topology includes online/health status in order to select the ideal route (best replicas) through the topology. The topology is cached locally and fetched in bulk by a background task.
4. With an ideal route selected, the primary *miru-reader* delivers the "solvable" to itself and/or to other *miru-readers* in the topology. Using [95th percentile failover](http://cacm.acm.org/magazines/2013/2/160173-the-tail-at-scale/abstract), the primary *miru-reader* collects the results and merges them incrementally for each subsequent tenant partition until the query is deemed "solved" and a response is delivered to the client.

### Manage: Step by step
![architecture](https://github.com/jivesoftware/miru/wiki/images/arch-manage.png)


1. bla

### Pull Repair: Step by step
![architecture](https://github.com/jivesoftware/miru/wiki/images/arch-pull-repair.png)


1. An activity or read/unread event is delivered to *miru-writer* by the client. In the background, *miru-writer* polls *miru-manage* at a configurable interval for the list of *miru-readers* (the replica set) that are responsible for each tenant's active partition.
2. Events are written by *miru-writer* to *miru-wal* (HBase). This constitutes successful delivery (as reported to the client).
3. A best-effort attempt is made by *miru-writer* to deliver the events to the responsible *miru-readers*. If for any reason the events cannot be sent, *miru-writer* simply gives up. The failed events will be processed when the responsible *miru-readers* make their next pull request for the partition (see next step).
4. Each *miru-reader* polls *miru-manage* for the list of tenant partitions it needs to serve, and automatically adjusts what its serves accordingly. Each *miru-reader* additionally pulls from the activity WAL for active partitions, applying any changes that may have been missed during *miru-writer's* best-effort push.



```
Push (Latency) -> backed up by <- Pull (Fault tolerance)
```

Now that we have a clear understanding of how "Push backed up by Pull" works, let’s look at how it addresses failure cases.

1. HBase region is down
  * Client cannot send new activities
  * Client cannot add activities to the WAL
  * Client can only route queries to last known (cached) partition topology
2. One or more services are down, in a full GC, or unable to keep up with ingress
  * Client cannot forward events to downed services; however, downed, garbage collecting, or drowning services will catch up from the activity WAL

#### How does Miru manage thousands of tenants and hundreds of thousands of partitions?

Currently, HBase is used as the system of record for all activities across all tenants and their partitions. These activities are write-time partitioned and stored in activity timestamp order. Miru maintains a separate record (in HBase or an alternative durable, HA store) which maps tenant ID and time-ordered partition ID to a list of hosts (its replica set).

#### How does Miru achieve scalability and high availability?

Miru indexes are both partitioned and replicated. Partitioning the index based on time lets us spread large customers across multiple nodes. High availability is solved by replicating partitions across nodes.

Several tables (HBase or alternative) are maintained by Miru to track partitions and replication, including:

1. Hosts: A list of the hosts that should be online to server partitions
2. Replication: A mapping of tenant-partition tuples to a list of hosts
3. Topology: A mapping of tenant-partition-host tuples to their replication status (offline, rebuilding, online)

Since we want activities and read tracking to appear in active users inboxes as soon as possible we rely on a push model backed up by a pull model. The following diagram shows how push and pull mechanisms work together to give us low latency ingress with fault tolerance. 

