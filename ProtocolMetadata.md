# ProtocolMetadata

``` swift
public struct ProtocolMetadata: TypeMetadata 
```

## Inheritance

[`TypeMetadata`](https://github.com/0x41c/Bridge/wiki/TypeMetadata)

## Properties

### `` `_` ``

``` swift
public var `_`: UnsafeMutablePointer<InternalRepresentation>
```

### `kind`

``` swift
public var kind: TypeMetatadaKind 
```

### `layoutFlags`

``` swift
public var layoutFlags: Int 
```

### `numberOfProtocols`

``` swift
public var numberOfProtocols: Int 
```

### `nominalTypeDescriptor`

``` swift
public var nominalTypeDescriptor: SignedPointer<ContextDescriptor> 
```
