We try to run a monthly play test session and may also run some ad hoc whenever there's a reason to. This page covers the logistics in setting up the test server.

## Overview

The involved phases will usually go like so:

* Create the server
* Expose the server (update DNS)
* Upload the desired build
* Adjust configuration
* Start server

Then we may rinse & repeat as necessary during a single play test to either adjust config or possible update to a newer build yet. In the end consider destroying the server again to clean up

## Create the server

At present we use DigitalOcean to host virtual machines, called droplets. There is a stored snapshot we can create a new droplet from to have everything needed for Terasology ready.

With access acquired to our DO account (ask any logistically minded contributor that looks like they might know what they're doing):

* Log in to DO and make sure you're on the "Terasology" project
* Go to "Create Droplets"
* Go to the "Snapshots" tab
* Pick the `testserver.terasology.net...` entry 
* Click the "Select all" checkbox in the Authentication section to give all keys access
* Adjust the hostname to just say "testserver.terasology.net" then press "Create Droplet"!

Wait for the droplet to appear in the list, and consider copying its IP. Occasionally we've enabled IPv6 as well but not sure we ever use it or have even tested it. If you need it there should be a checkbox to enable it as well to check

## Expose the server

* With the working server up go to Networking - Domains - `terasology.net`
* Find the existing `A` entry for `testserver.terasology.net` and click More -> Edit Record
* Paste in the IP, or just click in the box a time or two and let auto-complete show you all the droplets then pick the right one
* Do the same for the `AAAA` record if you want to enable IPv6 (will only work if you added IPv6 networking during droplet creation)

Consider testing locally with `ipconfig -flushdns` or comparable if needed, then ping `testserver.terasology.net` and make sure the IP looks right

## Upload build

Use a tool like WinSCP or any other SSH / file transfer tool of your choice

* Make sure you have the desired build available locally and extracted
* Open an `ssh` session on the server and go to `/opt/terasology` if not already there
* `rm -rf server libs modules` to reset current state
* Copy the `libs` and `modules` from your local build to the server

That is usually enough. The executables change exceedingly rarely, as do the natives - but they do change every once in a while! That's often when it is a good idea to make a whole new snapshot so you again only need to worry about `libs` and `modules` to get back up to date.

## Adjust configuration

With a remote session open the `override.cfg` file at `/opt/terasology` and adjust the list of active modules and the target world. Easy enough. Typical modules to _usually_ enable

* CheatsForAll (to ease console cheating for connected players)
* ChrisVolume1OST because pretty music (and maybe even ChrisVolume2OST!)
* HumanoidCharacters so you can see other players as more than a floating cube - can be situational (don't use for Light & Shadow, for instance)

Likely not needed but if for some reason you need to vary the launch arguments you may need to edit one of the executables (memory settings, server facade ..)

## Start server

In your `ssh` session:

* `screen` to get a detachable sub-shell or whatever that may be called :-)
* `run_linux.sh`
* `CTRL-A` then `D` to detach from the session (so the server doesn't die if you disconnect your `ssh`)
* To reattach SSH back in then use `screen -r` (if there are multiple screens instructions will be logged)

After the play test is over you may or may not want to terminate the droplet server, based on who might need it in the near future. Does cost money to keep it running.