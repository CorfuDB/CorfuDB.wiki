Conventional Java objects are turned into Corfu objects via `CorfuCompileProxy`. 
This class _wraps_ an in-memory object with methods that back it up by the Corfu stream. The object itself resides in the field `underlyingObject`. 

    public class CorfuCompileProxy<T> implements ICorfuSMRProxyInternal<T> {

        /** The underlying object. This object stores the actual
        state as well as the version of the object. It also
        provides locks to access the object safely from a
        multi-threaded context. */
       @Getter
       VersionLockedObject<T> underlyingObject;
Four basic functionalities are supported, an accessor helper, a mutator helper, an accessor-mutator, and a transaction helper. These functionalities manipulate the in-memory object by sending updates to the Corfu stream and synchronizing with it. 

Specifically, this class implements `ICorfuSMRProxy`. The key methods it needs to implements are the following:

    /** An interface for accessing a proxy, which
     * manages an SMR object.
     * Created by mwei on 11/10/16.
     */
    public interface ICorfuSMRProxy<T> {

     /** Access the state of the object.
      *
      * @param isTX              Whether or not we are being called in a
      *                          transactional context.
      * @param accessMethod      The method to execute when accessing an object.
      * @param <R>               The type to return.
      * @return                  The result of the accessMethod
      */
     <R> R access(boolean isTX, ICorfuSMRAccess<R,T> accessMethod);

     /**
      * Record an SMR function to the log before returning.
      * @param isTX                  Whether or not we are being called in a
      *                              transactional context.
      * @param smrUpdateFunction     The name of the function to record.
      * @param args                  The arguments to the function.
      *
      * @return  The address in the log the SMR function was recorded at.
      */
     long logUpdate(boolean isTX, String smrUpdateFunction, Object... args);

     /**
      * Return the result of an upcall at the given timestamp.
      * @param isTX                  Whether or not we are being called in a
      *                              transactional context.
      * @param timestamp             The timestamp to request the upcall for.
      * @param <R>                   The type of the upcall to return.
      * @return
      */
     <R> R getUpcallResult(boolean isTX, long timestamp);

     /** Get the ID of the stream this proxy is subscribed to.
      *
      * @return  The UUID of the stream this proxy is subscribed to.
      */
     UUID getStreamID();

     /** Run in a transactional context.
      *
      * @param txFunction    The function to run in a transactional context.
      * @param <R>           The return type.
      * @return              The value supplied by the function.
      */
     <R> R TXExecute(Supplier<R> txFunction);

The key fields of CorfuCompileProxy are the following:

    /** A map containing upcall targets. This takes a SMRMethod string
     * and converts it to an upcall function which transitions an object
     * to a new state given arguments.
     */
    @Getter
    Map<String, ICorfuSMRUpcallTarget<T>> upcallTargetMap;

Note, in order for this mapping of string-names to object-methods to work, an application developer needs to annotate the Mutator (and AccessorMutator) methods of Corfu objects with string names, as in:

    @CorfuObject
    class MyCorfuObject {

      @Mutator(name="Set")
      void Set(ValType newValue) { ... }

(For a tutorial on programming new Corfu objects, see [[Custom-Made Corfu Objects]].)

### `logUpdate` method implementation

The goal of `logUpdate` is to capture an object mutation as a log entry and append it to the log. Recall that Corfu object methods are identified by their string-name.
 
    /**
     * Record an SMR function to the log before returning.
     *
     * @param smrUpdateFunction The name of the function to record.
     * @param args              The arguments to the function.
     * @return The address in the log the SMR function was recorded at.
     */
    @Override
    public long logUpdate(boolean isTX, String smrUpdateFunction, Object... args) {

If we neglect transactions for a moment, then `logUpdate` simply obtains a token on the object stream and writes a record of the method and its arguments. This is done asynchronously by invoking the `acquireAndWrite` method of `StreamView`:

        // If we aren't in a transaction, we can just write the modification.
        // We need to add the acquired token into the pending upcall list.
        SMREntry smrEntry = new SMREntry(smrUpdateFunction, args, serializer);
        long address = underlyingObject.getStreamViewUnsafe().acquireAndWrite(smrEntry, t -> {
                pendingUpcalls.add(t.getToken());
                return true;
            }, t -> {
                pendingUpcalls.remove(t.getToken());
                return true;
            });

Inside transactional context, Mutator method invocations  are recorded in the transaction context, and not appended to the Corfu log until commit time. Therefore, inside `logUpdate` we first check for transactional context before trying to update `streamView`:

        // If we aren't coming from a transactional context,
        // redirect us to a transactional context first.
        if (!isTX) {
            if (TransactionalContext.isInTransaction()) {
                // We generate an entry to avoid exposing the serializer to the tx context.
                SMREntry entry = new SMREntry(smrUpdateFunction, args, serializer);
                return TransactionalContext.getCurrentContext()
                        .logUpdate(this, entry);
            }
        }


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

