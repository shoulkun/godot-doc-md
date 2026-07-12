::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#compressedtexture3d .section}
[]{#class-compressedtexture3d}

# CompressedTexture3D

**Inherits:** :ref:\`Texture3D\<class_Texture3D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Texture with 3 dimensions, optionally compressed.

::: {#description .classref-introduction-group .section}
## Description

**CompressedTexture3D** is the VRAM-compressed counterpart of
:ref:\`ImageTexture3D\<class_ImageTexture3D\>\`. The file extension for
**CompressedTexture3D** files is `.ctex3d`{.docutils .literal}. This
file format is internal to Godot; it is created by importing other image
formats with the import system.

**CompressedTexture3D** uses VRAM compression, which allows to reduce
memory usage on the GPU when rendering the texture. This also improves
loading times, as VRAM-compressed textures are faster to load compared
to textures using lossless compression. VRAM compression can exhibit
noticeable artifacts and is intended to be used for 3D rendering, not
2D.

See :ref:\`Texture3D\<class_Texture3D\>\` for a general description of
3D textures.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- -------------------------------------------------------------------- --------------------------
  :ref:\`String\<class_String\>\`   :ref:\`load_path\<class_CompressedTexture3D_property_load_path\>\`   `""`{.docutils .literal}
  --------------------------------- -------------------------------------------------------------------- --------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------- -----------------------------------------------------------------------------------------------
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`load\<class_CompressedTexture3D_method_load\>\`(path: :ref:\`String\<class_String\>\`)
  -------------------------------------------- -----------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **load_path** = `""`{.docutils .literal}
:ref:\`🔗\<class_CompressedTexture3D_property_load_path\>\`

- :ref:\`Error\<enum_@GlobalScope_Error\>\` **load**(path:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_load_path**()

The **CompressedTexture3D**\'s file path to a `.ctex3d`{.docutils
.literal} file.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Error\<enum_@GlobalScope_Error\>\` **load**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_CompressedTexture3D_method_load\>\`

Loads the texture from the specified `path`{.docutils .literal}.
:::
::::::::
:::::::::
