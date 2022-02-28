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

### init(\`\_\`:​)

Initializes the representation of the metadata with a pointer
to it that is bound to the `MetadataStructure` associated type.

``` swift
init(`_`: UnsafeMutablePointer<InternalRepresentation>)
```

  - \_: The pointer to the metadata that has been bound to `MetadataStructure`.

### init(withType:​)

Initializes the representation of the metadata with the type it's
representing.

``` swift
init(withType _type: Any.Type)
```

  - \_type: The type to represent the metadata of.
