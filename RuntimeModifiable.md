# RuntimeModifiable

A structure that allows the dynamic get/set of a swift structs stored properties.

``` swift
public protocol RuntimeModifiable: AnyRuntimeModifiable 
```

This exists for the purpose of internal use, but is public for limited use as seen fit.

## Inheritance

[`AnyRuntimeModifiable`](https://github.com/0x41c/Bridge/wiki/AnyRuntimeModifiable)

## Default Implementations

### `allKeyPaths`

``` swift
static var allKeyPaths: [String: PartialKeyPath<Self>] 
```

### `allKeyPathsOrdered`

``` swift
static var allKeyPathsOrdered: [Int: (String, PartialKeyPath<Self>)] 
```

### `writableKeyPaths`

``` swift
var writableKeyPaths: [String: PartialKeyPath<Self>] 
```

### `readOnlyKeyPaths`

``` swift
var readOnlyKeyPaths: [String: PartialKeyPath<Self>] 
```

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

## Requirements

### allKeyPaths

All the keypaths belonging to the structure.

``` swift
static var allKeyPaths: [String: PartialKeyPath<Self>] 
```

Every variable marked with `let` or `var` wil be included in this list. However,
computed variables are not on the list as the API retreiving them doesn't have
enough metadata to do so.

### allKeyPathsOrdered

An ordered version of all the keypaths belonging to the structure.

``` swift
static var allKeyPathsOrdered: [Int: (String, PartialKeyPath<Self>)] 
```

Every variable marked with `let` or `var` wil be included in this list. However,
computed variables are not on the list as the API retreiving them doesn't have
enough metadata to do so.

This will represent the order the values were declared in, from the top of the structure
to the bottom.

### writableKeyPaths

All the writable key paths belonging to the structure

``` swift
var writableKeyPaths: [String: PartialKeyPath<Self>] 
```

A filtered version of `allKeyPaths` that only includes ones that are castable
to `WritableKeyPath`. This directly corelates to the `var`s defined on the
structure.

### readOnlyKeyPaths

All the read only keypaths belonging to the structure

``` swift
var readOnlyKeyPaths: [String: PartialKeyPath<Self>] 
```

A filtered version of `allKeyPaths` that only includes ones that aren't castable
to `WritableKeyPath`. This directly corelates to the `let`s defined on the
structure.
