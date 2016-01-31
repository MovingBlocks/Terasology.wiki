To work with modules you need to either fetch existing ones or create new ones. We have utility tasks in Gradle to make this process easier.

Let us use the `Sample` module from https://github.com/Terasology/Sample for the examples below.


## Fetch an existing module

As long as you have the main Terasology workspace you can fetch existing modules without working directly with Git. Simply execute the following in the root of your workspace:
 
`gradlew fetchModuleSample`

Where `Sample` is the name of the module you want. In the case of the `Sample` module Gradle will fetch the existing GitHub repo from https://github.com/Terasology/Sample and place it in your local workspace where it should go at:

`modules/Sample`

To properly adjust your workspace you need to run Gradle again, usually by regenerating your IntelliJ project files:

`gradlew idea`

After execution finishes IntelliJ should notice (may take a moment or two) and prompt you to restart to pick up changed project files. Do so.

You may notice that additional files and directories were created in the `Sample` directory. This includes the `build.gradle` needed to build the module, along with placeholder dirs for all asset types and such.


## Create a new module

For new modules there is an additional step or two. Start with a slightly different command:

`gradlew createModuleMySample`

The will create a module named "MySample" at `modules/MySample`

As with fetching a module be sure to adjust your workspace after your module lineup has changed. `gradlew` is enough if you're working with pure command line, but usually for IntelliJ you again would do:

`gradlew idea`

Then let IntelliJ finish and prompt you to restart to update the project structure.
 
You'll notice the new module directory has been created with some placeholder files. Adjust `module.txt` accordingly to describe your module.
 
To activate Git for the new module switch to its directory (`cd modules/MySample`) then initialize a new repo: `git init`

Connecting your new module to a home on GitHub can be done in one of two ways, either of which needs you to create a new remote reference in the local Git repo.

* You can ask project staff to please create a module repo for you under the [Terasology organization on GitHub](https://github.com/Terasology) and give you access.
* You can create your own module repo on your personal GitHub account

After you have a module repo on Github, still in `modules/MySample` execute `git remote add origin https://github.com/[username]/MySample`

Where `[username]` is either your account name on GitHub for a personal repo or `Terasology` for official module repos.


## Understanding Terasology's Git setup

Having fetched or created a module you now have *two* Git repos in your local workspace.

* The root Terasology project containing the engine and everything else
* The module with its own nested Git root under `/modules/Sample` or so

This is known as having a nested Git project in your workspace. The nested Git root (the module) is excluded from tracking in the Git repo holding the main Terasology stuff.

All that means is that you treat the two pieces independently when it comes to source control. IntelliJ and other tools can handle this very easily. Here is a diagram to explain:

![One local workspace, two separate repos on GitHub](DevelopingModules.png)

## See also

* [[Module Dependencies]] - how to deal with modules that depend on another
* [[Dealing with Forks]] - work with your own copies of GitHub repos you can write to