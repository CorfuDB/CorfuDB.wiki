The infrastructure part of CorfuDB drives persistent logging and ordering. It does not understand transactions or distributed programs, it simply implements individual write-once stores which persist data efficiently. A striped log is built over a collection of these write-once stores by the client-side runtime. The runtime takes care of replication, unless individual components are already built atop a fault tolerant technolgy. 

Another component of the infrastructure is a sequencer which serves token requests.

Finally, there is a configuration master which stores information about all existing components and orchestrates configuration changes.

The client-runtime builds layers of service that interact with the infrastrucutre. 

* The base layer is a raw log view. 

* On top of it there is an abstract logging and streaming layer. 

* The next layer implements log-driven state-machine-replication.

* Above this is a library that drives transactions using SMR. The API is very simple. A program first calls `begin_tx`. It then invokes a block of normal operations on CorfuDB objects, which may include both reading and updates. However, the effects of updates within a transaction are visible only to the process running the transaction, and not outside, until commit time. At the end of the block, a program calls `end_tx`. This resolves the transaction, and if it does not conflict with any previous committed transaction, exposes the updates made by the transaction.

* finally, at the top is a collection of ready-made replicated data-structures driven by transactions. It also provides template modules that assist in building new ones

Everything is packaged in the `org.corfudb` Java package, see [[org.corfudb]] .