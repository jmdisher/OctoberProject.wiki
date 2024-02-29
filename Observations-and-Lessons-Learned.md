Since my background isn't in game development, I figured I would list some of the things I have learned over the course of this project.  For context, my background is systems development, so quite different from this.


## 1) It isn't a replicated state machine

Originally, I though that a good way to look at the client-server dialect would be along the lines of a replicated state machine.  For background, a replicated state machine is when a sequence of deterministic commands are run against every node in a distributed system, meaning that all of them become eventually consistent.

In this case, I figured that the clients could submit commands to the server (much like they do in a normal distributed system) but that they could also receive the authoritative command order from the server, much like a passive replica would in a conventional distributed system.

This idea mostly worked but became a problem when I realized that the server views the superset of the world seen by all clients, but they each only see what is near them.  Since the commands are allowed to read other parts of the world than just what they are changing, it means that the same command might see a value on the server but a null on the client, leading to a divergence in behaviour.

**Conclusion**:  Clients send commands but the server will only send the consequences of those commands (and follow-on commands) as idempotent "state set" messages.

This will also make network optimizations far easier to implement in the future as any given type of message not yet sent can just be replaced by a later message of the same type.


## 2) Think "incremental actions" to simplify considerations of time

A big area of confusion, earlier in development, was in how to account for the divergence of how "time" is considered on the client versus the server.  The client acts in real time while the server acts in discrete windows of abstract time.  While these ultimately sync up, they are very different within a given moment.

Originally, this meant that commands which take time (such as moving or crafting) were being described as large time units, sent to the server as single big commands.  For example, a crafting operation which would take 2000 ms would be sent as a command saying that the user was busy for 2000 ms.

This created complexity on the server as it meant that it needed to schedule an entity as "busy" for potentially many game ticks, in which time not much could happen to them.  Similarly, it created complexity and a poor experience on the client as the client needed to essentially "freeze" or "cancel" this operation before doing anything else.  The obvious area where this became bizarre is if another player broke a block underneath you:  You couldn't fall until you finished doing what you were doing (very Looney Tunes).

**Conclusion**:  Treat all operations as either instantaneous or incremental, treating the current fragment of the operation as "completed before now" not "pending into the future from now".  This required adding some additional state (the entity now needs to know its "progress" in some operation) but means that other clients can see the action as it is happening (as opposed to after it is done) and any other operation can be interleaved with it.

The server just has a budget of how much an entity can do within a given logical tick and will schedule items until that budget is full (also allowing for partially-complete "in progress" actions to avoid slack in the budget).  This also made detecting when a client is flooding the server or too far behind far easier:  If the backlog of not-yet-scheduled operations is too long, disconnect them.

This will also allow client-side network optimizations in the future where it can coalesce outgoing packets which haven't yet been sent.