* we need to ignore messages with non-matching destination tags during RECV
* try turning peer.rwsem into a mutex and drop it from read-paths (tricky: we then need to order SENDs via different means. Idea: order implicitly underneath peer_info.lock)
* Implement `bus1_peer_raw` that annotates raw active references
* fix `bus1_queue_link` regarding low odd entries ordered in front of high even entries
* `BUS1_ID_MAX` should go. But this requires the transaction to allocate ID buffers dynamically.

Minor:

* Figure out whether `raw_seqcount_begin()` is really a good idea.
* swap seqcount and rcu-readlock order