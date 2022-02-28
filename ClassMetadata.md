# ClassMetadata

``` swift
public struct ClassMetadata: StructureRepresentation 
```

## Inheritance

[`StructureRepresentation`](https://github.com/0x41c/Bridge/wiki/StructureRepresentation)

## Properties

### `` `_` ``

``` swift
public var `_`: UnsafeMutablePointer<InternalRepresentation>
```

### `kind`

``` swift
public var kind: Int 
```

### `superclass`

``` swift
public var superclass: Any.Type? 
```

### `reserved`

<dl>
<dt><code>swift(>=5.4) || canImport(ObjectiveC)</code></dt>
<dd>

``` swift
public var reserved: (Int, Int) 
```

</dd>
</dl>

### `rodata`

<dl>
<dt><code>swift(>=5.4) || canImport(ObjectiveC)</code></dt>
<dd>

``` swift
public var rodata: UnsafeRawPointer 
```

</dd>
</dl>

### `flags`

``` swift
public var flags: UInt32 
```

### `instanceAddressPoint`

``` swift
public var instanceAddressPoint: UInt32 
```

### `instanceSize`

``` swift
public var instanceSize: UInt32 
```

### `instanceAlignment`

``` swift
public var instanceAlignment: UInt16 
```

### `runtimeReservedField`

``` swift
public var runtimeReservedField: UInt16 
```

### `classObjectSize`

``` swift
public var classObjectSize: UInt32 
```

### `classObjectAddressPoint`

``` swift
public var classObjectAddressPoint: UInt32 
```

### `nominalTypeDescriptor`

``` swift
public var nominalTypeDescriptor: UnsafeRawPointer 
```

### `ivarDestroyer`

``` swift
public var ivarDestroyer: UnsafeRawPointer 
```
