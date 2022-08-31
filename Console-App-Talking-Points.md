using System;
    - Start with "System.Console.WriteLine();" without the using directive.
    - Point out that this is getting hard to look out and is repetative.
    - Refactor to using System, "System is a namespace, Console is a class, writeline is a static method of that class.
    - We will talk more about namespaces in the next few videos and make our own, all you need to remember for now is that "a namespace is a grouping of classes" We will make our own namespaces, aka our own grouping of classes. 
    - "using allows you to import all types from a single namespace

    to demonstrate further, we could also do using System.Console
    and then just "WriteLine (Are we using more from System?)

    - using Directive, importing the tools we need
    - System is a class in C# built for us
        - example, Console.WriteLine("hello"); is a static method of System.  System.Console.WriteLine("Hello");
        - Right now, "using System" is greyed out because we are not using  this Directive anywhere in our application
        - But, if we write: Using Console.WriteLine(); then it is being used.
            Because Console.WriteLine(); is a method of System. 


Program Class and Static Void Main()
- The main method is automatically run when we start our application.
- A method that is automatically run like this is called an entry point.
- From now on, when we make any C# application, we will have a class called Program and a method called Main()
- Don't be concerned at the moment with what "static" or "void" means. Just be content that we need those keywords at this time to run our project. We will learn about those keywords very soon when we learn how to write our own methods.

-------

dotnet watcher,

------

Now that we have this very basic project set up. Let's play around with C# datatypes and build a very basic console application.

Renting a car

declaring a variable
    - lower camelCase
    - using strictly typed language even though C# can to var

String
Int (float, decimal, double)
    - There are other int types out there but you can look those up and C# is really good about tell you if you need it
    - about memory, this is why you are seeing this but not really important for our projects right now
        -Further exploration resources
bool

BRNACHING with BOOLEANS and conditionals

----------------

METHODS
- What are methods? Predefined code that can be used again and again
- If you have learned other languages you are familar with Methods and just like other languages, C# has many many built in methods
- demo built in Methods
    - toString()
    - int32()
- You can look up others, at the end of this section will be text on how to do that "reference to text later", just type in C# and what you want a method to do

- We can even make our own Methods.
- Lets do that by moving our logic into a new method that we will make
- Again we do this because now we can call that method whenever we like and it makes our code more readable. 
----------------------

CLASSES and NAMESPACES
Before we go any further, we need to address a problem you may have noticed is starting
- We can't keep working in the MAIN method like this. It is going to become too big and too unreadable.
- We need to start making other .cs files so we can organize our code better
- How should we do that?
- C# convention says that any backend logic, in other words, any logic that is not concerned with interacting with the user, should go in a .cs file in a Model folder.
Lets make that now.

- Move the age checker to the class 
------------
NAMESPACES

- the Program class can't speak to the new class
- solved with NAMESPACES


----------------
- new class
- make a list of movies the user can see based on their age.
    - G = anyage
    - PG = any age but Parental Guidance is recommend
    - PG-13 = 13 years or older
    - R = 18 years or older

Arrays
Lists
Dictionaries

For each loops
for loops

----------------

Now that you have gone through the introduction videos.
Here are docs from Microsoft about the things we have learned.
You may not understand everything in these docs but you should reconize most of the vocbulary we have covered.
Remember that working with the docs, even if the docs are dense, is important and part of being a programmer.

When you read the docs, it is good practice to rewrite them in a way that makes sense to you.
ex, take dense language and rephrase it to something simplir or more familiar to you.

https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/using-directive