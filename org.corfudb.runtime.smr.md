A State-Machine-Replication (SMR) layer provides transparent object replication. An object is replicated by inflicting all object accesses through an SMR. The basic API of an SMR engine is defined in ISMREngine, and a direct log-based implementation is provided in a template class `SimpleSMREngine<T>`. 

ISMREngine defines two fundamental functionalities. 

1. `propose` takes as parameter a lambda function captured inside an ISMREngineCommand object, and appends it to the log. To mutate a replicated object state, user code needs to propose the update through the `ISMREngine.propose` method.

2. `sync` plays back the sequence of SMR updates, which are each applied to the in-memory state. To access the in-memory state of a replicated object, user code should first invoke `sync`.

An interesting use case to consider is an object method that contains conditional writes, such as a test-and-modify. In order to apply the compound operation, we need to wait until a log position is determined, play back the log, and then apply the operation. The recommended way to implement this is exemplified in the [CorfuDB tutorial example](https://github.com/CorfuDB/CorfuDB-HelloWorld).

Below is a recipe for transforming an object into a replicated object via SMREngine. To be concrete, consider a `Map` object with two methods, `get` and `put`.

    class Map<T> {

        Map<T>() { .. }

        public void put(<T> param1) { .. }

        public <T> get(param2) { .. }

    }


1. Inside the constructor, instantiate an `SMREngine` object over a stream. 

        Map<T>() { 
            smrEngine = new SMREngine(streamID); 
        }

2. Turn object methods private.

        private void pPut(<T> param1) { .. }

        private <T> pGet(param2) { .. }

3. Define a class `CmdWrapper` which captures a method type and its parameters.

        public class CmdWrapper implements Serializable { .. }

4. Supply public versions of the mutating-methods. The public version of a mutating-method is a one-line wrapper. It makes use of the CmdWrapper constructor to capture the method and its type in a Serializable object and passes it to `propose`.

        public void put(<T> param1) { 
            smrEngine.propose(new CmdWrapper(pPut, param1) );
        }

5. Write an `Apply` method which takes an update description, and invokes the corresponding private mutating method. The `Apply` method is registered with the SMREngine at construction time. 

        public void Apply(CmdWrapper cmd) {
            get(cmd.param);   // simple example, there is only one mutator method type
        }

6. Turn reading methods to first invoke `SMREngine.sync`.

        public <T> get(param2) { 
            return ( smrEngine.sync(new CmdWrapper(pGet, param2) ) );
        }


