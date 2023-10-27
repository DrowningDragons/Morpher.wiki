![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

## Morpher Set

A Morpher Set is a container of Morphs.

It also contains the bulk of the functionality pertaining to the external manipulation of Morphs such as setting their Morph Value.

## Morpher Morph

A Morph is either a Blueprint or C++ class that overrides `OnUpdateMorph()` to define the Morphing logic that is applied when the Morph is executed.

## Morpher Interface

Exists for the sole purpose of returning the Morpher Set.