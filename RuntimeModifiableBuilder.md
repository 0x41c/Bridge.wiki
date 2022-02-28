# RuntimeModifiableBuilder

A type to create a RuntimeModifiable from.

``` swift
@frozen
public struct RuntimeModifiableBuilder: AnyRuntimeModifiable 
```

`get` and `set` functions can't be called because this struct
has no initializers.

## Inheritance

[`AnyRuntimeModifiable`](https://github.com/0x41c/Bridge/wiki/AnyRuntimeModifiable)

## Methods

### `get(_:_:)`

``` swift
public func get<MemberType>(_ member: String, _ type: MemberType.Type?) -> MemberType? 
```

### `set(_:_:)`

``` swift
public mutating func set<MemberType>(_ member: String, _ newValue: MemberType) 
```
