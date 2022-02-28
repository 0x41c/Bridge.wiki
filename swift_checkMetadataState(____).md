# swift\_checkMetadataState(\_:\_:)

Wraps and initializes the request object with a structure
containing a range of functions available for getting the
`MetadataResponse`'s for the required metadata.

``` swift
@_silgen_name("swift_checkMetadataState")
public func swift_checkMetadataState(
    _ request: Int,
    _ type: Any.Type
) -> UnsafeRawPointer
```

## Parameters

  - request: The request to initialize with the struct `CheckStateCallbacks`
  - type: The type metadata to request the wrapper for.
