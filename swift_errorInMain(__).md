# swift\_errorInMain(\_:)

Invoked by the compiler when code at top level throws
an error.

``` swift
@_silgen_name("swift_errorInMain")
public func swift_errorInMain(
    _ error: Error
) -> Never
```

## Parameters

  - error: The error thrown/to throw.
