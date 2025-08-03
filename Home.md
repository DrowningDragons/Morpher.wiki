![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

**[Morpher on Fab](https://www.fab.com/listings/f2b67f1b-97a9-4c74-9fc3-260fe789e3ab)**

**[Tutorial Video](https://youtu.be/sY7dgdVgQWM)**

**[Tutorial Video V2](https://youtu.be/i3nWQ3kEZis)**

**[Support Discord Server](https://discord.gg/rk3VRYv)**

***

## Frequently Asked Questions

### What is Morpher?

Morpher's primary purpose is to morph a skeletal mesh to achieve an interesting variety of NPCs, to allow players to customize their characters, or anything you can think of!

It is a small and clean plugin despite it's inherently complex internal nature.

### What is Morpher Not?

Morpher only modifies bones via Translation, Rotation, and Scale. It does not apply any morph targets or material parameters or textures. However, you can absolutely use the values you are passing to Morpher to drive these yourself! If you want to create The Hulk and have him hulk out, this is *exactly* how you would do it!

### Why do I want to buy Morpher?

Morpher is great for many use cases, such as:
* Character customization
* Driving character deformation with animations (eg. Squash/Stretch, enlarging a hand or weapon during an attack)
* Characters changing over time, eg. starving, growing, ageing, getting overweight after eating too much
* Adding variety to NPCs
* Shapeshifting, eg. transforming into The Hulk

If you want to alter your skeletal meshes via their bone transforms, its easily the best solution. Its clean, its efficient, its minimal, its beautifully commented and documented and created with designers in mind.

Morpher is designed to cover most if not every use-case, with full support for montages, runtime retargeting, copy pose from mesh, and so forth.

### Is Morpher easy to use?

VERY easy!

Morpher never becomes actually difficult to use. There are some use-cases that might get a little bit tricky to understand. Head on over to the [tutorial video](https://youtu.be/sY7dgdVgQWM) to see what a full setup actually requires.

Setup is really simple in most cases and there are many base morphs for you to use already, and if they don't do exactly what you want, duplicating them and modifying should be a cinch. Most of the use-cases are already covered by the base morphs, so you can use them as templates to create your own!

However, these base morphs are designed for UE5 Manny/Quinn. If your skeleton is different then they will need to be modified to support your skeleton.

### Will Morpher work with my Character?

If its rigged to UE5 Manny or UE4 Mannequin then YES!

If not, then almost definitely still a yes! Feel free to ask on [Discord](https://discord.gg/rk3VRYv).

If your character has different bone orientations (eg. not aiming along X axis, or different up axis to what Unreal uses), then at minimum you will likely want to change the axes used by the Morphs. But this is easy to do, and only takes a few quick tests in editor to adapt them.

### Does Morpher support Multiplayer?

Morpher has [complete replication support](https://github.com/DrowningDragons/Morpher/wiki/Replication) as of version 2.0.0. Because most multiplayer games don't actually need Morpher to replicate anything, and every project's replication needs are different, replication is in an opt-in basis with settings and functions to achieve your desired result.

Morpher's replication is exceptionally fast and efficient using `FFastArraySerializer` for delta replication. It has user-settable float compression (compress to byte, short, long). It can automate the sending of RPCs with user-settings to customize the behaviour. In many cases it is as simple as dropping a component on your character.

In most cases, animation - which includes morpher - is a reflection of the game world, so long as that game world is replicated then Morpher can simply represent that information without any further replication required.

### Does Morpher support Saving & Loading

Morpher 100% can be used with games that need to save and load data, but contains no code pertaining to this, because you would simply save the values yourself and apply them when you load the game. Easy!

### Does Morpher work with Attachments?

If you want to attach your weapon to the character's hand, Morpher 100% supports this and requires no additional steps whatsoever.

When setting up Lyra, no changes were needed, attachments worked as expected.

### Does Morpher support Runtime Retargeting?

Yes! Provided Morpher is running on the source mesh's anim graph, the morphed pose will actually get retargeted for you!

The only limitation is the scaling of the pelvis bone. It is likely Epic never foresaw a scenario where this would need to be scaled and thus never tested nor resolved it. However, the inability to scale the pelvis shouldn't reasonably impact a game in a meaningful way.

### Does Morpher support Copy Pose from Mesh?

Yes! Provided Morpher is running on the source mesh's anim graph, the morphed pose will actually get copied for you!

### Does Morpher work with montages?

Yes! Make sure to insert Morpher after the Montage slots, or they will overwrite Morpher.

### Can I use Morpher to Shapeshift?

Yes! There are two ways to make a character visibly change while playing the game.

First, simply change the parameters that are driving Morpher with some interpolation for a smooth transition. This setup can be a bit more involved, but it has the advantage of allowing transitioning from one shape to another shape.

Or, open up the anim graph and provide an alpha value or a bool value on the Morpher anim node to toggle the change. Optionally, if using a bool, you can add some interpolation here to save yourself from having to do it. Of course, this method implies the base pose has no morphs applied at all as we are transitioning from a disabled state to an enabled state.

### Can I change available Morphs during runtime?

Yes! MorpherSets contain all of the available Morphs and MorpherSets can be changed during runtime. See the [Tutorial](https://youtu.be/sY7dgdVgQWM?t=1036) for more information. 

### If I "Get Socket Transform" from a Skeletal Mesh Component, will it be the Morphed Transform?

Yes! You will receive the morphed transform, which means any traces you do based on socket or bone location will be the morphed location!

### Has Morpher been tested in packaged builds?

Yes! Prior to release, Morpher was packaged successfully for both Development and Shipping targets in 5.1, 5.2, 5.3 without issues.

### Does Morpher work with Lyra?

Yes! Morpher specifically used Lyra as a testing ground to ensure it works in an actual game environment with multiplayer, weapon attachments, etc.

### Does Morpher work with ALS?

Yes! Morpher was tested with [ALS-Community](https://github.com/dyanikoglu/ALS-Community) without issues. Just insert Morpher right before the `HandIK` and `FootIK` nodes near the end of the graph so that they are applied after the Morph for your attachments to work properly.

Ragdoll will blend away Morpher with the way it is setup, so move Morpher as well as the `HandIK` and `FootIK` nodes so they are applied after Ragdoll's Blend by bool node. Alternatively, if this causes issues, you can leave it how it is, and add an additional Morpher after the Ragdoll state machine.

However with the arm length morph applied at a high value when entering/leaving ragdoll the arms extend unnaturally; it is probable that this issue exists in ALS and the extended arms simply amplify it enough to make it noticeable. Morpher has been tested thoroughly with multiple nodes blending between each other without issue.

### Why does Morpher only support Win64? Will it work on my platform?

Morpher was developed on Win64 and lack of access to other platforms as well as continued testing on other platforms throughout development means that official support cannot be added.

However, it should reasonably work on any, and if it doesn't, ask on Discord for a fix!

### Does Morpher have good performance?

Morpher itself is exceptionally lightweight.

The bulk of the cost of running Morpher is always from evaluating the Morphs themselves (where it calls `OnUpdateMorph`).

It is possible to make morphs that are expensive. The most expensive morph that ships with Morpher is `Morph_Posture` - its doing a LOT!

The included arm and leg length morphs cost 3μs to update from C++ or 16μs to update from BP - For reference 1ms is 1000μs, and this cost is incurred on Worker Threads. It is as close to 'free' in terms of performance cost as anything can ever be.

[Watch the tutorial from here for optimization tips](https://youtu.be/sY7dgdVgQWM?t=1346)

Use `stat morpher` to see the cost by only adding the morph you want to test. Morphs don't evaluate with 0 value by default, so apply some of the Morph when testing.

### How does Morpher handle Physics Assets?

Physics Assets translate and scale along with the bones. Example:

![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/PhysicsAsset_01.png)
![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/PhysicsAsset_02.png)