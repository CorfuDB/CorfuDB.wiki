Consider again the following code from the [First Corfu Program](First Corfu Program) example:

        Integer previous = map.get("a");
        if (previous == null) {
            System.out.println("This is the first time we were run!");
            map.put("a", 1);
        }
        else {
            map.put("a", ++previous);
            System.out.println("This is the " + previous + " time we were run!");
        }

If three program instances arrive at this code piece one after another, then the outcome would be:
* "This is the first time we were run!"<br> 
   "... 2 time ..." <br>
   "... 3 time"

What if we were to execute the above code concurrently? Try it. 

First, note that there is no need to worry about the atomicity of interleaved calls to individual Corfu-object methods, e.g., `map.put` and `map.get`. All Corfu-object methods are guaranteed to be atomic against multi-threaded programs and concurrent program instaces. 

However, there is no guarantee about the interleaving of `map.get` followed by `map.put`, when invoked from concurrent program instances. Therefore, any of the following outputs are valid: 

* "... first time ..."<br>
  "... first time ..."<br>
  "... first time ..."
* "... first time ..."  <br>
  "... first time ..."<br>
   "... 2 time ..."
* "... first time ..."<br>
  "... 2 time ..."<br>
  "... 2 time ..."
* "... first time ..."<br>
  "... 2 time ..."<br>
  "... 3 time ..."

In order to enforce a consistent behavior, Corfu provides support for ACID transactions. A transaction is a body of code wrapped with `TXBegin()` and `TXEnd()`. For example, we will wrap the code above with a transaction block:

        runtime.getObjectsView().TXBegin();
        Integer previous = map.get("a");
        if (previous == null) {
            System.out.println("This is the first time we were run!");
            map.put("a", 1);
        }
        else {
            map.put("a", ++previous);
            System.out.println("This is the " + previous + " time we were run!");
        }
        runtime.getObjectsView.TXEnd();

If we were to run three instances of this program concurrently, we would guarantee a **serializable** execution order. The only valid output would be 
* "... first time ..." <br>
  "... 2 time ..." <br>
  "... 3 time ..." 

***
Transactions can access multiple objects, and span across multiple Streams.

(TODO: tutorial in progress)

***

For advanced topics concerning concurrent interleaving of transactions and their performance behaviors, see:
  * [[Write-Only Transactions]]
  * [[Concurrency and Commit-Abort Topics]]
  * [[Read-Mostly Transactions]]
