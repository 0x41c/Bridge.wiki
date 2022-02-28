# swift\_continuation\_await(\_:)

<dl>
<dt><code>swift(>=5.1)</code></dt>
<dd>

Awaits a continuation on the current task until resumed. If it's
pending, restore the state to the current task as resumed.

``` swift
@_silgen_name("swift_continuation_await")
public func swift_continuation_await(
    _ continuationContext: UnsafeRawPointer
)
```

## Parameters

  - continuationContext: The context to check the status of.

</dd>
</dl>
