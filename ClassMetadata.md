# ClassMetadata

``` swift
struct ClassMetadata: StructureRepresentation 
```

## Inheritance

[`StructureRepresentation`](https://github.com/0x41c/Bridge/wiki/StructureRepresentation)

## Properties

### `` `_` ``

``` swift
var `_`: UnsafeMutablePointer<InternalRepresentation>
```

### `kind`

``` swift
var kind: Int 
```

### `superclass`

``` swift
var superclass: Any.Type? 
```

### `reserved`

<dl>
<dt><code>swift(>=5.4) || canImport(ObjectiveC)</code></dt>
<dd>

``` swift
var reserved: (Int, Int) 
```

</dd>
</dl>

### `rodata`

<dl>
<dt><code>swift(>=5.4) || canImport(ObjectiveC)</code></dt>
<dd>

``` swift
var rodata: UnsafeRawPointer 
```

</dd>
</dl>

### `flags`

``` swift
var flags: UInt32 
```

### `instanceAddressPoint`

``` swift
var instanceAddressPoint: UInt32 
```

### `instanceSize`

``` swift
var instanceSize: UInt32 
```

### `instanceAlignment`

``` swift
var instanceAlignment: UInt16 
```

### `runtimeReservedField`

``` swift
var runtimeReservedField: UInt16 
```

### `classObjectSize`

``` swift
var classObjectSize: UInt32 
```

### `classObjectAddressPoint`

``` swift
var classObjectAddressPoint: UInt32 
```

### `nominalTypeDescriptor`

``` swift
var nominalTypeDescriptor: UnsafeRawPointer 
```

### `ivarDestroyer`

``` swift
var ivarDestroyer: UnsafeRawPointer 
```
