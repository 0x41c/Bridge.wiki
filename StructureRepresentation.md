# StructureRepresentation

``` swift
public protocol StructureRepresentation 
```

## Default Implementations

### `type`

``` swift
var type: Any.Type 
```

### `init(withType:)`

``` swift
init(withType _type: Any.Type) 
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

### type

The type that the metadata represents.

``` swift
var type: Any.Type 
```

### init(withType:​)

Initializes the representation of the metadata with the type it's
representing.

``` swift
init(withType _type: Any.Type)
```

  - \_type: The type to represent the metadata of.
