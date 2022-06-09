# EnumDescriptor

``` swift
public struct EnumDescriptor: AnyContextDescriptor, StructureRepresentation 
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

### `numPayloadCasesAndPayloadSizeOffset`

``` swift
public var numPayloadCasesAndPayloadSizeOffset: UInt32 
```

### `numEmptyCases`

``` swift
public var numEmptyCases: UInt32 
```

### `numPayloadCases`

``` swift
public var numPayloadCases: Int 
```

### `payloadSizeOffset`

``` swift
public var payloadSizeOffset: Int 
```

### `numCases`

``` swift
public var numCases: Int 
```
