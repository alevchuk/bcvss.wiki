## Physical vs Logical storage

In a production deployment the logical available storage will be smaller than the physical purchased storage because of reliability and data integrity requirements.

Most likely it's going to be Physical = 9x Logical:
* 3x for hadoop block-level replication on HBase active cluster
* 3x for hadoop block-level replication on HBase standby cluster, a replica in a different geographical region. A standby cluster is for disaster recovery, business continuity, upgrades, and other maintenance operations
* 3x for hadoop block-level replication on a static file (hfile snapshots + hlogs) backup storage cluster