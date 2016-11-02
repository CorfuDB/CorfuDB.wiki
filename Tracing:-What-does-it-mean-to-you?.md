Recommended reading: [So, you want to trace your distributed system? Key design insights from years of practical experience][key-design-insights],
Sambasivan et al., CMU-PDL-14-102, April 2014.

This paper from CMU's Parallel Data Lab divides the tracing universe
into a set of partially-overlapping uses cases:

* anomaly detection
* diagnosing steady-state problems
* distributed profiling
* resource attribution
* workload modeling

Moreover, the representation of the trace data usually falls into
either the "tree" category or "DAG" category.  The tree category
cannot adequately describe systems that have (for example) fork-join
behavior.  This has surprised multiple tracing framework inventors
independently, much to their chagrin.

I (Scott) don't believe that we need to invent something new.  We
should just pick something off-the-shelf that supports Java well and
Corfu's use case well.  Fork-join probably isn't going to be needed,
so needing to seek out a DAG-based metadata framework probably isn't a
worry ... but we should worry (just a little bit!) at the beginning so
that we don't commit a lot of work that we end up throwing away.

## Scott's use cases

Scott's research & ops/management agenda focuses on two areas:

* Tracking causality between clients & servers.  Use cases: debugging,
  system verification at runtime/post mortem analysis.

* Visualization of network communication patterns and thus causality
  again ... mostly as a teaching aid for new developers, VMware
  customers, etc.  And to assist documentation efforts.

## Other uses cases

What Scott has heard so far from Michael, Maithem, and Johnny fall
into different categories.  According to the CMU paper, these use
cases may not always be supported fully by the same framework that
would be optimal for Scott's causality-tracking.

* distributed profiling
* performance anomaly detection
* diagnosing steady-state problems

Let the buyer beware.

## Tracing frameworks to investigate

In no particular order, with zero investigation done yet.

* [OpenTracing.io][opentracing] "vendor-neutral open standard for distributed tracing"
* [Zipkin][zipkin] from Twitter
* [HTrace][htrace] from Cloudera
* [Pivot Tracing][pivot] from Brown University
* [X-Trace][x-trace] also from Brown, superceded by Pivot Tracing?

[key-design-insights]: http://www.pdl.cmu.edu/PDL-FTP/SelfStar/CMU-PDL-14-102.pdf
[htrace]: http://github.com/cloudera/htrace
[zipkin]: http://github.com/twitter/zipkin
[pivot]: http://pivottracing.io
[x-trace]: http://www.x-trace.net/wiki/doku.php
[opentracing]: http://opentracing.io