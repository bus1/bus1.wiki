### Fixes:
* commit quotas on RECV
* let shmem deal with slice allocation, make pool size limit optional
* refcount messages and simplify flush/peek/dequeue accordingly
* truncate pages

### Features:
* implement monitors
* atomic destruction of multiple nodes