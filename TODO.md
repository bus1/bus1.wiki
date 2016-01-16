* `offset` in ioctls needs to be `cleared` to -1 instead of 0, as the latter is a valid value
* we need to ignore messages with non-matching destination tags during RECV
* implement TRACK
* make name-acquisition root only
* try turning peer.rwsem into a mutex and drop it from read-paths (tricky: we then need to order SENDs via different means. Idea: order implicitly underneath peer_info.lock)
* drop maximum DST restriction and do duplicate detection instead