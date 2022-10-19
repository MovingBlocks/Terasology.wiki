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

## How to restart the Artifactory

Prerequisites:
* Access to Digital Ocean "Terasology" project
* Optionally: SSH key configured on the artifactory droplet

Instructions:
1. Log in to [Digital Ocean (DO)](https://cloud.digitalocean.com/projects/ef80fed5-434c-450c-848e-f76a6a38667a/resources?i=dae9f4) and make sure you're on the "Terasology" project
1. Click on the "artifactory.terasology.org" droplet
1. If you have an SSH key configured on the artifactory droplet follow the steps below, otherwise go to [cheat-restart](#cheat-restart)
1. Copy the ipv4 address
1. Open a terminal and use SSH to connect to the droplet: `ssh root@<ipv4>`
1. Optional: If there is an issue with the artifactory and you know what you're doing, try to investigate the issue
1. Restart the artifactory: `service artifactory restart`
1. End the SSH connection and log out of DO

### Cheat Restart

1. If not yet done, log in to [Digital Ocean (DO)](https://cloud.digitalocean.com/projects/ef80fed5-434c-450c-848e-f76a6a38667a/resources?i=dae9f4), make sure you're on the "Terasology" project and click on the "artifactory.terasology.org" droplet
1. In the droplet sub-navigation on the left, go to "Power"
1. Click on "Turn off" and wait until the droplet is successfully stopped
1. Click on "Turn on" and wait until the droplet is successfully running again