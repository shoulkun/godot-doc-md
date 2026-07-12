::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#compressedtexturelayered .section}
[]{#class-compressedtexturelayered}

# CompressedTextureLayered

**Inherits:** :ref:\`TextureLayered\<class_TextureLayered\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`CompressedCubemap\<class_CompressedCubemap\>\`,
:ref:\`CompressedCubemapArray\<class_CompressedCubemapArray\>\`,
:ref:\`CompressedTexture2DArray\<class_CompressedTexture2DArray\>\`

Base class for texture arrays that can optionally be compressed.

::: {#description .classref-introduction-group .section}
## Description

Base class for
:ref:\`CompressedTexture2DArray\<class_CompressedTexture2DArray\>\` and
:ref:\`CompressedTexture3D\<class_CompressedTexture3D\>\`. Cannot be
used directly, but contains all the functions necessary for accessing
the derived resource types. See also
:ref:\`TextureLayered\<class_TextureLayered\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- ------------------------------------------------------------------------- --------------------------
  :ref:\`String\<class_String\>\`   :ref:\`load_path\<class_CompressedTextureLayered_property_load_path\>\`   `""`{.docutils .literal}
  --------------------------------- ------------------------------------------------------------------------- --------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------- ----------------------------------------------------------------------------------------------------
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`load\<class_CompressedTextureLayered_method_load\>\`(path: :ref:\`String\<class_String\>\`)
  -------------------------------------------- ----------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **load_path** = `""`{.docutils .literal}
:ref:\`🔗\<class_CompressedTextureLayered_property_load_path\>\`

- :ref:\`Error\<enum_@GlobalScope_Error\>\` **load**(path:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_load_path**()

The path the texture should be loaded from.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Error\<enum_@GlobalScope_Error\>\` **load**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_CompressedTextureLayered_method_load\>\`

Loads the texture at `path`{.docutils .literal}.
:::
::::::::
:::::::::
