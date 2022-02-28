# ClassMetadata.InternalRepresentation

``` swift
struct InternalRepresentation: InternalStructureBase 
```

## Inheritance

[`InternalStructureBase`](https://github.com/0x41c/Bridge/wiki/InternalStructureBase)

## Properties

### `_kind`

``` swift
private var _kind: Int
```

### `_superclass`

``` swift
private var _superclass: Any.Type?
```

### `_reserved`

<dl>
<dt><code>swift(>=5.4) || canImport(ObjectiveC)</code></dt>
<dd>

``` swift
private var _reserved: (Int, Int)
```

</dd>
</dl>

### `_rodata`

<dl>
<dt><code>swift(>=5.4) || canImport(ObjectiveC)</code></dt>
<dd>

``` swift
private var _rodata: UnsafeRawPointer
```

</dd>
</dl>

### `_flags`

``` swift
private var _flags: UInt32
```

### `_instanceAddressPoint`

``` swift
private var _instanceAddressPoint: UInt32
```

### `_instanceSize`

``` swift
private var _instanceSize: UInt32
```

### `_instanceAlignment`

``` swift
private var _instanceAlignment: UInt16
```

### `_runtimeReservedField`

``` swift
private var _runtimeReservedField: UInt16
```

### `_classObjectSize`

``` swift
private var _classObjectSize: UInt32
```

### `_classObjectAddressPoint`

``` swift
private var _classObjectAddressPoint: UInt32
```

### `_nominalTypeDescriptor`

``` swift
private var _nominalTypeDescriptor: UnsafeRawPointer 
```

### `_ivarDestroyer`

``` swift
private var _ivarDestroyer: UnsafeRawPointer
```
