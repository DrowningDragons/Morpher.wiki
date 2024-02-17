![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

_Requires Morpher version 2.0.0 or higher_ 

# Curve Handler
`UMorpherCurveHandlerComponent` can be added to an actor to provide functionality for getting and setting morph values with getter and setter functionality similar to `UMorpherSet` while using a `TMap<FName, float>`. This also includes callbacks when values change.

This is a significant quality of life improvement when using `Asynchronous` updates via the "Modify Curve" anim graph node.

Be aware that `UMorpherCurveReplicatorComponent` extends `UMorpherCurveHandlerComponent`, you should not add both. Add the former if you are using Morpher's replication system.