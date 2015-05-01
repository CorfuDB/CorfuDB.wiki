
A logging abstraction provides two services: a write-once-address-space (WOAS) and a sequencing service. 

A WOAS is a storage service which implements a reliable and potentially distributed linear store, with _write once_ semantics. There may be other features such as in-memory caching. 

The sequencing service abstract underlying sequencer implementations. 

Logging and streaming is built by implementing append in two steps. First, an offset is allocated using the sequencing service. Then an entry is written to the WOAS.