::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#rdtextureformat .section}
[]{#class-rdtextureformat}

# RDTextureFormat

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Texture format (used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`).

::: {#description .classref-introduction-group .section}
## Description

This object is used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------------------ -------------------------------------------------------------------------------- -----------------------------
  :ref:\`int\<class_int\>\`                                                            :ref:\`array_layers\<class_RDTextureFormat_property_array_layers\>\`             `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                            :ref:\`depth\<class_RDTextureFormat_property_depth\>\`                           `1`{.docutils .literal}
  :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`                               :ref:\`format\<class_RDTextureFormat_property_format\>\`                         `8`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                            :ref:\`height\<class_RDTextureFormat_property_height\>\`                         `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                          :ref:\`is_discardable\<class_RDTextureFormat_property_is_discardable\>\`         `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                          :ref:\`is_resolve_buffer\<class_RDTextureFormat_property_is_resolve_buffer\>\`   `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                            :ref:\`mipmaps\<class_RDTextureFormat_property_mipmaps\>\`                       `1`{.docutils .literal}
  :ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`                       :ref:\`samples\<class_RDTextureFormat_property_samples\>\`                       `0`{.docutils .literal}
  :ref:\`TextureType\<enum_RenderingDevice_TextureType\>\`                             :ref:\`texture_type\<class_RDTextureFormat_property_texture_type\>\`             `1`{.docutils .literal}
  \|bitfield\|\[:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`\]   :ref:\`usage_bits\<class_RDTextureFormat_property_usage_bits\>\`                 `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                            :ref:\`width\<class_RDTextureFormat_property_width\>\`                           `1`{.docutils .literal}
  ------------------------------------------------------------------------------------ -------------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- ----------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`add_shareable_format\<class_RDTextureFormat_method_add_shareable_format\>\`(format: :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`)
  \|void\|   :ref:\`remove_shareable_format\<class_RDTextureFormat_method_remove_shareable_format\>\`(format: :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`)
  ---------- ----------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **array_layers** = `1`{.docutils .literal}
:ref:\`🔗\<class_RDTextureFormat_property_array_layers\>\`

- \|void\| **set_array_layers**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_array_layers**()

The number of layers in the texture. Only relevant for 2D texture
arrays.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **depth** = `1`{.docutils .literal}
:ref:\`🔗\<class_RDTextureFormat_property_depth\>\`

- \|void\| **set_depth**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_depth**()

The texture\'s depth (in pixels). This is always `1`{.docutils .literal}
for 2D textures.

------------------------------------------------------------------------

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\` **format** =
`8`{.docutils .literal}
:ref:\`🔗\<class_RDTextureFormat_property_format\>\`

- \|void\| **set_format**(value:
  :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`)
- :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
  **get_format**()

The texture\'s pixel data format.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **height** = `1`{.docutils .literal}
:ref:\`🔗\<class_RDTextureFormat_property_height\>\`

- \|void\| **set_height**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_height**()

The texture\'s height (in pixels).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_discardable** = `false`{.docutils
.literal} :ref:\`🔗\<class_RDTextureFormat_property_is_discardable\>\`

- \|void\| **set_is_discardable**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_is_discardable**()

If a texture is discardable, its contents do not need to be preserved
between frames. This flag is only relevant when the texture is used as
target in a draw list.

This information is used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\` to figure out if a
texture\'s contents can be discarded, eliminating unnecessary writes to
memory and boosting performance.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_resolve_buffer** = `false`{.docutils
.literal}
:ref:\`🔗\<class_RDTextureFormat_property_is_resolve_buffer\>\`

- \|void\| **set_is_resolve_buffer**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_is_resolve_buffer**()

The texture will be used as the destination of a resolve operation.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **mipmaps** = `1`{.docutils .literal}
:ref:\`🔗\<class_RDTextureFormat_property_mipmaps\>\`

- \|void\| **set_mipmaps**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_mipmaps**()

The number of mipmaps available in the texture.

------------------------------------------------------------------------

:ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`
**samples** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDTextureFormat_property_samples\>\`

- \|void\| **set_samples**(value:
  :ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`)
- :ref:\`TextureSamples\<enum_RenderingDevice_TextureSamples\>\`
  **get_samples**()

The number of samples used when sampling the texture.

------------------------------------------------------------------------

:ref:\`TextureType\<enum_RenderingDevice_TextureType\>\`
**texture_type** = `1`{.docutils .literal}
:ref:\`🔗\<class_RDTextureFormat_property_texture_type\>\`

- \|void\| **set_texture_type**(value:
  :ref:\`TextureType\<enum_RenderingDevice_TextureType\>\`)
- :ref:\`TextureType\<enum_RenderingDevice_TextureType\>\`
  **get_texture_type**()

The texture type.

------------------------------------------------------------------------

\|bitfield\|\[:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`\]
**usage_bits** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDTextureFormat_property_usage_bits\>\`

- \|void\| **set_usage_bits**(value:
  \|bitfield\|\[:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`\])
- \|bitfield\|\[:ref:\`TextureUsageBits\<enum_RenderingDevice_TextureUsageBits\>\`\]
  **get_usage_bits**()

The texture\'s usage bits, which determine what can be done using the
texture.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **width** = `1`{.docutils .literal}
:ref:\`🔗\<class_RDTextureFormat_property_width\>\`

- \|void\| **set_width**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_width**()

The texture\'s width (in pixels).
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_shareable_format**(format:
:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`)
:ref:\`🔗\<class_RDTextureFormat_method_add_shareable_format\>\`

Adds `format`{.docutils .literal} as a valid format for the
corresponding :ref:\`RDTextureView\<class_RDTextureView\>\`\'s
:ref:\`RDTextureView.format_override\<class_RDTextureView_property_format_override\>\`
property. If any format is added as shareable, then the main
:ref:\`format\<class_RDTextureFormat_property_format\>\` must also be
added.

------------------------------------------------------------------------

\|void\| **remove_shareable_format**(format:
:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`)
:ref:\`🔗\<class_RDTextureFormat_method_remove_shareable_format\>\`

Removes `format`{.docutils .literal} from the list of valid formats that
the corresponding :ref:\`RDTextureView\<class_RDTextureView\>\`\'s
:ref:\`RDTextureView.format_override\<class_RDTextureView_property_format_override\>\`
property can be set to.
:::
::::::::
:::::::::
