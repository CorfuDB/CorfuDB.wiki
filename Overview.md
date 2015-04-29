# Overview

----
![shared-objects illustration](https://github.com/CorfuDB/CorfuDB/blob/master/resources/corfudb-illustrations/corfudb-illustrations.001.png)
----

CorfuDB is a data platform which drives transactional distributed programming at scale. A CorfuDB application developer links with the client-side library and can immediately attain the power of durable, resilient, scale-out distributed data-structures.

To an application developer, CorfuDB data structures look like normal programming objects, like Java Collections or C++ STL classes. A set of pre-defined data structures like a B+ tree and others are already implemented. Advanced users may define custom-made data-structures by utilizing two simple CorfuDB APIs: `update_helper` and `read_helper`.

Under the hood, CorfuDB data structures are durable via logging. They are fault tolerant and highly-available through replication. They provide highly throughput operations on both single and multiple objects through a novel distributed transactions engine. 
