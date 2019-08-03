# The ACBOBsTextAdventureEngine Command System.
Simple Docs.

***

## Command Class
This is where the magic happens.

This class defines commands.

### How to Define a Command
**IMPORTANT: Commands will most likely not run pure python forever.**

Initialise the Command Class.

The Command Class has This structure,

`Command(str name,str description,str python code,bool hasargs, str usage (not required))`

So to make a command Called `Test` that will print `"Hello, World!"`, we'd write,

`Command('Test','Prints Hello World','print("Hello, World!")',False)`

And to use it in-game,

````
: Test
Hello, World!