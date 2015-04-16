#### ![Miru](https://github.com/jivesoftware/miru/wiki/images/miru-logo.png)

TODO insert architecture diagram
![architecture](https://github.com/jivesoftware/miru/wiki/images/arch.png)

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


#### How does Miru manage thousands of tenants and hundreds of thousands of partitions?

Currently, HBase is used as the system of record for all activities across all tenants and their partitions. These activities are write-time partitioned and stored in activity timestamp order. Miru maintains a separate record (in HBase or an alternative durable, HA store) which maps tenant ID and time-ordered partition ID to a list of hosts (its replica set).

#### How does Miru system achieve scalability and high availability?

Miru indexes are both partitioned and replicated. Partitioning the index based on time lets us spread large customers across multiple nodes. High availability is solved by replicating partitions across nodes.

Several tables (HBase or alternative) are maintained by Miru to track partitions and replication, including:

1. Hosts: A list of the hosts that should be online to server partitions
2. Replication: A mapping of tenant-partition tuples to a list of hosts
3. Topology: A mapping of tenant-partition-host tuples to their replication status (offline, rebuilding, online)

Since we want activities and read tracking to appear in active users inboxes as soon as possible we rely on a push model backed up by a pull model. The following diagram shows how push and pull mechanisms work together to give us low latency ingress with fault tolerance. 

![Push-Pull Architecture](https://github.com/jivesoftware/miru/wiki/images/push-pull.png)

1. An activity or read/unread event is ready to be sent by the client.
2. In the background, the client polls HBase at a configurable interval for the list of Miru Services that are associated with the active tenants.
3. The client sends events to the HBase-backed WAL.
4. The client makes a best-effort attempt to send events to the appropriate hosts. If for any reason the event fails to be sent, the client simply gives up. The failed event will be process when the responsible service performs its next pull request.
5. Each service polls HBase for the list of tenant partitions it is responsible to serve, and automatically adjusts what its serves accordingly. Each service additionally pulls from the activity WAL for active partitions, applying any changes that failed to apply during the client's best-effort push.

Now that we have a clear understanding on how "Push backed up by Pull" works, let’s look at how it addresses failure cases.

```
Push -> backed up by <- Pull (Fault tolerance)
```

1. HBase region is down
  * Client cannot send new activities
  * Client cannot add activities to the WAL
  * Client can only route queries to last known (cached) partition topology
2. One or more services are down, in a full GC, or unable to keep up with ingress
  * Client cannot forward events to downed services; however, downed, garbage collecting, or drowning services will catch up from the activity WAL

