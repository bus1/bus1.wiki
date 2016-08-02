### Fixes:
* let shmem deal with slice allocation, make pool size limit optional
* `TRANSFER_HANDLE` should work on live nodes without userref
* don't publish a userref on node creation
* `dest_import()` 'leaks' node if `dest_export()` fails with `EFAULT`
* `BUS1_WARN_ON()`
* make `bus-client` pool management dynamic
* `bus1_message_pin/unpin`

### Features:
* implement monitors
* atomic destruction of multiple nodes
* truncate pages
* figure out `n_dropped`
* unmanaged nodes