Modding API
=================

Terasology's engine uses a whitelisting approach to expose an API for modules using two methods:

* Classes or packages marked with the `@API` annotation
* Classes or packages in the basic whitelist defined in `ModuleManagerImpl.java`

This is to both protect the user's system from malicious code (for instance you cannot use `java.io.File` directly) and to better document what is available.

While modules can themselves use the `@API` annotation to mark interesting code for reuse no special security is attached at this point beyond the engine. Any module can use anything from any other module it declares as a dependency.

The `ApiScraper.java` class will output a list of all `@API` marked functionality. An outdated sample is visible in the original [ApiScraper PR](https://github.com/MovingBlocks/Terasology/pull/2079#issuecomment-167278289)

As we improve our documentation system expect to eventually see a JavaDoc-like setup highlighting just the modding API related classes. Track status via [#2143](https://github.com/MovingBlocks/Terasology/issues/2143)