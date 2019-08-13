# The ACBOBsTextAdventureEngine Command System.
Simple Docs.

***

## Command Class
This is where the magic happens.

This class defines commands.

### How to Define a Command

**IMPORTANT: Don't have a back-end function with the same name as a command!**

Initialise the Command Class, and define the Function.

The Command Class has This structure,

`Command(str name,str description,bool hasargs, str usage (not required))`

So to make a command Called `Test` that will print `"Hello, World!"`, we'd write,

`Command('Test','Prints Hello World',False)`

And if we try to run it now, we'll get an error because there is no `Test` function!

So, we will have to define the function, above the definition of the `Magic` Global.

```py
def Test():
    return 'Hello, World!'
```

````
: Test
Hello, World!