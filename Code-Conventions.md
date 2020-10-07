Over the course of its life, every project develops it's own code conventions, and Terasology is no different. Note that we try and stick to the standard Java conventions as much as possible.

## Identation
We follow the [1TBS](https://en.wikipedia.org/wiki/Indentation_style#Variant:_1TBS_.28OTBS.29) (One true brace style) exclusively. Also, every text file (be it code, or text-asset like json) should end with an empty line.

For all code files, we follow a 4-space identation style, and firmly believe in the saying "death to all tabs".
```
void someFunction() {
    doSomething();
    doSomethingElse();
}
```

However, for asset files (like json, that is used for all prefab and config files) we follow a 2-space indentation style.
```
container: {
  property1: "someValue",
  property2: "someOtherValue"
}
```

Note that even for single line `if` and `while` statements, we use brackets.
```
// Bad
if (something)
    // Do something

// Good
if (something) {
    // Do something
}
```

## Naming Conventions
Almost everything uses either camelCase, or PascalCase (same as camelCase, but with the first letter capitalized).

| Type | Style to follow |
| --- | --- |
| Package name | camelCase |
| Class or interface name | PascalCase |
| Functions and attributes | camelCase |
| Constants | ALL_CAPITAL |

For more information, refer to the [official Oracle docs](http://www.oracle.com/technetwork/java/codeconventions-135099.html).
```
package test;

class TestClass {
    private static final int SOME_CONSTANT = 0;

    int someInt;

    void doSomething() {
    }
}
```

## Starred Imports
**_Strictly avoid star imports in all cases_**  
A number of IDE's by default collapse imports into the star format. For instance, a collection of imports such as
```java
import java.util.List;
import java.util.Set;
import java.util.LinkedList;
import java.util.Locale;
import java.util.Optional;
import java.util.Arrays;
```
would be condensed down to
```java
import java.util.*;
```
Whilst this is shorter code, it has a few drawbacks. For these reasons we strictly avoid star imports. 

Of note is that IntelliJ is known to not behave nicely when it comes to disabling this. [There are details on how to disable it in this stack overflow QA](https://stackoverflow.com/questions/3587071/disable-intellij-starred-package-imports)


## Descriptive Variable Names
_**Almost all variables should have descriptive names**_  
A single letter variable is almost always not a descriptive name. This means that a developer should be able to isolate a proportion of the code and have a rough understanding of what each variable does. This does not require long and complicated names, but primarily means that a variable should be a complete word.

There are reasonable exceptions to this such as using `i` as a variable in a `for` loop.

## Gray areas
* TODO: Empty function blocks
* TODO: Indentation in multi-line function calls

## Others
- Use // TODO comments to note where something needs to be done
- Don't use Hungarian notation to denote types
- Use interfaces over concrete classes for variables (e.g. Map instead of HashMap). Feel free to use guava to construct the actual instance (e.g. Maps.newHashMap())
- Use complete imports, instead of * imports
- Never have any `if` or `while` constructs without brackets, even if they only contain a single statement.

## Checkstyle
Terasology uses Checkstyle to ensure that the styling is correct. For more information, refer to the [Checkstyle wiki page](https://github.com/MovingBlocks/Terasology/wiki/Checkstyle).

## Some Random Examples
Control flow keywords (if, while, for) and other similar constructs are followed by a space, and the actual conditional statement is not padded by any space inside the parentheses.
```
if (x == 5) {
    // Something
}

for (int i = 0; i < 10; i++) {
    // Something
}

while ((x > 10 && x >= 20) || (y == 8 || z == 16)) {
}
```

Conditional operator `?:` is also padded liberally with spaces.
```
int x = y == 10 ? 20 : 30;
```

A few extra parentheses to make things clear are always appreciated, but don't overdo them!
```
// Good
int x = (y == 10) ? 20 : 30;

// Bad
int x = ((y == (10)) ? (20) : (30));
```

In the interest of not repeatedly making the same points about our code style, here are the common issues. Although these comprise the "FAQ of style" it is by no means an exhaustive list. More information on contributing to Terasology in an effective manner can be found [in the main contributor workflow guide](https://metaterasology.github.io/docs/workflow/workflow.html).