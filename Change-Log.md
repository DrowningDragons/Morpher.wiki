![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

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