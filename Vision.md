![](https://github.com/CorfuDB/CorfuDB/blob/master/resources/corfudb-illustrations/today.png)

Corfu is a distributed platform designed around the abstraction of a shared log. Corfu objects are in-memory, highly available data structures providing
linearizable read/write operations and strictly serializable transactions. CorfuDB is based on peer-reviewed research; See [[White Papers]]. 

Corfu addresses a strong deficiency in today's distributed software arena. Services require to store and manipulate very large state and process data at extremely high throughput, and many services are built to scale-out across large clusters. Unfortunately, distributed software developers are faced with a plethora of tools for managing a variety of ingredients: data-placement; location; ownership and fail-over; consistent snapshot; checkpoint and recovery; multi-object functionality; and distributed caching. At their core, all of these tools need a **log**, in order to order and persist a history of updates to state. They need tools for querying and modifying the state efficiently and conveniently. 

The idea behind Corfu is to simplify distributed software development via in-memory distributed data-structures backed by a shared log.

                 _______________________________
                 |     application   data      |
                 |                             |
                 |  []---[]---[]               |
                 |   \   /     \               |
                 |   [] []     []---[]--[]     |
                 |    \ /                      |
                 |     []                      |
                 -------------------------------
                     |                   ^
              update |                   |
                     |                   | sync
                     v                   |                       log of updates
            ===========================================================>


Everything in Corfu starts with a powerful, distributed shared log: 

* The log is a source of persistence which stores an entire history of data-object versions. 
* The log itself is replicated for fault tolerance. 
* The log provides a coherent view of data across distributed in-memory processes for scale-out.
* It facilitates fail-over with a stand-by copy and provides high availability.
* It allows a distributed service to dynamically grow and shrink and provides elasticity.

Building data software driven by a commit-log is itself a well understood concept, which the database and storage industries employ for decades. The unique aspect of the Corfu log is that the log is distributed and scales across a data center. The Corfu log distributes updates across a cluster using a novel paradigm that separates sequencing from IO. It enables logging over large clusters, pooling together the storage capacities and parallel network bandwidth of the entire cluster. 

                                                                 log of updates
            ===========================================================>
            |    |    |    |    |    |    |    |    |    |    |    |
            |   [_]  [_]  [_]  [_]  [_]  [_]  [_]  [_]  [_]  [_]  [_]
            |                                                    physical logging-units
       [sequencer]

Because the log itself is so powerful that it can accommodate millions of updates per second, it requires new mechanisms for processing the updates. The Corfu runtime selectively streams updates to/from from the high-throughput log and support millions of fine-grained streams over the shared log. The runtime implements advanced data-services atop streams:

  * basic resilient objects backed by a log
  * state-machine-replication of objects with strong linearizability guarantees
  * multi-operations/multi-object serializable transactions
  * automatic rendering of Java objects as log-based Corfu objects, providing high concurrency with minimal conflicts 

                 _______________________________
                 |     application   data      |
                 -------------------------------
                      |                   ^ stream-selected,
        stream-labeled|                   | lazy sync
              update  |                   | 
                      v                   |                       log of updates
            ===========================================================>

