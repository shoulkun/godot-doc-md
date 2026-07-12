::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#gltfaccessor .section}
[]{#class-gltfaccessor}

# GLTFAccessor

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents a glTF accessor.

::: {#description .classref-introduction-group .section}
## Description

GLTFAccessor is a data structure representing a glTF
`accessor`{.docutils .literal} that would be found in the
`"accessors"`{.docutils .literal} array. A buffer is a blob of binary
data. A buffer view is a slice of a buffer. An accessor is a typed
interpretation of the data in a buffer view.

Most custom data stored in glTF does not need accessors, only buffer
views (see :ref:\`GLTFBufferView\<class_GLTFBufferView\>\`). Accessors
are for more advanced use cases such as interleaved mesh data encoded
for the GPU.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Buffers, BufferViews, and Accessors in Khronos glTF
  specification](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_005_BuffersBufferViewsAccessors.md){.reference
  .external}
- :doc:\`Runtime file loading and saving
  \<../tutorials/io/runtime_file_loading_and_saving\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------- --------------------------------------------
  :ref:\`GLTFAccessorType\<enum_GLTFAccessor_GLTFAccessorType\>\`     :ref:\`accessor_type\<class_GLTFAccessor_property_accessor_type\>\`                                   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                           :ref:\`buffer_view\<class_GLTFAccessor_property_buffer_view\>\`                                       [`-1`{.docutils .literal}](.pre)
  :ref:\`int\<class_int\>\`                                           :ref:\`byte_offset\<class_GLTFAccessor_property_byte_offset\>\`                                       `0`{.docutils .literal}
  :ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`   :ref:\`component_type\<class_GLTFAccessor_property_component_type\>\`                                 `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                           :ref:\`count\<class_GLTFAccessor_property_count\>\`                                                   `0`{.docutils .literal}
  :ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\`             :ref:\`max\<class_GLTFAccessor_property_max\>\`                                                       `PackedFloat64Array()`{.docutils .literal}
  :ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\`             :ref:\`min\<class_GLTFAccessor_property_min\>\`                                                       `PackedFloat64Array()`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                         :ref:\`normalized\<class_GLTFAccessor_property_normalized\>\`                                         `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                           :ref:\`sparse_count\<class_GLTFAccessor_property_sparse_count\>\`                                     `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                           :ref:\`sparse_indices_buffer_view\<class_GLTFAccessor_property_sparse_indices_buffer_view\>\`         `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                           :ref:\`sparse_indices_byte_offset\<class_GLTFAccessor_property_sparse_indices_byte_offset\>\`         `0`{.docutils .literal}
  :ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`   :ref:\`sparse_indices_component_type\<class_GLTFAccessor_property_sparse_indices_component_type\>\`   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                           :ref:\`sparse_values_buffer_view\<class_GLTFAccessor_property_sparse_values_buffer_view\>\`           `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                           :ref:\`sparse_values_byte_offset\<class_GLTFAccessor_property_sparse_values_byte_offset\>\`           `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                           :ref:\`type\<class_GLTFAccessor_property_type\>\`                                                      
  ------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------- --------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`GLTFAccessor\<class_GLTFAccessor\>\`   :ref:\`from_dictionary\<class_GLTFAccessor_method_from_dictionary\>\`(dictionary: :ref:\`Dictionary\<class_Dictionary\>\`) \|static\|
  :ref:\`Dictionary\<class_Dictionary\>\`       :ref:\`to_dictionary\<class_GLTFAccessor_method_to_dictionary\>\`() \|const\|
  --------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **GLTFAccessorType**:
:ref:\`🔗\<enum_GLTFAccessor_GLTFAccessorType\>\`

:ref:\`GLTFAccessorType\<enum_GLTFAccessor_GLTFAccessorType\>\`
**TYPE_SCALAR** = `0`{.docutils .literal}

Accessor type \"SCALAR\". For the glTF object model, this can be used to
map to a single float, int, or bool value, or a float array.

:ref:\`GLTFAccessorType\<enum_GLTFAccessor_GLTFAccessorType\>\`
**TYPE_VEC2** = `1`{.docutils .literal}

Accessor type \"VEC2\". For the glTF object model, this maps to
\"float2\", represented in the glTF JSON as an array of two floats.

:ref:\`GLTFAccessorType\<enum_GLTFAccessor_GLTFAccessorType\>\`
**TYPE_VEC3** = `2`{.docutils .literal}

Accessor type \"VEC3\". For the glTF object model, this maps to
\"float3\", represented in the glTF JSON as an array of three floats.

:ref:\`GLTFAccessorType\<enum_GLTFAccessor_GLTFAccessorType\>\`
**TYPE_VEC4** = `3`{.docutils .literal}

Accessor type \"VEC4\". For the glTF object model, this maps to
\"float4\", represented in the glTF JSON as an array of four floats.

:ref:\`GLTFAccessorType\<enum_GLTFAccessor_GLTFAccessorType\>\`
**TYPE_MAT2** = `4`{.docutils .literal}

Accessor type \"MAT2\". For the glTF object model, this maps to
\"float2x2\", represented in the glTF JSON as an array of four floats.

:ref:\`GLTFAccessorType\<enum_GLTFAccessor_GLTFAccessorType\>\`
**TYPE_MAT3** = `5`{.docutils .literal}

Accessor type \"MAT3\". For the glTF object model, this maps to
\"float3x3\", represented in the glTF JSON as an array of nine floats.

:ref:\`GLTFAccessorType\<enum_GLTFAccessor_GLTFAccessorType\>\`
**TYPE_MAT4** = `6`{.docutils .literal}

Accessor type \"MAT4\". For the glTF object model, this maps to
\"float4x4\", represented in the glTF JSON as an array of sixteen
floats.

------------------------------------------------------------------------

enum **GLTFComponentType**:
:ref:\`🔗\<enum_GLTFAccessor_GLTFComponentType\>\`

:ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`
**COMPONENT_TYPE_NONE** = `0`{.docutils .literal}

Component type \"NONE\". This is not a valid component type, and is used
to indicate that the component type is not set.

:ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`
**COMPONENT_TYPE_SIGNED_BYTE** = `5120`{.docutils .literal}

Component type \"BYTE\". The value is `0x1400`{.docutils .literal} which
comes from OpenGL. This indicates data is stored in 1-byte or 8-bit
signed integers. This is a core part of the glTF specification.

:ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`
**COMPONENT_TYPE_UNSIGNED_BYTE** = `5121`{.docutils .literal}

Component type \"UNSIGNED_BYTE\". The value is `0x1401`{.docutils
.literal} which comes from OpenGL. This indicates data is stored in
1-byte or 8-bit unsigned integers. This is a core part of the glTF
specification.

:ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`
**COMPONENT_TYPE_SIGNED_SHORT** = `5122`{.docutils .literal}

Component type \"SHORT\". The value is `0x1402`{.docutils .literal}
which comes from OpenGL. This indicates data is stored in 2-byte or
16-bit signed integers. This is a core part of the glTF specification.

:ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`
**COMPONENT_TYPE_UNSIGNED_SHORT** = `5123`{.docutils .literal}

Component type \"UNSIGNED_SHORT\". The value is `0x1403`{.docutils
.literal} which comes from OpenGL. This indicates data is stored in
2-byte or 16-bit unsigned integers. This is a core part of the glTF
specification.

:ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`
**COMPONENT_TYPE_SIGNED_INT** = `5124`{.docutils .literal}

Component type \"INT\". The value is `0x1404`{.docutils .literal} which
comes from OpenGL. This indicates data is stored in 4-byte or 32-bit
signed integers. This is NOT a core part of the glTF specification, and
may not be supported by all glTF importers. May be used by some
extensions including `KHR_interactivity`{.docutils .literal}.

:ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`
**COMPONENT_TYPE_UNSIGNED_INT** = `5125`{.docutils .literal}

Component type \"UNSIGNED_INT\". The value is `0x1405`{.docutils
.literal} which comes from OpenGL. This indicates data is stored in
4-byte or 32-bit unsigned integers. This is a core part of the glTF
specification.

:ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`
**COMPONENT_TYPE_SINGLE_FLOAT** = `5126`{.docutils .literal}

Component type \"FLOAT\". The value is `0x1406`{.docutils .literal}
which comes from OpenGL. This indicates data is stored in 4-byte or
32-bit floating-point numbers. This is a core part of the glTF
specification.

:ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`
**COMPONENT_TYPE_DOUBLE_FLOAT** = `5130`{.docutils .literal}

Component type \"DOUBLE\". The value is `0x140A`{.docutils .literal}
which comes from OpenGL. This indicates data is stored in 8-byte or
64-bit floating-point numbers. This is NOT a core part of the glTF
specification, and may not be supported by all glTF importers. May be
used by some extensions including `KHR_interactivity`{.docutils
.literal}.

:ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`
**COMPONENT_TYPE_HALF_FLOAT** = `5131`{.docutils .literal}

Component type \"HALF_FLOAT\". The value is `0x140B`{.docutils .literal}
which comes from OpenGL. This indicates data is stored in 2-byte or
16-bit floating-point numbers. This is NOT a core part of the glTF
specification, and may not be supported by all glTF importers. May be
used by some extensions including `KHR_interactivity`{.docutils
.literal}.

:ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`
**COMPONENT_TYPE_SIGNED_LONG** = `5134`{.docutils .literal}

