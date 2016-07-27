All kernel resources consumed by userspcae, must be accounted and limited in some way. In _bus1_, all resources are accounted per user. This page outlines how the resource accounting and quotas work and what the rationale is.

The quota logic is designed in such a way as to the extent possible stay out of the way and not be triggered unless something is really wrong. Like the out-of-memory killer it should be thought of as a last-resort and not something that should ever be hit during regular operation.

An operation that fails due to the resource limits being exhausted will simply fail and have no effect. As such it is perfectly harmless, but on the other hand there is no support for recovering gracefully, such as polling for resources being available again.

## Global limits

Each user has a static, but configurable, limit on how much of each kind of resources it may consume, and this is shared between all its peers. Resources fully owned by a peer is accounted on the peer's user, and resources consumed by in-flight messages are accounted on the receiving peer's user. Later we will outline how we divide a user's limits between all its peers and all the other users that may be sending it messages.

Accounting on the receiving, rather than sending user for in-flight resources was a design decision, and the converse could also have been a possibility. One reason for accounting on the receiver, is that doing it in this way we can guarantee (with one exception, see fd accounting below) that if a message was sent successfully, it will also be possible to receive it successfully (as there is no need to reaccount from the sender to the receiver for resources that are still pinned after the message has been received).

### Memory

The number of bytes of pool memory used is accounted, both for in-flight as well as received messages. It is worth noting that the kernel will also account the memory usage, but will do this on the sender rather than the receiver. Resolving this apparent conflict is still a work in progress.

### Slices

The number of slices are accounted the same way as the number of bytes; counting both the in-flight and the dequeued slices.

### Handles

The number of handles are accounted, but with a twist. When a message is in-flight an upper bound on the number of handles it comes with will be accounted, and once it has been properly installed this will be adjusted down to the real number of handles. The reason for this logic is that handles are reference counted so even if a message is sent with a given number of handles, it may be that some of them are already installed in the destination, and hence only a reference is taken.

### File descriptors

Only the number of in-flight file descriptors are accounted, and once they are received the regular file descriptor accounting takes over. This means that it is possible for a message to be sent, but that receiving it will fail due to no more file descriptors being available.