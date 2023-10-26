![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

_Requires Morpher version 1.1.0 or higher_

![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/PostProcessBP_Goblin.gif)

![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/PostProcessBP_Goblin_Sequence.gif)

Morpher can update Morphs in the editor, provided their `UpdateMode` is not set to `EMorpherMorphUpdateMode::Value`.

However, additional setup is required.

Animation previews do not have an animation blueprint, which means the Morpher node has nowhere to run. For this use-case, you will need to create a post-process Animation Blueprint derived from `UMorpherAnimInstance`.

This animation blueprint implements `MorpherInterface` already. Create the `MorpherSet` the way the Actor usually would with `Construct Object From Class`, but during `Initialize Animation` instead of the construction script. Override `GetMorpherSet` and return your new `MorpherSet`.

Make sure to assign the post process animation blueprint to your mesh itself.

**WARNING: Make sure you set the `EditorUpdateMode` properly!**

When adding the Morpher node to this graph, you absolutely must ensure the `EditorUpdateMode` is set to `EditorOnly`, otherwise during gameplay it will compound the Morphs considerably and the behaviour will be undesirable.

![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/PostProcessBP.png)

It is also valid to add a `MorpherInterface` to your actual Animation Blueprint, however be aware that this will not exist during animation previews. It may be adequate for Sequencer. Be sure to set the `EditorUpdateMode` to `Enabled` for this use-case. This animation blueprint will also need to inherit `UMorpherAnimInstance`.