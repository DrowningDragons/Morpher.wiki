![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

TODO

Morpher wasn't thrown together at random nor by guess-work, everything has a specific place and is intended to cover a specific usage scenario.

Any part of Morpher that you aren't familiar with, is going to cripple the results you can achieve or make it difficult to work with.

## The Beginning

It is easy to think "I will make an anim node that changes character proportions", but that's only the very beginning of the matter.

First, IK bones don't move along with the rest of the skeleton.

Then, Montages blend away the Morpher node when they play on a Slot node.

And if you copy the IK bones back over after Morphing, if you're using animation warping techniques such as Stride Warping or Orientation Warping that specifically modifies the IK bones prior to where Morpher would *usually* be applied, then Morpher would have ended up overwriting these nodes.

That leaves us with 3 issues.

## Issue 1: Solving Montages

One of the most complex aspects of Morpher is how it handles Montages.

Lets visualize this with some basic math. If a montage blends in to 0.5 (half way), then Morpher must now be blended down to 0.5 also.

Now, in theory, if another node *knew* that a slot was blending Morpher away, it could then apply *another* Morpher over the top, for the amount that it has been blended away.

This is effectively what Morpher does - if it detects the `Local to Component Space` node that it is connected to is then connected to a Slot node, it will change it's behaviour drastically, and apply the logic above.

Thanks to this behaviour, Morpher can apply while montages are active!

However, there is one remaining issue: `Layered Blend Per Bone` used for UpperBody slot in particular. Thus, Morpher can also detect when its a `Layered Blend Per Bone` with a single Slot connected, and it even retrieves the BlendWeights that the Slot used to blend out usually the lower body and blends morphs back in on a per-bone basis.

Thanks to *this* behaviour, Morpher can apply while montages are active on slots that have been blended out partially, thereby achieving full montage support.

And finally, one minor issue remains; Morpher sometimes has no place to go other than next to a Slot or Blend, thus the `Morpher: Bypass Montage` node was born, simply connect it before the `Local to Component Space` node to prevent Morpher from detecting the Slot or Blend.

## Issue 2: Solving IK

Morpher has an option to Copy IK Bones. And usually, you should use it.

However, if you want to do this at a later part in the execution - or heck, use it without using Morpher at all to fix the animations that don't have IK snapped to the FK bones - then there is a `Morpher Copy IK` node available for you.

And now, when Morphing the skeletal mesh, the IK bones are moved along with it!

Except, when it comes to stride warping or orientation warping, this is actually overwriting those changes.