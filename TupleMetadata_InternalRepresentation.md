# TupleMetadata.InternalRepresentation

``` swift
struct InternalRepresentation: InternalStructureBase 
```

## Inheritance

[`InternalStructureBase`](https://github.com/0x41c/Bridge/wiki/InternalStructureBase)

## Properties

### `_kind`

``` swift
private var _kind: Int
```

### `_numberOfElements`

``` swift
private var _numberOfElements: Int
```

### `_labelsString`

``` swift
private var _labelsString: UnsafeMutablePointer<CChar>
```

### `_elementInfo`

``` swift
private var _elementInfo: UnsafeMutableBufferPointer<TupleElement>
```
