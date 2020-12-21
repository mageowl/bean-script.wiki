_Full list of functions and descriptions_

***
#### `def(memory) -> value`
_Defines a new function._<br>
**`memory`**: Memory literal to store value in.<br>
**`yield value`**: Initial value.

***
#### `defI(memory) -> value`
_Defines a new function with compiled value._<br>
**`memory`**: Memory literal to store value in.<br>
**`yield value`**: Initial value. (_Immediately compiled._)

***
#### `defI(memory) -> value`
_Sets a function's value._<br>
**`memory`**: Function<br>
**`yield value`**: Initial value. (_Immediately compiled._)

***
#### `print(text)`
_Prints to console._<br>
**`text`**: String to print.

***
#### `yield`
_Calls yield function_

***
#### `return(value)`
_Returns value_<br>
**`value`**: Value to return.

***
#### `add(...literals)`
_Add literals together_<br>
**`... literals`**: Literals to add.

***
#### `sub(num1, num2)`
_Subtracts two numbers._<br>
**`num1`**: First number.<br>
**`num2`**: Second number.

***
#### `mul(num1, num2) -> yName`
_Multiplies two numbers._<br>
**`num1`**: First number.<br>
**`num2`**: Second number.

***
#### `div(num1, num2) -> yName`
_Divides two numbers._<br>
**`num1`**: First number.<br>
**`num2`**: Second number.

***
#### `str(value)`
_Stringifies value_<br>
**`value`**: Value

***
#### `num(value)`
_Attempts to parse value as an integer_<br>
**`value`**: Value

***
#### `scope(memory) -> block`
_Creates and exposes a scope_<br>
**`memory`**: Memory to expose to<br>
**`yield block`**: Block

***
#### `if(condition) -> then`
_If statement._<br>
**`condition`**: Condition to check<br>
**`yield then`**: Block to run if condition is true.

***
#### `unless(condition) -> then`
_Unless statement. (Opposite of if.)_<br>
**`condition`**: Condition to check<br>
**`yield then`**: Block to run if condition is true.

***
#### `not(value)`
_Returns opposite of value_<br>
**`value`**: Boolean<br>

***
#### `is(value1) -> value2`
_Checks if values are equal._<br>
**`value1`**: Value<br>
**`yield value2`**: Value

***
#### `abs(value)`
_Returns absolute value_<br>
**`value`**: Integer