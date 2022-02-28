# swift\_allocBox(\_:)

Creates and returns a structure containing an allocated heap object
as well as the value itself following it.

``` swift
@_silgen_name("swift_allocBox")
public func swift_allocBox(
    _ type: Any.Type
) -> UnsafeRawPointer
```

## Parameters

  - type: The type of the heap object to allocate

## Returns

A pointer to the newly allocated box pair
