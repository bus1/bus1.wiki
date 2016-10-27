### Fixes:
* Check for O_RDWR on all ioctls.
* invert FDs of HANDLE_TRANSFER?
* Verify size of `BUS1_FLIST_BATCH` matches kmalloc slice sized. 511 looks like an obvious choice (see [comment][511] by PeterZ)

### Before RFC:
* fix sparse?
* document bus1_queue and bus1_queue_node structs

### RFC:
* buildsys
* active
* flist
* pool
* queue
* main.[ch] and peer.[ch], but without ioctls and reset
* handle ioctls and the parts of handle.[ch] necessary
* send+recv (without auxiliary handles) and message.[ch] and tx.[ch]
* notifications
* auxiliary handles
* users and quotas
* query and reset
* debug
* security
* tests
* documentation

### Features:
* allow instant node destruction; flushing the queue of any ID-destined messages

### Future
* UDS context manager that distributes handles
* truncate pages
* transport some sort of cgroup id
* implement monitors
* add `bus1_queue_group` and make multicast-commit atomic
* provide `POLLIN` in `key` parameter of wake-up, to optimize epoll
* make pool work with embedded slices, rather than allocating them
* investigate a `payload_type` tag for messages
* support `O_NONBLOCK`

[511]: http://lkml.iu.edu/hypermail/linux/kernel/1610.3/03563.html