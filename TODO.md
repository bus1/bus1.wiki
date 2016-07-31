### Fixes:
* commit handle-quotas on RECV
* let shmem deal with slice allocation, make pool size limit optional
* `TRANSFER_HANDLE` should somehow signal dead nodes
* `TRANSFER_HANDLE` should work on live nodes without userref

### Features:
* implement monitors
* atomic destruction of multiple nodes
* truncate pages
* figure out `n_dropped`
* unmanaged nodes