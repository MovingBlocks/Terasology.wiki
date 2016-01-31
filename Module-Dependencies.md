Placeholder - TODO!

## module.txt



## Module dependencies

You may end up fetching or creating a module that depends on other modules. Again our Gradle setup makes this super easy to handle!

If you fetch a module `X` that has a dependency on module `Y` the next execution of any `gradlew` command will automatically fetch a binary copy of module `Y` including in turn any of *its* dependencies (a "transitive" dependency).

Any binary module dependency will be stored both in your local Gradle cache as well as in `/modules` where the game will use it from at runtime.

If you later fetch the source code for module `Y` it will automatically take precedence over any old binary copy of `Y`
 
You can delete any binary copies of modules at any time then rerun `gradlew` to have them re-fetched.

