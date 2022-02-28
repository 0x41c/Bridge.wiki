# swift\_autoDiffCreateLinearMapContext(\_:)

`malloc`'s a buffer suitable for the `AutoDiffLinearMapContext`
and returns the initialized memory. The memory passed in increases
the allocation internally at the tail.

``` swift
@_silgen_name("swift_autoDiffCreateLinearMapContext")
public func swift_autoDiffCreateLinearMapContext(
    _ topLevelLinearMapStructSize: Int
) -> UnsafeRawPointer
```

## Parameters

  - topLevelLinearMapStructSize: The size of the linear map struct that will be located at the tail of the context.

## Returns

A pointer to the freshly allocated context.
