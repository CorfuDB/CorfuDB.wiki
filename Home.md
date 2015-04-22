### CorfuDB is a data platform that drives scale-out programs with consistency and transactional requirements.

Everything in CorfuDB starts with a commit-log, hence the log picture in our logo: 

* The sequential nature of a commit log drives sequential IO for best performance. 
* The log is a source of persistence which stores an entire history of data-object versions. 
* The log itself is replicated for fault tolerance. 
* The log provides a coherent view of data across distributed in-memory processes for scale-out.
* In the same manner, it facilitates fail-over with a stand-by copy and provides high availability.
* Also in the same manner, it provides elasticity and allowing a distributed service to dynamically grow and shrink.

If only a single log could be shared without becoming a bottleneck... 

This is where the innovative technology that underpins CorfuDB comes in. CorfuDB builds on a novel distributed logging architecture which separates control from IO. It harnesses distributed logging for driving distributed transactions at millions of IOPs, catering to data-center scale as well crossing data center boundaries. 