# Replay Tests

## Overview

With Record & Replay addition, it is now possible to record a play session and then replay them in a testing environment to test the game. This type of test is called "Replay Test". With them, it is possible to write JUnit tests that check the game right after a replay is loaded, during a replay and also when the replay ends. 
This wiki page has the purpose to explain how Replay Tests work and also how to write one of these tests. There is also a template test ("Terasology/engine-tests/src/test/java/org/terasology/replayTests/templates/ReplayTestTemplate.java") and an example test ("Terasology/engine-tests/src/test/java/org/terasology/replayTests/ExampleReplayTest") in the main repository, develop branch.

**DISCLAIMER: These changes are still to be merged to the develop branch. Meanwhile, they are located at https://github.com/iaronaraujo/Terasology/tree/replay_test_dev**

With the addition of the Record & Replay feature, a new module that uses replays for testing purposes was created: [TestReplayModule](https://github.com/Terasology/TestReplayModule). With this module, it is now possible to record a play session and then replay them in a testing environment to test the game. This type of test is called "Replay Test". These tests are JUnit tests that check the game right after a replay is loaded, during a replay and also when the replay ends.

This wiki page has the purpose to explain how Replay Tests work and also how to write one of these tests. There is also a [template test](https://github.com/Terasology/TestReplayModule/blob/master/src/test/java/org/terasology/replayTests/templates/ReplayTestTemplate.java) and an [example test](https://github.com/Terasology/TestReplayModule/blob/master/src/test/java/org/terasology/replayTests/ExampleReplayTest.java) in the module's main repository.


## Writing Replay Tests

First, it is necessary to download the TestReplayModule since it has the classes necessary to create a ReplayTest. Instructions on how to fetch a module [here](https://github.com/MovingBlocks/Terasology/wiki/Developing-Modules). 

To make a replay test, create a class in the package "replayTests" and make it extend `ReplayTestingEnvironment`. This environment class is responsible for starting the game in a replay state while using an instance of TerasologyEngine that can be accessed by the test class.

The next step should be to create a thread that runs `ReplayTestingEnvironment`'s `openReplay` method with the name of the recording to be played, so when the thread run, it will open a replay while the testing can be done in the main thread.

![](https://github.com/iaronaraujo/images/blob/master/testingWiki1.png)

After the first two steps, write a public method with `@Test` annotation as you would with a normal JUnit test. In this test, make the thread call its `run` method and then open a `try-catch` block. The assertions will be inside the `try-catch` block. As it can be seen in `ReplayTestTemplate` and in the image below, there are two important `while` statements that divide the code and therefore should be in every replay test. The first `while` runs until the replay is fully loaded. The tests that check the initial values of a replay should be written right after this `while`. The second `while` runs while the replay is playing and only stops when the replay finishes. Therefore, the asserts that check values in the middle of a replay should be inside this `while`, and the ones that test things right after a replay is finished should be placed right after it.

![](https://github.com/iaronaraujo/images/blob/master/testingWiki2.png)

When the tests finish their execution, it is important to close the replay properly. To do this, it is necessary to create a new public method with the `@After` annotation that calls the engine's `shutdown` method and then waits for the thread to end by calling its `join` method.

![](https://github.com/iaronaraujo/images/blob/master/testingWiki3.png)

For a better understanding of how to write ReplayTests and what can be tested using them, I suggest checking the [example test](https://github.com/Terasology/TestReplayModule/blob/master/src/test/java/org/terasology/replayTests/ExampleReplayTest.java).

## Suggestions and Important notes

* It is generally better to test things only in the beginning and in the ending of a replay since the replay doesn't stop while the asserts are being checked. Therefore, testing things in the middle of a replay may not have the expected behavior.
* As of now, the Replay Tests should also have the `@Ignore` annotation since Jenkins cannot run headed tests.
* There is a known issue that happens when more than one replay test is selected to run. The first test runs fine but the ones that come after it get stuck during the initialization of the game.
* Besides the `openReplay` method in the `ReplayTestingEnvironment` class, there is also an `openMainMenu` method, which opens the game in the main menu instead of opening the replay. To test replays using this method, the user has to manually select a replay to run.
* There is an [InvertedExampleReplayTest](https://github.com/Terasology/TestReplayModule/blob/master/src/test/java/org/terasology/replayTests/InvertedExampleReplayTest.java) class that makes the engine run on the main thread while the tests run on another thread. This class tests exactly the same thing as the ExampleReplayTest and was created to test some things out and to show that it is possible to structure the tests in a way different from the template.
