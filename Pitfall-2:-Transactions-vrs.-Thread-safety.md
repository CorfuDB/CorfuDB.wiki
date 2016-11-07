Corfu transactions provide isolation and atomicity across different JVMs. However, putting code inside Corfu transactions does not imply thread-safety for the block. When relevant, Java synchronization should be applied for thread safety.

Consider the following simple example:

        Map<String, Integer> myunsafemap =
                runtime.getObjectsView()
                        .build()
                        .setStreamName("M")
                        .setType(SMRMap.class)
                        .open();

        // thread 1: update "a" and "b" atomically
        new Thread(() -> {
                runtime.getObjectsView().TXBegin();
                myunsafemap.put("a", 1);
                myunsafemap.put("b", 1);
                runtime.getObjectsView().TXEnd();
            }
        ).start();

        // thread 2: read "a", then "b"
        new Thread(() -> {
            Integer valA=0, valB=0;
            valA = myunsafemap.get("a");
            System.out.println("a: " + valA);
            valB = myunsafemap.get("b");
            System.out.println("b: " + valB);
        }
        ).start();


Recall that Java collections, and in particular, Java HashMap, is **not** thread-safe. Therefore, the program above--two threads above competing for access to `myunsafemap`--behaves unpredictably.

To guard against concurrent threads, Java synchronization may be added, as follows:

        Map<String, Integer> myunsafemap =
                runtime.getObjectsView()
                        .build()
                        .setStreamName("M")
                        .setType(SMRMap.class)
                        .open();

        // thread 1: update "a" and "b" atomically
        new Thread(() -> {
                runtime.getObjectsView().TXBegin();
                synchronized (myunsafemap) { myunsafemap.put("a", 1); }
                synchronized (myunsafemap) { myunsafemap.put("b", 1); }
                runtime.getObjectsView().TXEnd();
            }
        ).start();

        // thread 2: read "a", then "b"
        new Thread(() -> {
            Integer valA=0, valB=0;
            synchronized (myunsafemap) {valA = myunsafemap.get("a");}
            System.out.println("a: " + valA);
            synchronized (myunsafemap) {valB = myunsafemap.get("b");}
            System.out.println("b: " + valB);
        }
        ).start();
