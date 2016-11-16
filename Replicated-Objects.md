Conventional Java objects are turned into Corfu objects via `CorfuCompileProxy`. 

This class _wraps_ an in-memory object with methods that back it up by the Corfu stream. The object itself resides in the field `underlyingObject`. Three basic functionalities are supported, an accessor helper, a mutator helper, and a transaction helper. These functionalities manipulate the in-memory object by sending updates to the Corfu stream and synchronizing with it. 

This class implements `ICorfuSMRProxy` which has the following main methods:

1. access
2. logUpdate
3. TXExecute

### access method

The goal of the `access` method is to synchronize the in-memory `underlyingObject` with the Corfu stream at the specific "timestamp", which is a stream-offset. Most of the work is done in `rawAccess`, except if we are within transactional context. We will overview transactional behavior later. Let's look at `rawAccess` first. 

                            syncObject(underlyingObject, timestamp, noUpdate);
                            return accessMethod.access(obj);

This is the core of the method. It synchronizes the in-memory object state and then invokes the requested access method on it. The method return value is the result from the underlying object's access method invokation. 

Several scenarios complicate this simple logic. 

            if (requestTimestamp == Long.MAX_VALUE) {
              TokenResponse tr =
                    rt.getSequencerView().nextToken(Collections.singleton(streamID), 0);
              requestTimestamp = tr.getToken();
            }

First, sometimes we don't want to access a specific timestamp, we just want the latest version of an object. In this case, the code above first queries the sequencer for the current tail of the steam, and uses that as the requested timestamp.  

            if (underlyingObject.getVersionUnsafe() == timestamp)
                return accessMethod.access(underlyingObject);

Second, we want to avoid calling `syncUpdate` if the object is already in sync with the requested timestamp. The check above is done before proceeding to sync.

