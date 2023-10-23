![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

TODO DEVNOTE there is a comment linking to this page in anim graph

_Async is in `EXPERIMENTAL` stage. Beginners beware._

Using Async updates doesn't considerably limit Morpher's functionality, however it does considerably limit the ways you can achieve that functionality.

## Limitations

These functions may not be used:
* `SetMorpherValueByClass`
* `SetMorpherValue`
* `SetMorpherUpdateMode`

## Methodology

Despite the loss of value setting functions, you can achieve the same thing another way.

### Anim Curve

Of course, you can add curves to animations, which is the intended use-case a lot of the time.

### Modify Curve

If you want to drive the morph values programmatically as you would with `Sync` updates, the way to do this is by using the `Modify Curve` node available to Animation Graphs.

**IMPORTANT** The curve MUST exist on the skeleton or it will not work.

TODO