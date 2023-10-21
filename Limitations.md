# Morpher Known Limitations

Disclaimer: There may be unknown limitations too, they will be added if they come to light.

## Is Morpher compatible with every possible use-case?

Unfortunately, this can never reasonably be guaranteed.

Sometimes highly complex anim graphs don't behave quite as you would hope. You would at least have to constrain morph values to sane numbers. There may even be cases where Morpher simply cannot handle the preceding setup, or you may have to make concessions.

You may struggle to use additive montage slots? TODO

## Morphing the legs breaks Control Rig FullBodyIK

Solution: You can almost always achieve the desired result by morphing upper body instead

## Morpher MIGHT not be able to run on bones that aren't in the skeleton

TODO needs testing

If you have a separated head and body mesh, Morpher can not run on any bones that are not weighted against the mesh you do use.

Solution 1: Use the mesh that has the weighting to each bone (usually the body instead of the head)

Solution 2: Use an invisible dummy mesh that weights all bones then use `Copy Pose From Mesh` to transfer the morph to the meshes below it