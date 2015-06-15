# Overview

----
![shared-objects illustration](https://github.com/CorfuDB/CorfuDB/blob/master/resources/corfudb-illustrations/corfudb-illustrations.001.png)
----

CorfuDB is a data platform which drives transactional distributed programming at scale. 

A CorfuDB application developer links with the client-side library and can immediately attain the power of durable, resilient, scale-out distributed data-structures.

### Using existing data structures

A simple example program for using existing data structures can be found under CorfuDB-helloworld.

Most developers will work with existing data structures under 'org.corfudb.runtime.collections'. You first needs to instantiate a CorfuDB runtime:

        /* To interact with a CorfuDB instance, we first need a runtime to interact with.
         * We can get an instance of CorfuDBRuntime by using the factory.
         */
        report("Creating CorfuDBRuntime...");
        CorfuDBRuntime cdr = cdbFactory.getRuntime();

        /* The basic unit of CorfuDB is called an instance. It encapsulates the logging units,
         * configuration master and sequencer. It provides the primary method of interacting with
          * CorfuDB.
          *
          * To get an instance, call the .getLocalInstance() method on CorfuDBRuntime.
         */

        ICorfuDBInstance instance = cdr.getLocalInstance();

Distributed objects are backed-up by the CorfuDB log. Because the object itself resides in the log, the program gets a handle to synchronize with the object using 'openObject()'. If the object has not been created already, this call initializes the object, and otherwise, it synchronizes with it. Distributed object are accessed through normal class methods. Here is an example taken from CorfuDB-helloworld of programming with a distributed map.

        /* CorfuDB provides a collection of objects to work with so you don't have to implement your own.
         * For example, here is a simple map which implements the java.util.Map interface.
         */
        CDBSimpleMap<Integer, Integer> map =
            (CDBSimpleMap<Integer, Integer>)
                cdr.getLocalInstance().openObject(UUID.randomUUID(), CDBSimpleMap.class);
        map.put(10, 100);

Note that, any program in the system can now access this map. Therefore, performing this may or may not return 100:

        map.get(10);




To an application developer, CorfuDB data structures look like normal programming objects, like Java Collections or C++ STL classes. A set of pre-defined data structures like a B+ tree and others are already implemented. Advanced users may define custom-made data-structures by utilizing two simple CorfuDB APIs: `update_helper` and `read_helper`.

Under the hood, CorfuDB data structures are durable via logging. They are fault tolerant and highly-available through replication. They provide highly throughput operations on both single and multiple objects through a novel distributed transactions engine. 
