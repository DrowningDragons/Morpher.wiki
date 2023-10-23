![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

TODO

## Scale Negation

## Rotation Negation

## Translation & Rotation Symmetry

If we want to move the `clavicle_l` and `clavicle_r` out 5cm, and we pass an `FVector` of `5,0,0`, they're going to move in the same direction `→ →` but we want them to move in opposite directions `← →`.

Rotation has the same need; if we rotate clavicles we generally want symmetrical rotation.

There are many ways you can solve this, so only one way will be offered here, it was chosen also because it can support characters with multiple limbs and vehicles with multiple wheels.

TODO