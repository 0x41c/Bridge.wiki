# ProtocolDescriptor

``` swift
public struct ProtocolDescriptor: AnyContextDescriptor, StructureRepresentation 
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

### `protocolFlags`

``` swift
public var protocolFlags: Flags 
```

### `numRequirementsInSignature`

``` swift
public var numRequirementsInSignature: Int 
```

### `numRequirements`

``` swift
public var numRequirements: Int 
```

### `associatedTypeNames`

``` swift
public var associatedTypeNames: String 
```

### `genericRequirements`

``` swift
public var genericRequirements: [GenericRequirementDescriptor] 
```

### `requirements`

``` swift
public var requirements: [ProtocolRequirement] 
```
