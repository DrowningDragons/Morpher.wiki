# Known Limitations with Morpher

Disclaimer: There may be unknown limitations too, they will be added if they come to light.

## Is Morpher compatible with every possible use-case?

Unfortunately, this can never reasonably be guaranteed.

Sometimes highly complex anim graphs don't behave quite as you would hope.

Any of these may be required when using Morpher:

* Constrain morph values to sane numbers
* You may have to make concessions when developing your animation setup
* It is possible that cases may exist where Morpher simply cannot handle the setup

If you run into any such scenario, feel free to ask in the Discord server to discuss it.

You may struggle to use additive montage slots? TODO

## Multiple Morpher Nodes may not blend together well

TODO test - als ragdoll may simply have translation

Take ALS for example, the ragdoll node overrides Morpher, but connecting it after the `Blend Poses by bool` means the IK is applied before Morpher and the left hand no longer plants on the rifle.

So if we try to add a Morpher before both the Ragdoll State and the HandIK, it will need to blend as these transitions. This often results in over-morphing and isn't supported.

Instead the anim graph is adjusted in this case, so that the Hand IK itself simply applies after the Ragdoll, which isn't an issue to begin with.

Therefore, designing your anim graphs effectively and with Morpher in mind, may in some cases be required.

## Morphing the legs breaks Control Rig FullBodyIK

Solution: You can almost always achieve the desired result by morphing upper body instead

## Morpher MIGHT not be able to run on bones that aren't in the skeleton

TODO needs testing

If you have a separated head and body mesh, Morpher can not run on any bones that are not weighted against the mesh you do use.

Solution 1: Use the mesh that has the weighting to each bone (usually the body instead of the head)

Solution 2: Use an invisible dummy mesh that weights all bones then use `Copy Pose From Mesh` to transfer the morph to the meshes below it