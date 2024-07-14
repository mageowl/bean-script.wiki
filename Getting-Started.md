The Bean Script is entirely composed of function calls. A function can be called like so:

```bean-script
my_function(arg1, arg2, arg3, ...): body
```

Both the parameters and body are optional. Literally *everything* is a function, besides constant values.

To define a variable use the `let` function:

```bean-script
let(<the_answer>): "???"
```

The angle brackets (`<` and `>`) are a variable name. These are like strings, but have more limitations on what characters can be put in them. *Name*ly only A-z, 0-9, and underscores can be used. This is to prevent creating functions that can never be used.

Variables are also functions, just without any arguments. To set a variable use the body:

```bean-script
the_answer: 42
```

Constants can never be modified:

```bean-script
const(<are_hotdogs_sandwiches>): false
are_hotdogs_sandwiches: true # error!
```

Functions can be created using the `fn` function.

```bean-script
fn(<greet>): {
  print("hello")
}
```