![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

Disclaimer: There may be unknown limitations too, they will be added if they come to light.

## Is Morpher compatible with every possible use-case?

Probably! However, this can never reasonably be guaranteed. If you run into any such use-case, feel free to discuss it in the Discord server.

## Morphing the legs breaks some IK Solutions

This was first noticed with the Third Person Template's Control Rig used for Foot IK, which uses Full Body IK. It is also present when using the Foot Placement node combined with LegIK.

Mostly a non-issue, just something to be aware of. You can usually achieve the desired result by morphing upper body instead and scaling the skeletal mesh component down. It may be possible to create a control rig that doesn't have this issue, but it hasn't been tested.

The Arm Length Morph was tested with Full Body IK for climbing ladders without any issue, thus it is specific to the lower body.

## Runtime Retargeter can't retarget pelvis scale properly

It is likely Epic never foresaw a scenario where this would need to be scaled and thus never tested nor resolved it. However, the inability to scale the pelvis shouldn't reasonably impact a game in a meaningful way.