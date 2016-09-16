### What should Corfu do for alarms?  Alarm management?  Event management in general?

Silly me and my telecom/network equipment background.  `^_^`

Perhaps we should define "event"?

Strawman: "event" is some kind of thing that happened to the system
(or a component of the system) at a particular time.  For example, an
important state change occurred at midnight yesterday, e.g., server C
crashed.  Humans and/or algorithms may be interested in knowing the
whats and whens for events as they happen.

Examples of events: disk failure, network link status change, disk
utilization above $FOO limit, X-percentile op latency above $BAR
limit, ...

Strawman: for "alarm" ... if some types of events can come in pairs,
then one type of pair would be "Some bad event X happened" and "Some
good event Y happened that's related to X's bad thing".  In this case,
an operator frequently needs to know if the system is
now/yesterday/last week in a state where bad X happened without a
corresponding good Y.

Examples of alarms: Server C crashed and has not yet rebooted, Chain D
is shorter than its configured ideal length.

### TODO Homework

What do other VMware products do w.r.t. events, alarms, and alarm
management?  We should mimic those practices, interfaces, etc.,
correct?

### Crazy idea

Here is the skeleton of an approach that I (Scott) have been
pondering.

* Each Log Unit has two namespaces: public & private.
    * Public = Corfu's distributed log storage
    * Private = Log storage for exclusive use of the local Log Unit
* A namespace argument is added to the Corfu client protocol & API to
  allow remote read-only access to private log data.
* Each Log Unit stores private data into Corfu streams in its private
  log data.
    * Raw log event data, alarm data, and any other
      historical goop that we want to store & analyze later
    * Perhaps use the stream layer for raw event data
    * Perhaps use SMRmap for event summaries, e.g. currently active alarms

PRO: We can re-use the existing Corfu client to query any of these
streams, via local client or remote client.

CON: Because we know that all writes will come from only a single
source (the local Corfu server), interleaving/multiplexing multiple
Corfu streams into a single log abstraction would be less efficient
I/O-wise than something simpler, like plain old append-only files (one
per stream) in the local file system.

