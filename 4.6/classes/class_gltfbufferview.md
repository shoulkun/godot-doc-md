:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#gltfbufferview .section}
[]{#class-gltfbufferview}

# GLTFBufferView

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents a glTF buffer view.

::: {#description .classref-introduction-group .section}
## Description

GLTFBufferView is a data structure representing a glTF
`bufferView`{.docutils .literal} that would be found in the
`"bufferViews"`{.docutils .literal} array. A buffer is a blob of binary
data. A buffer view is a slice of a buffer that can be used to identify
and extract data from the buffer.

Most custom uses of buffers only need to use the
:ref:\`buffer\<class_GLTFBufferView_property_buffer\>\`,
:ref:\`byte_length\<class_GLTFBufferView_property_byte_length\>\`, and
:ref:\`byte_offset\<class_GLTFBufferView_property_byte_offset\>\`. The
:ref:\`byte_stride\<class_GLTFBufferView_property_byte_stride\>\` and
:ref:\`indices\<class_GLTFBufferView_property_indices\>\` properties are
for more advanced use cases such as interleaved mesh data encoded for
the GPU.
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

  ----------------------------- ------------------------------------------------------------------------------- ----------------------------------
  :ref:\`int\<class_int\>\`     :ref:\`buffer\<class_GLTFBufferView_property_buffer\>\`                         [`-1`{.docutils .literal}](.pre)
  :ref:\`int\<class_int\>\`     :ref:\`byte_length\<class_GLTFBufferView_property_byte_length\>\`               `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`     :ref:\`byte_offset\<class_GLTFBufferView_property_byte_offset\>\`               `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`     :ref:\`byte_stride\<class_GLTFBufferView_property_byte_stride\>\`               [`-1`{.docutils .literal}](.pre)
  :ref:\`bool\<class_bool\>\`   :ref:\`indices\<class_GLTFBufferView_property_indices\>\`                       `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   :ref:\`vertex_attributes\<class_GLTFBufferView_property_vertex_attributes\>\`   `false`{.docutils .literal}
  ----------------------------- ------------------------------------------------------------------------------- ----------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`GLTFBufferView\<class_GLTFBufferView\>\`     :ref:\`from_dictionary\<class_GLTFBufferView_method_from_dictionary\>\`(dictionary: :ref:\`Dictionary\<class_Dictionary\>\`) \|static\|
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`load_buffer_view_data\<class_GLTFBufferView_method_load_buffer_view_data\>\`(state: :ref:\`GLTFState\<class_GLTFState\>\`) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`             :ref:\`to_dictionary\<class_GLTFBufferView_method_to_dictionary\>\`() \|const\|
  --------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **buffer** = [`-1`{.docutils .literal}](.pre)
:ref:\`🔗\<class_GLTFBufferView_property_buffer\>\`

- \|void\| **set_buffer**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_buffer**()

The index of the buffer this buffer view is referencing. If
[`-1`{.docutils .literal}](.pre), this buffer view is not referencing
any buffer.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **byte_length** = `0`{.docutils .literal}
:ref:\`🔗\<class_GLTFBufferView_property_byte_length\>\`

- \|void\| **set_byte_length**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_byte_length**()

The length, in bytes, of this buffer view. If `0`{.docutils .literal},
this buffer view is empty.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **byte_offset** = `0`{.docutils .literal}
:ref:\`🔗\<class_GLTFBufferView_property_byte_offset\>\`

- \|void\| **set_byte_offset**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_byte_offset**()

The offset, in bytes, from the start of the buffer to the start of this
buffer view.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **byte_stride** = [`-1`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_GLTFBufferView_property_byte_stride\>\`

- \|void\| **set_byte_stride**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_byte_stride**()

The stride, in bytes, between interleaved data. If [`-1`{.docutils
.literal}](.pre), this buffer view is not interleaved.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **indices** = `false`{.docutils .literal}
:ref:\`🔗\<class_GLTFBufferView_property_indices\>\`

- \|void\| **set_indices**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_indices**()

`true`{.docutils .literal} if the GLTFBufferView\'s OpenGL GPU buffer
type is an `ELEMENT_ARRAY_BUFFER`{.docutils .literal} used for vertex
indices (integer constant `34963`{.docutils .literal}).
`false`{.docutils .literal} if the buffer type is any other value. See
[Buffers, BufferViews, and
Accessors](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_005_BuffersBufferViewsAccessors.md){.reference
.external} for possible values. This property is set on import and used
on export.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **vertex_attributes** = `false`{.docutils
.literal} :ref:\`🔗\<class_GLTFBufferView_property_vertex_attributes\>\`

- \|void\| **set_vertex_attributes**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_vertex_attributes**()

`true`{.docutils .literal} if the GLTFBufferView\'s OpenGL GPU buffer
type is an `ARRAY_BUFFER`{.docutils .literal} used for vertex attributes
(integer constant `34962`{.docutils .literal}). `false`{.docutils
.literal} if the buffer type is any other value. See [Buffers,
BufferViews, and
Accessors](https://github.com/KhronosGroup/glTF-Tutorials/blob/master/gltfTutorial/gltfTutorial_005_BuffersBufferViewsAccessors.md){.reference
.external} for possible values. This property is set on import and used
on export.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`GLTFBufferView\<class_GLTFBufferView\>\`
**from_dictionary**(dictionary: :ref:\`Dictionary\<class_Dictionary\>\`)
\|static\| :ref:\`🔗\<class_GLTFBufferView_method_from_dictionary\>\`

Creates a new GLTFBufferView instance by parsing the given
:ref:\`Dictionary\<class_Dictionary\>\`.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**load_buffer_view_data**(state: :ref:\`GLTFState\<class_GLTFState\>\`)
\|const\|
:ref:\`🔗\<class_GLTFBufferView_method_load_buffer_view_data\>\`

Loads the buffer view data from the buffer referenced by this buffer
view in the given :ref:\`GLTFState\<class_GLTFState\>\`. Interleaved
data with a byte stride is not yet supported by this method. The data is
returned as a :ref:\`PackedByteArray\<class_PackedByteArray\>\`.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **to_dictionary**() \|const\|
:ref:\`🔗\<class_GLTFBufferView_method_to_dictionary\>\`

Serializes this GLTFBufferView instance into a
:ref:\`Dictionary\<class_Dictionary\>\`.
:::
:::::::::
::::::::::
