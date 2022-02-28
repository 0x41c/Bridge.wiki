# TupleMetadata

``` swift
public struct TupleMetadata: StructureRepresentation 
```

## Inheritance

[`StructureRepresentation`](https://github.com/0x41c/Bridge/wiki/StructureRepresentation)

## Properties

### `` `_` ``

``` swift
public var `_`: UnsafeMutablePointer<InternalRepresentation>
```

### `kind`

``` swift
public var kind: Int 
```

### `numberOfElements`

``` swift
public var numberOfElements: Int 
```

### `labelsString`

``` swift
public var labelsString: UnsafeMutablePointer<CChar> 
```

### `elementInfo`

``` swift
public var elementInfo: UnsafeMutableBufferPointer<TupleElement> 
```
