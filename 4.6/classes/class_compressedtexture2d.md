::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#compressedtexture2d .section}
[]{#class-compressedtexture2d}

# CompressedTexture2D

**Inherits:** :ref:\`Texture2D\<class_Texture2D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Texture with 2 dimensions, optionally compressed.

::: {#description .classref-introduction-group .section}
## Description

A texture that is loaded from a `.ctex`{.docutils .literal} file. This
file format is internal to Godot; it is created by importing other image
formats with the import system. **CompressedTexture2D** can use one of 4
compression methods (including a lack of any compression):

- Lossless (WebP or PNG, uncompressed on the GPU)
- Lossy (WebP, uncompressed on the GPU)
- VRAM Compressed (compressed on the GPU)
- VRAM Uncompressed (uncompressed on the GPU)
- Basis Universal (compressed on the GPU. Lower file sizes than VRAM
  Compressed, but slower to compress and lower quality than VRAM
  Compressed)

Only **VRAM Compressed** actually reduces the memory usage on the GPU.
The **Lossless** and **Lossy** compression methods will reduce the
required storage on disk, but they will not reduce memory usage on the
GPU as the texture is sent to the GPU uncompressed.

Using **VRAM Compressed** also improves loading times, as
VRAM-compressed textures are faster to load compared to textures using
lossless or lossy compression. VRAM compression can exhibit noticeable
artifacts and is intended to be used for 3D rendering, not 2D.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- -------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------
  :ref:\`String\<class_String\>\`   :ref:\`load_path\<class_CompressedTexture2D_property_load_path\>\`   `""`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`       resource_local_to_scene                                              `false`{.docutils .literal} (overrides :ref:\`Resource\<class_Resource_property_resource_local_to_scene\>\`)
  --------------------------------- -------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------- -----------------------------------------------------------------------------------------------
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`load\<class_CompressedTexture2D_method_load\>\`(path: :ref:\`String\<class_String\>\`)
  -------------------------------------------- -----------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **load_path** = `""`{.docutils .literal}
:ref:\`🔗\<class_CompressedTexture2D_property_load_path\>\`

- :ref:\`Error\<enum_@GlobalScope_Error\>\` **load**(path:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_load_path**()

The **CompressedTexture2D**\'s file path to a `.ctex`{.docutils
.literal} file.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Error\<enum_@GlobalScope_Error\>\` **load**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_CompressedTexture2D_method_load\>\`

Loads the texture from the specified `path`{.docutils .literal}.
:::
::::::::
:::::::::
