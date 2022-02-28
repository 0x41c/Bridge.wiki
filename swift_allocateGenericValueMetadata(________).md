# swift\_allocateGenericValueMetadata(\_:\_:\_:\_:)

Allocate a `GenericValueMetadata` object. This is intended to be
called by the metadata instantation function of a generic struct
or enum.

``` swift
@_silgen_name("swift_allocateGenericValueMetadata")
public func swift_allocateGenericValueMetadata(
    _ valueDescriptior: UnsafeRawPointer,
    _ arguments: UnsafeRawPointer,
    _ pattern: UnsafeRawPointer,
    _ extraDataSize: Int
) -> UnsafeRawPointer
```

## Parameters

  - valueDescriptor: The descriptor determining how the metadata will be allocated
  - arguments:
