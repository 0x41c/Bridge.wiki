# swift\_copyPOD(\_:\_:\_:)

Preforms a `memcpy` of the source data into the address of
the destination. It gets the size from the `objectType` parameter
once it's cast to a metadata type with an attached witness table size.

``` swift
@_silgen_name("swift_copyPOD")
public func swift_copyPOD(
    _ destination: UnsafeRawPointer,
    _ source: UnsafeRawPointer,
    _ objectType: Any.Type
)
```

## Parameters

  - destination: The destination address to copy the data to.
  - source: The source pointer to copy the memory of into the destination.
  - objectType: The metadata to get the memory size of.
