* * * * Welcome to the 20240213_CONSTRUCTOR_OVERLOADING-Wiki-Page wiki!* * * * 


CONSTRUCTOR IN JAVA:

A constructor in Java Programming is a block of code that initializes (constructs) the state and value during object creation.

It is called every time an object with the help of a new () keyword is created.

Even if you haven’t specified any constructor in the code, the Java compiler calls a default constructor.

Syntax :

class ClassName
{

 ClassName()

{ 

//creating a constructor

}

}


Type of Constructor:
1. Default constructors :-have No parameter

2. Parameterized constructors : we can pass parameters


**Constructor Overloading **

Constructor overloading in Java refers to the concept of defining multiple constructors within a class, each with a different signature.

This allows objects of the class to be instantiated in different ways, depending on the arguments passed to the constructor.

public class Example

{
    private int x;
    private int y;

    // Constructor with no arguments
    public Example() {
        this.x = 0;
        this.y = 0;
    }

    // Constructor with one argument
    public Example(int x) {
        this.x = x;
        this.y = 0;
    }

    // Constructor with two arguments
    public Example(int x, int y) {
        this.x = x;
        this.y = y;
    }

    // Other methods of the class
    // ...
}


Example obj1 = new Example();          // Calls constructor with no arguments

Example obj2 = new Example(5);         // Calls constructor with one argument

Example obj3 = new Example(10, 20);    // Calls constructor with two arguments

