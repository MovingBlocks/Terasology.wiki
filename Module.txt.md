### Module.txt

## Contents

        "id" : "CoreSampleGameplay",
        "version" : "2.0.0-SNAPSHOT",
        "displayName" : "Core Gameplay",
        "description" : "Minimal gameplay template. Little content but a few starting items.",
        "dependencies" : [
            {"id": "Core", "minVersion": "2.0.0"}
        ],

* defaultWorldGenerator - specifies a default world generator to use

# ways to categorize your module:

* serverSideOnly - only used on servers
* isGameplay - defines a mod pack
* isAsset - provides various assets
* isWorld - provides world generation options
* isLibrary - provides component systems
* isSpecial - ?
* isAugmentation - ?


Library module - no standalone purpose, purely utility for other modules. Example: BlockNetwork, or even the ScalaLib Skaldarnar just prepared ?
Asset module - plain art / passive content module, possibly with basic block/model definitions. Example: LASR, Minerals, Soils
World module - adds world gen feature (maybe specifically a "plugin" for the world gen process?). Example: AnotherWorld (I think - this category might be tricky / not needed)
Augmentation module - some sort of plug and play content that can be enabled and seen/played, but doesn't force particular gameplay. Could work in combination with a gameplay module. Example: NightTerrors
Gameplay module - defines a game type/mode that may depend on a large number of modules and force a particular style of play. Unlikely to work well with other gameplay modules. Example: WoodAndStone, LightAndShadow
Special module - Core, Sample, Malicious, maybe the module discussed previously to save user generated content in? Or nah ?

## Example


    {
        "id" : "CoreSampleGameplay",
        "version" : "2.0.0-SNAPSHOT",
        "displayName" : "Core Gameplay",
        "description" : "Minimal gameplay template. Little content but a few starting items.",
        "dependencies" : [
            {"id": "Core", "minVersion": "2.0.0"}
        ],
        "isGameplay" : "true",
        "defaultWorldGenerator" : "Core:FacetedPerlin"
    }
