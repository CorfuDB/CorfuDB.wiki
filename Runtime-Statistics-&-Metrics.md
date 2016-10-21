* Latencies: Median, quartiles, 99%, 99.9%, ...
* Throughput: ...
* Ops/sec/type: ...

... etc. etc.  We need to:

* Define what metrics we want on the server side

* Define what metrics we want on the client side (since so much "server"
  logic is executed on the client), and how to transfer those stats
  over to the server for management.

* How will they be stored internally?
    * Histogram storage would be best IMHO because they're not lossy
    like percentiles.
        * [hdrhistogram.org][hdrhistogram]
        * [HDR Histogram for Java at GitHub][hdrh-github]

* Choose an implementation Java interposition/magic technique to
implement them.

* Define the method for exposing the stats.  Examples include:
    * JSON blob delivered via RESTful HTTP query.
    * SNMP counters/gauges/etc.
    * VMware proprietary stats goop to play nicely with existing vProduct?

* One big area of monitoring that we'll want *soon* is disk capacity
  monitoring: how much storage capacity remains for each log unit?
  (And for the other Corfu server components, since they will freak
  out if their local disk store is unavailable.)
    * Capacity stats should be consumed by the Configuration Manager
    and it's replica placement policies: steer new writes away from
    log units that are near or exceeding their maximum capacity.

### TODO Homework

What do other VMware products do w.r.t. types of stats, gathering
techniques, and dissemination techniques?  We should mimic those
practices, interfaces, etc., correct?

* [Dropwizard Metrics][dw-metrics]: Used by the NSX-T project?
    * Yes, Scott, the Dropwizard Metrics library is the new name/version of the
      original Coda Hale "metrics" library.

Others:

* [Moskito][moskito]
* [Servo][servo] from Netflix

[hdrhistogram]: http://hdrhistogram.org
[hdrh-github]: https://github.com/HdrHistogram/HdrHistogram
[dw-metrics]: http://metrics.dropwizard.io/3.1.0/
[moskito]: http://www.moskito.org/
[servo]: http://github.com/Netflix/servo


#### Metrics
