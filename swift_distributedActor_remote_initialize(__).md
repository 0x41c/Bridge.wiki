# swift\_distributedActor\_remote\_initialize(\_:)

/ void swift\_distributedActor\_destroy(DefaultActor *actor);
/ OpaqueValue* swift\_distributedActor\_remote\_create( OpaqueValue \*identity, OpaqueValue \*transport);

``` swift
@_silgen_name("swift_distributedActor_remote_initialize")
public func swift_distributedActor_remote_initialize(
    _ actorType: UnsafeRawPointer
)
```

Initialize the runtime storage for a distributed remote actor

## Parameters

  - actorType: The type of the remote actor to use for size and alignment checking in the memory initialization.
