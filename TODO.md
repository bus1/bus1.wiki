### Fixes:
* `dest_import()` 'leaks' node if `dest_export()` fails with `EFAULT`
* `bus1_message_pin/unpin`

### RFC:
* buildsys
* active
* pool
* queue
* main.[ch], but without unused defines, peer.[ch], but without ioctls and reset
* handle ioctls and the parts of handle.[ch] necessary
* send+recv (without auxiliary handles) and message.[ch] and transaction.[ch]
* notifications
* auxiliary handles
* users and quotas
* query and reset
* debug
* security
* tests
* documentation

### Features:
* make per-peer resource limits configurable
* allow instant node destruction; flushing the queue of any ID-destined messages
* atomic destruction of multiple nodes (and handles?)
* truncate pages

### Future
* transport some sort of cgroup id
* unmanaged nodes
* implement monitors