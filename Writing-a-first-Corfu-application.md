This tutorial demonstrates a simple CorfuDB application. 

First, the application needs to instantiate a CorfuRuntime, which is a Java object that contains all of the Corfu utilities exposed to applications. Internally, the runtime interacts with the CorfuDB service over TCP/IP sockets.

    import org.corfudb.runtime.CorfuRuntime;

    private static CorfuRuntime getRuntimeAndConnect(String configurationString) {
        CorfuRuntime corfuRuntime = new CorfuRuntime(configurationString).connect();
        return corfuRuntime;
    }

The configuration string has format "hostname:port", for example, "localhost:9090".

Obviously, this application is not doing much yet, but you can run it already invoke `getRuntimeAndConnect` to test if you can connect to an existing, deplyed Corfu service. You will need to point it to a host and port which is running the service. (See [CorfuDB main page](https://github.com/CorfuDB/CorfuDB) for instructions on how to deploy Corfu.

Next, we will illustrate how to declare a Java object backed by a Corfu Stream. We will begin with Corfu commodity object types which are implemented in the Corfu repo already, under `org.corfudb.runtime.collections`. An application instatiates an object from the collection by specifying a class type and associating it with a new stream: 

            Map<String,Integer> map = runtime.getObjectsView()
                .build()
                .setStreamName("A")
                .setType(SMRMap.class)
                .open();

The magic has aleady happened! The application `map` view is an in-memory view of a shared map backed by the Corfu platform. The application can perform `put` and `get` on this map from different instances, crash and restart, and the map will remain persistent and consistent:

            Integer previous = map.get("a");
        if (previous == null) {
            System.out.println("This is the first time we were run!");
            map.put("a", 1);
        }
        else {
            map.put("a", ++previous);
            System.out.println("This is the " + previous + " time we were run!");
        }

The example above showed how to instantiate a shared Corfu map. Any object types may be stored inside a map. For a tutorial on what happens to objects stored inside a map, see [Objects within Corfu-Objects](Objects with Corfu Objects)

For a tutorial on existing Corfu object types in the `org.corfudb.runtime.collections`, see [Corfu collections](https://github.com/CorfuDB/CorfuDB/wiki/Corfu-Collections).

Applications can define custom-made Corfu objects. For a tutorial on building new Corfu object types, see
[Custom made Corfu Objects](https://github.com/CorfuDB/CorfuDB/wiki/Custom-made-Objects).
