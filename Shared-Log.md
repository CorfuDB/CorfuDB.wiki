# Shared Log

The core of CorfuDB is a shared distributed logging store. The log drives persistence, consistency, high availability, transactional guarantees, and efficiency. Application developers with the CorfuDB platform are alleviated all of these concerns. 

* A shared log drives persistence: Every update to a data structure in stored durably in the log. 

* It drives consistency: An object's state is a re-ification of a sequence of logged updates. 

* It provides fault tolerance and high availability: Hot or cold replicas may be driven by "playing" logged updates from the log.

* Transactions: A library of optimistic transaction derive conflict resolution using the log as a source of common ordering.

* High-throughput: Using a novel technology which separates control from IO, the log scales updates to hundreds of thousands of updates per second, and supports essentially unlimited read throughput. 

----
![shared-objects illustration](https://github.com/CorfuDB/CorfuDB/blob/master/resources/corfudb-illustrations/corfudb-illustrations.003.png)
----
