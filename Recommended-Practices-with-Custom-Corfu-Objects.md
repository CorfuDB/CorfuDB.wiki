## Summary of Recommended Practices with Custom Corfu Objects

Following is a list of best-practices guidelines regarding custom Corfu objects. We elaborate on each one below.

* Do not access a Corfu object's inner state directly.
* Corfu object classes must be top-level.
* Corfu object constructors must be without parameters. 

### No Direct Access into CorfuObject
We cannot emphasize this point enough. Corfu object state much be access only through the object methods. Remember, the object is replicated among all the application that instantiate it, and is backed by a shared log. Accessing the state directly only touches the current in-memory state, and does not synchronize it with the log and with other replicas.

For example, consider the following code working with the shared-counter above:

      cntr.Set(55);
      cntr.value = 33;

      // this will print 55
      System.out.println("Counter value after setting it directly: " + cntr.Get()); 

This will print "Counter value after setting it directly: 55". The counter value seen from another application will be 55.

### CorfuObject at top level 
Corfu object classes must be top-level, and reside on a file by themselves. This is an artifact of the pre-processing compiler. 

All object methods, including default getters/setters, must be declared explicitly and annotated as Mutator/Accessor/MutatorAccessor appropriately. 

    public class MyApplication {
    
       // does not work!!
       @CorfuObject
       public static class CorfuSharedCounter {
         // lombok annotations do not turn into Corfu Accessor/Mutator methods!
         @Getter @Setter
         int value = 0;
       }
    }

### CorfuObject constructor

Presently, Corfu objects support only default (empty parameter) constructors. Constructors with parameter are not accessible through the Corfu object initialization logic, and are ignored. If a Corfu object class contains such a non-default constructor, it must also have an explicit default constructor.

     @CorfuObject
     public class CorfuSharedCounter {
         int value;
         
         // the following constructor is never utilized
         public CorfuSharedCounter(int initvalue) { this.value = initvalue; }

         // if a non-default constructor exists, then a default constructor must be provided
         public CorfuSharedCounter() { this(-1); }
     } 
