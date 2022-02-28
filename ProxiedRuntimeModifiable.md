# ProxiedRuntimeModifiable

A structure that takes any other structure and allows the dynamic get/set of it's stored properties

``` swift
@dynamicMemberLookup
struct ProxiedRuntimeModifiable<T>: AnyRuntimeModifiable 
```

## Inheritance

[`AnyRuntimeModifiable`](https://github.com/0x41c/Bridge/wiki/AnyRuntimeModifiable)

## Properties

### `value`

``` swift
var value: T
```

### `allKeyPaths`

All the keypaths belonging to the structure.

``` swift
var allKeyPaths: [String: PartialKeyPath<T>] 
```

Every variable marked with `let` or `var` wil be included in this list. However,
computed variables are not on the list as the API retreiving them doesn't have
enough metadata to do so.

### `writableKeyPaths`

All the writable key paths belonging to the structure

``` swift
var writableKeyPaths: [String: PartialKeyPath<T>] 
```

A filtered version of `allKeyPaths` that only includes ones that are castable
to `WritableKeyPath`. This directly corelates to the `var`s defined on the
structure.

### `readOnlyKeyPaths`

All the read only keypaths belonging to the structure

``` swift
var readOnlyKeyPaths: [String: PartialKeyPath<T>] 
```

A filtered version of `allKeyPaths` that only includes ones that aren't castable
to `WritableKeyPath`. This directly corelates to the `let`s defined on the
structure.

## Methods

### `get(_:_:)`

``` swift
func get<MemberType>(
        _ member: String,
        _ type: MemberType.Type? = nil
    ) -> MemberType? 
```

### `set(_:_:)`

``` swift
mutating func set<MemberType>(
        _ member: String,
        _ newValue: MemberType
    ) 
```
