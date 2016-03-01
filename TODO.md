* try turning peer.rwsem into a mutex and drop it from read-paths (tricky: we then need to order SENDs via different means. Idea: order implicitly underneath peer_info.lock)
* implement monitors
* figure out peer RESET
* get rid of duplicate detection? Subscribing multiple times with the same handle actually sounds quite reasonable.

Minor:

* Figure out whether `raw_seqcount_begin()` is really a good idea.
* swap seqcount and rcu-readlock order