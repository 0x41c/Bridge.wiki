# swift\_bridgeObjectRelease\_n(\_:\_:)

Decrements the strong retain count of a bridged object
by `n`, or frees the memory if there are no longer any
retains.

``` swift
@_silgen_name("swift_bridgeObjectRelease_n")
public func swift_bridgeObjectRelease_n(
    _ value: AnyObject,
    _ n: Int32
)
```

## Parameters

  - value: A bridged object (Any objective-c object).
  - n: The number of retain counts to remove.
