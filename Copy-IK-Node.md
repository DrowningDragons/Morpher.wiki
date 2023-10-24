![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

This is a convenience node that will snap your IK bones to their FK counterparts, ensuring correct IK behaviour when the animations you are using did not animate the IK bones for you.

If using Stride Warping or another procedural animation warping node that modifies IK bones, then this node should precede it, otherwise it will overwrite those changes.

## Conversion Space Limitations

This node cannot exist within the same conversion space as Morpher, nor can any node that modifies component space transforms prior to the application of Morpher, because Morpher requires pre-modified pose data.

If you want to do:

`LocalToComponent`➜`CopyIK`➜`Morpher`

Then you actually need to do:

`LocalToComponent`➜`CopyIK`➜`ComponentToLocal`➜`LocalToComponent`➜`Morpher`