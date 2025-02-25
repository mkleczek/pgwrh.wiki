Why not Citus - great question!

# Choice of sharding keys
Citus allows specifying a single distribution column. Pgwrh gives flexibility: you design a partitioning scheme and pgwrh will distribute leaves (ie. partitions with data) of the partitioning tree among replicas.

Assignment of shards to replicas is based on any expression that you provide. That gives flexibility in how data should be distributed among replicas.

# Redundancy, load balancing
Pgwrh allows you to specify the level of redundancy for your shards. There is no need to configure any HA for replicas as shards are going to be maintained on the requested number of replicas.

Queries for data in a particular shard are load balanced among replicas hosting this shard.

Cluster topology is taken into account when assigning shards to replicas: each replica is assigned an availability zone and pgwrh makes sure copies are distributed among all availability zones.

There is no mandatory proxy layer between clients and replicas - applications query replicas directly (spreading load among all of them).

At the same time it is possible to define non-hosting "replicas" that do not replicate any data. This actually means that you can separate compute and storage layers and scale them independently (eg. make your non-hosting replicas stateless k8s pods while replicas that host data stateful). To make it even more performant your compute replicas can be configured to replicate (ie. cache) some smaller but frequently used data (eg. lookup tables). The storage layer in this architecture is actually smart storage - it not only provides basic read/write data functionality but is capable of filtering and aggregation (postgres_fdw can push down filtering and aggregation expressions)

# Memory hierarchy/storage tiering
Thanks to the flexibility in how data is sharded by pgwrh it is possible to implement memory hierarchy/storage tiering: hot data can be distributed among more replicas providing better latency when querying it while cold (less frequently used) data among fewer replicas. That's transparent to clients.

# HA
Setting up HA with Citus is complex: both coordinator and workers require configuration of streaming replication and failover. You can automate it using Patroni but that is yet another piece in the architecture that by itself is complex.

Because Citus HA is based on streaming replication and failover there is a noticeable downtime during failover events (and it affects both controller and all workers)

With pgwrh unavailability of a replica is transparently handled and invisible to clients thanks to how postgres_fdw works (actually how libpq handles connection issues and retries).

# pgwrh is pure SQL/PgSQL
Citus re-implements parts of PostgreSQL to implement sharding. That causes lags in support for new PostgreSQL versions. Pgwrh is based on built-in PostgreSQL partitioning, postgres_fdw and logical replication and grows with it - for example improvements in PostgreSQL partition pruning will improve pgwrh.
