# Known Limitations with Morpher

Disclaimer: There may be unknown limitations too, they will be added if they come to light.

## Is Morpher compatible with every possible use-case?

Probably! However, this can never reasonably be guaranteed. If you run into any such use-case, feel free to discuss it in the Discord server.

## Morphing the legs breaks some IK Solutions

This was first noticed with the Third Person Template's Control Rig used for Foot IK, which uses Full Body IK. It is also present when using the Foot Placement node combined with LegIK.

Mostly a non-issue, just something to be aware of. You can usually achieve the desired result by morphing upper body instead. It may be possible to create a control rig that doesn't have this issue, but it hasn't been tested.

The Arm Length Morph was tested with Full Body IK for climbing ladders without any issue, thus it is specific to the lower body.

## Morpher MIGHT not be able to run on bones that aren't in the skeleton

TODO needs testing

If you have a separated head and body mesh, Morpher can not run on any bones that are not weighted against the mesh you do use.

Solution 1: Use the mesh that has the weighting to each bone (usually the body instead of the head)

Solution 2: Use an invisible dummy mesh that weights all bones then use `Copy Pose From Mesh` to transfer the morph to the meshes below it