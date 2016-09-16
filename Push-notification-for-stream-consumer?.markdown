At the moment, Corfu doesn't have a server-initiated notification of
new data written to a stream.  Corfu clients must poll the sequencer
for appends to a stream.

If Corfu were to add a push notification of new data in a stream,
where should it come from?

* The sequencer ... but it doesn't know when an assigned log entry is
  actually written.

* The log unit ... but it may be a small part of a wide stripe in the
  log.  In order to notify a client of a write anywhere in a wide
  stripe, then push notifications must be requested from all log units
  in the stripe.  (Or at least all tail servers in the stripe.)

* None of the above?
