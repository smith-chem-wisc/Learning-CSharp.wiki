### Code Style
Much like writing prose, writing code involves stylistic choices. Some books or articles are quite easy reads and communicate their intent and content clearly, and others confuse and obfuscate. The same is true of code. Here we will discuss some basic tenants and tactics of code style.

The core tenant is:

_**Make your code easy to read and understand.**_

The reason why code readability is so important is because the code you write must often be maintained by other people. Alternatively, it must be maintained by "future you" - you a month or a year from now, etc. Believe it or not, you will end up writing so much code over your career that you will forget how some of it works. Code style helps you re-familiarize yourself with your old code. If your code cannot be understood by others, it cannot be maintained, and it must either be rewritten or removed entirely.

Code style is somewhat subjective and varies between programming languages, but there are a few strategies and tactics that are generally agreed upon. 

1. _Avoid copying and pasting code._ 
It is typically a very bad idea to copy and paste code, though exceptions can be made. If you need to re-use blocks of code, create a new function with that code inside and then call the function as you need to. The reason why copying and pasting code is such bad practice is because if you make a mistake in the block of code, and you have copied it 5 times, the mistake must be fixed in 5 different places. If one of those places is missed (likely), then the mistake will persist in the code until someone notices. If you put it in a function, and call the function when you need, the mistake can be fixed once (inside the function) and hopefully does not need to be dealt with again.

2. _Descriptive variable/method names._
This topic has been harped on already in previous lessons, but I'll repeat it here. Use variable/method names that describe what the variable/method represents. Don't use names like "temp" or "ok" - they do not help whoever is reading your code figure out what is going on. It is very easy to fall into this habit once you start. There are some exceptions to this rule, because certain seemingly nonsensical variable names (such as `i`) are used in specific contexts and any programmer will understand what these are being used for.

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

    It is conventional to add a space after the comment is declared, for readability.

4. _Avoiding "magic numbers"._


5. _Capitalization conventions._


6. _Enclosing single-line conditional/loop statements in curly brackets._


7. _Explicit versus implicit typing._


8. _Characters per line._


9. _Use of whitespace._


There are many opinions about code style - ask 10 different programmers about how to style code and you will get 10 different answers. Each team and/or project will probably have its own style(s). The developers on the project will help you structure your code appropriately.

### Miscellaneous Topics
#### Reading and writing to files on the hard disk
#### Integer math
#### Maximum values
#### Switches

## Homework 4
### Calculator - Part 4