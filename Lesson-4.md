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
    if (3 > myVariable)
       Console.WriteLine("Test");
    ```

    This is valid code because the Console.WriteLine statement is only one line of code; however, it is more difficult to maintain and arguably harder to read compared to using curly brackets. Curly brackets are preferred because if a second line must be added to the body, it is easier to do so if the curly brackets are already there. Secondly, explicitly using curly brackets helps the eye to see the body of the code as one cohesive unit.

7. _Explicit versus implicit typing._

    C# has a feature called implicit typing, where the type of variable does not actually need to be declared if the type is not ambiguous. Implicit typing uses the `var` type. For example:

    ```cs
    var myNumber = 3.0;
    double myNumber2 = 3.0;
    ```

    If you mouse over the `var` in Visual Studio, you will see that the `var` is actually of the `double` type. When we assigned the value of `myNumber` to `3.0`, this is unambiguously a `double`; the `double` type does not actually need to be declared. Generally speaking, I prefer explicit typing in most cases but `var` is helpful at times to shorten the line of code to make it more readable. It is generally regarded as bad practice to use `var` if the type is ambiguous to the reader, even if the type is unambiguous to the compiler.

8. _Characters per line._

    It is best to limit how wide a line of code is; generally, if you need to scroll over to see the end of the line, it is too long. Of course, monitors are of varying sizes, and some developers impose a character limit on a single line of code (for example, [80 characters](https://nickjanetakis.com/blog/80-characters-per-line-is-a-standard-worth-sticking-to-even-today) maximum per line). While I will not recommend a particular number of characters, simply know that it is good to keep an eye on how long your lines are, and try to maintain readability.

9. _Use of whitespace._

    As you have probably noticed with loops and conditionals, there is a convention to put spaces before the body of the loop/conditional. This is for readability; it helps to define the loop/conditional for the human eye. Adding a space after a `for`, `while`, `if`, operator, comment declaration, etc. is also good practice. For example:

    ```cs
    //not like this
    // like this
    ```

10. _Avoid complexity._

    This one is difficult to provide examples of, and perhaps most difficult to follow when you are at an intermediate level. At the beginning, you will only know how to write simple code, and so it can be easily understood and maintained. At the intermediate level, you know enough to be dangerous - enough to write complex code but not understand why it is problematic to do so. At higher levels of understanding, you will be able to solve a problem in many different ways and compare the pros and cons of each. There is sometimes a tradeoff between complexity (i.e., readability) and efficiency (speed). However, complexity carries its own problems; mistakes are introduced through incomplete understanding of the code you and others write. That is why an intermediate level of understanding often results in a more error-prone solution. Even if you understand your code completely, the risk of another developer not fully understanding your code and introducing mistakes with it is high. The simpler your code, the fewer mistakes you and others will make.

There are many opinions about code style - ask 10 different programmers about how to style code and you will get 10 different answers. Each team and/or project will probably have its own style(s). The developers on the project will help you structure your code appropriately.

You may be thinking that these guidelines are pedantic and not worth investing time in to follow. _Do not fall in to this trap._ It is probably even more important to follow stylistic rules/guidelines than to learn the syntax of a programming language. Learning these will help you make fewer mistakes (reducing the amount of time spent on maintenance) and reduce interpersonal friction with other developers on large projects.

### Miscellaneous Topics
#### Break and continue
The `break` statement prematurely ends a loop, and `continue` continues to the next iteration.

For example:
```cs
for (int i = 0; i < 10; i++)
{
   if (i == 1)
   {
      continue;
   }

   if (i == 7)
   {
      break;
   }

   Console.WriteLine(i);
}
```

The loop will print `0`, skip `1`, then print `2` through `6`, then exit the loop before `7` is printed.

#### Integer math
The `int` type behaves a little strangely with the division operator `/`. It will round down any result to the nearest whole number. For example, `6 / 5` evaluates to `1`, not `1.2`. This type of math is called integer math; it only occurs when both sides of the operator are `int`s. If you want to get a `double` out as a result, you can convert one or both of the numbers to `double`s. For example, `6.0 / 5` produces `1.2` as a result. You can also _cast_ (a way to convert types) an `int` to a `double`.

```cs
int myNumber = 3;
int mySecondNumber = 4;
double result = (double)myNumber / mySecondNumber;
Console.WriteLine(result);
```

#### Maximum values
Types such as `int`, `double`, etc. have maximum and minimum values because the amount of data that can be stored in them is limited by the compiler (and the operating system). For example, an `int` has a maximum value of about 2 billion and a minimum value of negative 2 billion. If a numerical type exceeds its maximum value, it will wrap around (overflow) into the negative side; for example:

```cs
int myNumber = 2147483647;

// this prints 2147483647
Console.WriteLine(myNumber);

myNumber++;

// this prints -2147483648
Console.WriteLine(myNumber);
```

Reference:
https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types

#### Switches
Some `if` statements can be simplified with a `switch` statement. A `switch` is best when there are many paths through a condition block, and the paths are small.

For example:
```cs
int myNumber = int.Parse(Console.ReadLine());
switch (myNumber)
{
   case 1: Console.WriteLine("Number is one"); break;
   case 2: Console.WriteLine("Number is two"); break;
   case 3: Console.WriteLine("Number is three"); break;
   case 4: Console.WriteLine("Number is four"); break;
   default: Console.WriteLine("Not 1, 2, 3, or 4"); break;
}
```

The switch statement is equivalent to:

```cs
if (myNumber == 1)
{
   Console.WriteLine("Number is one");
}
else if (myNumber == 2)
{
   Console.WriteLine("Number is two");
}
...
```

The switch clearly takes less space and can be more readable in many contexts. Putting the `break` statement on the same line as the rest is a stylistic choice and some developers prefer to have it on a separate line.

## Homework 4
### Calculator - Part 4
* Write a calculator that will read in a number, store it in a variable, then read in an operator and store it in another variable (`string` type). Read in another number if the operator requires two numbers. Implement the following functions: add (+), subtract (-), multiply (*), divide (/), remainder (%), power (^), factorial (!), square root (sqrt), is prime number (?).

For example, if a user inputs:
`3`
`sqrt`

Calculate the square root of 3 and print it out.

* Make the calculator not exit until the user types `exit`. (Hint: use a `while` loop.)
* If a user puts in an operator that is not recognized, print a useful error message.
* Write a summary comment (///) before each method definition that explains what the method does. Show your code to a colleague and see if they understand what your methods do from the comments.