In FScript everything is one of three things:
* A function
* A literal
* An operator

## Functions
Functions are the building blocks of FScript.
> **Fun Fact:** The F in FScript stands for Function.

A function is much like one in any other programming/scripting language.
You can call them in one of two ways:

* `myFunction(parameters);` This is a lot like the way you call functions in JavaScript.
* `myFunction;` This one is easier to use, but you cannot pass in parameters.

You can make functions using `def`

```
1| def(<myFunction>) -> {
2|  * do something.
3| };
```

On line 1, we call `def`, and pass in a **memory** literal. This will be the name of our function.
We then use the arrow (`->`) operator to pass in a **yield**. A yield is like a extra parameter, but it can be a block. You can also use a yield without using parentheses. In your own functions the `yield` function will give you the result of the yield.

And line 2 is just a **line comment** (`*`).

(line 3 closes the block.)

Functions can also be plain values as well.

```
1| def(<myVar>) -> "BINGO!";
2| print(myVar);
```

Here we see use of the `print` function. It does what you think (prints to console.)

## Literals
Literals can be one of four types:
* A string (defined with double quotes and like any other language)
* A number (it's a number)
* A boolean (true or false)
* A memory literal (basically a string defined with angle brackets. [[see more|In-Depth:-Memory-literals]])

They are static values which **cannot** be changed.

## Operators
These are basically just like any other programming language's operators, although you should note **there are no arithmetic operators** (`+`, `-`, `*`, `/`.)


***

These components, along with comments (`*` is a line comment, `** ... **` is a block), make a program.

Default function you can use include:

* `def(memory) -> value`<br>
  You saw this in the functions section.
* `print(string)`<br>
  Prints to the console. (basically `console.log()`.)
* `add(...values)`
  Adds any number of literals together (strings or numbers.)
* `sum(num1, num2)`
  Subtracts two numbers.
* `mul(num1, num2)`
  Multiplies two numbers. 
* `div(num1, num2)`
  Divides two numbers.
* `set(memory) -> value`
  Sets a **already created** value.

The full list is [[here|In-Depth:-Function-List]].