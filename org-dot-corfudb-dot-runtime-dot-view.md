
A view provides protocol endpoints to physical services: logging-units, sequencers, and configuration masters. Presently, these protocols are built with Thrift. A logging-unit exposes methods like read, write and trim. Two sequencer services are defined. A simple-sequencer has one API method, nextpos(X), which allocates the next contiguous batch of X tokens. A streaming-sequencer has an API to establish a logical stream, and then nextpos(streadID, X) allocates a batch of X tokens for the stream, which is not necessarily contiguous. 

 