# Welcome to the Morpher wiki!

***

_**[Morpher on the Marketplace](TODO)**_

_**[Support Discord Server](https://discord.gg/rk3VRYv)**_

***

## Frequently Asked Questions

### What is Morpher

At it's core, Morpher is an animation pose.

### Does Morpher support Multiplayer?

Morpher 100% can be used with a multiplayer game, but it contains no replication code whatsoever because that would be inappropriate. Animation, including morpher, is a reflection of the game world, so long as that game world is replicated then Morpher can simply represent that information.

Breaking it down:
* If a character changes shape when attacking, then that attack ability should be replicated and Morpher should change based on the replicated attack data
* If players in an online multiplayer game want to replicate their character customization, then that's exactly what you should do, replicate the customization and let Morpher update from it.

### Does Morpher support Saving & Loading

Morpher 100% can be used with games that need to save and load data, but contains no code pertaining to this, because you would simply save the values yourself and apply them when you load the game. Easy!

### Does Morpher work with attachments?

If you want to attach your weapon to the character's hand, Morpher 100% supports this and requires no additional steps whatsoever.

### Does Morpher support Runtime Retargeting?

TODO

### Does Morpher support Copy Pose from Mesh?

TODO


### Has Morpher been tested in packaged builds?

Yes! Packages fine and runs as expected.