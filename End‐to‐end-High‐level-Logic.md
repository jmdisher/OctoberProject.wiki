This is meant to be a basic summary of how data flows through the system.  Last updated for [v1.15](https://github.com/jmdisher/OctoberProject/releases/tag/v1.15).


## Terms

* Entity - A client's "player" within the world, defining what they can do and what they can see.
* CreatureEntity - The creatures within the world which are controlled by the server.
* PassiveEntity - An object in the world which is not controlled by anything and merely obeys physics while resting or moving in the world.
* Block - A single block in the world.
* Cuboid - The logical unit of how the world is stored and updated:  A 32x32x32 collection of blocks.
* Action - A change to apply to an Entity of CreatureEntity.  These typically originate from within the entity, and are used for things like movement, but can also come from other sources (to take damage, for example), or could be operator commands (teleportation, for example).
* SubAction - When the action is a movement type, it can also include a SubAction to execute at the beginning of the action.  This is how things like jumping, attacking, or using items is applied.
* Mutation - A change object to apply to a block.
* Speculative Projection - The name given to the client's perspective on the world which includes a partial copy of the server's state (shadow state), with local changes applied on top of it (projected state).
* Movement Accumulator - The name given to the container of not-quite-complete actions on the client.  User inputs are collected here until enough time has passed for them to be packaged as full actions and sent to the Speculative Projection (as a movement action must take the full time of a server tick).  Logically, one can consider the Movement Accumulator "on top" of the Speculative Projection in that they both do the same thing but the Movement Accumulator does it in smaller units.


### Local user interacts with the game within a frame

User inputs are interpreted and sent to the Movement Accumulator to change the user's perspective of the world.  Once at least a full server tick of time has been accumulated, and there are local movements collected, a full action is created and submitted to the Speculative Projection.

The Movement Accumulator then resets and applies whatever spill movement it still has.


### Client submits an action to Speculative Projection

Clients can only change the world by submitting an _action_ to the server.  Locally, this action is applied to their own Speculative Projection of the world state.  Any follow-up mutations or actions are run directly against this projection so the local user always sees what is "current".

If the change applies cleanly, it is assigned a _commit number_ and sent to the server.  If not, it is dropped by the client.


### Server receives an action

The server receives an action from a client and schedules it against their entity in the following tick.

The tick processing is done in parallel across many threads.  To avoid extraneous locking and data sharing, an action can only see the current state of its target entity and a mutation can only see the current state of its target block.  Both only have read-only access to the previous tick snapshot of the rest of the world.

If the action applies cleanly, any changes it made to the entity will be scheduled to be sent to the clients.  Any follow-up mutations or actions are scheduled for the following tick.  This means that it is not possible to force 2 dependent operations to run within the same tick or atomically.


### Client receives a list of changes at the end of a server tick

A client receives a list of changes to the world applied by the server within a tick, along with the last commit number which was applied from this client.  These will be snapshots of the state of updated entities and updated blocks.  This will include the consequences of the actions sent by all of the clients, follow-up mutations and actions, or other server-originating actions or mutations.

The client's Speculative Projection applies these changes to its shadow state of the server to update it.  It then rebuilds its projected state by re-applying any local actions with a greater commit number to this shadow state.


## Discussion

This allows the clients and server to be kept in sync while allowing each client to maintain a speculative set of changes applied to its local state.


### A note about Copy-On-Write

The core of the OctoberProject logic engine is designed around the data model being entirely copy-on-write.  This means that read-only access to previous snapshots is trivially available (for parallel logic in the next tick, but also network-level buffering and storage write-back).  This mechanism also makes detecting deltas between snapshots feasible as instance-comparisons can be used at every level of deep data structures.


### How does this apply to single-player?

Technically, there has never been a "single-player OctoberProject".  The entire design is based around client and server perspectives of the world.  This means that even a single-player game still starts a local server and connects to it over the loopback network device.

