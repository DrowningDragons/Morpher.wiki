![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

**[Tutorial Video](https://youtu.be/sY7dgdVgQWM)**

**[Tutorial Video V2](https://youtu.be/i3nWQ3kEZis)**

This is for people who have already watched the tutorial videos and need a quick refresher for setting up Morpher. This is for the bare minimum setup only. It is not a substitute for watching the video.

This assumes you have a project setup with Morpher installed already.

1. Open your character blueprint
2. Implement `MorpherInterface`
3. Override `GetMorpherSet`
4. Drag off the `Return Value` and promote to variable
5. In the Construction Script, `Construct Object from Class` and give it a morph set
6. Assign the result to the promoted variable
7. Open the character's Animation Blueprint and add a `Morpher` node to the anim graph
8. If setting Morph values on Begin Play, don't, instead click on the promoted variable and click the `+` button in the details panel for `On Morpher Set Initialized` and do it there instead