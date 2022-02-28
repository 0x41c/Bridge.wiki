# swift\_autoDiffProjectTopLevelSubcontext(\_:)

Calculates and returns the address to the start of the tail-allocated
sub-context.

``` swift
@_silgen_name("swift_autoDiffProjectTopLevelSubcontext")
public func swift_autoDiffProjectTopLevelSubcontext(
    _ instance: UnsafeRawPointer
) -> UnsafeRawPointer
```

## Parameters

  - instance: The context to retrieve the pointer from.

## Returns

A pointer to the top-level subcontext.
