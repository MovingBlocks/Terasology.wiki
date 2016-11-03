## #1: Set up a local workspace and run Terasology from source

To get started with coding for Terasology you'll need to have the game's engine repository up and running in a local workspace. This is a fairly easy task to start off with, and an integral prerequisite for some of the more challenging ones!

### Definition of 'Done'

- A screenshot of your favourite IDE or text editor displaying Terasology's source code is submitted.
- A second screenshot is submitted, displaying the game running from source.

### Where to Start?

- Following the instructions in the [Preparing an Engine Workspace](https://github.com/MovingBlocks/Terasology/wiki/Preparing-an-Engine-Workspace) tutorial, create a fork of Terasology's [engine repository](http://github.com/MovingBlocks/Terasology), clone it to your local workspace and run the game from source. That's it!
- Contact us via the [Support Forum](http://forum.terasology.org/forum/support.20/) or IRC (#terasology on [freenode](http://webchat.freenode.net/?channels=%23terasology)) if you encounter any issues.

---

- Tags: git, gradle, install
- Categories: Code
- **Beginner Task**

## #2: Create a new block

Terasology's entity system allows developers and modders to easily add new blocks and items to the game using simple, JSON-based definition files. This task will involve adding a simple block to Terasology's Sample module and testing it out in-game.

### Definition of 'Done'

- A pull request containing a new decorative block (`.png` and `.block` files) is submitted to the [Sample module's repository](https://github.com/Terasology/Sample).
- A screenshot is submitted of your name (or nickname) being spelled out in a game world, using the block you've created to build each letter.

### Where to start?

- Following the instructions in [the module development guide](https://github.com/MovingBlocks/Terasology/wiki/Developing-Modules#fetch-an-existing-module), fetch the Sample module to your local environment. Add a new block to the module using the [Add a New Block tutorial](https://github.com/Terasology/TutorialAssetSystem/wiki/Add-New-Block) (the name and texture are up to you), then submit the required deliverables!
  - Use the `giveBlock` console command to obtain the block in-game for testing purposes.
- Don't forget to contact us via the [Support Forum](http://forum.terasology.org/forum/support.20/) or IRC (#terasology on [freenode](http://webchat.freenode.net/?channels=%23terasology)) if you encounter any issues.

---

- Tags: art, design, json
- Categories: Code
- **Beginner Task**

## #3: Develop a simple interface screen

Working with Terasology's user interface requires knowledge of NUI - a framework used to create in-game interfaces, also known as _screens_. This task will walk you through the basics of creating and testing NUI screens and will be a nice introduction to the more complicated User Interface tasks.

### Definition of 'Done'

- A pull request containing a new interface screen, created using the [NUI Quick Start Tutorial](https://github.com/Terasology/TutorialNui/wiki/Quick-Start), is submitted to the [Sample module's repository](https://github.com/Terasology/Sample).
  - Modify `infoArea` to contain information from an in-game system of your choice. A static piece of text - like an interesting or inspiring quote - is fine too!

### Where to start?

- Following the instructions in the NUI quick start tutorial linked above, create a new interface screen (including a `*.ui` definition file and a code-behind class), then submit the pull request.
- Don't forget to contact us via the [Support Forum](http://forum.terasology.org/forum/support.20/) or IRC (#terasology on [freenode](http://webchat.freenode.net/?channels=%23terasology)) if you encounter any issues.

---

- Tags: design, java
- Categories: Code, User Interface
- **Beginner Task**

## #4: Develop an in-game credits screen

Terasology has a fairly lengthy [Credits file](https://github.com/MovingBlocks/Terasology/blob/develop/docs/Credits.md), containing names of GitHub contributors as well as miscellaneous attributions. It would be really cool to have this file viewable ingame as a typical [closing credits](https://en.wikipedia.org/wiki/Closing_credits) screen - developing the screen will also involve creating widgets that can be used in future user interface elements.

### Definition of 'Done'

- A pull request is submitted to [Terasology's engine repository](http://github.com/MovingBlocks/Terasology), containing the following:
  - A new NUI widget, `UIScrollingText`. It should load a large text string (too large to fit on a single screen), display a portion of it and scroll from the bottom of the screen to the top until the entire string is shown.
  - A new NUI screen with a `UIScrollingText` containing a modified version of Credits.md (intro paragraph removed, has each contributor / icon / library on a separate line, links removed as unnecessary).
  - A button in the main menu that accesses the NUI screen.

### Where to start?

- Check out the [NUI Quick Start](https://github.com/Terasology/TutorialNui/wiki/Quick-Start) tutorial for information on how to create a NUI screen and work with the framework.

---

- Tags: design, java
- Categories: Code, User Interface

## #5: Implement art assets for Light & Shadow

Light & Shadow (L&S) is one of Terasology's major gameplay modules - a gamemode that has chess pieces waging war in an Alice in Wonderland-inspired setting, with the player being an independent chesspiece that can choose to join one of the factions or operate independently. Bringing the L&S word to life requires a large number of assets, from 3D models for chesspiece NPCs to interior decorations and custom cardsy trees.

### Definition of 'Done'

- A pull request containing one or more assets described in [issue #2575 in Terasology's issue tracker](https://github.com/MovingBlocks/Terasology/issues/2575) is submitted to the [Light & Shadow resource repository](https://github.com/Terasology/LightAndShadowResources/).

### Where to start?

- Most of the assets have concept art available that can be used as a reference (ask us on IRC - #terasology on [freenode](http://webchat.freenode.net/?channels=%23terasology))
- 2D assets can be created in any image editor of your choosing.
- Terasology currently supports .md5 or Wavefront .obj models - a Blender importer is also available. To familiarize yourself with 3D modeling, check out an online tutorial such as https://cgcookie.com/flow/introduction-to-blender/. No fancy lighting or shading is required - in fact, the models should be fairly simple in terms of polygon counts.

---

- Tags: 3d, art, blender, design 
- Categories: Outreach/Research

## #6: Create a video tutorial for setting up the game environment 

While setting up Terasology from source is fairly easy due to the gradle build system handling most of the boring and complicated parts, it can be a little overwhelming for new contributors. A modder, texture artist, playtesting enthusiast, or other individual who hasn't done much - if any - coding before might get a lot out of seeing a basic video that covers installing the game from source and making some basic changes.

### Definition of 'Done'

A single tutorial video (~10-15 minutes) or a playlist of several short videos (~1 minute each) is recorded and submitted, containing a tutorial showcasing the following:
- Creating a GitHub account and forking the project.
- Cloning the game to your desktop from the fork using `git clone`.
- [Configuring a remote for the fork.](https://help.github.com/articles/configuring-a-remote-for-a-fork/)
- Fetching several custom modules or creating a new one.
- Running the `gradlew idea` task and launching the game using IntelliJ IDEA.
- Running the game via command line and IntelliJ.
- Making a simple change to the engine code and pushing it to the GitHub fork, then creating a pull request with the changes.

### Where to start?

- Most of the information the tutorial should cover can be found in the [Development Setup](https://github.com/MovingBlocks/Terasology/wiki/Dev-Setup) tutorial and associated wiki articles.
- [OBS Studio](https://obsproject.com/) is a great (and open-source!) video recording program, but feel free to use whatever software suits you best!

---

- Tags: documentation, video
- Categories: Documentation/Training, Outreach/Research

## #7: Write a "light" environment setup guide

The [Preparing an Engine Workspace](https://github.com/MovingBlocks/Terasology/wiki/Preparing-an-Engine-Workspace) article is a nice tutorial on setting up and running Terasology from source. However, it might be a little too complicated for some contributors: with GitHub's web interface and desktop client being fairly mature, not all contributors will want or need a full Git-linked local workspace. An article on contributing to Terasology without requiring a local workspace would be a nice addition to the project's wiki.

### Definition of 'Done'

- A wiki page is created describing features of the GitHub web interface. It should mention adding and editing files, as well as creating forks, branches and pull requests.
- A wiki page is created describing the above, but done through the GitHub desktop client.

### Where to start?

- Check out the [Development Setup](https://github.com/MovingBlocks/Terasology/wiki/Dev-Setup) page to get a basic understanding of the wiki layout.
- Reference resources include the [GitHub Desktop Client](https://desktop.github.com/) and [GitHub Workflow in the Browser](https://help.github.com/articles/github-flow-in-the-browser/) articles.

---

- Tags: documentation, github, wiki
- Categories: Documentation/Training

## #8: Unify the giveBlock and giveItem console commands

Terasology's `giveBlock` and `giveItem` console commands grant players a stack of a specified block and a single instance of a specified item, respectively. Since there's a fair bit of overlap between the two commands, they can be combined into a single `give` command that will attempt to look for a block _or_ item with a given name and grant it to the user. 

### Definition of 'Done'

- A pull request is submitted to [Terasology's engine repository](http://github.com/MovingBlocks/Terasology) with a new `give` command that combines the `giveBlock` and `giveItem` commands into a single one. (``giveBlock` and `giveItem` themselves don't need to be deprecated for now.)
  - If both a block and an item with the same name exist, the user should be prompted to resolve the ambiguity.

### Where to start?

- Check out the [Developing Commands tutorial](https://github.com/MovingBlocks/Terasology/wiki/Developing-Commands) for an introduction to developing console commands!

---

- Tags: java
- Categories: Code

## #9: Create unit tests for a UI layout

Terasology's NUI interface framework includes layouts - containers for several interface elements that are structured according to the type of the layout. One of the layouts, `ColumnLayout` (places each element to the right of the previous one) has a fairly comprehensive unit test suite - expanding it to other layouts would go a long way towards improving the game's test coverage.

### Definition of 'Done'

- A pull request is submitted to [Terasology's engine repository](http://github.com/MovingBlocks/Terasology) with a new UI layout unit test, based on (and contained alongside) [ColumnLayoutTest](https://github.com/MovingBlocks/Terasology/blob/develop/engine-tests/src/test/java/org/terasology/rendering/nui/layouts/ColumnLayoutTest.java).

### Where to start?

- The source code for NUI layouts is located in the [`rendering.nui.layouts`](https://github.com/MovingBlocks/Terasology/tree/develop/engine/src/main/java/org/terasology/rendering/nui/layouts) package - you'll want to familiarize yourself with it (or even try to create an interface screen using it) before starting.
- To get started with devveloping NUI interfaces and unit testing, check out the [NUI Quick Start](https://github.com/Terasology/TutorialNui/wiki/Quick-Start) and [Unit Testing](https://github.com/MovingBlocks/Terasology/wiki/Unit-Testing) tutorials respectively.

---

- Tags: java, qa, testing, unit test
- Categories: Quality Assurance, User Interface

## #10: Audit Terasology's user interface on smaller resolutions

Navigating some of the game's menus can be tricky on devices with smaller screens/resolutions due to sizing issues. For instance, in the "Create Game" screen the world generator type cannot be properly selected on lower resolutions as the respective interface element reaches beyond the bottom of the screen. A report of odd interface behaviour on lower resolutions would help us detect and fix these issues.

### Definition of 'Done'

- An issue is submitted to [Terasology's bug tracker](https://github.com/MovingBlocks/Terasology/issues) with screenshots of **three or more** screens that have issues on a small resolution (1024x768).

### Where to start?

- A full list of Terasology's interface screens that can be tested is found [here](https://github.com/MovingBlocks/Terasology/tree/develop/engine/src/main/resources/assets/ui).

---

- Tags: qa, testing
- Categories: Quality Assurance, User Interface

## #11: Create a README for the Rails module

Terasology's Rails module (https://github.com/Terasology/Rails) is a mod that adds rail blocks and different types of minecarts to the game and has been recently updated to include railroad-related physics. The module is currently missing a README containing a list of its' features - your task is to fix that.

### Definition of 'Done'

- A pull request is submitted to [the Rails module's repository](https://github.com/Terasology/Rails) containing a README with details about the mod's various features.

### Where to start?

- A short overview of the module, along with development videos, can be found at the [Rails forum thread](http://forum.terasology.org/threads/rails.1044/).
- The [Pathfinding](https://github.com/Terasology/Pathfinding) and [SubstanceMatters](https://github.com/Terasology/SubstanceMatters) modules are some examples of modules with great README files - use these as an ideal reference!

---

- Tags: documentation, writing
- Categories: Documentation/Training

## #12: Fix outdated information in the SnakeTournament tutorial

SnakeTournament (https://github.com/Terasology/SnakeTournament/wiki) is one of Terasology's earlier module development tutorials, walking modders through simulating the classic [Snake](https://en.wikipedia.org/wiki/Snake_(video_game)) game where two opponents controlling rectangular snakes attempt to crash each other into a wall. Since the tutorial is over 2 years old, some of the API calls and methods described in the wiki articles may be outdated and need to be replaced.

### Definition of 'Done'

- The SnakeTournament's wiki article is updated so that the code matches the 1.0 API. Any missing/broken links or invalid Markdown markup is also fixed or removed.

### Where to start?

- The current module development tutorial that can be used as a reference is [Developing Modules](https://github.com/MovingBlocks/Terasology/wiki/Developing-Modules).

---

- Tags: documentation, wiki
- Categories: Documentation/Training

## #13: Add additional scripts to Gooey the IRC bot

Gooey is a friendly IRC bot for #terasology on [freenode](http://webchat.freenode.net/?channels=%23terasology). The bot is written in Coffeescript and is a spawn of [Hubot](https://hubot.github.com/). Gooey's current abilities include IRC logging, delayed messaging and GitHub integration - the list of these can be further extended using Gooey's CoffeeScript-based scripting system.

### Definition of 'Done'

- A pull request is submitted to [Gooey's GitHub repository](https://github.com/MovingBlocks/Gooey/) containing implementations for one or more feature requests from the issue tracker. Feel free to implement your own script ideas if you think they could be fun additions to the bot!

### Where to start?

- A guide to Hubot scripting (that also applies to Gooey) can be found at https://hubot.github.com/docs/scripting/.

---

- Tags: coffeescript, irc, scripting
- Categories: Outreach/Research

## #14: Improve vertical alignment in Terasology's splash site

Terasology's splash site (http://terasology.org/#development) is a GitHub Pages-hosted website containing links to the game itself along with gameplay videos, contributor guides and so forth. The website's design could be improved with the following changes:
- The "social buttons" are glued to the bottom - otherwise they are located in different spots depending on the number of buttons in the active page.
- The central buttons are placed in the center of the screen.
- Terasology's logo sticks to the top.

### Definition of 'Done'

- A pull request is submitted to [the website's repository](https://github.com/MovingBlocks/movingblocks.github.com) containing the changes described above.

### Where to start?

- This task assumes some proficiency in basic HTML/CSS, though you can use the various learning resources out there (FreeCodeCamp, Khan Academy etc.) to teach yourself these on the fly!

---

- Tags: html, css
- Categories: Outreach/Research

## #15: Record an end user tutorial for TerasologyLauncher

The Terasology Launcher (https://github.com/MovingBlocks/TerasologyLauncher) is the official launcher for Terasology, providing an easy way to install and manage different game versions and build types. As the launcher was specifically designed as a user-friendly method of installing the game, a short video tutorial showcasing it will be a welcome addition for new players.

### Definition of 'Done'

- A single tutorial video (~7-10 minutes) is recorded and submitted, containing a tutorial showcasing the following:
  - The first launcher start-up (selecting the game save directory, downloading and launching the game etc.)
  - An overview of the launcher's interface
  - A description for each of the launcher's advanced settings
- Note that the tutorial should NOT include information from the [Setup Guide](https://github.com/MovingBlocks/TerasologyLauncher/wiki/Setup-Guide), as it's intended for developers and contributors as opposed to end users.

### Where to start?

- The first launcher startup can be based on the [Getting Started](https://github.com/MovingBlocks/TerasologyLauncher/wiki/Getting-Started) wiki guide. 
- Contact us on IRC (#terasology on [freenode](http://webchat.freenode.net/?channels=%23terasology)) if you're not sure what some of the advanced settings such as Java memory limits are for.

---

- Tags: video
- Categories: Outreach/Research

## #16: Monitor/protocol performance data with a specific module enabled

Terasology's core developers regularly use profiling tools to measure game performance: random lag or inconsistent performance over long periods of time can be a sign of a badly optimized system, and memory usage constantly going up over time can only mean that a memory leak's managed to sneak in. Your task is to test the performance of a complex module using a Java profiler.

### Definition of 'Done'

- A profiler report of the game running for 1-2 hours with a specific module enabled. It should ideally be a performance-intensive module doing constant processing (e.g. [DynamicCities](https://github.com/Terasology/DynamicCities)), and no other modules should be enabled.

### Where to start?

- Our favourite tool for measuring game performance is the [YourKit Java profiler](https://yourkit.com/java/profiler/features/). Ask on IRC (#terasology on [freenode](http://webchat.freenode.net/?channels=%23terasology)) for a free FOSS license!

---

- Tags: java, profiling
- Categories: Quality Assurance

## #17: Add dimensions to view distance naming

Terasology's Video Settings menu includes a view distance level setting. The separate view levels are currently described in relative terms ("near", "moderate", "extreme" and so on). They should be change to reflect the number of chunks being loaded in memory (i.e. "Minimal" is changed to "Minimal (5x5x5)").

### Definition of 'Done'

- A pull request is submitted to [Terasology's engine repository](http://github.com/MovingBlocks/Terasology) containing the changes described above. Note that the chunk dimensions should be loaded from the `ViewDistance` class, not just added to the i18n strings - this is because the text should remain accurate if the dimensions are changed.

### Where to start?

- The [ViewDistance](https://github.com/MovingBlocks/Terasology/blob/develop/engine/src/main/java/org/terasology/rendering/world/viewDistance/ViewDistance.java) enum handles the setting internally and should be the source of dimension info.

---

- Tags: java
- Categories: Code, User Interface

## #18: Create an overview of plants and farming modules

The Terasology ecosystem provides a variety of basic modules, including assets and common functionality for plants, plant growth, and farming mechanisms. Your task is to familiarize yourself with the corresponding modules and improve the documentation both

- for the modules itself, and
- for the way they interact with each other and how they can be reused.

Module documentation (README.md) should include information on how to use them (technical documentation, e.g. code examples) as well as on what they offer gameplay-wise (user documentation, e.g. screenshots).

### Definition of 'Done'

- A README.md file is added for [GrowingFlora](https://github.com/Terasology/GrowingFlora).
- The README of [PlantPack](https://github.com/Terasology/PlantPack) is improved and expanded with the content described above.
- The README of [SimpleFarming](https://github.com/Terasology/SimpleFarming) is improved and expanded with the content described above.

### Where to start?

- [Pathfinding](https://github.com/Terasology/Pathfinding) and [SubstanceMatters](https://github.com/Terasology/SubstanceMatters) are some examples of modules with great README files.
- [JoshariasSurvival](https://github.com/Terasology/JoshariasSurvival) uses PlantPack and SimpleFarming in a gameplay mode and can be used as a reference for the developer-oriented guides.

---

- Tags: documentation, readme
- Categories: Documentation/Training

## #19: Detect and fix non-internationalized strings

All interface strings in Terasology that are shown through the user should be processed through a translation system. Terasology is currently translated into 14 languages, with 3 translations (Arabic, Galician and Turkish) in progress; all interface strings that are shown to the user are processed through a translation system and assigned a specific value based on the game's current language. However, some strings don't use the system yet and are hardcoded to contain English values - your task is to fix that.

### Definition of 'Done'

- A pull request is submitted to [Terasology's engine repository](http://github.com/MovingBlocks/Terasology) that makes **two or more** previously hardcoded strings internationalizable, processing them through a translation system and adding their values to language files.
  - You can also translate the strings to non-English languages (if you know any), but this is entirely optional.

### Where to start?

- Running the game with a non-English language that has a 100% translation rate (as per [Weblate](http://translate.terasology.org/projects/terasology/menu/)) and going through different interface screens is a good first step. A full list of Terasology's interface screens to verify can be found [here](https://github.com/MovingBlocks/Terasology/tree/develop/engine/src/main/resources/assets/ui).
- The [Translation Guide's](https://github.com/MovingBlocks/Terasology/wiki/Translation-Guide#manual-translation) Manual Translation section contains useful information on adding new i18n strings.

---

- Tags: i18, java, translation
- Categories: Code, Quality Assurance, User Interface

## #20: Add support for equipment pieces with AlterationEffects

Terasology's Equipment module (https://github.com/Terasology/Equipment) implement a basic equipment system and a character screen, along with 6 tiers of equipment - an essential component to any roleplaying gamemode.

Currently equipment items only confer changes to (physical) attack, (physical) defense, weight, and speed. One way to make the system more interesting is to attach special effects upon equipping or using the item: for instance, equipping a Helmet of Health Regeneration will allow the player to regenerate 1 HP per seconds, and a Poisoned Longsword will inflict the Poison status ailment on the targeted enemy.

### Definition of 'Done'

- A pull request is submitted to [the Equipment module](https://github.com/Terasology/Equipment) containing one or more special effects that affect either the player wearing/equipping the item with it or the hostile NPC damaged by a weapon with it.

### Where to start?

- The [Add New Item](https://github.com/Terasology/TutorialAssetSystem/wiki/Add-New-Item) tutorial is a good introduction to working with items in Terasology's entity system.
- Each effect will require a new **component** to be added to the entity system - read more about them [here](https://github.com/MovingBlocks/Terasology/wiki/Entity-system-concepts#components-and-systems).

---

- Tags: design, java
- Categories: Code

## #21: Improve the unit test suite of the Terasology Launcher

While Terasology has a large unit test suite spanning over 350 tests with most of the core systems covered, the Terasology Launcher's could use some enhancements in that area: it currently contains a [single test class](https://github.com/MovingBlocks/TerasologyLauncher/blob/develop/src/test/java/org/terasology/launcher/util/TestLanguages.java) related to localization settings. Adding additional tests will help us detect bugs before they sneak in to the master branch and potentially fix existing issues.

### Definition of 'Done'

- A pull request is submitted to the [Terasology Launcher repository](https://github.com/MovingBlocks/TerasologyLauncher) with one or more unit test class that contains around ~5-10 test methods.

### Where to start?

- To get started with unit testing, check out the [Unit Testing](https://github.com/MovingBlocks/Terasology/wiki/Unit-Testing) tutorial - while it's Terasology-specific most of it also applies to the launcher.
- Some good systems to test include [`TerasologyGameVersions`](https://github.com/MovingBlocks/TerasologyLauncher/blob/develop/src/main/java/org/terasology/launcher/game/TerasologyGameVersions.java), [`BaseLauncherSettings`](https://github.com/MovingBlocks/TerasologyLauncher/blob/develop/src/main/java/org/terasology/launcher/settings/BaseLauncherSettings.java) and [`DirectoryUtils`](https://github.com/MovingBlocks/TerasologyLauncher/blob/develop/src/main/java/org/terasology/launcher/util/DirectoryUtils.java) - they are conceptually simple but fairly extensive, so testing suites for these can easily meet the test method requirement!

---

- Tags: java, qa, testing, unit test
- Categories: Code, Quality Assurance

## #22: Research AI crowd simulation

With the [DynamicCities](https://github.com/Terasology/DynamicCities) module created by one of our Google Summer Of Code students the world of Terasolgy becomes more interesting for adventurers. However, buildings alone don't create a believable city atmosphere.

Your task is to investigate models and techniques for AI for crowds - i.e., large groups of entities such as the population of a city. The goal is to be able to simulate the behavior of all inhabitants to a reasonable degree, avoiding static entities (the one shopkeeper NPC that's always standing in front of his house).

### Definition of 'Done'

- A collection of resources (scientific papers, books, blog posts, similar FOSS projects, etc.) is prepared.
- A short wrap-up of the research result is provided, e.g., as blog or forum post.

### Where to start?

- [Google Scholar](scholar.google.com) is a good entry point to search for scientific papers.
- Think of other games simulating population behavior, such as Assassin's Creed or Sim City, and look out for blog posts by the developers of the game in question.
- Plenty of talks on AI topics can be found on YouTube.

---

- Tags: ai, modeling, research, simulation
- Categories: Outreach/Research

## #23: Research Java AWT whitelist 

Terasology's currently uses the [Abstract Window Toolkit (AWT)](https://en.wikipedia.org/wiki/Abstract_Window_Toolkit) to render 2D graphics, read image data, write screenshots in different file formats and handle copy&pasting. As such, the entire `java.awt` package is whitelisted so that it can be used by external modules. However, sneaky things could exist in there that could be a security risk for the module sandbox and most of it is most likely unused. A report on the package's security and usage will help us determine how to handle its' inclusion in the API whitelist.

### Definition of 'Done'

- A short text report (as a blog or forum post) is submitted, containing the following:
  - A list of potentially unsafe classes in the `java.awt` package (anything that allows file or socket access and could potentially be used for), if any exist.
  - A list of `java.awt` classes used by the following popular modules: [JoshariasSurvival](https://github.com/Terasology/JoshariasSurvival), [LightAndShadow](https://github.com/Terasology/LightAndShadow), [GooeysQuests](https://github.com/Terasology/GooeysQuests), [MedievalCities](https://github.com/Terasology/MedievalCities). 

### Where to start?

- Check out [PR #2494](https://github.com/MovingBlocks/Terasology/pull/2494) for some high-level discussion of AWT usage in the game.
- The easiest way to obtain a list of classes used by the modules is to simply remove `java.awt` from the [external API whitelist](https://github.com/SoniEx2/Terasology/blob/develop/engine/src/main/java/org/terasology/engine/module/ExternalApiWhitelist.java). The game will most likely crash with a `ClassNotFound` error - re-add the mentioned class to the whitelist (to the CLASSES list instead of the PACKAGES list), rinse and repeat. until the game works fine.

---

- Tags: awt, java, security
- Categories: Outreach/Research

## #24: Improve module metadata files

In Terasology's module system, each module contains a `module.txt` file in JSON format containing additional information (metadata) - the module's author(s), its current version and dependencies. In addition to this, every module should have a short description in its `module.txt` giving a hint regarding its purpose. This description is shown in-game in the module selection screen.

Your task is to improve the module descriptions or add them if none are present. It could be a single informative sentence, a short text, a least of features and so forth.

### Definition of 'Done'

- Pull requests are submitted to **three or more** module repositories that improve the description of the modules' `module.txt` metadata files.

### Where to start?

- Browse through the list community modules at https://github.com/Terasology/ to find modules with missing or incomplete information (e.g. [ManualLabor](https://github.com/Terasology/ManualLabor)). 

---

- Tags: documentation, json, writing
- Categories: Documentation/Training

## #25: Develop an interactive gradle command

Terasology's gradle build system handles most of the boring and complicated parts of the build process - you can set up a project using `gradlew idea`, run the game from source with `gradlew run` and create a fully setup headless server by running `gradlew server`! However, some of these commands require some manual changes after - for instance, `createModule` requires that the user manually inputs metadata info. This can be fixed by integrating steps like these into the command itself.

### Definition of 'Done'

- A pull request is submitted to the [Terasology engine repository](https://github.com/MovingBlocks/TerasologyLauncher) with one or more interactive gradle commands that generate files or perform actions based on user input.

### Where to start?

- Gradle scripts are Groovy scripts, so we can use all the functionality of Groovy in our Gradle scripts, including `java.io.Console` - use this to process user input. See [this blog post](http://mrhaki.blogspot.com/2010/09/gradle-goodness-get-user-input-values.html) for more details.
- An interactive version of `gradlew createModule` should ask the user to provide a module name, an initial version, a description, and your author name, then create the module metadata file based on the provided data. Think of similar ways to improve other gradle commands!

---

- Tags: gradle, scripting, usability
- Categories: Code