A write-only transaction in a normal transaction that has only object-mutator method invokations, and no object-accessor invocations. Since it has no read-set, a write-only transaction never needs to abort due to another transaction's commit. 

The main reason to group mutator updates into a write-transaction is _commit atomicity_: Either all of mutator updates are visible to an application or none.

The following illustrates the atomicity concept with a simple transaction example:

        Map<String, Integer> map =
                runtime.getObjectsView()
                        .build()
                        .setStreamName("M")
                        .setType(SMRMap.class)
                        .open();

        // thread 1: update "a" and "b" atomically
        new Thread(() -> {
                runtime.getObjectsView().TXBegin();
                synchronized (map) { map.put("a", 1); }
                synchronized (map) { map.put("b", 1); }
                runtime.getObjectsView().TXEnd();
            }
        ).start();

        // thread 2: read "a", then "b" 
        // this thread will print either both 1's, or both nil's
        new Thread(() -> {
            Integer valA=0, valB=0;
            synchronized (map) {valA = map.get("a");}
            System.out.println("a: " + valB);
            synchronized (map) {valA = map.get("b");}
            System.out.println("b: " + valB);
        }
        ).start();

***
Sometimes developers may group mutator operations into transactions for performance reasons. Consider the following example, which populates a large map with entries in two ways:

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

Running on a single macbook, the first loop takes (roughly) 57 seconds, the second one 5 seconds.

The reason is somewhat subtle. Internally, the Corfu runtime sends updates to the Corfu log to persist. When an application performs a bunch of individual updates, they are persisted one at a time, each in a separate log entry. In a transaction, the runtime waits until the transaction end and persists one (large) log entry for the entire transaction. Writing one large entry takes much less time than many small ones.

This sort of batching must be done with care, to avoid causing false-sharing and inflicting aborts. For a discussion of concurrency and commit/abort topics, see [Concurrency and Commit-Abort Topics](Concurrency and Commit-Abort Topics).

***
Let us consider a slightly different example:

        List<Map<String, Integer>> maparray = new ArrayList<Map<String, Integer>>(100);
        for (int m = 0; m < 100; m++) {
            maparray.add(m,
                    runtime.getObjectsView()
                            .build()
                            .setStreamName("C" + m)
                            .setType(SMRMap.class)
                            .open()
            );
        }

        startt = System.currentTimeMillis();
        for (int i = 0; i < 1000; i++) {
            runtime.getObjectsView().TXBegin();
            if (i < 10 || (i%10)==0) System.out.println("put " + i);
            for (int j = 0; j < 100; j++)
                // if (i < 10 || (i % 1000)==0) System.out.println("put " + i);
                maparray.get(j).put("k2"+(i*100+j), i);
            runtime.getObjectsView().TXEnd();
        }
        endt = System.currentTimeMillis();
        System.out.println("time to populate map-array in batches (secs): " + (endt-startt)/1000);

This program also populates map entries in transaction batches. Can you guess the performance here? Running again on a single mac-book, it takes (roughly) 59 seconds. The reason is that in this program, transactions group updates to distinct streams. Each stream needs to persist the transaction independently. So the result is the same as performing individual updates, one by one. 

Presently, there is no way for Corfu to dedup entries from different streams. Streams are autonomous: Each one may be stored on different (nodes), and even for streams stored on the same node, each stream may be read and queried separately. A stream may also be garbage collected independently from other streams, and therefore, separate copies must be kept for each one.