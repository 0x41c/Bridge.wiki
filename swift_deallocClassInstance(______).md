# swift\_deallocClassInstance(\_:\_:\_:)

Deallocate the given memory.

``` swift
@_silgen_name("swift_deallocClassInstance")
public func swift_deallocClassInstance(
    _ heapObject: UnsafeRawPointer,
    _ allocatedSize: Int,
    _ alignMask: Int
)
```

It must have been returned by `swift_allocObject`, possibly used as an
Objective-C class instance, and the strong reference must have the
`RC_DEALLOCATING_FLAG` flag set, but otherwise the object is in an unknown
state.

## Parameters

  - heapObject: Never nil.
  - allocatedSize: The allocated size of the object from the. program's perspective, i.e. the value.
  - alignMask: The alignment requirement passed to \`swift\_allocObject.
