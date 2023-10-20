# Async Morph Updates

Using Async updates doesn't considerably limit Morpher's functionality, however it does considerably limit the ways you can achieve that functionality.

## Limitations

These functions may not be used:
* `SetMorpherValueByClass`
* `SetMorpherValue`
* `SetMorpherUpdateMode`
* `SetMorpherUpdateFromCurveName`

## Methodology

Despite the loss of value setting functions, you can achieve the same thing another way.

Of course, you can add curves to animations, which is the intended use-case a lot of the time.

However, if you want to drive the morph values programmatically as you would with `Sync` updates, the way to do this is by using the `Modify Curve` node available to Animation Graphs.

You still lose the ability to change the curve a particular morph updates from during runtime, however you can simply have multiple morphs with different hard-set curve names instead.

TODO