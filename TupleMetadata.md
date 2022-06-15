# TupleMetadata

``` swift
public struct TupleMetadata: TypeMetadata 
```

## Inheritance

[`TypeMetadata`](https://github.com/0x41c/Bridge/wiki/TypeMetadata)

## Properties

### `` `_` ``

``` swift
public var `_`: UnsafeMutablePointer<MetadataStructure>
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
public var elementInfo: UnsafeMutablePointer<TupleElement> 
```

### `labels`

``` swift
public var labels: [String] 
```

### `elements`

``` swift
public var elements: [TupleElementMetadata] 
```
