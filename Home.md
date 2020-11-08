# Description

InfiniteNumber is a struct usable in Unity that represent an integer with infinite capacity and precision.

It is a wrapper for C# BigInteger struct with a custom inspector drawer, serialization support, and overloaded operators and cast for ease of use. 

# Content

* InfiniteNumber.cs which define the class
* InfiniteNumberDrawer.cs which define a custom drawer for the struct

# How To Use

Simply use it like any other value type.

You can also use it with a string that will be parsed. For example:  
`InfiniteNumber nb = "123 456 789";`  
The parser will filter any non-digit characters, meaning "1a2a3" will be interpreted as 123.

If you want, you can edit the separation character by changing:  
`const char separationCharacter = ' ';`  
At the top of the InfiniteNumber.cs file.

# Author / License

This is entirely created by Lucas Sarkadi.

It's under a Creative Commons Zero v1.0 Universal licence, meaning it's free to use in any project with no need to ask permission or credits the author.



