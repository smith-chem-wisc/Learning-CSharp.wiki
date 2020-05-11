## Lesson 1
### Why code? The purpose of a program (automation of work)
Computers were invented to perform computations so that humans don't have to. Computers are thus meant to save time and effort by performing menial computational work that would be time-consuming and/or tedious for humans to do. 

However, computers must be told what the computation is; for example, you could have the computer print out all numbers for 2^x where x ranges from 0 to 100. You could do this calculation manually but it would take a while; a computer could do this in milliseconds. However, it must be told to calculate 2^x from x=0 to x=100. 

This is what computer programming is: a set of instructions for computers to perform. It is the task of the computer programmer to give the computer accurate instructions. Computers are very literal beings and need to be given tasks in a very specific manner; they have their own language with its own syntax, vocabulary, etc. called "machine language".

Machine language is very difficult for humans to understand and learn, and so we have created intermediate languages that are intelligible to us. The programming language we will use in these lessons is C# (pronounced "see sharp"). Luckily, the C# language was invented by humans and so it is designed to be easy to learn. This intermediate language is transformed ("compiled") into machine language automatically by a C# compiler.

### CPU, RAM, and disk; time cost of storing/retrieving data from RAM vs. disk


### Input and Output (I/O) (from/to console, from/to disk)


### Storing data in primitive types (int, double, etc.)



## Homework 1
### Calculator - Part 1
* Open Visual Studio and create a new project. Select the Console App (.NET Core) template. Name your project "ConsoleCalculator".
* Delete the "Console.WriteLine("Hello World!");" line.
* Write a line of code that will print out `42` (without the quotes) to the console.
* On the top area of Visual Studio, click the button with the green arrow that says "ConsoleCalculator". This runs the program.
* Did your program print out `42`? If so, continue.
* Replace the line of code that prints out `42` with a line of code that asks the user for a number. Store that number in a primitive variable. Then write a line of code that prints that number to the console. Run the program; does it work?
* Try to run your program and when it prompts for input, try putting in `42.5`. Does your program handle a decimal value or does it print an error message?
* Try running it again but put in a value that isn't a number, like `number`. Does it report an error message? Is the error message useful or confusing?