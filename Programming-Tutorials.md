A package containing sample working programs with details comments can serve as the best programming practices guideline:
  * `org.corfudb.samples` [(here)](https://github.com/CorfuDB/CorfuDB/tree/fgperformance/samples) 

Developing Corfu applications:  
  * First Corfu application: [HeloCorfu.java](https://github.com/CorfuDB/CorfuDB/blob/fgperformance/samples/src/main/java/org/corfudb/samples/HeloCorfu.java)
  * An explanation and simple demonstration of transaction atomicity: [SimpleAtomicTransaction.java](https://github.com/CorfuDB/CorfuDB/blob/fgperformance/samples/src/main/java/org/corfudb/samples/SimpleAtomicTransaction.java) 
  * Simple write-only atomic TX: [WriteOnlySimpleTransaction.java](https://github.com/CorfuDB/CorfuDB/blob/fgperformance/samples/src/main/java/org/corfudb/samples/WriteOnlySimpleTransaction.java)
  * Batched-writes in TXs: [BatchedWriteTransaction.java](https://github.com/CorfuDB/CorfuDB/blob/fgperformance/samples/src/main/java/org/corfudb/samples/BatchedWriteTrasnaction.java)

  * [[Transactions Isolation Guarantees]]
  * [[Read-Mostly Transactions]]
  * [[Concurrency and Commit-Abort Topics]]
  * [[Corfu Collections]]
  * [[Custom-made Corfu-Objects]]
  * [[Nested Corfu-Objects]]

Writing Corfu unit tests:
  * See instructions [here](https://github.com/CorfuDB/CorfuDB/blob/master/TestingFramework.md)

Recommended Practices and Pitfall Avoidance:

  * [[Recommended Practices: Avoid Direct Accessing into Corfu Object State]]
  * [[Recommended Practices: Thread-Safety vrs. Transactions]]
  * [[Recommended Practices: Custom Corfu Objects]]

Using Corfu from another package:

  * [[Linking with the Corfu package]] 
  * [[Writing a hello-world app]]
  * [[Writing a hello-world test]]
		
