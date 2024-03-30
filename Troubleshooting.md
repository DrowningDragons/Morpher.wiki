![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

_This will increase as common issues come to light_

## Nothing is happening when I set a morph value

An important step was likely missed. Ensure that you have assigned your animation blueprint which contains morpher nodes to your mesh.

If you are calling `Set Morph Value` on Begin Play then Morpher Set may not yet be initialized. Instead use the Morpher Set's `OnMorpherSetInitialized` event.

## Morpher stops working after changing set

Ensure your Morpher node(s) have `bCanChangeMorpherSetDuringRuntime` enabled

## My Morph doesn't run when value is 0.0

This is by design to reduce CPU overhead

You can enable this on each individual Morph `ExecuteMorphWithZeroValue`

## When applying Pelvis Size morph my montages blend the feet through the ground

Actually, this isn't an issue with Morpher specifically, the change to the pelvis dimensions exponentially increases the difference in pose resulting in this issue. As such, there is nothing for Morpher to fix.

Solution: Inertialization blending handles this significantly better! Its actually cheaper than Standard Blend, too.