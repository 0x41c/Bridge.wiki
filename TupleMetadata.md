# TupleMetadata

``` swift
struct TupleMetadata: StructureRepresentation 
```

## Inheritance

[`StructureRepresentation`](https://github.com/0x41c/Bridge/wiki/StructureRepresentation)

## Properties

### `` `_` ``

``` swift
var `_`: UnsafeMutablePointer<InternalRepresentation>
```

### `kind`

``` swift
var kind: Int 
```

### `numberOfElements`

``` swift
var numberOfElements: Int 
```

### `labelsString`

``` swift
var labelsString: UnsafeMutablePointer<CChar> 
```

### `elementInfo`

``` swift
var elementInfo: UnsafeMutableBufferPointer<TupleElement> 
```
