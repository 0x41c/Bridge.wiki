# Types

  - [ClassMetadata](https://github.com/0x41c/Bridge/wiki/ClassMetadata)
  - [ClassMetadata.InternalRepresentation](https://github.com/0x41c/Bridge/wiki/ClassMetadata_InternalRepresentation)
  - [EnumMetadata](https://github.com/0x41c/Bridge/wiki/EnumMetadata)
  - [EnumMetadata.InternalRepresentation](https://github.com/0x41c/Bridge/wiki/EnumMetadata_InternalRepresentation)
  - [FunctionMetadata](https://github.com/0x41c/Bridge/wiki/FunctionMetadata)
  - [FunctionMetadata.InternalRepresentation](https://github.com/0x41c/Bridge/wiki/FunctionMetadata_InternalRepresentation)
  - [ProtocolMetadata](https://github.com/0x41c/Bridge/wiki/ProtocolMetadata)
  - [ProtocolMetadata.InternalRepresentation](https://github.com/0x41c/Bridge/wiki/ProtocolMetadata_InternalRepresentation)
  - [StructMetadata](https://github.com/0x41c/Bridge/wiki/StructMetadata)
  - [StructMetadata.InternalRepresentation](https://github.com/0x41c/Bridge/wiki/StructMetadata_InternalRepresentation)
  - [TupleMetadata](https://github.com/0x41c/Bridge/wiki/TupleMetadata)
  - [TupleMetadata.InternalRepresentation](https://github.com/0x41c/Bridge/wiki/TupleMetadata_InternalRepresentation)
  - [TupleMetadata.TupleElement](https://github.com/0x41c/Bridge/wiki/TupleMetadata_TupleElement)
  - [RuntimeModifiableBuilder](https://github.com/0x41c/Bridge/wiki/RuntimeModifiableBuilder):
    A type to create a RuntimeModifiable from.
  - [ProxiedRuntimeModifiable](https://github.com/0x41c/Bridge/wiki/ProxiedRuntimeModifiable):
    A structure that takes any other structure and allows the dynamic get/set of it's stored properties
  - [\_EachFieldOptions](https://github.com/0x41c/Bridge/wiki/_EachFieldOptions):
    Internal bit mask for determining options passed into the other
    internal function, ` _forEachFieldWithKeyPath`

# Protocols

  - [InternalStructureBase](https://github.com/0x41c/Bridge/wiki/InternalStructureBase)
  - [AnyRuntimeModifiable](https://github.com/0x41c/Bridge/wiki/AnyRuntimeModifiable):
    A protocol to which all `RuntimeModifiable` structures conform
  - [RuntimeModifiable](https://github.com/0x41c/Bridge/wiki/RuntimeModifiable):
    A structure that allows the dynamic get/set of a swift structs stored properties.
  - [StructureRepresentation](https://github.com/0x41c/Bridge/wiki/StructureRepresentation)

# Global Typealiases

  - [getExtraInhabitantTag\_t](https://github.com/0x41c/Bridge/wiki/getExtraInhabitantTag_t)

# Global Functions

  - [\_forEachFieldWithKeyPath(of:​options:​body:​)](https://github.com/0x41c/Bridge/wiki/_forEachFieldWithKeyPath\(of_options_body_\))
  - [\_getResilientPointer(\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/_getResilientPointer\(____\))
  - [swift\_desanitizeMetadata(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_desanitizeMetadata\(__\))
  - [*Block\_copy(*:​)](https://github.com/0x41c/Bridge/wiki/_Block_copy\(__\)):
    Copies an objective-c block given its pointer, then returns
    the block back to the caller. This can be used to take a compile
    time block literal, and elevate it to the runtime by moving it
    into the heap, or if already there, by incrementing the retain
    counter.
  - [*Block\_release(*:​)](https://github.com/0x41c/Bridge/wiki/_Block_release\(__\)):
    Releases an objective-c block. If the block is in the heap, this
    will either (1) decrement the retain count and/or (2) free the
    memory at the location of the block if the retain count is 0.
  - [swift\_allocObject(*:​*:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_allocObject\(______\)):
    For `swift_allocObject` (in this version of the function signature)
    you pass in `UnsafeRawPointer` Once we get all the metadata bridged
    replace it with `ClassMetadata` or similar type. Also, I'm not sure
    enough about how the alignment mask works to explain it. If someone
    feels like documenting it, that would be amazing. (zoomer problem)
  - [swift\_allocBox(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_allocBox\(__\)):
    Creates and returns a structure containing an allocated heap object
    as well as the value itself following it.
  - [swift\_allocateGenericClassMetadata(*:​*:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_allocateGenericClassMetadata\(______\)):
    Allocates a `ClassMetadata` and returns the new memory.
  - [swift\_allocateGenericValueMetadata(*:​*:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_allocateGenericValueMetadata\(________\)):
    Allocate a `GenericValueMetadata` object. This is intended to be
    called by the metadata instantation function of a generic struct
    or enum.
  - [swift\_arrayAssignWithCopyBackToFront(*:​*:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_arrayAssignWithCopyBackToFront\(________\)):
    The type `UnsafeRawPointer` in the case of the array function signatures
    actually represent `OpaqueValue*`. Until That is properly bridged over,
    it is what it is. `Any.Type` Represents the self parameter or `Metadata`.
    This follows the same principle. Until the proper Array metadata is bridged,
    we leave it be. This may not be the best solution so every suggestion
    is appreciated
  - [swift\_arrayAssignWithCopyFrontToBack(*:​*:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_arrayAssignWithCopyFrontToBack\(________\)):
    Using an already existant array and associated heap object, this
    assigns values from the source object to the destination object
    by copying them from the front of the object to the back. It does
    this using a `memove` when the witness table is POD, and by using
    a default witness function when not POD.
  - [swift\_arrayAssignWithCopyNoAlias(*:​*:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_arrayAssignWithCopyNoAlias\(________\)):
    Using an already existant array and associated heap object, this
    assigns values from the source object object to the destination
    by defaulting to a witness function to copy the values when not
    POD, but using `memcpy` when it is POD.
  - [swift\_arrayDestroy(*:​*:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_arrayDestroy\(______\)):
    Using an already existant array, it destorys a certain amount of
    values from inside of it. This is done using the destroy function
    of the arrays witness table function `destroy`. There is no
    alternative to this so non POD values will not be able to utilize
    the function.
  - [swift\_arrayInitWithCopy(*:​*:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_arrayInitWithCopy\(________\)):
    Taking an empty heap object and an already initialized one, this
    initializes the empty one by copying a certain amount of children
    from the initialized one. If the source object is POD, it gets
    copied using `memcpy`. If not, it utilizes the provided witness
    functions located in the metadata's witness table.
  - [swift\_initWithTakeBackToFront(*:​*:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_initWithTakeBackToFront\(________\)):
    Using an empty heap object and an already existant array, this
    takes values from the existant one and fills the empty one. If
    the metadata is POD, this is done `memmove`; else it is done with
    a witness funcion.
  - [swift\_initWithTakeFrontToBack(*:​*:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_initWithTakeFrontToBack\(________\)):
    Using an empty heap object and an already existant array, this
    takes values from the existant one and fills the empty one. If
    the metadata is POD, this is done `memmove`; else it is done with
    a witness funcion.
  - [swift\_initWithTakeNoAlias(*:​*:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_initWithTakeNoAlias\(________\)):
    Using an empty heap object and an already existant array, this
    takes values from the existant one and fills the empty one. If
    the metadata is POD, this is done `memcpy`; else it is done with
    a witness funcion.
  - [swift\_autoDiffAllocateSubContext(*:​*:​)](https://github.com/0x41c/Bridge/wiki/swift_autoDiffAllocateSubContext\(____\)):
    For this section, `UnsafeRawPointer` is in place of `AutoDiffLinearMapContext`;
    of course, this is here until we exchange the code with the type implementation.
    I'm thinking that it would be cool to just rewrite the `AutoDiffLinearMapContext`
    to tail allocate the initial slab. This would cover their TODO and it would be
    in swift. Two big bonuses.
  - [swift\_autoDiffCreateLinearMapContext(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_autoDiffCreateLinearMapContext\(__\)):
    `malloc`'s a buffer suitable for the `AutoDiffLinearMapContext`
    and returns the initialized memory. The memory passed in increases
    the allocation internally at the tail.
  - [swift\_autoDiffProjectTopLevelSubcontext(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_autoDiffProjectTopLevelSubcontext\(__\)):
    Calculates and returns the address to the start of the tail-allocated
    sub-context.
  - [swift\_beginAccess(*:​*:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_beginAccess\(______\)):
    Starts dynamically tracking accesses to a variable for modification
    monitoring. This is to ensure the exclusivity rule. Learn more about
    it here at https://www.swift.org/blog/swift-5-exclusivity/
  - [swift\_bridgeObjectRelease(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_bridgeObjectRelease\(__\)):
    Decrements the strong retain count of a bridged object
    by one, or frees the memory if there are no longer any
    retains.
  - [swift\_bridgeObjectRelease\_n(*:​*:​)](https://github.com/0x41c/Bridge/wiki/swift_bridgeObjectRelease_n\(____\)):
    Decrements the strong retain count of a bridged object
    by `n`, or frees the memory if there are no longer any
    retains.
  - [swift\_bridgeObjectRetain(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_bridgeObjectRetain\(__\)):
    Increments the retain count of the passed in object by
    one. Nothing happens to the object if the retain count
    is zero.
  - [swift\_bridgeObjectRetain\_n(*:​*:​)](https://github.com/0x41c/Bridge/wiki/swift_bridgeObjectRetain_n\(____\)):
    Increments the retain count of the passed in object by
    `n`. Nothing happens to the object if the retain count
    is zero.
  - [swift\_bridgeRelease(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_bridgeRelease\(__\)):
    An alias of `swift_bridgeObjectRelease`
  - [swift\_checkMetadataState(*:​*:​)](https://github.com/0x41c/Bridge/wiki/swift_checkMetadataState\(____\)):
    Wraps and initializes the request object with a structure
    containing a range of functions available for getting the
    `MetadataResponse`'s for the required metadata.
  - [compareTypeContextDescriptors(*:​*:​)](https://github.com/0x41c/Bridge/wiki/compareTypeContextDescriptors\(____\)):
    By comparing multiple features of a type descriptor such as pointer
    equality, being null, uniqueness, kinds, and parents, it determines
    whether they are the same and/or describe the same type context.
  - [swift\_conformsToProtocol(*:​*:​)](https://github.com/0x41c/Bridge/wiki/swift_conformsToProtocol\(____\)):
    Checks and determines the protocol conformance of a given type.
  - [swift\_continuation\_await(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_continuation_await\(__\)):
    Awaits a continuation on the current task until resumed. If it's
    pending, restore the state to the current task as resumed.
  - [swift\_continuation\_init(*:​*:​)](https://github.com/0x41c/Bridge/wiki/swift_continuation_init\(____\)):
    Creates an async task around the flags/context and sets the
    default task values.
  - [swift\_continuation\_resume(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_continuation_resume\(__\)):
    Resumes an async continuation task that has a non throwing continuation.
  - [swift\_continuation\_throwingResume(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_continuation_throwingResume\(__\)):
    Resumes an async continuation task that does have a throwing continuation.
  - [swift\_continuation\_throwingResumeWithError(*:​*:​)](https://github.com/0x41c/Bridge/wiki/swift_continuation_throwingResumeWithError\(____\)):
    Resumes an async continuation task by throwing an error.
  - [swift\_copyPOD(*:​*:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_copyPOD\(______\)):
    Preforms a `memcpy` of the source data into the address of
    the destination. It gets the size from the `objectType` parameter
    once it's cast to a metadata type with an attached witness table size.
  - [swift\_deallocClassInstance(*:​*:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_deallocClassInstance\(______\)):
    Deallocate the given memory.
  - [swift\_deallocObject(*:​*:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_deallocObject\(______\)):
    Deallocate the given memory.
  - [swift\_deallocPartialClassInstance(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_deallocPartialClassInstance\(__\)):
    Deallocate the given memory after destroying instance variables.
  - [swift\_deallocUninitializedObject(*:​*:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_deallocUninitializedObject\(______\)):
    Deallocate an uninitialized object with a strong reference count of +1.
  - [swift\_defaultActor\_deallocate(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_defaultActor_deallocate\(__\)):
    Deallocates an instance of a default actor.
  - [swift\_defaultActor\_deallocateResilient(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_defaultActor_deallocateResilient\(__\)):
    Deallocate a heap object that might be a default actor.
  - [swift\_defaultActor\_destroy(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_defaultActor_destroy\(__\)):
    Destroys a default actor.
  - [swift\_defaultActor\_initialize(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_defaultActor_initialize\(__\)):
    Initializes a default actor by calling its initializer.
  - [swift\_deletedMethodError()](https://github.com/0x41c/Bridge/wiki/swift_deletedMethodError\(\)):
    Crashes when a deleted method is called by accident.
  - [swift\_distributedActor\_remote\_initialize(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_distributedActor_remote_initialize\(__\)):
    / void swift\_distributedActor\_destroy(DefaultActor *actor);
    / OpaqueValue* swift\_distributedActor\_remote\_create( OpaqueValue \*identity, OpaqueValue \*transport);
  - [swift\_dynamicCast(*:​*:​\_:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_dynamicCast\(__________\)):
    Tries to preform a cast on one value type to another with the possibility
    of failing.
  - [swift\_dynamicCastClass(*:​*:​)](https://github.com/0x41c/Bridge/wiki/swift_dynamicCastClass\(____\)):
    Checked dynamic cast to a Swift class type.
  - [swift\_dynamicCastClassUnconditional(*:​*:​\_:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_dynamicCastClassUnconditional\(__________\)):
    Unconditional, checked dynamic cast to a Swift class type.
  - [swift\_dynamicCastMetatype(*:​*:​)](https://github.com/0x41c/Bridge/wiki/swift_dynamicCastMetatype\(____\)):
    Check to determine if a cast will succeed from one type
    to a metatype.
  - [swift\_dynamicCastMetatypeToObjectConditional(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_dynamicCastMetatypeToObjectConditional\(__\)):
    Takes an objective-c class object type and returns the underlying class.
  - [swift\_dynamicCastMetatypeToObjectUnconditional(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_dynamicCastMetatypeToObjectUnconditional\(__\)):
    Takes an objective-c class object type and returns the underlying class.
  - [swift\_dynamicCastMetatypeUnconditional(*:​*:​\_:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_dynamicCastMetatypeUnconditional\(__________\)):
    Check to determine if one type is compatable with another if casted.
  - [swift\_dynamicCastObjCClass(*:​*:​)](https://github.com/0x41c/Bridge/wiki/swift_dynamicCastObjCClass\(____\)):
    Checked Objective-C-style dynamic cast to a class type.
  - [swift\_dynamicCastObjCClassMetatype(*:​*:​)](https://github.com/0x41c/Bridge/wiki/swift_dynamicCastObjCClassMetatype\(____\)):
    Check to determine castability from a source type of objective-c origin
    to a target type also of the same origin.
  - [swift\_dynamicCastObjCClassMetatypeUnconditional(*:​*:​\_:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_dynamicCastObjCClassMetatypeUnconditional\(__________\)):
    Check to determine castability from a source type of objective-c origin
    to a target type also of the same origin.
  - [swift\_dynamicCastObjCClassUnconditional(*:​*:​\_:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_dynamicCastObjCClassUnconditional\(__________\)):
    Checked Objective-C-style dynamic cast to a class type.
  - [swift\_dynamicCastObjCProtocolConditional(*:​*:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_dynamicCastObjCProtocolConditional\(______\)):
    Performs a check to determine if the object conforms the protocol(s).
  - [swift\_dynamicCastObjCProtocolUnconditional(*:​*:​\_:​\_:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_dynamicCastObjCProtocolUnconditional\(____________\)):
    Performs a check to determine if the object conforms the protocol(s).
  - [swift\_dynamicCastTypeToObjCProtocolConditional(*:​*:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_dynamicCastTypeToObjCProtocolConditional\(______\)):
    Performs a check to determine if the type conforms the protocol(s).
  - [swift\_dynamicCastTypeToObjCProtocolUnconditional(*:​*:​\_:​\_:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_dynamicCastTypeToObjCProtocolUnconditional\(____________\)):
    Performs a check to determine if the type conforms the protocol(s).
  - [swift\_dynamicCastUnknownClass(*:​*:​)](https://github.com/0x41c/Bridge/wiki/swift_dynamicCastUnknownClass\(____\)):
    Checked dynamic cast of a class instance pointer to the given type.
  - [swift\_dynamicCastUnknownClassUnconditional(*:​*:​\_:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_dynamicCastUnknownClassUnconditional\(__________\)):
    Checked dynamic cast of a class instance pointer to the given type.
  - [swift\_endAccess(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_endAccess\(__\)):
    Stop dynamically tracking an access
  - [swift\_errorInMain(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_errorInMain\(__\)):
    Invoked by the compiler when code at top level throws
    an error.
  - [swift\_errorRelease(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_errorRelease\(__\)):
    Decrements or deallocates the error object depending on
    the strong retain count.
  - [swift\_errorRetain(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_errorRetain\(__\)):
    Increments the strong retain count of the error object.
  - [swift\_getAssociatedConformanceWitness(*:​*:​\_:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_getAssociatedConformanceWitness\(__________\)):
    Retrieve an associated conformance witness table from the
    given witness table.
  - [swift\_getAssociatedTypeWitness(*:​*:​\_:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_getAssociatedTypeWitness\(__________\)):
    Retrieve an associated type witness from the given witness table.
  - [swift\_getCanonicalPrespecializedGenericMetadata(*:​*:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_getCanonicalPrespecializedGenericMetadata\(________\)):
    Fetch a uniqued metadata object for the generic nominal type described by
    the provided description and arguments, adding the canonical
    prespecializations attached to the type descriptor to the metadata cache on
    first run.
  - [swift\_getCanonicalSpecializedMetadata(*:​*:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_getCanonicalSpecializedMetadata\(______\)):
    Fetch a uniqued metadata object for the generic nominal type described by
    the provided candidate metadata, using that candidate metadata if there is
    not already a canonical metadata.
  - [swift\_getDynamicType(*:​*:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_getDynamicType\(______\)):
    Get the dynamic type of an opaque value.
  - [swift\_getEnumCaseMultiPayload(*:​*:​)](https://github.com/0x41c/Bridge/wiki/swift_getEnumCaseMultiPayload\(____\)):
    Returns an integer value representing which case of a multi-payload
    enum is inhabited.
  - [swift\_getEnumTagSinglePayloadGeneric(*:​*:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_getEnumTagSinglePayloadGeneric\(________\)):
    Implement `getEnumTagSinglePayload` generically in terms of a
    payload type with a `getExtraInhabitantIndex` function.
  - [swift\_getExistentialMetatypeMetadata(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_getExistentialMetatypeMetadata\(__\)):
    Fetch a uniqued metadata for an existential metatype type.
  - [swift\_getExistentialTypeMetadata(*:​*:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_getExistentialTypeMetadata\(________\)):
    Fetch a uniqued metadata for an existential type.
  - [swift\_getForeignTypeMetadata(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_getForeignTypeMetadata\(__\)):
    Fetch a unique type metadata object for a foreign type.
  - [swift\_getFunctionTypeMetadata(*:​*:​\_:​\_:​)](https://github.com/0x41c/Bridge/wiki/swift_getFunctionTypeMetadata\(________\)):
    / Metadata \*swift\_getFunctionTypeMetadata(unsigned long flags, const Metadata \*\*parameters, const uint32\_t \*parameterFlags, const Metadata \*result);
  - [swift\_isClassType(\_:​)](https://github.com/0x41c/Bridge/wiki/swift_isClassType\(__\)):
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
  - [getKeypaths(ofType:​)](https://github.com/0x41c/Bridge/wiki/getKeypaths\(ofType_\)):
    Gets all the keypaths of a type

# Global Variables

  - [\_mutatingMetadataCache](https://github.com/0x41c/Bridge/wiki/_mutatingMetadataCache)
