# Replay Tests

## Overview

With the addition of the Record & Replay feature, a new module that uses replays for testing purposes was created: [TestReplayModule](https://github.com/Terasology/TestReplayModule). With this module, it is now possible to record a play session and then replay them in a testing environment to test the game. This type of test is called "Replay Test" and they 
 are JUnit tests that check the game right after a replay is loaded, during a replay and also when the replay ends.

This wiki page has the purpose to explain how Replay Tests work and also how to write one of these tests. There is also a [template test](https://github.com/Terasology/TestReplayModule/blob/master/src/test/java/org/terasology/replayTests/templates/ReplayTestTemplate.java) and an [example test](https://github.com/Terasology/TestReplayModule/blob/master/src/test/java/org/terasology/replayTests/ExampleReplayTest.java) in the module's main repository.


## Writing Replay Tests

First, it is necessary to download the TestReplayModule since it has the classes necessary to create a ReplayTest. Instructions on how to fetch a module [here](https://github.com/MovingBlocks/Terasology/wiki/Developing-Modules). It is also important to put the recording that will be tested in the "assets/recordings" module's folder.

To make a replay test, create a class in the package "replayTests" and make it extend `ReplayTestingEnvironment`. This environment class is responsible for starting the game in a replay state while using an instance of TerasologyEngine that can be accessed by the test class.

The next step should be to create a thread that runs `ReplayTestingEnvironment`'s `openReplay` method with the name of the recording to be played, so when the thread run, it will open a replay while the testing can be done in the main thread.

`public class ReplayTestTemplate extends ReplayTestingEnvironment { //Every replay test should extend ReplayTestingEnvironment

    /*
     * To test the replay while it is executing, it is necessary to create threads which will run the replays.
     */
    private Thread replayThread = new Thread() {

        @Override
        public void run() {
            try {
                //This is the title of the replay to be played. It is generally the name of the folder in the 'recordings' directory.
                String replayTitle = "REPLAY_TITLE";

                //This executes the game opening the replay desired for testing. It is always 'TEST_CLASS_NAME.super.openReplay(replayTitle)' .
                ReplayTestTemplate.super.openReplay(replayTitle);
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    };`

After the first two steps, write a public method with `@Test` annotation as you would with a normal JUnit test. In this test, make the thread call its `run` method and then open a `try-catch` block since the assertions will be inside this block. As it can be seen in `ReplayTestTemplate` and in the image below, there are two important `while` statements that divide the code and therefore should be in every replay test. The first `while` runs until the replay is fully loaded. The asserts that check the initial values of a replay should be written right after this `while`. The second `while` runs while the replay is playing and only stops when the replay finishes. Therefore, the asserts that check values in the middle of a replay should be inside this `while`, and the ones that test things right after a replay is finished should be placed right after it.

`@Test
    public void testTemplate() {
        replayThread.start(); //always start the thread before the test, so the replay can execute.
        try {

            /*
            This 'while' is useful because when it is over it means everything in the replay was loaded, which means it
            is possible to test the replay's initial state, such as the player character's initial position.
             */
            while (!isInitialised() || getRecordAndReplayStatus() != RecordAndReplayStatus.REPLAYING) {
                Thread.sleep(1000); //this sleep is optional and is used only to improve the game performance.
            }

            //the checks of initial states should be written here, between the 'while' statements.

            //The code inside this 'while' will execute while the replay is playing.
            while (getRecordAndReplayStatus() != RecordAndReplayStatus.REPLAY_FINISHED) {
                //Tests can be written here to check something in the middle of a replay.

                /*
                Example of test: The test in the comment below gets the event system and checks if the RecordedEvent of
                number 1000 was already processed. If it was, it tests something. This is useful to test, for example,
                if a block disappeared after its destruction, if the player location changed after a certain movement
                event was sent.
                 */
                /*
                EventSystemReplayImpl eventSystem = (EventSystemReplayImpl) CoreRegistry.get(EventSystem.class);
                if (eventSystem.getLastRecordedEventPosition() >= 1000) {
                    //test something
                }
                */

                //this sleep is optional and is used only to improve the game performance.
                Thread.sleep(1000);
            }
            //tests can be written here to test something at the end of a replay.
        } catch (Exception e) {
            e.printStackTrace();
        }
    }`

When the tests finish their execution, it is important to close the replay properly. To do this, it is necessary to create a new public method with the `@After` annotation that calls the engine's `shutdown` method and then waits for the thread to end by calling its `join` method.

`@After
    public void closeReplay() throws Exception {
        //these last two lines are important to correctly shutdown the game after the tests are done.
        super.getHost().shutdown();
        replayThread.join();
    }`

For a better understanding of how to write ReplayTests and what can be tested using them, I suggest checking the [example test](https://github.com/Terasology/TestReplayModule/blob/master/src/test/java/org/terasology/replayTests/ExampleReplayTest.java).

## Suggestions and Important notes

* It is generally better to test things only in the beginning and in the ending of a replay since the replay doesn't stop while the asserts are being checked. Therefore, testing things in the middle of a replay may not have the expected behavior.
* As of now, the Replay Tests should also have the `@Ignore` annotation since Jenkins cannot run headed tests.
* There is a known issue that happens when more than one replay test is selected to run. The first test runs fine but the ones that come after it get stuck during the initialization of the game.
* Besides the `openReplay` method in the `ReplayTestingEnvironment` class, there is also an `openMainMenu` method, which opens the game in the main menu instead of opening the replay. To test replays using this method, the user has to manually select a replay to run.
* There is an [InvertedExampleReplayTest](https://github.com/Terasology/TestReplayModule/blob/master/src/test/java/org/terasology/replayTests/InvertedExampleReplayTest.java) class that makes the engine run on the main thread while the tests run on another thread. This class tests exactly the same thing as the ExampleReplayTest and was created to test some things out and to show that it is possible to structure the tests in a way different from the template.
