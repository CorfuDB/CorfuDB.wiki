A State-Machine-Replication (SMR) layer provides transparent object replication. An object is replicated by inflicting all object accesses through the SMR engine provided in class `SMREngine`. 

To mutate the object state, methods need to propose an update through the `SMREngine.propose` method. 

To access the state of an object, methods need to sync up their in-memory state through the `SMREngine.sync`. The `sync` method plays back the sequence of SMR updates, which are each applied to the in-memory state. 

Inside `SMREngine.sync`, upon playback completion, the access method is immediately invoked, thus preventing any further updates from interfering with it.

Synchronization invokes `Apply` on each update. `Apply` is the only method which must be implemented by an object developer in order to register itself to `SMREngine`.  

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


