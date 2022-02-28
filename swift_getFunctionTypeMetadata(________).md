# swift\_getFunctionTypeMetadata(\_:\_:\_:\_:)

/ Metadata \*swift\_getFunctionTypeMetadata(unsigned long flags, const Metadata \*\*parameters, const uint32\_t \*parameterFlags, const Metadata \*result);

``` swift
@_silgen_name("swift_getFunctionTypeMetadata")
public func swift_getFunctionTypeMetadata(
    _ flags: UInt32,
    _ parameters: UnsafeBufferPointer<UnsafeRawPointer>,
    _ porameterFlags: UInt32,
    _ result: Any.Type
) -> Any.Type
```
