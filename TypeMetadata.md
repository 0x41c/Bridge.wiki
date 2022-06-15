# TypeMetadata

``` swift
public protocol TypeMetadata: StructureRepresentation 
```

## Inheritance

[`StructureRepresentation`](https://github.com/0x41c/Bridge/wiki/StructureRepresentation)

## Default Implementations

### `type`

The type that the metadata represents.

``` swift
var type: Any.Type 
```

### `valueWitnessTable`

The types VWT located right before the base of the type structure.

``` swift
var valueWitnessTable: ValueWitnessTable 
```

### `kind`

The kind of the metadata

``` swift
var kind: TypeMetadataKind 
```

### `init(withType:)`

Initializes the representation of the metadata with the type it's
representing.

``` swift
init(withType _type: Any.Type) 
```

  - \_type: The type to represent the metadata of.

## Requirements

### MetadataStructure

``` swift
associatedtype MetadataStructure = InternalRepresentation
```
