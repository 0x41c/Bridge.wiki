# ClassDescriptor

``` swift
public struct ClassDescriptor: AnyContextDescriptor, StructureRepresentation 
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
public var base: TypeDescriptor 
```

### `superclass`

``` swift
public var superclass: String 
```

### `negativeSizeOrResilientBounds`

``` swift
public var negativeSizeOrResilientBounds: UInt32 
```

### `positiveSizeOrResilientBounds`

``` swift
public var positiveSizeOrResilientBounds: UInt32 
```

### `numImmediateMembers`

``` swift
public var numImmediateMembers: UInt32 
```

### `numFields`

``` swift
public var numFields: UInt32 
```

### `fieldOffsetVectorOffset`

``` swift
public var fieldOffsetVectorOffset: UInt32 
```
