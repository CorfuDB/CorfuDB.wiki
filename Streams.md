One of the most powerful data services implemented by the runtime over the log is _streams_. The code for streaming is in runtime.view.StreamView. 

StreamView is a front-end mechanism that writes and reads log entries. Each entry is tagged with a stream-ID and contains back-pointers to recent offsets sharing the same stream-ID. 

### Writing
Stream write works in two steps, similarly to normal log-append, but adding stream context and linking among stream entries: 

1. The first step reserves a log-offset using the sequencer service front-end (SequencerView). Presently, the sequencer front-end **is** aware of streams, and a stream reservation is different from a raw-log reservation. The sequencer front-end returns a reserved log-offset and a list containing the latest reserved offset of this stream. 

        example: stream reservations 
        
        // S is the current SequencerView front-end in the CorfuRuntime runtime 
        // sid1, sid2, sid3 are distinct stream-IDs
        
        S.nextToken(sid1, 1) : return next token 1, empty back list
        S.nextToken(sid2, 1) : return next token 2, empty back list
        S.nextToken(sid1, 1) : return next token 3, back list (1)
        S.nextToken(sid1, 1) : return next token 4, back list (1,3)
        S.nextToken(sid3, 1) : return next token 5, empty back list
        S.nextToken(sid2, 1) : return next token 6, back list (2)

2. The second steps writes content into the log at the reserved offset. Similar to basic log append (see [[The Basic Log]]), the runtime writes directly to logging-units using a replication front-end. (See also [[Replication]]). <br> <br> Different from basic log append, writing to a stream tags the entry with the stream-ID. It also includes a list of recent log offsets that contain entries with the same stream-ID. This is the list that was obtained from the sequencer in the first step. 

### Reading

Reading skips over log-entries with non-matching stream-IDs and reads the next log entry with matching stream-ID.

more on this , later .. 