# TypeDescriptor

``` swift
public struct TypeDescriptor: AnyContextDescriptor, StructureRepresentation 
```

## Inheritance

[`AnyContextDescriptor`](https://github.com/0x41c/Bridge/wiki/AnyContextDescriptor), [`StructureRepresentation`](https://github.com/0x41c/Bridge/wiki/StructureRepresentation)

## Properties

### `` `_` ``

``` swift
public var `_`: UnsafeMutablePointer<InternalRepresentation>
```

### `base`

``` swift
public var base: ContextDescriptor 
```

### `name`

``` swift
public var name: String 
```

### `isReflectable`

``` swift
public var isReflectable: Bool 
```

### `typeFlags`

``` swift
public var typeFlags: Flags 
```
