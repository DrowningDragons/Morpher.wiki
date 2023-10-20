# Async Morph Updates

_Async is in `EXPERIMENTAL` stage. Beginners beware._

Using Async updates doesn't considerably limit Morpher's functionality, however it does considerably limit the ways you can achieve that functionality.

## Limitations

These functions may not be used:
* `SetMorpherValueByClass`
* `SetMorpherValue`
* `SetMorpherUpdateMode`

## Methodology

Despite the loss of value setting functions, you can achieve the same thing another way.

Of course, you can add curves to animations, which is the intended use-case a lot of the time.

However, if you want to drive the morph values programmatically as you would with `Sync` updates, the way to do this is by using the `Modify Curve` node available to Animation Graphs.

TODO