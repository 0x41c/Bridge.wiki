# GenericContextDescriptor

``` swift
public struct GenericContextDescriptor: AnyContextDescriptor, StructureRepresentation 
```

## Inheritance

[`AnyContextDescriptor`](https://github.com/0x41c/Bridge/wiki/AnyContextDescriptor), [`StructureRepresentation`](https://github.com/0x41c/Bridge/wiki/StructureRepresentation)

## Properties

### `` `_` ``

``` swift
public var `_`: UnsafeMutablePointer<InternalRepresentation>
```

### `numParams`

``` swift
public var numParams: Int 
```

### `numRequirements`

``` swift
public var numRequirements: Int 
```

### `numKeyArguments`

``` swift
public var numKeyArguments: Int 
```

### `numExtraArguments`

``` swift
public var numExtraArguments: Int 
```

### `parameterSize`

``` swift
public var parameterSize: Int 
```

### `requirementSize`

``` swift
public var requirementSize: Int 
```

### `parameters`

``` swift
public var parameters: [GenericParameterDescriptor] 
```

### `requirements`

``` swift
public var requirements: [GenericRequirementDescriptor] 
```

### `size`

``` swift
public var size: Int 
```
