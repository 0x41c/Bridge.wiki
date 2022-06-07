# StructureRepresentation

``` swift
public protocol StructureRepresentation: CustomStringConvertible 
```

## Inheritance

`CustomStringConvertible`

## Default Implementations

### `init(withStructure:)`

``` swift
init(withStructure structure: UnsafeMutablePointer<InternalRepresentation>) 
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
