# \_Block\_release(\_:)

Releases an objective-c block. If the block is in the heap, this
will either (1) decrement the retain count and/or (2) free the
memory at the location of the block if the retain count is 0.

``` swift
@_silgen_name("_Block_release")
public func _Block_release(
    _ blockPointer: UnsafeRawPointer
)
```

## Parameters

  - blockPointer: The pointer of the objective-c
