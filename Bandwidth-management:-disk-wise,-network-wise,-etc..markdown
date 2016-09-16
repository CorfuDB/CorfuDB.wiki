We know/assume/hope that Corfu will eventually grow to a system that
has different classes of computation/activity that have different
latency/SLA constraints.  Strawmen include:

* Regular client ops on raw logs, SMR objects, streams, ...
* Internal/metadata ops on streams/SMR objects/etc for internal
  management purposes, e.g. log trim.
* Data re-sync/repair/re-replication activity
* Data integrity check/scrub
    * Single log unit activity
    * Inter-log unit coordinated activity
* Erasure code parity creation
* Erasure code data/parity repair

Classifying these activities into low/high/other latency/SLA
categories could be a good idea.  Then we'd need mechanisms to enforce
the bandwidth limits at per-node level.  Perhaps also at cluster-wide
enforcement? 

Related: different client-centric SLAs for latency and/or bandwidth
use?  Examples include:

* For example, Scott's experience with Riak KV clusters in-the-field
found examples of TCP incast that caused intermittently terrible long
tail latencies (as observed by Riak client applications).

* Premium customers get 50% more max bandwidth than regular customers.

### TODO homework

What techniques are used for rate limiting, throttling,
etc. in other VMware products?

Also:
* [Kafka bandwidth quotas proposal][kafka-bw-quotas]

[kafka-bw-quotas]: https://cwiki.apache.org/confluence/display/KAFKA/KIP-13+-+Quotas
