### Fixes:
* commit handle-quotas on RECV
* let shmem deal with slice allocation, make pool size limit optional
* `TRANSFER_HANDLE` should work on live nodes without userref
* `dest_import(),transfer_install()` 'leaks' node if `dest_export(),transfer_export()` fails with `EFAULT`

### Features:
* implement monitors
* atomic destruction of multiple nodes
* truncate pages
* figure out `n_dropped`
* unmanaged nodes