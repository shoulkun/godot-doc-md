::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#rdtextureview .section}
[]{#class-rdtextureview}

# RDTextureView

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Texture view (used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`).

::: {#description .classref-introduction-group .section}
## Description

This object is used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------- -------------------------------------------------------------------------- ---------------------------
  :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`           :ref:\`format_override\<class_RDTextureView_property_format_override\>\`   `232`{.docutils .literal}
  :ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`   :ref:\`swizzle_a\<class_RDTextureView_property_swizzle_a\>\`               `6`{.docutils .literal}
  :ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`   :ref:\`swizzle_b\<class_RDTextureView_property_swizzle_b\>\`               `5`{.docutils .literal}
  :ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`   :ref:\`swizzle_g\<class_RDTextureView_property_swizzle_g\>\`               `4`{.docutils .literal}
  :ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`   :ref:\`swizzle_r\<class_RDTextureView_property_swizzle_r\>\`               `3`{.docutils .literal}
  ---------------------------------------------------------------- -------------------------------------------------------------------------- ---------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
**format_override** = `232`{.docutils .literal}
:ref:\`🔗\<class_RDTextureView_property_format_override\>\`

- \|void\| **set_format_override**(value:
  :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`)
- :ref:\`DataFormat\<enum_RenderingDevice_DataFormat\>\`
  **get_format_override**()

Optional override for the data format to return sampled values in. The
corresponding :ref:\`RDTextureFormat\<class_RDTextureFormat\>\` must
have had this added as a shareable format. The default value of
:ref:\`RenderingDevice.DATA_FORMAT_MAX\<class_RenderingDevice_constant_DATA_FORMAT_MAX\>\`
does not override the format.

------------------------------------------------------------------------

:ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`
**swizzle_a** = `6`{.docutils .literal}
:ref:\`🔗\<class_RDTextureView_property_swizzle_a\>\`

- \|void\| **set_swizzle_a**(value:
  :ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`)
- :ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`
  **get_swizzle_a**()

The channel to sample when sampling the alpha channel.

------------------------------------------------------------------------

:ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`
**swizzle_b** = `5`{.docutils .literal}
:ref:\`🔗\<class_RDTextureView_property_swizzle_b\>\`

- \|void\| **set_swizzle_b**(value:
  :ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`)
- :ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`
  **get_swizzle_b**()

The channel to sample when sampling the blue color channel.

------------------------------------------------------------------------

:ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`
**swizzle_g** = `4`{.docutils .literal}
:ref:\`🔗\<class_RDTextureView_property_swizzle_g\>\`

- \|void\| **set_swizzle_g**(value:
  :ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`)
- :ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`
  **get_swizzle_g**()

The channel to sample when sampling the green color channel.

------------------------------------------------------------------------

:ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`
**swizzle_r** = `3`{.docutils .literal}
:ref:\`🔗\<class_RDTextureView_property_swizzle_r\>\`

- \|void\| **set_swizzle_r**(value:
  :ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`)
- :ref:\`TextureSwizzle\<enum_RenderingDevice_TextureSwizzle\>\`
  **get_swizzle_r**()

The channel to sample when sampling the red color channel.
:::
::::::
:::::::
