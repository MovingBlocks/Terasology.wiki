# Maintenance Task Instructions

## How to archive a module?

You moved the contents of a module into other modules and now the old one is empty?
You cleaned broken and deprecated code out of a module and now it's empty?
You found a module, that is not used anymore and wasn't tested for ages and is probably just broken?

Well maybe it's time to archive that module. The following steps are required before hitting that "Archive this repository" button in the module's repository settings:

* Remove the module name from any distro's `gradle.properties` file in the [`Index` module](https://github.com/Terasology/Index/tree/master/distros)
* Remove the module name and description from the [engine's module list](https://github.com/MovingBlocks/Terasology/blob/develop/docs/Modules.md)
* Remove the module dependency from any other module's `module.txt` file
