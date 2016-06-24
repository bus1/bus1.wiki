An IPC system should be predictable and should not introduce any ambiguities into the system. In particular, the order in which messages are delivered should be well-defined and should make intuitive sense without knowing the internals of the system. An IPC system should also be performant and scalable, which may be at odds with predictability.

This document sets out what requirements we place on the message ordering in bus1, and outlines how they are implemented.

## Behavior

From the point of view of userspace, one may think of the message ordering being determined as if the whole system had one global lock, ensuring that only one message transaction took place at any given time. With only the one small quirk that completing sending a message does not ensure it is ready to be received, there may be a small delay. In practice, there is no global lock, nor any global synchronization of any kind, but it may still be a helpful intuition.

The behaviour of the system may be summarized in three concepts: /consistency/, /causality/ and /locality/.

### Consistency

The bus should not introduce any ambiguity which may lead different peers to observe the system in different ways. In particular, the order of multicast messages must be consistent. If two peers multicast one message each, then any two peers receiving both messages must always receive them in the same order.

### Causality

If one event happens before another (in the sense of Lamport), then that should be reflected in the order of messages. For instance: if the sending of one message completes before the sending of another starts, then they should be ordered accordingly. Or if a message is received before another is sent, they should be ordered accordingly. Due to the possibility of side-channel communication, this rule should apply even across peers. I.e., if one peer finishes sending one message before another starts, the former may send a side-chennal signal to the latter causing the latter to send the message, so it is important that also this ordering is respected.

### Locality

No global synchronization. Each queue has a set of operations, each of which are considered to be atomic (protected by a per-queue lock) and each of which may at most have a cost of `O(log(n))` in the number of queued messages, but that is the only synchronization taking place. No queue lock is held for anything other than queue operations, and no queue lock is held under another.

## Implementation

Naively, one could imagine queues simply being implemented as FIFOs. Though without some sort of synchronization, that contradicts our requirements. For instance:

* the delivery of one multicast could "overtake" the delivery of another (even if the destination peers were visited in the same order) and hence inverting the order of the messages different peers observe; and
* one queue may receive one instance of a multicast message and successfully send a reaction to it to a third peer, before that peer receives its instance of the original multicast message.

Instead of basing the message order on the order of delivery, it is based on 'timestamps' stamped on each message. In this way, a total order is implemented on all messages, allowing them to be compared independently of the order of delivery.

The idea is based on Lamport clocks (though adopted for multicast). The scheme is unlikely to be unique, though we did not yet find anything in the literature precisely matching the semantics we want (any references would be welcome).

### Timestamps

Each queue has a local clock, which can be fast-forwarded to be synchronized with other clocks (though never rewinded), and which may be ticked to advance and assign a locally unique timestamp to an event.

When a message is sent, the clock on the local queue is ticked, and the resulting timestamp (which is unique for the sending queue) is stamped on the sent message. Based on this, the order of any two messages received on a queue may be determined by first comparing their timestamps, and if they happen to coincide (the timestamps are only guaranteed to be unique per-sender), the total order is ensured by secondarily ordering the messages by their sender (the pointer to the queue taken as an unsigned integer, but this could be any unique and stable per-sender number).

### Synchronizing the clocks

Ticking the clock of the sending queue ensures that messages sent from the same queue are ordered accordingly. However, we also need that a message sent from a queue after a message received on that queue, should be ordered against each other correctly as well.

In order to achieve this, after obtaining the timestamp for the message from the sending queue, all the receiving queues are synchronized, by fast-forwarding their clocks to the timestamp in question (in case they are behind) before queueing the messages. This ensures that any timestamp acquired from a clock, after a message has been queued on the associated queue is guaranteed to be higher than the timestamp of the message in question.

Note that it is crucial to first synchronize all the clocks, before starting to queue messages, as otherwise there could be side-channel communication between the destinations causing the receipt of a message instance on one queue to cause the sending of a message on another of the destination queues with a lower timestamp than the incoming message.

### Blocking the queue

Knowing how to order messages is only sufficient if you know you have all the relevant messages to compare. When dequeuing a message, the one with the lowest timestamp should be dequeued first, but without any further synchronization, it may be that there are other messages with even lower timestamps in-flight that are yet to arrive at the queue, so waiting a bit would give a different result.

This problem is solved by allowing the queue to be "blocked" at a certain timestamp. There may be any number of blocks in place and the effect is that no message can be dequeued if it is preceded by a block. Before obtaining the timestamp for a message, we go through all the destination queues and blocks them at their current timestamp and collect the maximum of all the timestamps. The sending queue is then synchronized to this maximum timestamp before being ticked. Once the message is queued the corresponding block is removed.

As any block is placed after all messages already on the queue, and any message is placed after its corresponding block, we know that if a message is not preceded by any block, it is not possible that any future queued message has a lower timestamp. It therefore follows that if the first message on a queue is not blocked, it is ready to be dequeued.

### Algorithm

Bringing it all together, the algorithm works as follows:

 * place a block on each of the destination queues, and collect the maximum of their current timestamps;
 * synchronize the sending queue to this timestamp;
 * tick the sending queue and assign this timestamp to the message being sent;
 * synchronize each of the receiving clocks to the message's timestamp;
 * queue the message on each destination queue and remove the corresponding block.