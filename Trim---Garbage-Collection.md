In Corfu, objects store state machine updates (which can be thought of as deltas) to the log. Since every change to an object results in a new log entry being written, an object can take up a significant amount of storage on a disk. 

Below you will find the average storage requirements for various data structures in Corfu:

| Structure                  | Update Size (bytes) | Updates per 100GB disk | Time to fill 100GB at 100 updates/s | Time to fill 100GB at 10000 updates/s |
|----------------------------|---------------------|------------------------|-------------------------------------|---------------------------------------|
| Counter                    | 62                  | 1.613E9                | 186 days                            |                                       |
| HashMap<Integer, Integer>  | 68                  | 1.47E9                 | 170 days                            | 40.85 hours                           |
| HashMap<String, String>    | 112                 | 8.929E8                | 103 days                            | 24.8 hours                            |
| SkipList<Integer, Integer> | 68                  | 1.47E9                 | 170 days                            | 40.85 hours                           |

The reclamation of fragmented freed space, or garbage collection, is traditionally viewed as an achilles heel of log-based designs because the log needs to be scanned and defragmented (or "compacted") to free space. 