# Known Limitations with Morpher

Disclaimer: There may be unknown limitations too, they will be added if they come to light.

## Is Morpher compatible with every possible use-case?

Probably! However, this can never reasonably be guaranteed. If you run into any such use-case, feel free to discuss it in the Discord server.

## Morphing the legs breaks Control Rig FullBodyIK

Mostly a non-issue, just something to be aware of. You can usually achieve the desired result by morphing upper body instead.

## Morpher MIGHT not be able to run on bones that aren't in the skeleton

TODO needs testing

If you have a separated head and body mesh, Morpher can not run on any bones that are not weighted against the mesh you do use.

Solution 1: Use the mesh that has the weighting to each bone (usually the body instead of the head)

Solution 2: Use an invisible dummy mesh that weights all bones then use `Copy Pose From Mesh` to transfer the morph to the meshes below it