## Representation of data in memory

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

References are represented as a `uint32le` address to a heap block.

## Heap

The heap starts at the address stored in global `heap_start`.

A heap block has the following structure :

```
        0 -  -  - 7  8 -  -  - F
HEADER [nn nn nn nn  tt tt tt tt] +0
DATA   [xx xx xx xx  xx xx xx xx] +10
...
DATA   [xx xx xx xx  xx xx xx xx] +?
```

`HEADER - n = address of next heap block (uint32le addr); t = type (typeident struct)`

`DATA   - x = block data`

As you can see, heap blocks cannot store values of trait types.

## Metadata on complex typess

### Type identifiers

A type identifier is a `uint32le` which uniquely represents a type that can be known to the runtime. 
Those include all complex types. The integer is an 8-aligned offset into the type table.

### Trait element indices

Trait element indices are scalar indices that index elements in a trait, in the order they appear in the source code.

They are always statically generated.

### Type table

The type table starts at the address stored in global `type_table_start`.

A type table entry has the following structure : 

#### For structs

```
        0 -  -  - 7  8 -  -  - F
HEADER [nd nd nd nd  __ __ __ __] +0
DERIVE [tt tt tt tt  vv vv vv vv] +10
...
DERIVE [tt tt tt tt  vv vv vv vv] +?
```

`HEADER - nd = number of derive entries (uint32le)`

`DERIVE - t = derived trait (typeident); v = address of vtable for derived trait and described type (uint32le addr)`

#### For traits

```
        0 -  -  - 7  8 -  -  - F
HEADER [__ __ __ __  __ __ __ __] +0
```

## VTables

VTables are stored at the address stored in global `vt_start`.

A VTable has the following structure :

```
          0 -  -  - 7  8 -  -  - F
2ENTRIES [xx xx xx xx  zz zz zz zz] +10
...
2ENTRIES [xx xx xx xx  zz zz zz zz] +?
```

`2ENTRIES - x / z = wasm table index for trait element n (n = offset of first byte from (+0, 0)) (uint32le)`