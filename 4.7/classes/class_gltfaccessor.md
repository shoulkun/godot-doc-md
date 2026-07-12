github_url
:   hide

# GLTFAccessor {#class_GLTFAccessor}

**Inherits:** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Represents a glTF accessor.

## Description

GLTFAccessor is a data structure representing a glTF `accessor` that would be found in the `"accessors"` array. A buffer is a blob of binary data. A buffer view is a slice of a buffer. An accessor is a typed interpretation of the data in a buffer view.

Most custom data stored in glTF does not need accessors, only buffer views (see [GLTFBufferView](#class_GLTFBufferView)). Accessors are for more advanced use cases such as interleaved mesh data encoded for the GPU.

## Tutorials

- [Buffers, BufferViews, and Accessors in Khronos glTF specification](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_005_BuffersBufferViewsAccessors.md)
- [Runtime file loading and saving](tutorials/io/runtime_file_loading_and_saving.md)

## Properties

## Methods

------------------------------------------------------------------------

## Enumerations

::: {#enum_GLTFAccessor_GLTFAccessorType}
:::

enum **GLTFAccessorType**: [🔗](#enum_GLTFAccessor_GLTFAccessorType)

::: {#class_GLTFAccessor_constant_TYPE_SCALAR}
:::

[GLTFAccessorType](#enum_GLTFAccessor_GLTFAccessorType) **TYPE_SCALAR** = `0`

Accessor type \"SCALAR\". For the glTF object model, this can be used to map to a single float, int, or bool value, or a float array.

::: {#class_GLTFAccessor_constant_TYPE_VEC2}
:::

[GLTFAccessorType](#enum_GLTFAccessor_GLTFAccessorType) **TYPE_VEC2** = `1`

Accessor type \"VEC2\". For the glTF object model, this maps to \"float2\", represented in the glTF JSON as an array of two floats.

::: {#class_GLTFAccessor_constant_TYPE_VEC3}
:::

[GLTFAccessorType](#enum_GLTFAccessor_GLTFAccessorType) **TYPE_VEC3** = `2`

Accessor type \"VEC3\". For the glTF object model, this maps to \"float3\", represented in the glTF JSON as an array of three floats.

::: {#class_GLTFAccessor_constant_TYPE_VEC4}
:::

[GLTFAccessorType](#enum_GLTFAccessor_GLTFAccessorType) **TYPE_VEC4** = `3`

Accessor type \"VEC4\". For the glTF object model, this maps to \"float4\", represented in the glTF JSON as an array of four floats.

::: {#class_GLTFAccessor_constant_TYPE_MAT2}
:::

[GLTFAccessorType](#enum_GLTFAccessor_GLTFAccessorType) **TYPE_MAT2** = `4`

Accessor type \"MAT2\". For the glTF object model, this maps to \"float2x2\", represented in the glTF JSON as an array of four floats.

::: {#class_GLTFAccessor_constant_TYPE_MAT3}
:::

[GLTFAccessorType](#enum_GLTFAccessor_GLTFAccessorType) **TYPE_MAT3** = `5`

Accessor type \"MAT3\". For the glTF object model, this maps to \"float3x3\", represented in the glTF JSON as an array of nine floats.

::: {#class_GLTFAccessor_constant_TYPE_MAT4}
:::

[GLTFAccessorType](#enum_GLTFAccessor_GLTFAccessorType) **TYPE_MAT4** = `6`

Accessor type \"MAT4\". For the glTF object model, this maps to \"float4x4\", represented in the glTF JSON as an array of sixteen floats.

------------------------------------------------------------------------

::: {#enum_GLTFAccessor_GLTFComponentType}
:::

enum **GLTFComponentType**: [🔗](#enum_GLTFAccessor_GLTFComponentType)

::: {#class_GLTFAccessor_constant_COMPONENT_TYPE_NONE}
:::

[GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType) **COMPONENT_TYPE_NONE** = `0`

Component type \"NONE\". This is not a valid component type, and is used to indicate that the component type is not set.

::: {#class_GLTFAccessor_constant_COMPONENT_TYPE_SIGNED_BYTE}
:::

[GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType) **COMPONENT_TYPE_SIGNED_BYTE** = `5120`

Component type \"BYTE\". The value is `0x1400` which comes from OpenGL. This indicates data is stored in 1-byte or 8-bit signed integers. This is a core part of the glTF specification.

::: {#class_GLTFAccessor_constant_COMPONENT_TYPE_UNSIGNED_BYTE}
:::

[GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType) **COMPONENT_TYPE_UNSIGNED_BYTE** = `5121`

Component type \"UNSIGNED_BYTE\". The value is `0x1401` which comes from OpenGL. This indicates data is stored in 1-byte or 8-bit unsigned integers. This is a core part of the glTF specification.

::: {#class_GLTFAccessor_constant_COMPONENT_TYPE_SIGNED_SHORT}
:::

[GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType) **COMPONENT_TYPE_SIGNED_SHORT** = `5122`

Component type \"SHORT\". The value is `0x1402` which comes from OpenGL. This indicates data is stored in 2-byte or 16-bit signed integers. This is a core part of the glTF specification.

::: {#class_GLTFAccessor_constant_COMPONENT_TYPE_UNSIGNED_SHORT}
:::

[GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType) **COMPONENT_TYPE_UNSIGNED_SHORT** = `5123`

Component type \"UNSIGNED_SHORT\". The value is `0x1403` which comes from OpenGL. This indicates data is stored in 2-byte or 16-bit unsigned integers. This is a core part of the glTF specification.

::: {#class_GLTFAccessor_constant_COMPONENT_TYPE_SIGNED_INT}
:::

[GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType) **COMPONENT_TYPE_SIGNED_INT** = `5124`

Component type \"INT\". The value is `0x1404` which comes from OpenGL. This indicates data is stored in 4-byte or 32-bit signed integers. This is NOT a core part of the glTF specification, and may not be supported by all glTF importers. May be used by some extensions including `KHR_interactivity`.

::: {#class_GLTFAccessor_constant_COMPONENT_TYPE_UNSIGNED_INT}
:::

[GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType) **COMPONENT_TYPE_UNSIGNED_INT** = `5125`

Component type \"UNSIGNED_INT\". The value is `0x1405` which comes from OpenGL. This indicates data is stored in 4-byte or 32-bit unsigned integers. This is a core part of the glTF specification.

::: {#class_GLTFAccessor_constant_COMPONENT_TYPE_SINGLE_FLOAT}
:::

[GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType) **COMPONENT_TYPE_SINGLE_FLOAT** = `5126`

Component type \"FLOAT\". The value is `0x1406` which comes from OpenGL. This indicates data is stored in 4-byte or 32-bit floating-point numbers. This is a core part of the glTF specification.

::: {#class_GLTFAccessor_constant_COMPONENT_TYPE_DOUBLE_FLOAT}
:::

[GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType) **COMPONENT_TYPE_DOUBLE_FLOAT** = `5130`

Component type \"DOUBLE\". The value is `0x140A` which comes from OpenGL. This indicates data is stored in 8-byte or 64-bit floating-point numbers. This is NOT a core part of the glTF specification, and may not be supported by all glTF importers. May be used by some extensions including `KHR_interactivity`.

::: {#class_GLTFAccessor_constant_COMPONENT_TYPE_HALF_FLOAT}
:::

[GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType) **COMPONENT_TYPE_HALF_FLOAT** = `5131`

Component type \"HALF_FLOAT\". The value is `0x140B` which comes from OpenGL. This indicates data is stored in 2-byte or 16-bit floating-point numbers. This is NOT a core part of the glTF specification, and may not be supported by all glTF importers. May be used by some extensions including `KHR_interactivity`.

::: {#class_GLTFAccessor_constant_COMPONENT_TYPE_SIGNED_LONG}
:::

[GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType) **COMPONENT_TYPE_SIGNED_LONG** = `5134`

Component type \"LONG\". The value is `0x140E` which comes from OpenGL. This indicates data is stored in 8-byte or 64-bit signed integers. This is NOT a core part of the glTF specification, and may not be supported by all glTF importers. May be used by some extensions including `KHR_interactivity`.

::: {#class_GLTFAccessor_constant_COMPONENT_TYPE_UNSIGNED_LONG}
:::

[GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType) **COMPONENT_TYPE_UNSIGNED_LONG** = `5135`

Component type \"UNSIGNED_LONG\". The value is `0x140F` which comes from OpenGL. This indicates data is stored in 8-byte or 64-bit unsigned integers. This is NOT a core part of the glTF specification, and may not be supported by all glTF importers. May be used by some extensions including `KHR_interactivity`.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_GLTFAccessor_property_accessor_type}
:::

[GLTFAccessorType](#enum_GLTFAccessor_GLTFAccessorType) **accessor_type** = `0` [🔗](#class_GLTFAccessor_property_accessor_type)

- void (No return value.) **set_accessor_type**(value: [GLTFAccessorType](#enum_GLTFAccessor_GLTFAccessorType))
- [GLTFAccessorType](#enum_GLTFAccessor_GLTFAccessorType) **get_accessor_type**()

The glTF accessor type, as an enum.

------------------------------------------------------------------------

::: {#class_GLTFAccessor_property_buffer_view}
:::

[int](#class_int) **buffer_view** = `-1` [🔗](#class_GLTFAccessor_property_buffer_view)

- void (No return value.) **set_buffer_view**(value: [int](#class_int))
- [int](#class_int) **get_buffer_view**()

The index of the buffer view this accessor is referencing. If `-1`, this accessor is not referencing any buffer view.

------------------------------------------------------------------------

::: {#class_GLTFAccessor_property_byte_offset}
:::

[int](#class_int) **byte_offset** = `0` [🔗](#class_GLTFAccessor_property_byte_offset)

- void (No return value.) **set_byte_offset**(value: [int](#class_int))
- [int](#class_int) **get_byte_offset**()

The offset relative to the start of the buffer view in bytes.

------------------------------------------------------------------------

::: {#class_GLTFAccessor_property_component_type}
:::

[GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType) **component_type** = `0` [🔗](#class_GLTFAccessor_property_component_type)

- void (No return value.) **set_component_type**(value: [GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType))
- [GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType) **get_component_type**()

The glTF component type as an enum. See [GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType) for possible values. Within the core glTF specification, a value of 5125 or \"UNSIGNED_INT\" must not be used for any accessor that is not referenced by mesh.primitive.indices.

------------------------------------------------------------------------

::: {#class_GLTFAccessor_property_count}
:::

[int](#class_int) **count** = `0` [🔗](#class_GLTFAccessor_property_count)

- void (No return value.) **set_count**(value: [int](#class_int))
- [int](#class_int) **get_count**()

The number of elements referenced by this accessor.

------------------------------------------------------------------------

::: {#class_GLTFAccessor_property_max}
:::

[PackedFloat64Array](#class_PackedFloat64Array) **max** = `PackedFloat64Array()` [🔗](#class_GLTFAccessor_property_max)

- void (No return value.) **set_max**(value: [PackedFloat64Array](#class_PackedFloat64Array))
- [PackedFloat64Array](#class_PackedFloat64Array) **get_max**()

Maximum value of each component in this accessor.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedFloat64Array](#class_PackedFloat64Array) for more details.

------------------------------------------------------------------------

::: {#class_GLTFAccessor_property_min}
:::

[PackedFloat64Array](#class_PackedFloat64Array) **min** = `PackedFloat64Array()` [🔗](#class_GLTFAccessor_property_min)

- void (No return value.) **set_min**(value: [PackedFloat64Array](#class_PackedFloat64Array))
- [PackedFloat64Array](#class_PackedFloat64Array) **get_min**()

Minimum value of each component in this accessor.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedFloat64Array](#class_PackedFloat64Array) for more details.

------------------------------------------------------------------------

::: {#class_GLTFAccessor_property_normalized}
:::

[bool](#class_bool) **normalized** = `false` [🔗](#class_GLTFAccessor_property_normalized)

- void (No return value.) **set_normalized**(value: [bool](#class_bool))
- [bool](#class_bool) **get_normalized**()

Specifies whether integer data values are normalized before usage.

------------------------------------------------------------------------

::: {#class_GLTFAccessor_property_sparse_count}
:::

[int](#class_int) **sparse_count** = `0` [🔗](#class_GLTFAccessor_property_sparse_count)

- void (No return value.) **set_sparse_count**(value: [int](#class_int))
- [int](#class_int) **get_sparse_count**()

Number of deviating accessor values stored in the sparse array.

------------------------------------------------------------------------

::: {#class_GLTFAccessor_property_sparse_indices_buffer_view}
:::

[int](#class_int) **sparse_indices_buffer_view** = `0` [🔗](#class_GLTFAccessor_property_sparse_indices_buffer_view)

- void (No return value.) **set_sparse_indices_buffer_view**(value: [int](#class_int))
- [int](#class_int) **get_sparse_indices_buffer_view**()

The index of the buffer view with sparse indices. The referenced buffer view MUST NOT have its target or byteStride properties defined. The buffer view and the optional byteOffset MUST be aligned to the componentType byte length.

------------------------------------------------------------------------

::: {#class_GLTFAccessor_property_sparse_indices_byte_offset}
:::

[int](#class_int) **sparse_indices_byte_offset** = `0` [🔗](#class_GLTFAccessor_property_sparse_indices_byte_offset)

- void (No return value.) **set_sparse_indices_byte_offset**(value: [int](#class_int))
- [int](#class_int) **get_sparse_indices_byte_offset**()

The offset relative to the start of the buffer view in bytes.

------------------------------------------------------------------------

::: {#class_GLTFAccessor_property_sparse_indices_component_type}
:::

[GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType) **sparse_indices_component_type** = `0` [🔗](#class_GLTFAccessor_property_sparse_indices_component_type)

- void (No return value.) **set_sparse_indices_component_type**(value: [GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType))
- [GLTFComponentType](#enum_GLTFAccessor_GLTFComponentType) **get_sparse_indices_component_type**()

The indices component data type as an enum. Possible values are 5121 for \"UNSIGNED_BYTE\", 5123 for \"UNSIGNED_SHORT\", and 5125 for \"UNSIGNED_INT\".

------------------------------------------------------------------------

::: {#class_GLTFAccessor_property_sparse_values_buffer_view}
:::

[int](#class_int) **sparse_values_buffer_view** = `0` [🔗](#class_GLTFAccessor_property_sparse_values_buffer_view)

- void (No return value.) **set_sparse_values_buffer_view**(value: [int](#class_int))
- [int](#class_int) **get_sparse_values_buffer_view**()

The index of the bufferView with sparse values. The referenced buffer view MUST NOT have its target or byteStride properties defined.

------------------------------------------------------------------------

::: {#class_GLTFAccessor_property_sparse_values_byte_offset}
:::

[int](#class_int) **sparse_values_byte_offset** = `0` [🔗](#class_GLTFAccessor_property_sparse_values_byte_offset)

- void (No return value.) **set_sparse_values_byte_offset**(value: [int](#class_int))
- [int](#class_int) **get_sparse_values_byte_offset**()

The offset relative to the start of the bufferView in bytes.

------------------------------------------------------------------------

::: {#class_GLTFAccessor_property_type}
:::

[int](#class_int) **type** [🔗](#class_GLTFAccessor_property_type)

- void (No return value.) **set_type**(value: [int](#class_int))
- [int](#class_int) **get_type**()

**Deprecated:** Use [accessor_type](#class_GLTFAccessor_property_accessor_type) instead.

The glTF accessor type, as an [int](#class_int). Possible values are `0` for \"SCALAR\", `1` for \"VEC2\", `2` for \"VEC3\", `3` for \"VEC4\", `4` for \"MAT2\", `5` for \"MAT3\", and `6` for \"MAT4\".

------------------------------------------------------------------------

## Method Descriptions

::: {#class_GLTFAccessor_method_from_dictionary}
:::

[GLTFAccessor](#class_GLTFAccessor) **from_dictionary**(dictionary: [Dictionary](#class_Dictionary)) static (This method doesn\'t need an instance to be called, so it can be called directly using the class name.) [🔗](#class_GLTFAccessor_method_from_dictionary)

Creates a new GLTFAccessor instance by parsing the given [Dictionary](#class_Dictionary).

------------------------------------------------------------------------

::: {#class_GLTFAccessor_method_to_dictionary}
:::

[Dictionary](#class_Dictionary) **to_dictionary**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_GLTFAccessor_method_to_dictionary)

Serializes this GLTFAccessor instance into a [Dictionary](#class_Dictionary).
