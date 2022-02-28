# InternalStructureBase

``` swift
@dynamicMemberLookup
public protocol InternalStructureBase: RuntimeModifiable 
```

## Inheritance

[`RuntimeModifiable`](https://github.com/0x41c/Bridge/wiki/RuntimeModifiable)

## Default Implementations

### `mutable`

``` swift
fileprivate var mutable: Bool 
```

### `beginUnsafeMutableAccess()`

Enables mutable access to the underlying memory located
in the structure.

``` swift
mutating func beginUnsafeMutableAccess() 
```

### `endUnsafeMutableAccess()`

Disables mutable access to the underlying memory located
in the structure.

``` swift
mutating func endUnsafeMutableAccess() 
```

### `subscript(dynamicMember:)`

``` swift
subscript<T>(dynamicMember member: String) -> T? 
```
