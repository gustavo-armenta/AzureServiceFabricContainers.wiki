* Apple has 75,000+ nodes running Cassandra in 2015
* Data replication in same datacenter takes 150ms
* Data replication from US to Asia takes 750ms
* Don't store large files. Cassandra has a 2GB limit per row. In reality, you should test and probably work with 100MB chunk size files.
