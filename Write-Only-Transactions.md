A write-only transaction in a normal transaction that has only object-mutator method invokations, and no object-accessor invocations. Since it has no read-set, a write-only transaction never needs to abort due to another transaction's commit. 

The main reason to group mutator updates into a write-transaction is _commit atomicity_: Either all of mutator updates are visible to an application or none.

Sometimes developers may group mutator operations into transactions for performance reasons. This must be done with care. Consider the following example, which populates a large map with entries in two ways:

            Map<String,Integer> map = runtime.getObjectsView()
                .build()
                .setStreamName("Benchmap")
                .setType(SMRMap.class)
                .open();

        // populate map: sequentially
        long startt = System.currentTimeMillis();
        for (int i = 0; i < 100000; i++) {
                map.put("k1"+i, i);
        }
        long endt = System.currentTimeMillis();
        System.out.println("time to populate map sequentially (secs): " + (endt-startt)/1000);

        // populate map: in batched transactions
        startt = System.currentTimeMillis();
        for (int i = 0; i < 100; i++) {
            runtime.getObjectsView().TXBegin();
            for (int j = 0; j < 1000; j++)
                map.put("k2"+(i*1000+j), i);
            runtime.getObjectsView().TXEnd();
        }
        endt = System.currentTimeMillis();
        System.out.println("time to populate map in batches (secs): " + (endt-startt)/1000);

Running on a single macbook, the first loop takes 47 seconds, the second 14.

The reason is somewhat subtle. Internally, the Corfu runtime sends updates to the Corfu log to persist. When an application performs a bunch of individual updates, they are persisted one at a time, each in a separate log entry. In a transaction, the runtime waits until the transaction end and persists one (large) log entry for the entire transaction. Writing one large entry takes much less time than many small ones.

It is important to understand that grouping operations into transactions has downsides as well. A transaction block such as the one above conflicts with any concurrent transaction reading the same entries, and would cause it to abort and retry. Application developers should carefully choose the right size for transactions: Not too small, to induce good batching, not too large, to enable good concurrency.  