# ValueWitnessTable

``` swift
public struct ValueWitnessTable: StructureRepresentation 
```

## Inheritance

[`StructureRepresentation`](https://github.com/0x41c/Bridge/wiki/StructureRepresentation)

## Properties

### `` `_` ``

``` swift
public var `_`: UnsafeMutablePointer<InternalRepresentation>
```

### `size`

``` swift
public var size: Int 
```

### `stride`

``` swift
public var stride: Int 
```

### `flags`

``` swift
public var flags: Flags 
```

### `extraInhabitantCount`

``` swift
public var extraInhabitantCount: UInt32 
```

## Methods

### `initializeBufferWithCopyOfBuffer(_:_:)`

``` swift
public func initializeBufferWithCopyOfBuffer(
        _ destination: UnsafeMutableRawPointer,
        _ source: UnsafeMutableRawPointer
    )  
```

### `destroy(_:)`

``` swift
public func destroy(
        _ value: UnsafeMutableRawPointer
    ) 
```

### `initializeWithCopy(_:_:)`

``` swift
public func initializeWithCopy(
        _ destination: UnsafeMutableRawPointer,
        _ source: UnsafeMutableRawPointer
    ) 
```

### `assignWithCopy(_:_:)`

``` swift
public func assignWithCopy(
        _ destination: UnsafeMutableRawPointer,
        _ source: UnsafeMutableRawPointer
    ) 
```

### `initializeWithTake(_:_:)`

``` swift
public func initializeWithTake(
        _ destination: UnsafeMutableRawPointer,
        _ source: UnsafeMutableRawPointer
    ) 
```

### `assignWithTake(_:_:)`

``` swift
public func assignWithTake(
        _ destination: UnsafeMutableRawPointer,
        _ source: UnsafeMutableRawPointer
    ) 
```

### `getEnumTagSinglePayload(_:_:)`

``` swift
public func getEnumTagSinglePayload(
        _ enumInstance: UnsafeRawPointer,
        _ numEmptyCases: UInt32
    ) -> UInt32 
```

### `storeEnumTagSinglePayload(_:_:_:)`

``` swift
public func storeEnumTagSinglePayload(
        _ enumInstance: UnsafeMutableRawPointer,
        _ tag: UInt32,
        _ numEmptyCases: UInt32
    ) 
```
