::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::: {#placeholdercubemap .section}
[]{#class-placeholdercubemap}

# PlaceholderCubemap

**Inherits:**
:ref:\`PlaceholderTextureLayered\<class_PlaceholderTextureLayered\>\`
**\<** :ref:\`TextureLayered\<class_TextureLayered\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A :ref:\`Cubemap\<class_Cubemap\>\` without image data.

::: {#description .classref-introduction-group .section}
## Description

This class replaces a :ref:\`Cubemap\<class_Cubemap\>\` or a
:ref:\`Cubemap\<class_Cubemap\>\`-derived class in 2 conditions:

- In dedicated server mode, where the image data shouldn\'t affect game
  logic. This allows reducing the exported PCK\'s size significantly.
- When the :ref:\`Cubemap\<class_Cubemap\>\`-derived class is missing,
  for example when using a different engine version.

**Note:** This class is not intended for rendering or for use in
shaders. Operations like calculating UV are not guaranteed to work.
:::
::::
:::::
