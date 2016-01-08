* `offset` in ioctls needs to be `cleared` to -1 instead of 0, as the latter is a valid value
* we need to ignore messages with non-matching destination tags during RECV
* implement TRACK
* make rb-tree lookups rcu-safe, use seq-locks
* make name-acquisition root only