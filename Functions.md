## Free functions

Free functions can be declared as top-level items.

```
function square(n: i32): i32 {
    return n * n
}
```

For functions returning a single expression, the `=>` syntax can be used.

```
function square(n: i32): i32 => n * n
```

If the return type can be inferred, it can be omitted.


```
function square(n: i32) => n * n
```

## Extension functions

Extension functions are functions that can only be called in a particular context.

```
function (i32).square() => this * n

25.square()
```