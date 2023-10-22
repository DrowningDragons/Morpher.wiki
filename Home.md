# Welcome to the Morpher wiki!

![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

***

_**[Morpher on the Marketplace](TODO)**_

_**[Support Discord Server](https://discord.gg/rk3VRYv)**_

***

## Frequently Asked Questions

### What is Morpher?

Morpher's primary purpose is to morph a skeletal mesh to achieve an interesting variety of NPCs, to allow players to customize their characters, or anything you can think of!

At it's core, Morpher is an animation pose. You can even think of it as applying an additive animation! Of course, Morpher is a lot more than that, the pose is generated procedurally rather than through an animation asset and is based on external data. It is a small and clean plugin despite it's inherently complex internal nature.

### What is Morpher Not?

Morpher only modifies bones via Translation, Rotation, and Scale. It does not apply any morph targets (aka blend shapes) or material parameters or textures. However, you can absolutely use the values you are passing to Morpher to drive these yourself! If you want to create The Hulk and have him hulk out, this is *exactly* how you would do it!

### Why do I want to buy Morpher?

Morpher is great for many use cases, such as:
* Character customization
* Driving character deformation with animations (eg. Squash/Stretch, enlarging a hand or weapon during an attack)
* Characters changing over time, eg. starving, growing, ageing, getting overweight after eating too much
* Adding variety to NPCs
* Shapeshifting, eg. transforming into The Hulk

If you want to alter your characters via their bone transforms for any reason, its easily the best solution. Its clean, its efficient, its minimal, its beautifully commented and documented and created with designers in mind.

Morpher is designed to cover most if not every use-case, with full support for montages, runtime retargeting, copy pose from mesh, and so forth.

### Is Morpher easy to use?

VERY easy!

Morpher never becomes actually difficult to use. There are some use-cases that might get a little bit tricky to understand. Head on over to the TODO section to see what a full setup actually requires.

Setup is really simple in most cases and there are many base morphs for you to use already, and if they don't do exactly what you want, duplicating them and modifying should be a cinch. Most of the use-cases are already covered by the base morphs, so you can use them as templates to create your own!

However, these base morphs are designed for UE5 Manny/Quinn. If your skeleton is different then they will need to be modified to support your skeleton. They expect a `spine_01` all the way through to `spine_05`, and the `spine_05` doesn't weight the chest and simply rotates the arms/neck/etc., which is something that Morpher takes advantage of. Feel free to jump in the Discord and show your character's skeleton if you are unsure of how much work or difficulty would be required.

Furthermore, while Morpher is a simple anim graph node, some more complex anim graph setups can have requirements that may be difficult to understand. Lyra is a good example of this because their locomotion poses. Read the TODO to learn more.

### Will Morpher work with my Character?

If its rigged to UE5 Manny or UE4 Mannequin then YES!

If not, then almost definitely still a yes but feel free to come in the Discord and send a screenshot of your character's skeleton for more information. Send a screenshot with a bone selected and the translation tool active and set to object space so we can see which axis the bone points along.

If your character has different bone orientations (eg. not aiming along X axis, or different up axis to what Unreal uses), then at minimum you will likely want to change the axes used by the Morphs. But this is easy to do, and only takes a few quick tests in editor to adapt them.

### Does Morpher support Multiplayer?

Morpher 100% can be used with a multiplayer game, but it contains no replication code whatsoever because that would be inappropriate. Animation, including morpher, is a reflection of the game world, so long as that game world is replicated then Morpher can simply represent that information.

Breaking it down:
* If a character changes shape when attacking, then that attack ability should be replicated and Morpher should change based on the replicated attack data
* If players in an online multiplayer game want to replicate their character customization, then that's exactly what you should do, replicate the customization and let Morpher update from it.

### Does Morpher support Saving & Loading

Morpher 100% can be used with games that need to save and load data, but contains no code pertaining to this, because you would simply save the values yourself and apply them when you load the game. Easy!

### Does Morpher work with Attachments?

If you want to attach your weapon to the character's hand, Morpher 100% supports this and requires no additional steps whatsoever.

When setting up Lyra, no changes were needed, attachments worked as expected.

### Does Morpher support Runtime Retargeting?

Yes! Provided Morpher is running on the source mesh's anim graph, the morphed pose will actually get retargeted for you!

### Does Morpher support Copy Pose from Mesh?

Yes! Provided Morpher is running on the source mesh's anim graph, the morphed pose will actually get copied for you!

### Does Morpher work with montages?

Yes! Read more [here](https://github.com/DrowningDragons/Morpher/wiki/Montage-Support)

### Can I use Morpher to Shapeshift?

Yes! There are two ways to make a character visibly change while playing the game.

First, simply change the parameters that are driving Morpher with some interpolation for a smooth transition. This setup can be a bit more involved, but it has the advantage of allowing transitioning from one shape to another shape.

Or, open up the anim graph and provide an alpha value or a bool value to the TODO on the anim node to toggle the change. Optionally you can add some interpolation here to save yourself from having to do it. Of course, this method implies the base pose has no morphs applied at all as we are transitioning from a disabled state to an enabled state.

### Can I change Morphs during runtime?

Yes! Both Morphs and MorphSets (TODO) can be changed during runtime. Read more here TODO

### If I grab the Bone Transform, will it be the Morphed Transform?

Yes! You will receive the morphed transform, which means any traces you do based on socket or bone location will be the morphed location!

### Has Morpher been tested in packaged builds?

Yes! Prior to release, Morpher was packaged successfully in 5.1, 5.2, 5.3 without issues.

### Does Morpher work with Lyra?

Yes! Morpher specifically used Lyra as a testing ground to ensure it works in an actual game environment with multiplayer, weapon attachments, etc.

### Does Morpher work with ALS?

Yes! Morpher was tested with ALS-Community without issues. Just insert Morpher right before the HandIK and FootIK nodes near the end of the graph so that they are applied after the Morph for your attachments to work properly.

Ragdoll will blend away Morpher with the way it is setup, so move Morpher as well as the HandIK and FootIK nodes so they are applied after Ragdoll's Blend by bool node. Alternatively, if this causes issues, you can leave it how it is, and add an additional Morpher after the Ragdoll state machine.

However with the arm length morph applied at a high value when entering/leaving ragdoll the arms extend unnaturally; it is probable that this issue exists in ALS and the extended arms simply amplify it enough to make it noticeable. Morpher has been tested thoroughly with multiple nodes blending between each other without issue.

Yes! Packages fine and runs as expected.

### Why does Morpher only support Win64? Will it work on my platform?

Morpher was developed on Win64 and lack of access to other platforms as well as continued testing on other platforms throughout development means that official support cannot be added.

However, it should reasonably work on any, and if it doesn't, ask on Discord for a fix!

### Does Morpher have good performance?

Morpher itself is exceptionally lightweight.

The bulk of the cost of running Morpher is always from evaluating the Morphs themselves (where it calls `OnUpdateMorph`).

It is possible to make morphs that are expensive, and the cost can become exponential when running multiple Morpher nodes, which more complex anim graph setups can require. The most expensive morph that ships with Morpher is `Morph_Posture` - its doing a LOT!

Read here for optimization tips TODO

Use `stat morpher` to see the cost by only adding the morph you want to test.

### Are there any Known Limitations?

Disclaimer: There may be unknown limitations too, they will be added if they come to light.

* Morphing the legs breaks Control Rig FullBodyIK
  * Solution: You can almost always achieve the desired result by morphing upper body instead