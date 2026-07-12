::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#rdvertexattribute .section}
[]{#class-rdvertexattribute}

# RDVertexAttribute

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Vertex attribute (used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`).

::: {#description .classref-introduction-group .section}
## Description

This object is used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------ ------------------------------------------------------------------ ----------------------------------
  :ref:\`int\<class_int\>\`                                          :ref:\`binding\<class_RDVertexAttribute_property_binding\>\`       `4294967295`{.docutils .literal}
  :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`             :ref:\`format\<class_RDVertexAttribute_property_format\>\`         `232`{.docutils .literal}
  :ref:\`VertexFrequency\<enum_RenderingDevice_VertexFrequency\>\`   :ref:\`frequency\<class_RDVertexAttribute_property_frequency\>\`   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                          :ref:\`location\<class_RDVertexAttribute_property_location\>\`     `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                          :ref:\`offset\<class_RDVertexAttribute_property_offset\>\`         `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                          :ref:\`stride\<class_RDVertexAttribute_property_stride\>\`         `0`{.docutils .literal}
  ------------------------------------------------------------------ ------------------------------------------------------------------ ----------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **binding** = `4294967295`{.docutils .literal}
:ref:\`🔗\<class_RDVertexAttribute_property_binding\>\`

- \|void\| **set_binding**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_binding**()

The index of the buffer in the vertex buffer array to bind this vertex
attribute. When set to [`-1`{.docutils .literal}](.pre), it defaults to
the index of the attribute.

**Note:** You cannot mix binding explicitly assigned attributes with
implicitly assigned ones (i.e. [`-1`{.docutils .literal}](.pre)). Either
all attributes must have their binding set to [`-1`{.docutils
.literal}](.pre), or all must have explicit bindings.

------------------------------------------------------------------------

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\` **format** =
`232`{.docutils .literal}
:ref:\`🔗\<class_RDVertexAttribute_property_format\>\`

- \|void\| **set_format**(value:
  :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`)
- :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
  **get_format**()

The way that this attribute\'s data is interpreted when sent to a
shader.

------------------------------------------------------------------------

:ref:\`VertexFrequency\<enum_RenderingDevice_VertexFrequency\>\`
**frequency** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDVertexAttribute_property_frequency\>\`

- \|void\| **set_frequency**(value:
  :ref:\`VertexFrequency\<enum_RenderingDevice_VertexFrequency\>\`)
- :ref:\`VertexFrequency\<enum_RenderingDevice_VertexFrequency\>\`
  **get_frequency**()

The rate at which this attribute is pulled from its vertex buffer.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **location** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDVertexAttribute_property_location\>\`

- \|void\| **set_location**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_location**()

The location in the shader that this attribute is bound to.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **offset** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDVertexAttribute_property_offset\>\`

- \|void\| **set_offset**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_offset**()

The number of bytes between the start of the vertex buffer and the first
instance of this attribute.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **stride** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDVertexAttribute_property_stride\>\`

- \|void\| **set_stride**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_stride**()

The number of bytes between the starts of consecutive instances of this
attribute.
:::
::::::
:::::::
