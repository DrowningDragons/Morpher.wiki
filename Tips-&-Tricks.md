![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

## Values are not clamped

Even if you created a morph that lerps a scale vector between `1, 1, 1` and `2, 2, 2` if you use `SetMorpherValue()` and give it a `2.0` it will then interpolate between `1, 1, 1` and `4, 4, 4`