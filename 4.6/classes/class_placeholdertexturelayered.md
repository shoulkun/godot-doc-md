::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#placeholdertexturelayered .section}
[]{#class-placeholdertexturelayered}

# PlaceholderTextureLayered

**Inherits:** :ref:\`TextureLayered\<class_TextureLayered\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`PlaceholderCubemap\<class_PlaceholderCubemap\>\`,
:ref:\`PlaceholderCubemapArray\<class_PlaceholderCubemapArray\>\`,
:ref:\`PlaceholderTexture2DArray\<class_PlaceholderTexture2DArray\>\`

Placeholder class for a 2-dimensional texture array.

::: {#description .classref-introduction-group .section}
## Description

This class is used when loading a project that uses a
:ref:\`TextureLayered\<class_TextureLayered\>\` subclass in 2
conditions:

- When running the project exported in dedicated server mode, only the
  texture\'s dimensions are kept (as they may be relied upon for
  gameplay purposes or positioning of other elements). This allows
  reducing the exported PCK\'s size significantly.
- When this subclass is missing due to using a different engine version
  or build (e.g. modules disabled).

**Note:** This is not intended to be used as an actual texture for
rendering. It is not guaranteed to work like one in shaders or materials
(for example when calculating UV).
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- -------------------------------------------------------------------- --------------------------------------
  :ref:\`int\<class_int\>\`             :ref:\`layers\<class_PlaceholderTextureLayered_property_layers\>\`   `1`{.docutils .literal}
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`size\<class_PlaceholderTextureLayered_property_size\>\`       `Vector2i(1, 1)`{.docutils .literal}
  ------------------------------------- -------------------------------------------------------------------- --------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **layers** = `1`{.docutils .literal}
:ref:\`🔗\<class_PlaceholderTextureLayered_property_layers\>\`

- \|void\| **set_layers**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_layers**()

The number of layers in the texture array.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **size** =
`Vector2i(1, 1)`{.docutils .literal}
:ref:\`🔗\<class_PlaceholderTextureLayered_property_size\>\`

- \|void\| **set_size**(value: :ref:\`Vector2i\<class_Vector2i\>\`)
- :ref:\`Vector2i\<class_Vector2i\>\` **get_size**()

The size of each texture layer (in pixels).
:::
::::::
:::::::
