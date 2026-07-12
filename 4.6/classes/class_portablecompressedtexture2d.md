::::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::::::: {#portablecompressedtexture2d .section}
[]{#class-portablecompressedtexture2d}

# PortableCompressedTexture2D

**Inherits:** :ref:\`Texture2D\<class_Texture2D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Provides a compressed texture for disk and/or VRAM in a way that is
portable.

::: {#description .classref-introduction-group .section}
## Description

This class allows storing compressed textures as self contained (not
imported) resources.

For 2D usage (compressed on disk, uncompressed on VRAM), the lossy and
lossless modes are recommended. For 3D usage (compressed on VRAM) it
depends on the target platform.

If you intend to only use desktop, S3TC or BPTC are recommended. For
only mobile, ETC2 is recommended.

For portable, self contained 3D textures that work on both desktop and
mobile, Basis Universal is recommended (although it has a small quality
cost and longer compression time as a tradeoff).

This resource is intended to be created from code.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ------------------------------------------------------------------------------------------------------ --------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`         :ref:\`keep_compressed_buffer\<class_PortableCompressedTexture2D_property_keep_compressed_buffer\>\`   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         resource_local_to_scene                                                                                `false`{.docutils .literal} (overrides :ref:\`Resource\<class_Resource_property_resource_local_to_scene\>\`)
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`size_override\<class_PortableCompressedTexture2D_property_size_override\>\`                     `Vector2(0, 0)`{.docutils .literal}
  ----------------------------------- ------------------------------------------------------------------------------------------------------ --------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                       :ref:\`create_from_image\<class_PortableCompressedTexture2D_method_create_from_image\>\`(image: :ref:\`Image\<class_Image\>\`, compression_mode: :ref:\`CompressionMode\<enum_PortableCompressedTexture2D_CompressionMode\>\`, normal_map: :ref:\`bool\<class_bool\>\` = false, lossy_quality: :ref:\`float\<class_float\>\` = 0.8)
  :ref:\`CompressionMode\<enum_PortableCompressedTexture2D_CompressionMode\>\`   :ref:\`get_compression_mode\<class_PortableCompressedTexture2D_method_get_compression_mode\>\`() \|const\|
  :ref:\`Format\<enum_Image_Format\>\`                                           :ref:\`get_format\<class_PortableCompressedTexture2D_method_get_format\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                    :ref:\`is_keeping_all_compressed_buffers\<class_PortableCompressedTexture2D_method_is_keeping_all_compressed_buffers\>\`() \|static\|
  \|void\|                                                                       :ref:\`set_basisu_compressor_params\<class_PortableCompressedTexture2D_method_set_basisu_compressor_params\>\`(uastc_level: :ref:\`int\<class_int\>\`, rdo_quality_loss: :ref:\`float\<class_float\>\`)
  \|void\|                                                                       :ref:\`set_keep_all_compressed_buffers\<class_PortableCompressedTexture2D_method_set_keep_all_compressed_buffers\>\`(keep: :ref:\`bool\<class_bool\>\`) \|static\|
  ------------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

:::::::::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **CompressionMode**:
:ref:\`🔗\<enum_PortableCompressedTexture2D_CompressionMode\>\`

:ref:\`CompressionMode\<enum_PortableCompressedTexture2D_CompressionMode\>\`
**COMPRESSION_MODE_LOSSLESS** = `0`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`CompressionMode\<enum_PortableCompressedTexture2D_CompressionMode\>\`
**COMPRESSION_MODE_LOSSY** = `1`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`CompressionMode\<enum_PortableCompressedTexture2D_CompressionMode\>\`
**COMPRESSION_MODE_BASIS_UNIVERSAL** = `2`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`CompressionMode\<enum_PortableCompressedTexture2D_CompressionMode\>\`
**COMPRESSION_MODE_S3TC** = `3`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`CompressionMode\<enum_PortableCompressedTexture2D_CompressionMode\>\`
**COMPRESSION_MODE_ETC2** = `4`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`CompressionMode\<enum_PortableCompressedTexture2D_CompressionMode\>\`
**COMPRESSION_MODE_BPTC** = `5`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

:ref:\`CompressionMode\<enum_PortableCompressedTexture2D_CompressionMode\>\`
**COMPRESSION_MODE_ASTC** = `6`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::
::::::::::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **keep_compressed_buffer** =
`false`{.docutils .literal}
:ref:\`🔗\<class_PortableCompressedTexture2D_property_keep_compressed_buffer\>\`

- \|void\| **set_keep_compressed_buffer**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_keeping_compressed_buffer**()

If `true`{.docutils .literal}, when running in the editor, this texture
will keep the source-compressed data in memory, allowing the data to
persist after loading. Otherwise, the source-compressed data is lost
after loading and the texture can\'t be re-saved.

**Note:** This property must be set before
:ref:\`create_from_image()\<class_PortableCompressedTexture2D_method_create_from_image\>\`
for this to work.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **size_override** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_PortableCompressedTexture2D_property_size_override\>\`

- \|void\| **set_size_override**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_size_override**()

Allows overriding the texture\'s size (for 2D only).
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **create_from_image**(image: :ref:\`Image\<class_Image\>\`,
compression_mode:
:ref:\`CompressionMode\<enum_PortableCompressedTexture2D_CompressionMode\>\`,
normal_map: :ref:\`bool\<class_bool\>\` = false, lossy_quality:
:ref:\`float\<class_float\>\` = 0.8)
:ref:\`🔗\<class_PortableCompressedTexture2D_method_create_from_image\>\`

Initializes the compressed texture from a base image. The compression
mode must be provided.

`normal_map`{.docutils .literal} is recommended to ensure optimum
quality if this image will be used as a normal map.

If lossy compression is requested, the quality setting can optionally be
provided. This maps to Lossy WebP compression quality.

------------------------------------------------------------------------

:ref:\`CompressionMode\<enum_PortableCompressedTexture2D_CompressionMode\>\`
**get_compression_mode**() \|const\|
:ref:\`🔗\<class_PortableCompressedTexture2D_method_get_compression_mode\>\`

Return the compression mode used (valid after initialized).

------------------------------------------------------------------------

:ref:\`Format\<enum_Image_Format\>\` **get_format**() \|const\|
:ref:\`🔗\<class_PortableCompressedTexture2D_method_get_format\>\`

Return the image format used (valid after initialized).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_keeping_all_compressed_buffers**()
\|static\|
:ref:\`🔗\<class_PortableCompressedTexture2D_method_is_keeping_all_compressed_buffers\>\`

Returns `true`{.docutils .literal} if the flag is overridden for all
textures of this type.

------------------------------------------------------------------------

\|void\| **set_basisu_compressor_params**(uastc_level:
:ref:\`int\<class_int\>\`, rdo_quality_loss:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PortableCompressedTexture2D_method_set_basisu_compressor_params\>\`

Sets the compressor parameters for Basis Universal compression. See also
the settings in
:ref:\`ResourceImporterTexture\<class_ResourceImporterTexture\>\`.

**Note:** This method must be called before
:ref:\`create_from_image()\<class_PortableCompressedTexture2D_method_create_from_image\>\`
for this to work.

------------------------------------------------------------------------

\|void\| **set_keep_all_compressed_buffers**(keep:
:ref:\`bool\<class_bool\>\`) \|static\|
:ref:\`🔗\<class_PortableCompressedTexture2D_method_set_keep_all_compressed_buffers\>\`

If `keep`{.docutils .literal} is `true`{.docutils .literal}, overrides
the flag globally for all textures of this type. This is used primarily
by the editor.
:::
::::::::::::::::
:::::::::::::::::
