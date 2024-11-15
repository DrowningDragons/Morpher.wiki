![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

### 2.2.0
* 5.5 Support (no changes required, updating plugin version to upload for FAB)
* Quality of Life Improvements for User-Error in Setup
	* Add Toast notifications when Morpher fails due to user-error in setup
		* Helps alleviate confusion when nothing happens in PIE
	* Notify when attempting incorrectly to modify a default MorpherSet (vs an instanced Morpher Set)
	* Notify attempts to set Morph Value when MorpherSet is not initialized
		* You can disable these if undesired by setting bWarnWhenNotInitialized to false on the MorpherSet

### 2.1.1
* Fixed a bug (or typo) where checking CVar on gamethread instead of anythread resulted in a crash

### 2.1.0
* UE5.4 support

### 2.0.1
* Replaced incorrect `INDEX_NONE` checks with `UINT8_MAX` checks

### 2.0.0
_Replication - [Read the guide here for instructions](https://github.com/DrowningDragons/Morpher/wiki/Replication)_

_Curve Handler - [Read the information here](https://github.com/DrowningDragons/Morpher/wiki/Curve-Handler)_

This version has quality of life changes, but primarily it is an update that adds efficient and thorough replication to Morpher.

_Note: Replication in Morpher is opt-in and requires specific steps to enable it. It will not interfere with your own project-specific replication unless you specifically ask it to._

**Breaking:** This version introduces MorphValue clamping which is mandatory for float compression and enabled by default. If you don't want this, disable `UMorpherSet::bClampMorphValue`

#### Core Changes
* Added `UMorpherCurveComponent : public UActorComponent` to handle `EMorpherUpdateSyncMode::Async` updates
	* Offers functionality similar to getting and setting Morph Values on the `UMorpherSet` or `UMorpherMorph` but for a `TMap<FName, float>` that the anim graph uses with `Modify Curves` anim graph node
	* Error checking for common things that can be missed when doing it manually
	* `OnMorpherValueUpdated` callback
* Added event delegates for `UMorpherSet` that you can bind to
	* `OnMorpherSetMorphValueChanged`
	* `OnMorpherSetInitialized`
	* `OnMorpherSetDeinitialized`
	* `OnMorpherSetMarkedForDestroy`
* Added event delegates for `UMorpherMorph` that you can bind to
	* `OnMorpherValueChanged`
* Added `UMorpherSet::MaxMorphValue` and `bClampMorphValue` to clamp morph values, this is required for networked float compression
* `uint8` indices assigned to each `UMorpherMorph` on initialization that can be used to access or reference morphs
* Added index-based getters and setters to `UMorpherMorph` (eg. `SetMorpherValueByIndex`)
* Added settings to `UMorpherSet` for float compression
* Added significant demo assets specific to this release, see `Morpher Content/DemoV2`
	* Renamed `Morpher Content/Demo` to `Morpher Content/DemoV1`
	* DemoV2 does not make DemoV1 obsolete, these assets demo the `UMorpherCurveComponent` and replication functionality

#### Replication
* Added `MorpherReplicationTypes.h` library
	* `FMorpherReplicationArray : public FFastArraySerializer` serialization (fast delta replication of Morph Values)
	* `FMorpherCompressToByte` etc. for Float Compression
		* See `UMorpherSet::FloatCompressionLevel` to select between byte (`uint8`), short (`uint16`), or long (`uint32`) compression
	* `FMorpherMultipleMorphs_Byte` etc. for compressing an array of morphs and their values (so they can be sent in a single RPC)
* `UMorpherReplicator : public UActorComponent` for core Morpher replication functionality that utilizes the `MorpherReplicationTypes.h` library
* `IMorpherReplicatorInterface` is used to request that the owning actor or component sends RPCs; this can be utilized to bypass the replication overhead of `UActorComponent` too (read the guide linked above)
* `UMorpherReplicatorComponent : public UActorComponent, public IMorpherReplicatorInterface` is a component that when added to an actor running Morpher will automatically handle the replication of any changes in MorphValues
	* Sends them to the server from the AutonomousProxy 
		* Option to send automatically, either as reliable or unreliable, or call a function on `UMorpherReplicator` manually
		* Optional float compression specifically for Unreliable RPCs settable on `UMorpherSet::FloatCompressionLevelUnreliableRPC`
	* Replicates them from the server to SimulatedProxy
		* Optional float compression settable on `UMorpherSet::FloatCompressionLevel`
* `UMorpherCurveReplicator : public UMorpherReplicator` derived `UMorpherReplicator` with changes required for handling `TMap<FName, float>` instead of `UMorpherSet::Morphs`
* `UMorpherCurveReplicatorComponent : public UMorpherCurveComponent, public IMorpherReplicatorInterface` is an alternative version of `UMorpherReplicatorComponent` specifically for using `UMorpherCurveReplicator` instead of `UMorpherReplicator`

### 1.1.0

* Added caching for drastic performance gains for any Morphs that don't need to run their logic each frame, [read here to learn how to use it](https://github.com/DrowningDragons/Morpher/wiki/Cache-Modes)
* Added Blueprint-Exposed helper functions to access Actor/Pawn/Character specific information during runtime to assist Morph logic (see `UMorpherMorph::GetMorpherOwnerCharacter`, `UMorpherMorph::GetMorpherOwnerPawn`, `UMorpherMorph::GetMorpherOwnerActor`
* Added `UE_INLINE_GENERATED_CPP_BY_NAME` compiler optimization to all relevant .cpp
* Added MorpherLib.cpp and moved all definitions out of class scope

### 1.0.3
* Added additional validity check

### 1.0.2
* Added missing bone validity check

### 1.0.1
* Fixed bug where 0.0 time dilation was interfering with Morpher

### 1.0.0
* Initial Release