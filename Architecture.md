#### ![Miru](https://github.com/jivesoftware/miru/wiki/images/miru-logo.png) Architecture

TODO insert architecture diagram

Miru Services:
* Miru WAL
    * TODO Description 
* Miru Manage
    * TODO Description (link to Amza)
* Miru Writer
    * TODO Description (link to Amza)
* Miru Reader
    *TODO Description


TODO insert ingress diagram
TODO insert ingress diagram explanation


TODO insert query diagram
TODO insert ingress diagram explanation


How does Miru manage all these tenants and partitions? HBase is used as the source of record for all stream activities for all tenants. These activity streams are pre partitioned by tenant and stored in activity timestamp order. Miru maintains a separate HBase table that maps tenant-id + stream partition-id to a list of hostnames. 

How does Miru system achieve scalability and high availability? Miru indexes are both partitioned and replicated. Partitioning the index based on time allows us to spread large customers across multiple nodes. High availability is solved by replicating partitions across nodes. Several table in HBase are maintained by Miru to track partitions and replications. The first table is the Miru hosts table which simply contains a list of the hosts that should be online to server partitions. The second table stores a mapping of tenant-id to a list of partitions with host locations. The last table maps which which tenant-id may have partitions on which hosts. Since we want activities and read tracking to appear in active users inboxes as soon as possible we rely on a push model backed up by a pull model. The following diagram shows how push and pull work together to give us a low latency ingress with fault tolerance. 


![Miru](https://github.com/jivesoftware/miru/wiki/images/push-pull.png) Architecture


1. An activity, a read or unread event is ready to be sent by the Miru Client. In the background Miru Client polls 2. HBase at a configurable interval for the list of Miru Services that are associated with the active tenants.
3. Miru Client sends events to HBase backed WAL.
4. Miru Client makes a best effort attempt to send events to applicable Miru Services. If for any reason the event fails to be sent the client simply gives up. The failed event will be process when the applicable Miru Service performs its next pull request.
5. Each Miru Service polls HBase for the list of tenant’s partitions it is responsible for serving and automatically adjust what its actually serving as needed. Each Miru Service also PULLs from the activity WAL for active partitions applying any changes that may have failed to make it during the Miru Clients best effort push.



Now that we have a clear understanding on how ‘Push backed up by Pull’ works, let’s look at how it addresses failure cases.

	Push -> backed up by <- Pull (Fault tolerance)
1. HBase Region is down
  * Miru Client will not be able to send new activities
  * Miru Client will not be able to add activities to the WAL.
  * Miru Client will only be able to route queries to last know (caches) partition topology.
2. One or more of the Miru Services are down, In a full GC, or unable to keep up with ingress
  * Miru client will not be able to forward events to downed services however downed, garbage collecting, or drowning services will be able to catch up from the activity WAL.

