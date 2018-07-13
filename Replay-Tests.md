# Replay Tests

## Overview

With Record & Replay addition, it is now possible to record a play session and then replay them in a testing environment to test the game. This type of test is called "Replay Test". With them, it is possible to write JUnit tests that check the game right after a replay is loaded, during a replay and also when the replay ends. 
This wiki page has the purpose to explain how Replay Tests work and also how to write one of these tests. There is also a template test ("Terasology/engine-tests/src/test/java/org/terasology/replayTests/templates/ReplayTestTemplate.java") and an example test ("Terasology/engine-tests/src/test/java/org/terasology/replayTests/ExampleReplayTest") in the main repository, develop branch.

**DISCLAIMER: These changes are still to be merged to the develop branch. Meanwhile, they are located at https://github.com/iaronaraujo/Terasology/tree/replay_test_dev **

## Writing Replay Tests

To make a replay test, simply create a class and make it extend `ReplayTestingEnvironment`. This environment class is responsible for starting the game in a replay state while using an instance of TerasologyEngine that can be accessed by the test class for testing purposes.

The next step should be to create an anonymous thread which calls `ReplayTestingEnvironment`'s `openReplay` method, so when the thread run, it will open a replay while the testing can be done in the main thread.

