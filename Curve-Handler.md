![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

_Requires Morpher version 2.0.0 or higher_ 

# Curve Handler
`UMorpherCurveHandlerComponent` can be added to an actor to provide functionality for getting and setting morph values with getter and setter functionality similar to `UMorpherSet` while using a `TMap<FName, float>`. This also includes callbacks when values change.

This is a significant quality of life improvement when using `Asynchronous` updates via the "Modify Curve" anim graph node.

To use this component, simply add it to your actor. Not much else should be needed (but do check the available properties on the component). From there, use `Get Component by Class` in your animation blueprint and cache the resulting component, then you can access the `TMap<FName, float> MorphMap` on update to feed to the "Modify Curves" anim graph node.

Be aware that `UMorpherCurveReplicatorComponent` extends `UMorpherCurveHandlerComponent`, you should not add both. Add the former if you are using Morpher's [replication system](https://github.com/DrowningDragons/Morpher/wiki/Replication).