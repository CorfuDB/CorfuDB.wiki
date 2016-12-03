In this tutorial we will perform a step by step walk through of defining a new Corfu object.

**NOTE NOTE NOTE. No available yet. These Features Will Become Available Once AnnotationProcessor integration is completed. Perhaps next week**

### Simple shared object 

Our first example is a simple shared counter.


    import org.corfudb.runtime.object.*;
    import org.corfudb.runtime.CorfuRuntime;

    /**
     * Corfu allows application developers to create custom-made objects from any Java class.
     * A Corfu object has its state backed by the Corfu log. All object methods are transparently wrapped by Corfu proxies.
     *
     * There are several types of methods:
     *
     * @Accessor: Indicates that this method only looks at the object state and does not modify it
     * @Mutator: Indicates that this method only sets (overwrites) the object state, and does not need to look at it first
     * @MutatorAccessor: Indicates that this method needs to both look at the object state and modify it; execution should be atomic
     * @Transactional: Indicates that this is a transactions method that may access and/or modify multiple objects. In a sense, this is simply a "compound" method.
     *
     * This tutorial illustrates a very simple Corfu object, a shared value.
    */

    /**
     * The annotation @CorfuObject turns this into a Corfu object
     */
    @CorfuObject
    public class FirstCustomCorfuObject {
      Integer value = 0;

      /**
       * Increment() method is annotated as a MutatorAccessor Method.
       * This guarantee that concurrent threads and processes invoking Increment on an object behave as if occurring sequentially, one after another.
       *
       * @return the old value of the counter, before incrementing
       */
      @MutatorAccessor
      public int Increment() {
        int tmp = value;
        value++;
        return tmp;
      }

      /**
       * Get() method is annotates as an Accessor method.
       * This guarantees that the runtime synchronizes with the latest state of the object, and then looks at it.
       * @return the latest value of the counter
       */
      @Accessor
      public int Get() { return value; }

      /**
       * Set() method is annotates as a Mutator method.
       * This guarantees that the runtime will capture the update and append it to the Corfu log, and only then return. 
       */
      @Mutator
      public void Set(int newvalue) { value = newvalue; }
    }

An application can already use this as an atomic fetch-and-increment distributed shared counter. Try the follows:

        FirstCustomCorfuObject cntr = runtime.getObjectsView()
                .build()
                .setStreamName("cntr")
                .setType(FirstCustomCorfuObject.class)
                .open();

        System.out.println("Counter value before increment: " + cntr.Get());
        cntr.Set(55);
        System.out.println("Counter value before increment: " + cntr.Increment());
        System.out.println("Counter value before increment: " + cntr.Increment());

### Best Programming Practices

Following is a list of best-practices guidelines regarding custom Corfu objects. We elaborate on each one below.

* Do not access a Corfu object's inner state directly.
* Corfu object classes must be top-level.
* Corfu object constructors must be without parameters. 

**No Direct Access into CorfuObject:**
We cannot emphasize this point enough. Corfu object state much be access only through the object methods. Remember, the object is replicated among all the application that instantiate it, and is backed by a shared log. Accessing the state directly only touches the current in-memory state, and does not synchronize it with the log and with other replicas.

For example, consider the following code working with the shared-counter above:

      cntr.Set(55);
      cntr.value = 33;

      // this will print 55
      System.out.println("Counter value after setting it directly: " + cntr.Get()); 

This will print "Counter value after setting it directly: 55". The counter value seen from another application will be 55.

**CorfuObject at top level:** 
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

**CorfuObject constructor:**

Presently, Corfu objects support only default (empty parameter) constructors. Constructors with parameter are not accessible through the Corfu object initialization logic, and are ignored. If a Corfu object class contains such a non-default constructor, it must also have an explicit default constructor.

     @CorfuObject
     public class CorfuSharedCounter {
         int value;
         
         // the following constructor is never utilized
         public CorfuSharedCounter(int initvalue) { this.value = initvalue; }

         // if a non-default constructor exists, then a default constructor must be provided
         public CorfuSharedCounter() { this(-1); }
     } 
  
### Compound Custom Corfu Objects

Corfu objects may be compound, and work as expected. Here is a simple example of a compound Corfu class:

     @CorfuObject
     public class CorfuCompoundObj {

       public class Inner {
         @Setter @Getter
         String firstName, lastName;

       }

       Inner user;
       int ID;

       @Mutator
       public void set(Inner in, int id) {
         this.user = in;
         this.ID = id;
       }

       @Accessor
       public Inner getUser() { return user;}

       @Accessor
       public int getID() { return ID;}
     }
 