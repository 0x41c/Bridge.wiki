# GenericRequirementDescriptor

``` swift
public struct GenericRequirementDescriptor: AnyContextDescriptor, StructureRepresentation 
```

## Inheritance

[`AnyContextDescriptor`](https://github.com/0x41c/Bridge/wiki/AnyContextDescriptor), [`StructureRepresentation`](https://github.com/0x41c/Bridge/wiki/StructureRepresentation)

## Properties

### `` `_` ``

``` swift
public var `_`: UnsafeMutablePointer<InternalRepresentation>
```

### `requirementPointer`

``` swift
public var requirementPointer: UnsafeMutableRawPointer 
```

### `flags`

``` swift
public var flags: Flags 
```

### `paramName`

``` swift
public var paramName: UnsafeRawPointer 
```

### `mangledTypeName`

``` swift
public var mangledTypeName: UnsafeRawPointer 
```

### `layoutKind`

``` swift
public var layoutKind: GenericRequirementLayoutKind 
```
