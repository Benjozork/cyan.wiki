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
array  - [t: i32, s: i32, ...x: i32] (t = element type (typeident); s = size (int32le); x = data, members ordered by index)
struct - [t: i32, ...x: i32]         (t = type (typeident); x = data, field values ordered by index) 
```

As you can see, all values inside complex types are encoded as 32-bit integers.

Those can either be primitives stored in 4 bytes or references to heap blocks (for values of complex types).

### References

TODO

## Heap

The heap starts at the address stored in global `heap_start`.

A heap block has the following structure :

```
        0 -  -  - 7  8 -  -  - F
HEADER [nn nn nn nn  tt tt tt tt]
DATA   [xx xx xx xx  xx xx xx xx]
...
DATA   [xx xx xx xx  xx xx xx xx]
```

`HEADER - n = address of next heap block (uint32le); t = type (typeident)`

`DATA   - x = block data`

## VTables

VTables are stored at the address stored in global `vt_start`.

A VTable has the following structure :

```
          0 -  -  - 7  8 -  -  - F
HEADER   [cc cc cc cc  tt tt tt tt]
2ENTRIES [xx xx xx xx  zz zz zz zz]
...
2ENTRIES [xx xx xx xx  zz zz zz zz]
```

`HEADER - c = for concrete type (typeident); t = derived trait (typeident)`

`DATA   - x / z (at 4-aligned position n) = wasm table index for trait element n (uint32le)`