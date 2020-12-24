A memory literal is a lot like a string, except for one detail:

**They store a space in the current scope.**

This makes it so if you make a memory literal one scope, then use it to make a value in another, you can access it in the other.

```
1| def(<mem>) -> <value>;
2|
3| def(<func>) -> {
4|  def(mem) -> "Wow!"
5| }
6|
7| func;
8| print(value); * Wow!
```