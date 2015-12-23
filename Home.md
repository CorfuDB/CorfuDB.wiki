### Corfu is  a technology for driving distributed data and control platforms with ACID guarantees at scale. 

> Conventional wisdom has it, that the only way to scale data-services is by partitioning the data and by that give up global consistency and multi-object atomicity. What would you do if given an infrastructure that breaks the seeming trade-off between consistency and scale ?

The following visual depicts a convenient and familiar view of a software architecture is a program, whose state is maintained in various data-structures and its code manipulates them.  

![developer's view: in-memory data structures and program-logic to manipulate them]( https://github.com/CorfuDB/CorfuDB/blob/master/resources/corfudb-illustrations/devview.png )

Today the state may be very large and require manipulation at very high throughput. Today's software state is large and needs to scale out across large clusters. Distributed software developers are faced with a plethora of tools for managing a variety of ingredients: data-placement; location; ownership and fail-over; snapshot; checkpoint; multi-object functionality; caching; etc., etc.

![today's complicated reality of software tools for distributed software development]( https://github.com/CorfuDB/CorfuDB/blob/master/resources/corfudb-illustrations/today.png )

At their core, all of these tools need a **log**, in order to order and persist a history of updates to state. They need tools for querying and modifying the state efficiently and conveniently. 

The idea behind Corfu is to simplify distributed software development via in-memory distributed data-structures backed by a shared log.

![simple development using in-memory distributed data-structures backed by a shared log]( https://github.com/CorfuDB/CorfuDB/blob/master/resources/corfudb-illustrations/simpledev.png)

Everything in Corfu starts with a powerful, distributed shared log: 

![the Corfu log does all the heavy lifting for distributed software development]( https://github.com/CorfuDB/CorfuDB/blob/master/resources/corfudb-illustrations/commonlog.png)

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