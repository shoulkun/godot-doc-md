::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#imagetexture3d .section}
[]{#class-imagetexture3d}

# ImageTexture3D

**Inherits:** :ref:\`Texture3D\<class_Texture3D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Texture with 3 dimensions.

::: {#description .classref-introduction-group .section}
## Description

**ImageTexture3D** is a 3-dimensional
:ref:\`ImageTexture\<class_ImageTexture\>\` that has a width, height,
and depth. See also
:ref:\`ImageTextureLayered\<class_ImageTextureLayered\>\`.

3D textures are typically used to store density maps for
:ref:\`FogMaterial\<class_FogMaterial\>\`, color correction LUTs for
:ref:\`Environment\<class_Environment\>\`, vector fields for
:ref:\`GPUParticlesAttractorVectorField3D\<class_GPUParticlesAttractorVectorField3D\>\`
and collision maps for
:ref:\`GPUParticlesCollisionSDF3D\<class_GPUParticlesCollisionSDF3D\>\`.
3D textures can also be used in custom shaders.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`create\<class_ImageTexture3D_method_create\>\`(format: :ref:\`Format\<enum_Image_Format\>\`, width: :ref:\`int\<class_int\>\`, height: :ref:\`int\<class_int\>\`, depth: :ref:\`int\<class_int\>\`, use_mipmaps: :ref:\`bool\<class_bool\>\`, data: :ref:\`Array\<class_Array\>\`\[:ref:\`Image\<class_Image\>\`\])
  \|void\|                                     :ref:\`update\<class_ImageTexture3D_method_update\>\`(data: :ref:\`Array\<class_Array\>\`\[:ref:\`Image\<class_Image\>\`\])
  -------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Error\<enum_@GlobalScope_Error\>\` **create**(format:
:ref:\`Format\<enum_Image_Format\>\`, width: :ref:\`int\<class_int\>\`,
height: :ref:\`int\<class_int\>\`, depth: :ref:\`int\<class_int\>\`,
use_mipmaps: :ref:\`bool\<class_bool\>\`, data:
:ref:\`Array\<class_Array\>\`\[:ref:\`Image\<class_Image\>\`\])
:ref:\`🔗\<class_ImageTexture3D_method_create\>\`

Creates the **ImageTexture3D** with specified `format`{.docutils
.literal}, `width`{.docutils .literal}, `height`{.docutils .literal},
and `depth`{.docutils .literal}. If `use_mipmaps`{.docutils .literal} is
`true`{.docutils .literal}, generates mipmaps for the
**ImageTexture3D**.

------------------------------------------------------------------------

\|void\| **update**(data:
:ref:\`Array\<class_Array\>\`\[:ref:\`Image\<class_Image\>\`\])
:ref:\`🔗\<class_ImageTexture3D_method_update\>\`

Replaces the texture\'s existing data with the layers specified in
`data`{.docutils .literal}. The size of `data`{.docutils .literal} must
match the parameters that were used for
:ref:\`create()\<class_ImageTexture3D_method_create\>\`. In other words,
the texture cannot be resized or have its format changed by calling
:ref:\`update()\<class_ImageTexture3D_method_update\>\`.
:::
::::::
:::::::
