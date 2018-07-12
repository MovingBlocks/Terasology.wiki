# Replay Tests

## Overview

With Record & Replay addition, it is now possible to record a play session and then replay them in a testing environment to test the game. This type of test is called "Replay Test". With them, it is possible to write JUnit tests that check the game right after a replay is loaded, during a replay and also when the replay ends. 
This wiki page has the purpose to explain how Replay Tests work and also how to write one of these tests. There is also a template test "Terasology/engine-tests/src/test/java/org/terasology/replayTests/templates/ReplayTestTemplate.java".