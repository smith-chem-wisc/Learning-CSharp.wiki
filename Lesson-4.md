### Code Style
Much like writing prose, writing code involves stylistic choices. Some books or articles are easy to read and communicate their intent and content clearly; others confuse and obfuscate. The same is true of code. Here we will discuss some basic tenants and tactics of code style.

The core tenant is:

_**Make your code easy to understand and maintain.**_

The reason why code readability is so important is because the code you write must often be maintained by other people. Alternatively, it must be maintained by "future you" - you a month or a year from now, etc. Believe it or not, you will end up writing so much code over your career that you will forget how some of it works. Additionally, most of the software developer's time is spent maintaining old code rather than writing new code - to the tune of [80% of your time](https://en.wikipedia.org/wiki/Software_maintenance). Code style helps you re-familiarize yourself with your old code. If your code cannot be understood by others, it cannot be maintained, and it must either be rewritten or removed entirely. This takes time and effort, and detracts from other more productive enterprises. Be respectful of your fellow developers' time by writing clean, maintainable code.

Code style is somewhat subjective and varies between programming languages, but there are a few strategies and tactics that are generally agreed upon. 

1. _Avoid copying and pasting code._ 

    It is typically a very bad idea to copy and paste code, though exceptions can be made. If you need to re-use blocks of code, create a new function with that code inside and then call the function as you need to. The reason why copying and pasting code is such bad practice is because if you make a mistake in the block of code, and you have copied it 5 times, the mistake must be fixed in 5 different places. If one of those places is missed (likely), then the mistake will persist in the code until someone notices. If you put it in a function, and call the function when you need, the mistake can be fixed once (inside the function) and hopefully does not need to be dealt with again.

2. _Descriptive variable/method names._

    This topic has been harped on already in previous lessons, but I'll repeat it here. Use variable/method names that describe what the variable/method represents. Don't use names like "temp" or "ok" - they do not help whoever is reading your code figure out what is going on. It is very easy to fall into this habit once you start. There are some exceptions to this rule, because certain seemingly nonsensical variable names (such as `i` inside of a `for` loop) are used in specific contexts and any programmer will understand what these are being used for.

3. _Comments._

    A comment is a line of code that doesn't get compiled and doesn't need to follow the rules of the programming language; it is written in English. Comments describe a piece of code. Below is an example of a comment.

    ```cs
    // This variable doesn't do anything.
    double notUsedForAnything = 5.0;
    ```
    You can write comments three different ways in C#:

    `//` - Single-line comment.

    `///` - Method/class summary. Visual Studio will use this comment style to provide a description of the method or class you're defining. (At this point we haven't defined our own classes; that comes in a couple of lessons.)

    `/* */` - Multi-line comment. `/*` defines the start of the comment, and `*/` defines the end.

    It is conventional to add a space after the comment is declared, for readability. Comments help other people understand what a piece of code does. Even if the code is relatively self-explanatory, it is best to add a "high-level" comment explaining the purpose of the code (i.e., what it does and why it exists).

4. _Avoiding "magic numbers"._

     [Magic numbers](https://en.wikipedia.org/wiki/Magic_number_(programming)) are when numbers are used in the code that are not stored in a variable name. For example, using `7` instead of `int numberOfTimesToLoop = 7`. There are two distinct disadvantages to using a number instead of a named variable. First, it becomes increasingly difficult to alter the code as the size of the program gets larger. If you have the same magic number used throughout your code, and you want to change the number, it must be changed in each place in the code where the number is used. If you use a named variable, then simply assigning a different value to the variable will alter the code in many places automatically. The other issue that magic numbers creates is that a magic number does not help the reader understand the purpose of the number, whereas a named variable does, through its name.

5. _Naming/capitalization conventions._

    Capitalization is often used to make code easier to read. There are several different conventions:

    Pascal case - Each word in the variable name begins with a capital letter. For example, `MyVariableName`.

    Camel case - The same as Pascal case, except the first word begins with a lower-case letter. For example, `myVariableName`.

    Underscores - This is somewhat more rare and used in particular places, which we will discuss later. For example, `_myVariable` or `my_Variable`.

6. _Enclosing single-line conditional/loop statements in curly brackets._

    You can actually use conditionals (if/else) and loops (for/while) without curly brackets if the body of the conditional/loop is only one line. For example:

    ```cs
    if (3 > myVariable)`
       `Console.WriteLine("Test");
    ```

    This is valid code because the Console.WriteLine statement is only one line of code; however, it is more difficult to maintain and arguably harder to read compared to using curly brackets. Curly brackets are preferred because if a second line must be added to the body, it is easier to do so if the curly brackets are already there. Secondly, explicitly using curly brackets helps the eye to see the body of the code as one cohesive unit.

7. _Explicit versus implicit typing._

    C# has a feature called implicit typing, where the type of variable does not actually need to be declared if the type is not ambiguous. Implicit typing uses the `var` type. For example:

    ```cs
    var myNumber = 3.0;
    double myNumber2 = 3.0;
    ```

    If you mouse over the `var` in Visual Studio, you will see that the `var` is actually of the `double` type. When we assigned the value of myNumber to 3.0, this is unambiguously a `double`; the `double` type does not actually need to be declared. Generally speaking, I prefer explicit typing in most cases but `var` is helpful at times to in shorten the line of code to make it more readable. It is generally regarded as bad practice to use `var` if the type is ambiguous to the reader, even if the type is unambiguous to the compiler.

8. _Characters per line._


9. _Use of whitespace._


10. _Avoid complexity._


There are many opinions about code style - ask 10 different programmers about how to style code and you will get 10 different answers. Each team and/or project will probably have its own style(s). The developers on the project will help you structure your code appropriately.

### Miscellaneous Topics
#### Integer math
#### Maximum values
#### Switches

## Homework 4
### Calculator - Part 4