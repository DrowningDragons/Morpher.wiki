![](https://raw.githubusercontent.com/DrowningDragons/Morpher/main/MorpherLogo.png)

Coming Soon with Morpher 1.1.0

# Is Caching Right for Me?

You will benefit from caching if you have Morphs that ever need to *not* update.

Example 1: NPCs are created using Morpher to modify their proportions, and will never change again. Setting `CacheMode` to `Cache Once` for these Morphs means it will only process once and won't needlessly update Morphs that never change.

Example 2: The player's hand scales up during an attack animation. Setting `CacheMode` to `Cache Conditional` and checking if the owning Character is attacking to return True for the Morph's `Can Update Conditional Morph Cache` override means that this Morph will only update while attacking.

# Cache Modes

* Disabled - Does not use any caching, Morph logic will run every update
* CacheOnce - Caches a single time only, and only when the Morph value is not 0.0 (Morphs with CacheOnce and a value of 0.0 are redundant and should probably not be a part of the MorphSet)
* CacheConditional - Advanced usage to cache based on runtime parameters