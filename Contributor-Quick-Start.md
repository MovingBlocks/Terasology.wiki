## Requirements

* installed Java 11 JDK (e.g. [Oracle Java 11](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html) or [OpenJDK](http://openjdk.java.net)<sup id="a1">[1](#f1)</sup>)
* command prompt / terminal or GUI Client (e.g. [GitKraken](https://www.gitkraken.com/)) for working with Git
* command prompt / terminal or [Intellij](https://www.jetbrains.com/idea/download)<sup id="a2">[2](#f2)</sup> for compiling, starting and debugging the game


## Set up your Terasology Development Workspace

1. Fork https://github.com/MovingBlocks/Terasology and clone your fork to a local workspace
1. Change into the new "Terasology" directory
1. Grab our module foundation ("iota" line-up)<sup id="a3">[3](#f3)</sup>
   * `groovyw module init iota`<sup id="a4">[4](#f4)</sup>
1. (Optional) Open your workspace directory into IntelliJ; choose "Import Gradle Project" if prompted.
   * _Note: Simply open the directory, don't pick "New Project". Our Gradle config will setup the project for you._
1. Compile and start Terasology from source for the first time
   * On the command-line, use `gradlew jar game`
   * In IntelliJ, run the "TerasologyPC" run configuration
1. Select the "CoreSampleGameplay" gameplay
1. Start the game


## Start a Custom Basic Gameplay

1. Grab additional modules and their dependencies
   * `groovyw module recurse <module>` will fetch all the modules used by that in source form
1. Compile and start Terasology (see #Dev-Setup)
1. Select "CoreSampleGameplay" and click on "Advanced Game Setup"
1. Double-click on the module you grabbed to activate it
1. Start the game


## Get Help when Facing Issues

* Check out our wiki pages on [[Troubleshooting|Troubleshooting-Developer]]
* Join our community on [Discord](https://discord.gg/terasology) and ask questions


## Start Contributing

* Take the [Gooey Tour](https://terasology.org/AdventureSite/) to find resources for the contribution area you're interested in
* Look through the code, change small things and see how they affect your game
* Find some ["Good First Issues"](https://github.com/MovingBlocks/Terasology/labels/Good%20First%20Issue) to work on
* Code and test your changes locally in-game
* Push to your fork for engine changes, create module forks and push module changes there
* Make PRs and ask the community for review

Check out the general [contributing guidelines](https://github.com/MovingBlocks/Terasology/blob/develop/.github/CONTRIBUTING.md).


## Go deeper

You can read through the intro topics for more details on exactly how to set up and develop.

* [Resources for Learning Git & GitHub](https://help.github.com/articles/good-resources-for-learning-git-and-github)
  * [Recommended Git Tutorial](http://learngitbranching.js.org)
  * [Recommended GitHub Tutorial](https://help.github.com/categories/bootcamp)
* [[Codebase Structure]]
* [[Module Dependencies]] - explains how you can have module `X` depend on module `Y` even at a specific version level
* [[Developing Modules]] - shows you how to interact with and organize modules that hold most the content for the game
* Advanced Gradle and Groovy usage: take a look at `gradlew tasks` and `groovyw usage`
* [[Using Locally Developed Libraries]]


## Notes

<b id="f1">1</b> We recommend Intellij, because we have a series of customizations that prepare run configurations, Git integration, and so on for the project. You can use any IDE (or none at all) that you like, however you will not be able to benefit from these customizations. [↩](#a1)

<b id="f2">2</b> Using OpenJDK has a slightly higher risk for encountering [[common issues|Troubleshooting]] - for instance the [Launcher](https://github.com/MovingBlocks/TerasologyLauncher) requires JavaFX which isn't always bundled with OpenJDK. [↩](#a2)

<b id="f3">3</b> To get all modules that are part of our release, grab the "omega" line-up instead. Please note, that this line-up requires more memory and time for compilation and start-up. Check our `Index` repo to see all available [line-ups](https://github.com/Terasology/Index/tree/master/distros). [↩](#a3)

<b id="f4">4</b> Please note, that both `gradlew` and `groovyw` are scripts locally present in your workspace root directory. On *nix systems, you can execute them from within the root directory by prefixing them with `./`. [↩](#a4)