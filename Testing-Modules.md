## Unit Tests

The build server runs `gradlew unitTest` to run [JUnit](https://junit.org/junit5/) tests included in your module. 

## Integration Tests

Unit tests that are each focused on the behavior of a small amount of code
are the best at giving you fast feedback and a precise description of what's wrong.

Sometimes that's not enough, and you also need ***integration tests***:
scenarios that test the integration of your system with the engine
and the other modules it depends on.

Terasology provides extensions to JUnit that will help set up a fully configured engine and module environment for your integration tests: [`engine-tests:org.terasology.engine.integrationenvironment`](https://github.com/MovingBlocks/Terasology/tree/develop/engine-tests/src/main/java/org/terasology/engine/integrationenvironment)

🚧 **TODO**: set up a javadoc server that includes classes from `/engine-tests/src/main/`.

## Logging

🚧 _stub_ 🚧
