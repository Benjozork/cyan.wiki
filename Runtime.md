## Representation of data

### Primitive numbers

Number primitives are stored in the following form.

```
i32  - int32le       (4 bytes)
u32  - uint32le      (4 bytes)
f32  - iee754-32     (4 bytes)
f64  - iee754-64     (4 bytes)
bool - int8          (4 bytes)
char - UTF-8         (1-4 bytes)
```

### Complex types

Complex types are laid out in the following way.

```
array  - [t: i32, s: i32, ...x: i32] (t = typeident; s = size (int32le); x = data, members ordered by index)
struct - [t: i32, ...x: i32]         (t = typeident; x = data, field values ordered by index) 
```

As you can see, all values inside complex types are encoded as 32-bit integers.

Those can either be primitives stored in 4 bytes or references to heap blocks (for values of complex types).

### References

TODO

## Heap structure

A heap block has the following structure :

```
HEADER [nnnnnnnn tttttttt]
DATA   [xxxxxxxx xxxxxxxx]
...
DATA   [xxxxxxxx xxxxxxxx]
```

`HEADER - n = address of next heap block (uint32le); t = typeident`

`DATA   - x = block data`
