This tutorial demonstrates a simple Corfu application. 

First, the application needs to instantiate a CorfuRuntime, which is a Java object that contains all of the Corfu utilities exposed to applications. Internally, the runtime interacts with the CorfuDB service over TCP/IP sockets.

    import org.corfudb.runtime.CorfuRuntime;

    private static CorfuRuntime getRuntimeAndConnect(String configurationString) {
        CorfuRuntime corfuRuntime = new CorfuRuntime(configurationString).connect();
        return corfuRuntime;
    }

The configuration string has format "hostname:port", for example, "localhost:9090".

Obviously, this application is not doing much yet, but you can already invoke `getRuntimeAndConnect` to test if you can connect to a deployed Corfu service. You will need to point it to a host and port which is running the service. (See [CorfuDB main page](https://github.com/CorfuDB/CorfuDB) for instructions on how to deploy Corfu.)

Next, we will illustrate how to declare a Java object backed by a Corfu Stream. A Corfu Stream is a log dedicated specifically to the history of updates of one object. We will instantiate a stream by giving it a name, and then instantiate an object by specifying its class:

            Map<String,Integer> map = runtime.getObjectsView()
                .build()
                .setStreamName("A")
                .setType(SMRMap.class)
                .open();

The magic has aleady happened! `map`is an in-memory view of a shared map, backed by the Corfu log. The application can perform `put` and `get` on this map from different application instances, crash and restart applications, and so on. The map will persist and be consistent across all applications.

For example, try the following code repeatedly in a sequence, in between run/exit, from multiple instances, and see the different interleaving of values that result:

        Integer previous = map.get("a");
        if (previous == null) {
            System.out.println("This is the first time we were run!");
            map.put("a", 1);
        }
        else {
            map.put("a", ++previous);
            System.out.println("This is the " + previous + " time we were run!");
        }


***
SMRmap is a commodity Corfu-object, which is implemented in the Corfu repo already, under `org.corfudb.runtime.collections`.  For a tutorial on existing Corfu object types in the `org.corfudb.runtime.collections`, see [Corfu collections](Corfu Collections).

The example above showed how to instantiate a shared Corfu map. Any object type may be stored inside a map. For a tutorial on what happens to objects stored inside a map, see [Recommended Practices 1: Avoid Direct Accessing into Corfu Object State](Recommended Practices 1: Avoid Direct Accessing into Corfu Object State).

Applications can define custom-made Corfu objects. For a tutorial on building new Corfu object types, see
[Custom-made Corfu Objects](Custom-made Corfu Objects).

For a tutorial on using transactions to guarantee atomicity of concurrent executions of the `map.get`/`map.put` block above, see [Atomic-Transactions](Atomic-Transactions).
