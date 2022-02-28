# \_EachFieldOptions

Internal bit mask for determining options passed into the other
internal function, ` _forEachFieldWithKeyPath`

``` swift
internal struct _EachFieldOptions: OptionSet 
```

## Inheritance

`OptionSet`

## Initializers

### `init(rawValue:)`

``` swift
public init(rawValue: UInt32) 
```

## Properties

### `rawValue`

``` swift
var rawValue: UInt32
```

### `classType`

Require the top-level type to be a class.

``` swift
public static var classType 
```

If this is not set, the top-level type is required to be a struct or
tuple.

### `ignoreUnknown`

Ignore fields that can't be introspected.

``` swift
public static var ignoreUnknown 
```

If not set, the presence of things that can't be introspected causes
the function to immediately return `false`.
