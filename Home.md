### Corfu is  a technology for driving distributed data and control platforms with ACID guarantees at scale. 

> Conventional wisdom has it, that the only way to scale data-services is by partitioning the data and by that give up global consistency and multi-object atomicity. What would you do if given an infrastructure that breaks the seeming trade-off between consistency and scale ?

In [[this wiki|Home]]:

* High-level Concepts: 
  * [[Vision]]
  * [[Replication]]
     * [[Chain Replication]]
     * [[Quorum Replication]]
  * [[Transactions]]
  * [[Configuration Changes]]

* Software Repo Walk-through
  * [[Main Packages]]
  * [[RPC Framework]]
  * [[Corfu Service]]
    * [[LayoutServer]]
  * [[App Runtime]]
    * [[Client Endpoints]]
    * [[Log Algorithms]]
    * [[Streams, Objects, and SMR]]
    * [[Transactions]]
  * [[Collections]]

* Writing a hello-world test
* Writing a hello-world app
		
* Further reading:
  * [[White Papers]]