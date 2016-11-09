Corfu transactions provide isolation and atomicity across different JVMs. However, putting code inside Corfu transactions does not imply thread-safety. When relevant, Java synchronization should be applied for thread safety. 

All Corfu collections **are** thread safe. Developers should take care when they build custom-made Corfu objects to guarantee their thread safety.

Consider the following simple example:

        Map<String, Integer> maybesafemap =
                runtime.getObjectsView()
                        .build()
                        .setStreamName("M")
                        .setType(MaybeSafeMap.class)
                        .open();

        // thread 1: update "a" and "b" atomically
        new Thread(() -> {
                runtime.getObjectsView().TXBegin();
                maybesafemap.put("a", 1);
                maybesafemap.put("b", 1);
                runtime.getObjectsView().TXEnd();
            }
        ).start();

        // thread 2: read "a", then "b"
        new Thread(() -> {
            Integer valA=0, valB=0;
            valA = maybesafemap.get("a");
            System.out.println("a: " + valA);
            valB = maybesafemap.get("b");
            System.out.println("b: " + valB);
        }
        ).start();


Recall that Java collections, and in particular, Java HashMap, is **not** thread-safe. Therefore, if the Corfu object type `MaybeSafeMap` is itself not thread-safe, then wrapping accesses to it in Corfu transactions is not going to guard it. If `MaybeSafeMap` is itself not thread-safe, then the outcome of the program above--two threads above competing for access to `maybesafemap`--would be unpredictale.

To guard against concurrent threads, Java thread-safe data structures must be used, or thread synchronization explicitly built into custom-made objecct logic. 