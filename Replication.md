***THIS PAGE IS A WORK IN PROGRESS, IGNORE IT, THE VERSION DOES NOT YET EXIST***

![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

***THIS PAGE IS A WORK IN PROGRESS, IGNORE IT, THE VERSION DOES NOT YET EXIST***

_Requires Morpher version 2.0.0 or higher_

# Foreword
Morpher's replication techniques are extremely efficient and performant, significant development time and expertise went into creating the functionality. This maintains Morpher's high standard and also allows for scenarios where significant amounts of data are sent in short periods of time.

Morpher's replication uses a `uint8` to identify the specific Morph, the `UMorpherMorph*` or class is not replicated due to the high cost.

# Limitations
* Morph Values must be clamped to `UMorpherSet::MaxMorphValue`. This is required for float compression. Disabling `UMorpherSet::bClampMorphValue` will have erroneous results and fail `ensure`.
  * `UMorpherSet::MaxMorphValue` does not want to be set to a higher value if you can help it because it will reduce compression accuracy.
* Because `uint8` is used, no more than 255 morphs can be replicated (without modifying Morpher to accept a `uint16` or `uint32`)

# Class Overview

## UMorpherReplicator : public UActorComponent
This component contains the core functionality behind Morpher's internal replication systems.

It makes use of `FMorpherReplicationArray : public FFastArraySerializer` for efficient delta serialization of replicated morph values.

This component does not replicate, it makes calls using `IMorpherReplicationInterface` to request RPCs to be sent from the local client to the server, and the owner is responsible for replication of the `FMorpherReplicationArray` to send morph values from the server to simulated clients.

Accessing this component provides access to RPCs that can be called manually.

## UMorpherCurveReplicator : public UMorpherReplicator
Handles replication of a `TMap<FName, uint8>` used with Morpher for Async updates via the `Modify Curve` anim graph node. `UMorpherCurveReplicator` is only compatible with a `UMorpherCurveComponent` (see `UMorpherReplicatorCurveComponent`).

## MorpherReplicatorInterface
This interface is used by `MorpherReplicator` to instruct the owning `UActorComponent` or `AActor` to send an RPC.

This is used for two reasons. First because it means that replication is not tied to any specific component or actor allowing for project-specific derived implementations. Secondly because when replicating a `UActorComponent` an additional 4 bytes to identify the component that is replicating as well as an additional 1 byte for the footer is replicated along with it, and this allows us to create actor-based implementations to avoid the overhead.

## UMorpherReplicatorComponent : public UActorComponent, public IMorpherReplicatorInterface
Add this component to your actor and it will handle the automatic sending of morphs to the server as well as the replication to all simulated clients.

This component is only used when `SyncMode==Sync` on the Morpher Anim Graph Node and `UpdateMode==EMorpherMorphUpdateMode::Value` on each `UMorpherMorph*`

## UMorpherCurveReplicatorComponent : public UMorpherCurveComponent, public IMorpherReplicatorInterface
Add this component to your actor and it will handle the automatic sending of morphs to the server as well as the replication to all simulated clients.

This component is only used when `SyncMode==Async` on the Morpher Anim Graph Node and `UpdateMode==EMorpherMorphUpdateMode::Curve` on each `UMorpherMorph*`