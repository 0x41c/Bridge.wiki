# swift\_dynamicCastTypeToObjCProtocolConditional(\_:\_:\_:)

Performs a check to determine if the type conforms the protocol(s).

``` swift
@_silgen_name("swift_dynamicCastTypeToObjCProtocolConditional")
public func swift_dynamicCastTypeToObjCProtocolConditional(
    _ type: Any.Type,
    _ protocolCount: Int,
    _ protocols: UnsafeRawBufferPointer
) -> Any.Type?
```

## Parameters

  - type: The objective-c type to perform the cast on.
  - protocolCount: The amount of protocols to check conformance of.
  - protocols: An array of protocols to check conformance of.

## Returns

The type when successful, or nil otherwise.
