# swift\_bridgeObjectRelease(\_:)

Decrements the strong retain count of a bridged object
by one, or frees the memory if there are no longer any
retains.

``` swift
@_silgen_name("swift_bridgeObjectRelease")
public func swift_bridgeObjectRelease(
    _ value: AnyObject
)
```

## Parameters

  - value: A bridged object (Any objective-c object).
