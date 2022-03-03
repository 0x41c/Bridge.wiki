# swift\_compareTypeContextDescriptors(\_:\_:)

<dl>
<dt><code>swift(>=5.4)</code></dt>
<dd>

By comparing multiple features of a type descriptor such as pointer
equality, being null, uniqueness, kinds, and parents, it determines
whether they are the same and/or describe the same type context.

``` swift
@_silgen_name("swift_compareTypeContextDescriptors")
public func swift_compareTypeContextDescriptors(
    _ firstContextDescriptor: UnsafeRawPointer,
    _ secondContextDescriptor: UnsafeRawPointer
) -> Bool
```

## Parameters

  - firstContextDescriptor: The first context descriptor to compare.
  - secondContextDescriptor: The second context descriptor to compare.

</dd>
</dl>
