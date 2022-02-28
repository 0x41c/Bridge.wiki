# swift\_getEnumTagSinglePayloadGeneric(\_:\_:\_:\_:)

Implement `getEnumTagSinglePayload` generically in terms of a
payload type with a `getExtraInhabitantIndex` function.

``` swift
@_silgen_name("swift_getEnumTagSinglePayloadGeneric")
public func swift_getEnumTagSinglePayloadGeneric(
    _ value: UnsafeRawPointer,
    _ emptyCasesCount: UInt,
    _ payloadType: Any.Type,
    _ getExtraInhabitantIndex_ptr: getExtraInhabitantTag_t
) -> UInt
```

## Parameters

  - value: Pointer to the enum value.
  - emptyCasesCount: The number of empty cases in the enum.
  - payloadType: Type metadata for the payload case of the enum.

## Returns

`0` if the payload case is inhabited. If an empty case is inhabited, it returns a value greater than or equal to `1` and less than or equal to `emptyCasesCount`
