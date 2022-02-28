# swift\_isClassType(\_:)

/ Metadata \*swift\_getFunctionTypeMetadata0(unsigned long flags, const Metadata \*resultMetadata);
/ Metadata \*swift\_getFunctionTypeMetadata1(unsigned long flags, const Metadata \*arg0, const Metadata \*resultMetadata);
/ Metadata \*swift\_getFunctionTypeMetadata2(unsigned long flags, const Metadata \*arg0, const Metadata \*arg1, const Metadata \*resultMetadata);
/ Metadata \*swift\_getFunctionTypeMetadata3(unsigned long flags, const Metadata \*arg0, const Metadata \*arg1, const Metadata \*arg2, const Metadata \*resultMetadata);
/ Metadata \* swift\_getFunctionTypeMetadataDifferentiable(unsigned long flags, unsigned long diffKind, const Metadata \*\*parameters, const uint32\_t \*parameterFlags, const Metadata \*result);
/ Metadata \* swift\_getFunctionTypeMetadataGlobalActor(unsigned long flags, unsigned long diffKind, const Metadata \*\*parameters, const uint32\_t \*parameterFlags, const Metadata \*result, const Metadata \*globalActor);
/ MetadataResponse swift\_getGenericMetadata(MetadataRequest request, const void \* const \*arguments, TypeContextDescriptor \*type);
/ Metadata \*swift\_getMetatypeMetadata(Metadata \*instanceTy);
/ unsigned swift\_getMultiPayloadEnumTagSinglePayload(const OpaqueValue \*value, uint32\_t numExtraCases, const Metadata \*enumType)
/ Metadata \*swift\_getObjCClassFromMetadata(objc\_class \*theClass);
/ Metadata \*swift\_getObjCClassFromObject(id object);
/ Metadata \*swift\_getObjCClassMetadata(objc\_class \*theClass);
/ Metadata \*swift\_getObjectType(id object);
/ const WitnessTable \*swift\_getOpaqueTypeConformance(const void \* const \*arguments, const OpaqueTypeDescriptor \*descriptor, uintptr\_t index);
/ MetadataResponse swift\_getOpaqueTypeMetadata(MetadataRequest request, const void \* const \*arguments, const OpaqueTypeDescriptor \*descriptor, uintptr\_t index);
/ MetadataResponse swift\_getSingletonMetadata(MetadataRequest request, TypeContextDescriptor \*type);
/ void swift\_getTupleTypeLayout(TypeLayout \*result, uint32\_t offsets, TupleTypeFlags flags, const TypeLayout \* const \*elts);
/ Int swift\_getTupleTypeLayout2(TypeLayout \*layout, const TypeLayout \*elt0, const TypeLayout \*elt1);
/ OffsetPair swift\_getTupleTypeLayout3(TypeLayout \*layout, const TypeLayout \*elt0, const TypeLayout \*elt1, const TypeLayout \*elt2);
/ MetadataResponse swift\_getTupleTypeMetadata(MetadataRequest request, TupleTypeFlags flags, Metadata \* const \*elts, const char \*labels, value\_witness\_table\_t \*proposed);
/ MetadataResponse swift\_getTupleTypeMetadata2(MetadataRequest request, Metadata \*elt0, Metadata \*elt1, const char \*labels, value\_witness\_table\_t \*proposed);
/ MetadataResponse swift\_getTupleTypeMetadata3(MetadataRequest request, Metadata \*elt0, Metadata \*elt1, Metadata \*elt2, const char \*labels, value\_witness\_table\_t \*proposed);
/ const Metadata \*swift\_getTypeByMangledNameInContext( const char \*typeNameStart, Int typeNameLength, const TargetContextDescriptor<InProcess> \*context, const void \* const \*genericArgs)
/ const Metadata \*swift\_getTypeByMangledNameInContextInMetadataState( Int metadataState, const char \*typeNameStart, Int typeNameLength, const TargetContextDescriptor<InProcess> \*context, const void \* const \*genericArgs)
/ const ProtocolWitnessTable \* swift\_getWitnessTable(const ProtocolConformanceDescriptor \*conf, const Metadata \*type, const void \* const \*instantiationArgs);
/ void swift\_initClassMetadata(Metadata \*self, ClassLayoutFlags flags, Int numFields, TypeLayout \* const \*fieldTypes, Int \*fieldOffsets);
/ MetadataDependency swift\_initClassMetadata2(Metadata \*self, ClassLayoutFlags flags, Int numFields, TypeLayout \* const \*fieldTypes, Int \*fieldOffsets);
/ void swift\_initEnumMetadataMultiPayload(Metadata \*enumType, Int numPayloads, TypeLayout \* const \*payloadTypes);
/ void swift\_initEnumMetadataSingleCase(Metadata \*enumType, EnumLayoutFlags flags, TypeLayout \*payload);
/ void swift\_initEnumMetadataSinglePayload(Metadata \*enumType, EnumLayoutFlags flags, TypeLayout \*payload, unsigned num\_empty\_cases);
/ HeapObject \*swift\_initStackObject(HeapMetadata const \*metadata, HeapObject \*object);
/ HeapObject \*swift\_initStaticObject(HeapMetadata const \*metadata, HeapObject \*object);
/ void swift\_initStructMetadata(Metadata \*structType, StructLayoutFlags flags, Int numFields, TypeLayout \* const \*fieldTypes, uint32\_t \*fieldOffsets);

``` swift
@_silgen_name("swift_isClassType")
func swift_isClassType(
    _ type: Any.Type
) -> Bool
```

Determines whether the provided type is a class type.

## Parameters

  - type: The type to perform the check on.

## Returns

True if `type` is a class  type, and false otherwise.
