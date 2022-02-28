# swift\_getForeignTypeMetadata(\_:)

Fetch a unique type metadata object for a foreign type.

``` swift
@_silgen_name("swift_getForeignTypeMetadata")
public func swift_getForeignTypeMetadata(
    _ foreignType: Any.Type
) -> Any.Type
```

## Parameters

  - foreignType: The type to get the unique counterpart of.

## Returns

A unique type metadata object.
