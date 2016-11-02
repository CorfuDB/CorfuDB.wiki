This tutorial demonstrates a simple CorfuDB application. 

First, the application needs to instantiate a CorfuRuntime, which is a Java object that contains all of the Corfu utilities exposed to applications. Internally, the runtime interacts with the CorfuDB service over TCP/IP sockets.

    import org.corfudb.runtime.CorfuRuntime;

    private static CorfuRuntime getRuntimeAndConnect(String configurationString) {
        CorfuRuntime corfuRuntime = new CorfuRuntime(configurationString).connect();
        return corfuRuntime;
    }

The configuration string has format "hostname:port", for example, "localhost:9090".

Obviously, this application is not doing much yet, but you can run it already invoke `getRuntimeAndConnect` to test if you can connect to an existing, deplyed Corfu service. You will need to point it to a host and port which is running the service. (See [CorfuDB main page](https://github.com/CorfuDB/CorfuDB) for instructions on how to deploy Corfu.

Next, we will illustrate how to declare a Java object backed by a Corfu Stream.



