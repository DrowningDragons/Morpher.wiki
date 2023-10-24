![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

This node is the initial port of call for all Morphing logic, it is the 'master' node where everything originates from.

Where you add this node in your anim graph is an important decision that can affect behaviour. Generally, the Morpher Anim Node should be placed after your montage slots and before your IK.

This is because if you place it before montage slots, when a montage is played on those slots, it will blend away Morpher.

And we apply it after IK, then the IK will be based on pre-morph proportions, so placing it before the IK is important.

When using stride warping or other procedural animation warping nodes, Morpher will not overwrite these IK changes, so long as `HandlingMode` is set to `MaintainOffset` and not `CopyTransforms`.