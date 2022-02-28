# swift\_bridgeObjectRetain(\_:)

Increments the retain count of the passed in object by
one. Nothing happens to the object if the retain count
is zero.

``` swift
@_silgen_name("swift_bridgeObjectRetain")
public func swift_bridgeObjectRetain(
    _ value: AnyObject
)
```

## Parameters

  - value: A bridged object (Any objective-c object).
