## How to archive a module?

You moved the contents of a module into other modules and now the old one is empty?
You cleaned broken and deprecated code out of a module and now it's empty?
You found a module, that is not used anymore and won't be in the near future but is fully functional?
You found a module that wasn't tested for ages and is probably just broken?

Well maybe it's time to archive that module. 

### Prerequisites

The following steps are required before archiving:

* Remove the module name from any distro's `gradle.properties` file in the [`Index` module](https://github.com/Terasology/Index/tree/master/distros)
* Remove the module name and description from the [engine's module list](https://github.com/MovingBlocks/Terasology/blob/develop/docs/Modules.md)
* Remove the module dependency from any other module's `module.txt` file

### Archiving unused modules

Modules that are simply currently not in use (and won't be in the near future) are welcome to stay in the ["Terasology" GitHub organization](https://github.com/Terasology).

For these, you can simply (if you have the required permissions) go to the module's repository settings, scroll down to the very bottom and click on "Archive this repository". This will mark the repository as archived and read-only. Thus, if it gets traction again, 

### Archiving broken / deprecated modules

Modules that are broken or deprecated or whose contents were moved into other modules - to cut it short modules that "won't be coming back" - should be removed from the "Terasology" GitHub organization. For these modules, we have a dedicated ["Terasology-Archived" Github organization](https://github.com/Terasology-Archived).

To archive such a module, you can (if you have the required permissions) go to the module' repository settings, scroll down to the very bottom and click on "Transfer". This will open up a form asking for the new organization this repository should be moved to. Enter "Terasology-Archived" and confirm.

_Please note, that you need to have permissions to create repositories in "Terasology-Archived" to be able to do so._