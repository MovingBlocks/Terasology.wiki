If you're already familiar with Java development, Git, and GitHub, then congratulations! All this stuff will be easy for you can you can just skip down to the "Quick Start" for a brief primer on some suggested workflow. Just have a Java 8 SDK handy, and ideally IntelliJ.
 
If not so familiar read through the Intro topics in the side bar and consider going through a Git / GitHub tutorial or two.

* [[Preparing an Engine Workspace]] - shows you how to grab the base source code needed to run the game and see it work in IntelliJ
* [[Developing Modules]] - shows you how to interact with and organize modules that hold most the content for the game
* [[Dealing with Forks]] - gives you a quick overview of how to interact with multiple repositories on GitHub and submitting Pull Requests (PRs)
* [[Module Dependencies]] - explains how you can have module `X` depend on module `Y` even at a specific version level

## Quick start

* Fork https://github.com/MovingBlocks/Terasology and clone your fork to a local workspace
* If you want to work on any modules fetch them using `gradlew fetchModuleName` with `Name` being the module, or create one with `gradlew createModuleName`
  * For instance you can run `gradlew fetchModulePortals fetchModuleSpawning fetchModuleOreons` to get all three in one go
* Run `gradlew idea` and load the resulting project into IntelliJ (don't import via Gradle!)
* Code code code, test locally.
* Push to your fork for engine changes, create module forks or ask for write permissions and push module changes there
* Make PRs, get them merged, revel in open source geek Nirvana!
* Check the [Contributor friendly issues list](https://github.com/MovingBlocks/Terasology/labels/Contributor-friendly) for some work to do 
* Come [introduce yourself in the forum](http://forum.terasology.org/forum/contributor-introductions.7) and let us know what you'd like to do!