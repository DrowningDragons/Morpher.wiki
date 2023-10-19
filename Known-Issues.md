# Known Issues with Morpher

## Changing Morph Sets during runtime with Async Morphs

Actually, this is an unknown issue. Please report any evidence if you run into any. It is possible that worker threads may be unable to handle changes in the Morph Set when any Morphs are set to Async. This requires extensive testing because any issues that arise will likely be rare edge cases.