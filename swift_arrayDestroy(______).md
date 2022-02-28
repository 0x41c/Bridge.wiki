# swift\_arrayDestroy(\_:\_:\_:)

Using an already existant array, it destorys a certain amount of
values from inside of it. This is done using the destroy function
of the arrays witness table function `destroy`. There is no
alternative to this so non POD values will not be able to utilize
the function.

``` swift
@_silgen_name("swift_arrayDestroy")
public func swift_arrayDestroy(
    _ begin: UnsafeRawPointer,
    _ count: Int,
    _ self: Any.Type
)
```

> 

## Parameters

  - begin: The array heap object.
  - count: Amount of items to destroy in the heap object.
  - self: The arrays initialized metadata.
