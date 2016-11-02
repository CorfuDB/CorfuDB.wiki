This tutorial demonstrates a simple CorfuDB application. 

First, the application needs to instantiate a CorfuRuntime, which is a Java object that contains all of the Corfu utilities exposed to applications. Internally, the runtime interacts with the CorfuDB service over TCP/IP sockets.

    import org.corfudb.runtime.CorfuRuntime;

    private static CorfuRuntime getRuntimeAndConnect(String configurationString) {
        CorfuRuntime corfuRuntime = new CorfuRuntime(configurationString).connect();
        return corfuRuntime;
    }

The configuration string has format "hostname:port", for example, "localhost:9090".
