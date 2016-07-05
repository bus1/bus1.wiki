All kernel resources consumed by userspcae, must be accounted and limited in some way. In _bus1_, all resources are accounted per-user. This page outlines how the resource accounting and quotas work and what the rationale is.

The resources consumed by a message that has been received from the kernel, is accounted on the receiving peer as the peer is in control of when to receive new messages and when to release their resources. The challenge comes with accounting the resources consumed by a message that has been delivered, but not yet received.

## The naive approaches

Let's first consider the two obvious options and why they do not work.

### Accounting on the receiver

The receiver has no control over what messages may be sent to it. It could therefore easily be starved of resources by one malicious or broken peer simply flooding the receiver.

### Accounting on the sender

The sender can not know when nor induce the recipient to dequeue messages. The sender could therefore easily be starved of resources by having a malicious or broken peer simply receive and never dequeue messages from the given sender.

## The chosen approach

In the end we settled on a combination of the two above solutions. Each receiver has a limit on the total amount of each kind of resource it may consume, and each sender may consume some of the resources of each of its destinations. We employ a quota logic per receiver-sender pair to determine how much of a receiver's available resources a given sender may consume.

### Half-the-remainder

A sender may consume half of the available resources not consumed by anyone else.