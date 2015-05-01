A State-Machine-Replication (SMR) layer provides transparent object replication. An object is replicated by inflicting all object accesses through the SMR engine in class `SMREngine`. 

To mutate the object state, methods need to propose an update through the `SMREngine.propose` method. 

To access the state of an object, methods need to sync up their in-memory state through the `SMREngine.sync`. The `sync` method plays back the sequence of SMR updates, which are each applied to the in-memory state. 

Inside `SMREngine.sync`, upon playback completion, the access method is immediately invoked, thus preventing any further updates from interfering with it.

Synchronization invokes `Apply` on each update. `Apply` is the only method which must be implemented by an object developer in order to register itself to `SMREngine`.  

Below is a five-step recipe for transforming an object into a replicated object via SMREngine. To be concrete, consider a `map` object with two methods, `get` and `put`.

    class Map<T> {

        Map<T> { .. }

        public void put(<T> param1) { .. }

        public <T> get(param2) { .. }

    }

The transformation is as follows:

1. Instantiate an `SMREngine` object over a stream. 

2. Turn methods which mutate the object state private.

3. Write public versions of the mutating-methods. The public version of a mutating-method is a one-line wrapper. It captures the method parameters and its type in a Serializable object and passes it to `propose`.

4. Write an `Apply` method which takes an update description, and invokes the corresponding private mutating method. The `Apply` method is registered with the SMREngine at construction time. 


5. Turn reading methods to first invoke `SMREngine.sync`.