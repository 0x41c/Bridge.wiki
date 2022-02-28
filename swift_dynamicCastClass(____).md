# swift\_dynamicCastClass(\_:\_:)

Checked dynamic cast to a Swift class type.

``` swift
@_silgen_name("swift_dynamicCastClass")
public func swift_dynamicCastClass(
    _ object: UnsafeRawPointer,
    _ targetType: AnyObject.Type
) -> UnsafeRawPointer?
```

## Parameters

  - object: The class object to cast.
  - targetType: The type to cast the class to.

## Returns

The object of the cast succeeds, or null otherwise.
