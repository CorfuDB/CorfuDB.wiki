A Corfu object state must only be manipulated through its methods. Otherwise, Corfu will not be aware that the in-memory state has modified, and will not back the update on the Corfu log. 

Consider our first Corfu example ([First Corfu Program](First Corfu Program)), which showed how to instantiate a generic map and share it across application instances. 

Any object type can be used inside a map, just like a normal Java map. However, modifications to objects stored in the map should only be made via map methods. Modifications made directly to objects which are stored in a map cannot tracked by Corfu. 

The following code demonstrates this point. First, let us declare some mutable class:

    class MutableClass {
        public int value;
        public MutableClass(int value) {
            this.value = value;
        }
    }

Next, we will declare a map that stores MutableClass objects:

        Map<String, MutableClass> testMap = runtime.getObjectsView()
                .build()
                .setType(SMRMap.class)
                .setStreamName("stream1")
                .open();

We will insert a MutableClass object with key "key1" to the map. We then let the application modify the memory object directly, not through map operations. The Corfu runtime will not be aware of the change, so the in-memory cached copy of the object will not be backed by the Corfu log.  

        String key = "key1";
        testMap.put(key, new MutableClass(1));

        int value1 = testMap.get(key).value;
        MutableClass mutable = testMap.get(key);

        mutable.value = 2;  // this modifies mutable directly, not through the map 
        int value2 = testMap.get(key).value;

        // the following will output "value1=1 value2=2"
        System.out.println("value1=" + value1);
        System.out.println("value2=" + value2);

If we now run another application below, it will continue seeing the first value of the object:

        String key = "key1";
        int value = testMap.get(key).value;

        // this will print "value=1"
        System.out.println("value=" + value);

We revisit this topic when discussing [Custom-made Corfu-Objects](Custom-made Corfu-Objects).