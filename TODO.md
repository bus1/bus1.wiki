### Fixes:
* commit handle-quotas on RECV
* let shmem deal with slice allocation, make pool size limit optional
* truncate pages
* module parameters: user limits
* `BUS1_RECV_FLAG_INSTALL_FDS`
* unmanaged nodes
* init fds to -1
* allow sending (to) BUS1_HANDLE_INVALID
* fix `n_dropped`
* allow -1 in `HANDLE_TRANSFER`

### Features:
* implement monitors
* atomic destruction of multiple nodes