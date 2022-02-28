# \_Block\_copy(\_:)

Copies an objective-c block given its pointer, then returns
the block back to the caller. This can be used to take a compile
time block literal, and elevate it to the runtime by moving it
into the heap, or if already there, by incrementing the retain
counter.

``` swift
@_silgen_name("_Block_copy")
public func _Block_copy(
    _ blockPointer: UnsafeRawPointer
) -> UnsafeRawPointer
```

## Parameters

  - blockPointer: The pointer of the objective-c block.

## Returns

A pointer to the block passed in