Component type \"LONG\". The value is `0x140E`{.docutils .literal} which
comes from OpenGL. This indicates data is stored in 8-byte or 64-bit
signed integers. This is NOT a core part of the glTF specification, and
may not be supported by all glTF importers. May be used by some
extensions including `KHR_interactivity`{.docutils .literal}.

:ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`
**COMPONENT_TYPE_UNSIGNED_LONG** = `5135`{.docutils .literal}

Component type \"UNSIGNED_LONG\". The value is `0x140F`{.docutils
.literal} which comes from OpenGL. This indicates data is stored in
8-byte or 64-bit unsigned integers. This is NOT a core part of the glTF
specification, and may not be supported by all glTF importers. May be
used by some extensions including `KHR_interactivity`{.docutils
.literal}.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`GLTFAccessorType\<enum_GLTFAccessor_GLTFAccessorType\>\`
**accessor_type** = `0`{.docutils .literal}
:ref:\`🔗\<class_GLTFAccessor_property_accessor_type\>\`

- \|void\| **set_accessor_type**(value:
  :ref:\`GLTFAccessorType\<enum_GLTFAccessor_GLTFAccessorType\>\`)
- :ref:\`GLTFAccessorType\<enum_GLTFAccessor_GLTFAccessorType\>\`
  **get_accessor_type**()

The glTF accessor type, as an enum.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **buffer_view** = [`-1`{.docutils
.literal}](.pre) :ref:\`🔗\<class_GLTFAccessor_property_buffer_view\>\`

- \|void\| **set_buffer_view**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_buffer_view**()

The index of the buffer view this accessor is referencing. If
[`-1`{.docutils .literal}](.pre), this accessor is not referencing any
buffer view.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **byte_offset** = `0`{.docutils .literal}
:ref:\`🔗\<class_GLTFAccessor_property_byte_offset\>\`

- \|void\| **set_byte_offset**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_byte_offset**()

The offset relative to the start of the buffer view in bytes.

------------------------------------------------------------------------

:ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`
**component_type** = `0`{.docutils .literal}
:ref:\`🔗\<class_GLTFAccessor_property_component_type\>\`

- \|void\| **set_component_type**(value:
  :ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`)
