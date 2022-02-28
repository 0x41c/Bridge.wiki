# swift\_defaultActor\_deallocateResilient(\_:)

Deallocate a heap object that might be a default actor.

``` swift
@_silgen_name("swift_defaultActor_deallocateResilient")
public func swift_defaultActor_deallocateResilient(
    _ possibleDefaultActor: UnsafeRawPointer
)
```

Objects that are not default objects get deallocated normally using
`swift_deallocObject`.

## Parameters

  - possibleDefaultActor: The heap-object/actor to deallocate.
