### Corfu is  a technology for driving distributed data and control platforms with ACID guarantees at scale. 

> Conventional wisdom has it, that the only way to scale data-services is by partitioning the data and by that give up global consistency and multi-object atomicity. What would you do if given an infrastructure that breaks the seeming trade-off between consistency and scale ?



Everything in Corfu starts with a commit-log, hence the log picture in our logo: 

* The sequential nature of a commit log drives sequential IO for best performance. 
* The log is a source of persistence which stores an entire history of data-object versions. 
* The log itself is replicated for fault tolerance. 
* The log provides a coherent view of data across distributed in-memory processes for scale-out.
* It facilitates fail-over with a stand-by copy and provides high availability.
* It allows a distributed service to dynamically grow and shrink and provides elasticity.

The Corfu log is based on a novel Paxos variant which separates control from IO and enables driving millions of transactions per second across a wide cluster. For technical details, see out published papers.

In this wiki:

* [[How replication is implemented inside Corfu|Replication]]
* [[How Netty RPCs are implemented inside Corfu|AsyncIO]]
* [[How transactions are implemented inside Corfu|Transactions]]
* [[How Corfu manages its configuration with dynamic changes|Layouts]]

Further reading:

* [[White Papers]]