- :ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`
  **get_component_type**()

The glTF component type as an enum. See
:ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\` for
possible values. Within the core glTF specification, a value of 5125 or
\"UNSIGNED_INT\" must not be used for any accessor that is not
referenced by mesh.primitive.indices.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **count** = `0`{.docutils .literal}
:ref:\`🔗\<class_GLTFAccessor_property_count\>\`

- \|void\| **set_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_count**()

The number of elements referenced by this accessor.

------------------------------------------------------------------------

:ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\` **max** =
`PackedFloat64Array()`{.docutils .literal}
:ref:\`🔗\<class_GLTFAccessor_property_max\>\`

- \|void\| **set_max**(value:
  :ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\`)
- :ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\` **get_max**()

Maximum value of each component in this accessor.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\` for more
details.

------------------------------------------------------------------------

:ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\` **min** =
`PackedFloat64Array()`{.docutils .literal}
:ref:\`🔗\<class_GLTFAccessor_property_min\>\`

- \|void\| **set_min**(value:
  :ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\`)
- :ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\` **get_min**()

Minimum value of each component in this accessor.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\` for more
details.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **normalized** = `false`{.docutils .literal}
:ref:\`🔗\<class_GLTFAccessor_property_normalized\>\`

- \|void\| **set_normalized**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_normalized**()

Specifies whether integer data values are normalized before usage.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **sparse_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_GLTFAccessor_property_sparse_count\>\`

- \|void\| **set_sparse_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_sparse_count**()

Number of deviating accessor values stored in the sparse array.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **sparse_indices_buffer_view** = `0`{.docutils
.literal}
:ref:\`🔗\<class_GLTFAccessor_property_sparse_indices_buffer_view\>\`

- \|void\| **set_sparse_indices_buffer_view**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_sparse_indices_buffer_view**()

The index of the buffer view with sparse indices. The referenced buffer
view MUST NOT have its target or byteStride properties defined. The
buffer view and the optional byteOffset MUST be aligned to the
componentType byte length.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **sparse_indices_byte_offset** = `0`{.docutils
.literal}
:ref:\`🔗\<class_GLTFAccessor_property_sparse_indices_byte_offset\>\`

- \|void\| **set_sparse_indices_byte_offset**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_sparse_indices_byte_offset**()

The offset relative to the start of the buffer view in bytes.

------------------------------------------------------------------------

:ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`
**sparse_indices_component_type** = `0`{.docutils .literal}
:ref:\`🔗\<class_GLTFAccessor_property_sparse_indices_component_type\>\`

- \|void\| **set_sparse_indices_component_type**(value:
  :ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`)
- :ref:\`GLTFComponentType\<enum_GLTFAccessor_GLTFComponentType\>\`
  **get_sparse_indices_component_type**()

The indices component data type as an enum. Possible values are 5121 for
\"UNSIGNED_BYTE\", 5123 for \"UNSIGNED_SHORT\", and 5125 for
\"UNSIGNED_INT\".

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **sparse_values_buffer_view** = `0`{.docutils
.literal}
:ref:\`🔗\<class_GLTFAccessor_property_sparse_values_buffer_view\>\`

- \|void\| **set_sparse_values_buffer_view**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_sparse_values_buffer_view**()

The index of the bufferView with sparse values. The referenced buffer
view MUST NOT have its target or byteStride properties defined.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **sparse_values_byte_offset** = `0`{.docutils
.literal}
:ref:\`🔗\<class_GLTFAccessor_property_sparse_values_byte_offset\>\`

- \|void\| **set_sparse_values_byte_offset**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_sparse_values_byte_offset**()

The offset relative to the start of the bufferView in bytes.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **type**
:ref:\`🔗\<class_GLTFAccessor_property_type\>\`

- \|void\| **set_type**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_type**()

**Deprecated:** Use
:ref:\`accessor_type\<class_GLTFAccessor_property_accessor_type\>\`
instead.

The glTF accessor type, as an :ref:\`int\<class_int\>\`. Possible values
are `0`{.docutils .literal} for \"SCALAR\", `1`{.docutils .literal} for
\"VEC2\", `2`{.docutils .literal} for \"VEC3\", `3`{.docutils .literal}
for \"VEC4\", `4`{.docutils .literal} for \"MAT2\", `5`{.docutils
.literal} for \"MAT3\", and `6`{.docutils .literal} for \"MAT4\".
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`GLTFAccessor\<class_GLTFAccessor\>\`
**from_dictionary**(dictionary: :ref:\`Dictionary\<class_Dictionary\>\`)
\|static\| :ref:\`🔗\<class_GLTFAccessor_method_from_dictionary\>\`

Creates a new GLTFAccessor instance by parsing the given
:ref:\`Dictionary\<class_Dictionary\>\`.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **to_dictionary**() \|const\|
:ref:\`🔗\<class_GLTFAccessor_method_to_dictionary\>\`

Serializes this GLTFAccessor instance into a
:ref:\`Dictionary\<class_Dictionary\>\`.
:::
::::::::::
:::::::::::
