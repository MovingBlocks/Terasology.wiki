## #1: Set up a local workspace and run Terasology from source

To get started with coding for Terasology you'll need to have the game's engine repository up and running in a local workspace. This is a fairly easy task to start off with an integral prerequisite for some of the more challenging ones!

### Definition of 'Done'

- A screenshot is submitted of your favourite IDE (or text editor) displaying Terasology's source code.
- A second screenshot is submitted, displaying the game running from source.

### Where to Start?

- Following the instructions in https://github.com/MovingBlocks/Terasology/wiki/Preparing-an-Engine-Workspace, create a fork of Terasology's engine repository, clone it to your local workspace and run the game from source.
- Don't forget to contact us via the [Support Forum](http://forum.terasology.org/forum/support.20/) or IRC (#terasology on [freenode](http://webchat.freenode.net/?channels=%23terasology)) if you encounter any issues.

---

- Tags: git, gradle, install
- Categories: Code, Outreach/Research
- **Beginner Task**

## #2: Create a new block

Terasology's entity system allows developers and modders to easily add new blocks and items to the game using simple, JSON-based definition files. This task will involve adding a simple block to Terasology's Sample module and testing it out in-game.

### Definition of 'Done'

- A pull request containing a new decorative block (`.png` and `.block` files) is submitted to the https://github.com/Terasology/Sample repository.
- A screenshot is submitted of your name being spelled out in-world, using the block to build each letter.

### Where to start?

- Following the instructions in https://github.com/MovingBlocks/Terasology/wiki/Developing-Modules#fetch-an-existing-module, fetch the Sample module to your local environment. Add a new block to the module using the guide in https://github.com/Terasology/TutorialAssetSystem/wiki/Add-New-Block (the name and texture are up to you!), then submit the required deliverables!
  - Use the `giveBlock` console command to obtain the block in-game.
- Don't forget to contact us via the [Support Forum](http://forum.terasology.org/forum/support.20/) or IRC (#terasology on [freenode](http://webchat.freenode.net/?channels=%23terasology)) if you encounter any issues.

---

- Tags: art, design, json
- Categories: Code
- **Beginner Task**

## #3: Develop an in-game credits screen

Terasology has a long [list of contributors and credits](https://github.com/MovingBlocks/Terasology/blob/develop/docs/Credits.md). It would be really cool to have this file viewable ingame as a typical [closing credits](https://en.wikipedia.org/wiki/Closing_credits) screen.

### Definition of 'Done'

- A new NUI widget, `UIScrollingText`, is created. It is designed to load a large text string (too high to fit on a single screen) and scroll from the bottom of the screen to the top until the entire string is shown.
- A new NUI screen is created, with a `UIScrollingText` containing a modified version of Credits.md (intro paragraph removed, has each contributor / icon / library on a separate line, potentially with links removed). It should be accessed using a new button added to the main menu.

### Where to start?

- Check out the [NUI Quick Start](https://github.com/Terasology/TutorialNui/wiki/Quick-Start) tutorial for information on how to create a NUI screen and work with the framework.

---

- Tags: java
- Categories: Code, User Interface

---
---
---

## #X: Name

Words

### Definition of 'Done'

- Words
- Words

### Where to start?

- Words
- Words

---

- Tags: comma, separated
- Categories: Code, Documentation/Training, Outreach/Research, Quality Assurance, User Interface