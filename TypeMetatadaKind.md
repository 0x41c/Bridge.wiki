# TypeMetatadaKind

``` swift
public enum TypeMetatadaKind: Int 
```

## Inheritance

`Int`

## Initializers

### `init(raw:)`

``` swift
public init(raw: Int) 
```

## Enumeration Cases

### `` `struct` ``

``` swift
case `struct`                   = 0x200
```

### `` `enum` ``

``` swift
case `enum`                     = 0x201
```

### `` `optional` ``

``` swift
case `optional`                 = 0x202
```

### `foreignClass`

``` swift
case foreignClass               = 0x203
```

### `opaque`

``` swift
case opaque                     = 0x300
```

### `tuple`

``` swift
case tuple                      = 0x301
```

### `function`

``` swift
case function                   = 0x302
```

### `existential`

``` swift
case existential                = 0x303
```

### `metatype`

``` swift
case metatype                   = 0x304
```

### `objcClassWrapper`

``` swift
case objcClassWrapper           = 0x305
```

### `existentialMetatype`

``` swift
case existentialMetatype        = 0x306
```

### `heapLocalVariable`

``` swift
case heapLocalVariable          = 0x400
```

### `genericHeapLocalVariable`

``` swift
case genericHeapLocalVariable   = 0x500
```

### `error`

``` swift
case error                      = 0x501
```

### `` `class` ``

``` swift
case `class`
```
