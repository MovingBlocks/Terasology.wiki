Google looks for:

- A mix of tasks across multiple categories. (Code, Documentation/Training, Outreach/Research, Quality Assurance, and User Interface)
- Tasks of appropriate scope, length, and complexity.
- Fully fleshed out descriptions with enough information to get started on.
- Clear and understandable descriptions and titles.
- Appropriate tags for searchability.

It is possible to link to external resources for more detail, but the core task description must be on the contest website.

## #1: Set up a local workspace and run Terasology from source

### Description

To get started with coding for Terasology you'll need to have the game's engine repository up and running in a local workspace. This is a fairly easy task to start off with an integral prerequisite for some of the more challenging ones!

### Definition of 'Done'

- A screenshot is submitted of your favourite IDE (or text editor) displaying Terasology's source code.
- A second screenshot is submitted, displaying the game running from source.

### Where to Start?

- Following the instructions in https://github.com/MovingBlocks/Terasology/wiki/Preparing-an-Engine-Workspace, create a fork of Terasology's engine repository, clone it to your local workspace and run the game from source.
- Don't forget to contact us via the [Support Forum](http://forum.terasology.org/forum/support.20/) or IRC (#terasology on [freenode](http://webchat.freenode.net/?channels=%23terasology)) if you encounter any issues.

- Tags: git, gradle, install
- Categories: Code, Outreach/Research
- **Beginner Task**

## #2: Develop an in-game credits screen

### Description

Terasology has a long [list of contributors and credits](https://github.com/MovingBlocks/Terasology/blob/develop/docs/Credits.md). It would be really cool to have this file viewable ingame as a typical [closing credits](https://en.wikipedia.org/wiki/Closing_credits) screen.

### Definition of 'Done'

- A new NUI widget, `UIScrollingText`, is created. It is designed to load a large text string (too high to fit on a single screen) and scroll from the bottom of the screen to the top until the entire string is shown. _[Optional / Advanced]_ API features include:
  - A function to start/stop scrolling.
  - A scroll speed modifier.
  - The ability to automatically "restart" the widget when it fully reaches the top.
  - Fancy text support (HTML, Markdown etc.)
- A new NUI screen is created, with a `UIScrollingText` containing a modified version of Credits.md (intro paragraph removed, has each contributor / icon / library on a separate line, potentially with links removed). It should be accessed using a new button added to the main menu.

### Where to start?

- Check out the [NUI Quick Start](https://github.com/Terasology/TutorialNui/wiki/Quick-Start) tutorial for information on how to create a NUI screen and work with the framework.

- Tags: java
- Categories: Code, User Interface