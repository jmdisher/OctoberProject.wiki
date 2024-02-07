This is meant to be a basic summary of how data flows through the system.


## Terms

* Entity - A client's "player" within the world, defining what they can do and what they can see
* Block - A single block in the world
* Mutation - A change object to apply to an entity or a block, changing the entity/block and potentially scheduling follow-up mutations
* Speculative Projection - The name given to the client's perspective on the world


### Client submits a mutation

Clients can only change the world by submitting a _mutation_ to the server.  Locally, they create this mutation and it apply it to their own _speculative projection_ of the world state.  Any follow-up mutations are run directly against this projection.

If the mutation applies cleanly, it is assigned a _commit number_ and sent to the server.


### Server receives a mutation

The server receives a mutation from a client and schedules it against their entity in the following tick.

The tick processing is done in parallel across many threads.  To avoid extraneous locking and data sharing, a mutation can only see the current state of the block or entity it is mutating and has read-only access to the previous tick snapshot of the rest of the world.

If the mutation applies cleanly, it is scheduled to be sent to the clients.  Any follow-up mutations are scheduled for the following tick.


### Client receives a list of mutations at the end of a server tick

A client receives a list of mutations which were applied by the server.  This can include mutations it previously sent as well as mutations from other clients or mutations originating as follow-up mutations executed by the server.

The client discards any local changes it has made to its speculative projection and applies all mutations from the server.

The client then attempts to re-apply any of the mutations it had previously applied to the speculative projection, dropping any which are covered by the commit number which was sent back from the server (as this commit number is per-client).


## Discussion

This allows the clients and server to be kept in sync while allowing each client to maintain a speculative set of changes applied to its local state.

NOTE:  This element of the design is planned to change in the 0.0-demo1 release since the client will only have a subset of the data the server has, meaning it won't be able to apply the same mutations with the same result (consider a mutation on the border of its vision trying to read a block beyond its vision).  To resolve this, the server will NOT send back the same mutations it ran, but "consequence summary" mutations.  The logic on the client will be the same, however.


### A note about Copy-On-Write

The core of the OctoberProject logic engine is designed around the data model being entirely copy-on-write.  This means that read-only access to previous snapshots is trivially available (for parallel logic but also network-level buffering and reversing speculative projection changes).  This mechanism also makes detecting deltas between snapshots feasible as instance-comparisons can be used at every level of deep data structures.
