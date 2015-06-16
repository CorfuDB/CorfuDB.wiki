# Overview

----
![shared-objects illustration](https://github.com/CorfuDB/CorfuDB/blob/master/resources/corfudb-illustrations/corfudb-illustrations.001.png)
----

CorfuDB is a data platform which drives transactional distributed programming at scale. 

A CorfuDB application developer links with the client-side library and can immediately attain the power of durable, resilient, scale-out distributed data-structures. Under the hood, CorfuDB data structures are durable via logging. They are fault tolerant and highly-available through replication. They provide highly throughput operations on both single and multiple objects through a novel distributed transactions engine. 


### Using existing data structures

A simple example program for using existing data structures can be found under CorfuDB-helloworld.

Most developers will work with existing data structures under `org.corfudb.runtime.collections`. You first need to instantiate a CorfuDB runtime:

        /* To interact with a CorfuDB instance, we first need a runtime to interact with.
         * We can get an instance of CorfuDBRuntime by using the factory.
         */
        CorfuDBRuntime cdr = cdbFactory.getRuntime();

        /* The basic unit of CorfuDB is called an instance. It encapsulates the logging units,
         * configuration master and sequencer. It provides the primary method of interacting with
         * CorfuDB.
         *
         * To get an instance, call the .getLocalInstance() method on CorfuDBRuntime.
         */

        ICorfuDBInstance instance = cdr.getLocalInstance();

Because a distributed object resides in the CorfuDB log, the program needs to get a handle to synchronize with the object using `openObject()`. If the object has not been created already, this call initializes the object, and otherwise, it synchronizes with it. Distributed object are accessed through normal class methods. Here is an example taken from CorfuDB-helloworld of programming with a distributed map.

        /* CorfuDB provides a collection of objects to work with so you don't have to implement your own.
         * For example, here is a simple map which implements the java.util.Map interface.
         */
        CDBSimpleMap<Integer, Integer> map =
            (CDBSimpleMap<Integer, Integer>)
                cdr.getLocalInstance().openObject(UUID.randomUUID(), CDBSimpleMap.class);
        map.put(10, 100);

Note that, any program in the system can now access this map. Therefore, performing this may or may not return 100, depending on whether other `put()`s happened meanwhile:

        map.get(10);

The package `org.corfudb.runtime.collections` contains many useful objects like B-trees, skip-lists, hash-maps and others.

### Advanced use: custom-made data structures

Advanced users may develop their own custom-made distributed data-structures. A distributed data structures needs to implement `ICorfuDBObject<K>`, where `K` is the basic (non-distributed) object type. They need to transform their methods to use one of three _helper_ functions:

* `accessorHelper(lambda)`: for methods that only read the object state
* `mutatorHelper(lambda)`: for methods that only modify the object state
* `mutatorAccessorHelper(lambda)`: for methods that first read the object state and then modify it.

The simple example below here implements a distributed counter. It is taken from `org.corfudb.collections.CDBCounter`:

    /* implement a simple distributed counter */
    public class CDBCounter implements ICorfuDBObject<AtomicInteger> {

      /* this method reads the counter. 
       * it uses accessorHelper to synchronize with the log 
       */
      public Integer get()
      {
        return accessorHelper((i,o)-> i.get());
      }

      /* this method modifies the counter. 
       * it uses mutatorHelper to append a modification intention to the log.
       */
      public void reset() {
        mutatorHelper((i,o)-> i.set(0));
      }

      /* this method reads the counter and modifies it. 
       * it uses mutatorAccessorHelper to defer execution of the lambda. This helper appends an update record to the log, synchronizes with the log,
       * and then applies the modification.
       */ 
      public Integer increment()
      {
        return mutatorAccessorHelper((i,o)-> i.getAndIncrement());
      }
    }
