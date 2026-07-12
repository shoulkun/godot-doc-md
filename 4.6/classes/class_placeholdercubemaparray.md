::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::: {#placeholdercubemaparray .section}
[]{#class-placeholdercubemaparray}

# PlaceholderCubemapArray

**Inherits:**
:ref:\`PlaceholderTextureLayered\<class_PlaceholderTextureLayered\>\`
**\<** :ref:\`TextureLayered\<class_TextureLayered\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A :ref:\`CubemapArray\<class_CubemapArray\>\` without image data.

::: {#description .classref-introduction-group .section}
## Description

This class replaces a :ref:\`CubemapArray\<class_CubemapArray\>\` or a
:ref:\`CubemapArray\<class_CubemapArray\>\`-derived class in 2
conditions:

- In dedicated server mode, where the image data shouldn\'t affect game
  logic. This allows reducing the exported PCK\'s size significantly.
- When the :ref:\`CubemapArray\<class_CubemapArray\>\`-derived class is
  missing, for example when using a different engine version.

**Note:** This class is not intended for rendering or for use in
shaders. Operations like calculating UV are not guaranteed to work.
:::
::::
:::::
