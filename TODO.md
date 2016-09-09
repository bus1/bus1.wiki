### Fixes:
* `dest_import()` 'leaks' node if `dest_export()` fails with `EFAULT`
* `bus1_message_pin/unpin`
* add `max_offset` to `RECV`, describing the highest offset that user-space can access

### Features:
* make per-peer resource limits configurable
* allow instant node destruction; flushing the queue of any ID-destined messages
* atomic destruction of multiple nodes (and handles?)
* truncate pages

### Future
* transport some sort of cgroup id
* unmanaged nodes
* implement monitors