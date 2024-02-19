![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

_Requires Morpher version 2.0.0 or higher_ 

***Replication in Morpher 2.0.0 is experimental, please report outcomes via [Discord](https://discord.gg/rk3VRYv)***

# Foreword
Morpher's replication techniques are extremely efficient and performant, significant development time and expertise went into creating the functionality. This maintains Morpher's high standard and also allows for scenarios where significant amounts of data are sent in short periods of time.

If you require replication, you must follow this guide, Morpher does not replicate out of the box as a lot of multiplayer projects won't require it at all.

Morpher's replication uses a `uint8` to identify the specific Morph, the `UMorpherMorph*` or class is not replicated due to the high cost.

You should also watch the [Tutorial Video V2](https://youtu.be/i3nWQ3kEZis) which discusses Morpher's replication.

# Limitations
* Morph Values must be clamped to `UMorpherSet::MaxMorphValue`. This is required for float compression. Disabling `UMorpherSet::bClampMorphValue` will have erroneous results and fail `ensure`.
  * `UMorpherSet::MaxMorphValue` does not want to be set to a higher value if you can help it because it will reduce compression accuracy.
* Because `uint8` is used, no more than 255 morphs can be replicated (without modifying Morpher to accept a `uint16` or `uint32`).
* Because Morphs are replicated via a `uint8` index into an array, changing `UMorpherSet` during runtime may be erroneous and you will need to handle this manually by ensuring changes to morphs don't occur during the set change.

# Do I need to add Morpher's Replication?

Even if you're making a multiplayer game, you might not need to use Morpher's replication.

You will need replication if:
* The player needs to tell the server what their chosen values are (eg. Character Creator)
* The player can make changes to their morphs via UI or input (or anything the server needs to be 'told' about)

You won't need replication if:
* BeginPlay sets the MorphValues to specific values that are set during construction instead of during runtime based on non-replicated parameters
* The character triggers a change in MorphValues by moving into something (the triggering event would have been replicated already)
* Animations are driving MorphValues via Curves (the playing of the animation would have been replicated already)
* It is changed via a GameplayAbility or GameplayCue, etc. (these systems are already replicated)

# RPCs
_README: This is extremely important_

MorphValues that are changed locally can be automatically sent to the server via RPC, however please note that this requires an `APlayerController` in the owner chain, usually resulting from `APawn` possession. Please plan accordingly; anything changing `MorphValue` locally must have an `APlayerController` possessing the calling actor so that there is a valid net connection. The output log will display a warning if you violate this rule, so if something isn't working, look for it.

By default the included Morpher Replication Systems automatically send any changes to `MorphValue` using unreliable RPC. If you change this to reliable RPC then you can guarantee the information reaches the server (and therefore replicates to simulated proxies).

However, changing to reliable could swamp the connection. If you are only making the odd change, then it would make sense to set to reliable.

But if you can see other players customizing their characters using UI sliders in realtime, then leave it as unreliable otherwise you will completely swamp the connection, which could result in unstable networking conditions.

If you leave this set to unreliable, which you often should, then once you have finished making any changes to MorphValues, it would be sensible to manually instruct the system to send the morphs using a reliable RPC by calling `UMorpherReplicator::K2_SendAllMorphsToServerReliable`

# Morpher Replication Systems
You may want to read the Class Overview below first.

Morpher's core replication functionality is provided via `UMorpherReplicator : public UActorComponent` but it does not perform any replication itself, instead it makes calls via an interface to send RPCs and the owning actor or component will perform the replication. You can see this in effect by looking at `MorpherReplicatorComponent` or `AMorpherReplicatedCharacter` as an example.

The options provided for your use are classes that wrap the `UMorpherReplicator`.

## Option A: Actor Component
This is the easiest option. Add the component to your character blueprint and viola, it replicates!

If you are using `Synchronous` updates you will need `MorpherReplicatorComponent` and if you are using `Asynchronous` or curve based updates you will need `UMorpherCurveReplicatorComponent`.

Make sure to check the settings and read the tooltips, they are not covered here.

## Option B: Included Actors
Using these included actors avoids the 4 byte identifier + 1 byte footer that is used to identify which `UActorComponent` is replicating.

The following actors are included: `AMorpherReplicatedActor`, `AMorpherReplicatedPawn`, `AMorpherReplicatedCharacter`

And curve-based versions of the same classes: `AMorpherCurveReplicatedActor`, `AMorpherCurveReplicatedPawn`, `AMorpherCurveReplicatedCharacter`

## Option C: Custom Actors (C++)
It is not always feasible or simple to use the included classes from OptionB, however you can simply copy/paste the code from these into your own project.

# Can I use my own replication system instead?

Yes. If you have project-specific needs then you can build your own replication and the included classes should give you some insight on how you can achieve this.

Morpher's replication systems will never fight your project-specific systems because Morpher's replication needs to be added specifically/intentionally.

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

## AMorpherReplicatedActor, AMorpherReplicatedPawn, AMorpherReplicatedCharacter
These actors can either be utilized directly or used as an example of how to add Morpher replication to your own character.