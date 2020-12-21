A memory literal is a lot like a string, except for one detail:

**They store a space in the current scope.**

This makes it so if you make a memory literal one scope, then use it to make a value in another, you can access it in the other.

```
def(<mem>) -> <value>;

def(<func>) -> {
 def(mem) -> "Wow!"
}

func;
print(value); * Wow!
```