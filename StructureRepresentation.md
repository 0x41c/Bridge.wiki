# StructureRepresentation

``` swift
public protocol StructureRepresentation: CustomStringConvertible 
```

## Inheritance

`CustomStringConvertible`

## Default Implementations

### `init(withPointer:)`

Initializes this representation with a raw pointer. This will
be casted to the representation type.

``` swift
init(withPointer pointer: UnsafeRawPointer) 
```

#### Parameters

  - pointer: The pointer to the metadata to represent.

### `init(withStructure:)`

Initializes this representation with a pointer to the already casted
metadata representation.

``` swift
init(withStructure structure: UnsafeMutablePointer<InternalRepresentation>) 
```

#### Parameters

  - structure: The structure to initialize this metadata wrapper with.

### `structureSize`

Represents the size of the internal representation.

``` swift
static var structureSize: Int 
```

### `description`

``` swift
var description: String 
```

## Requirements

### InternalRepresentation

``` swift
associatedtype InternalRepresentation
```

### \`\_\`

A pointer the the types underlying representation. This pointer
is resilient.

``` swift
var `_`: UnsafeMutablePointer<InternalRepresentation> 
```
