::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::: {#placeholdertexture2darray .section}
[]{#class-placeholdertexture2darray}

# PlaceholderTexture2DArray

**Inherits:**
:ref:\`PlaceholderTextureLayered\<class_PlaceholderTextureLayered\>\`
**\<** :ref:\`TextureLayered\<class_TextureLayered\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Placeholder class for a 2-dimensional texture array.

::: {#description .classref-introduction-group .section}
## Description

This class is used when loading a project that uses a
:ref:\`Texture2D\<class_Texture2D\>\` subclass in 2 conditions:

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
::::
:::::
