Adding a lighting mechanic within OctoberProject is complicated by 2 factors:

1. World mutation execution is highly parallel so making dependent changes to state within one tick is not generally possible
1. Since the world has infinite height, it is not generally possible to know what block has direct sky light visibility


## Traditional approach

Other projects typically handle changes to a static lighting model using a breadth-first flood-fill kind of approach with checks on existing lighting values to bound its decisions.

In this approach, adding a light source walks the surrounding blocks until the light value dims to 0 or until a block with higher value is encountered.  Removing a light source is done similarly but spreads darkness instead of light until it finds darkness or a block with a higher than expected value (meaning it is lit by something else - requiring it to re-spread its light).  Adding and removing non-source blocks is handled much the same way, just backward (adding a dark block is much like removing a light block).

This approach can't be directly applied in OctoberProject since the termination conditions for the search involve checking values within the same pass as they are written.  Multiple lights being changed in the same tick wouldn't be able to see each other like they can in a purely synchronous and in-order system.


## Proposed solution to light updates

(this section should be considered a living document)

It would be possible for each light block change to run this same algorithm, as though they were in a traditional system, but use it to create mutations to set block light value and enqueue those for the following tick (this way, they still only happen if the original change was applied).


### Saturating self-scheduling

Note that this may still result in confusion since multiple changes could send such a "set light level" mutation to the same block within a given tick and they would likely be conflicting.  While no mutations can normally be scheduled from within the current tick _into_ the current tick, it may be possible for a single block to schedule some kind of "saturate data" operation onto itself for the very end of its current tick (as this wouldn't break the visibility rules since it is only talking to itself).  This would allow it a way to resolve such racy or conflicting changes (since once the block has seen all of them, it can determine a reasonable interpretation).


### Potential problems

This approach could potentially mean that the block must redo all of the lighting applied to it in order to order to make sense of the change, correctly.  This is especially true if only changes which modify the light level are reported.  Consider the case where a light source and a solid block are applied in the same tick and a block now in the shadow would only see the update from the new light.  This would actually mean discovering the light sources by running the search in reverse (instead of counting down light, counting up some kind of _gloom_).

Unless these cases can be well-constrained, this creates an `n^2` complexity problem where each changed block would need to find each influencing block.


## Proposed solution to sky light

Technically, the sky light problem due to infinite height is only an issue since we don't know if there is something opaque not-yet-generated above us.  This means that the cuboid generator could provide this information at the time of cuboid generation.

This sky light information could be stored in the cuboid or as some kind of out-of-band meta-structure, since it is already purely 2-dimensional.

Note that there is also some consideration required for infinite depth, not just height, since the lowest solid block in the loaded cuboids could be broken meaning that the highest block with sky light wouldn't be a specific value but something _below_ another value, to be determined later.

This would potentially lead to bizarre situation, no matter how it is handled, if there is an unknown area above what is currently loaded, but below what the height map shows.  However, these corner-cases would be unlikely to happen often or be "game-breaking".