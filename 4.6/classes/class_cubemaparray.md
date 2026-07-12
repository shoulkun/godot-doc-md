::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#cubemaparray .section}
[]{#class-cubemaparray}

# CubemapArray

**Inherits:** :ref:\`ImageTextureLayered\<class_ImageTextureLayered\>\`
**\<** :ref:\`TextureLayered\<class_TextureLayered\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

An array of :ref:\`Cubemap\<class_Cubemap\>\`s, stored together and with
a single reference.

::: {#description .classref-introduction-group .section}
## Description

**CubemapArray**s are made of an array of
:ref:\`Cubemap\<class_Cubemap\>\`s. Like
:ref:\`Cubemap\<class_Cubemap\>\`s, they are made of multiple textures,
the amount of which must be divisible by 6 (one for each face of the
cube).

The primary benefit of **CubemapArray**s is that they can be accessed in
shader code using a single texture reference. In other words, you can
pass multiple :ref:\`Cubemap\<class_Cubemap\>\`s into a shader using a
single **CubemapArray**. :ref:\`Cubemap\<class_Cubemap\>\`s are
allocated in adjacent cache regions on the GPU, which makes
**CubemapArray**s the most efficient way to store multiple
:ref:\`Cubemap\<class_Cubemap\>\`s.

Godot uses **CubemapArray**s internally for many effects, including the
:ref:\`Sky\<class_Sky\>\` if you set
:ref:\`ProjectSettings.rendering/reflections/sky_reflections/texture_array_reflections\<class_ProjectSettings_property_rendering/reflections/sky_reflections/texture_array_reflections\>\`
to `true`{.docutils .literal}.

To create such a texture file yourself, reimport your image files using
the Godot Editor import presets. To create a CubemapArray from code, use
:ref:\`ImageTextureLayered.create_from_images()\<class_ImageTextureLayered_method_create_from_images\>\`
on an instance of the CubemapArray class.

The expected image order is X+, X-, Y+, Y-, Z+, Z- (in Godot\'s
coordinate system, so Y+ is \"up\" and Z- is \"forward\"). You can use
one of the following templates as a base:

- [2×3 cubemap template (default layout
  option)](https://raw.githubusercontent.com/godotengine/godot-docs/master/tutorials/assets_pipeline/img/cubemap_template_2x3.webp){.reference
  .external}
- [3×2 cubemap
  template](https://raw.githubusercontent.com/godotengine/godot-docs/master/tutorials/assets_pipeline/img/cubemap_template_3x2.webp){.reference
  .external}
- [1×6 cubemap
  template](https://raw.githubusercontent.com/godotengine/godot-docs/master/tutorials/assets_pipeline/img/cubemap_template_1x6.webp){.reference
  .external}
- [6×1 cubemap
  template](https://raw.githubusercontent.com/godotengine/godot-docs/master/tutorials/assets_pipeline/img/cubemap_template_6x1.webp){.reference
  .external}

Multiple layers are stacked on top of each other when using the default
vertical import option (with the first layer at the top). Alternatively,
you can choose a horizontal layout in the import options (with the first
layer at the left).

**Note:** **CubemapArray** is not supported in the Compatibility
renderer due to graphics API limitations.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------- -----------------------------------------------------------------------------------------
  :ref:\`Resource\<class_Resource\>\`   :ref:\`create_placeholder\<class_CubemapArray_method_create_placeholder\>\`() \|const\|
  ------------------------------------- -----------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Resource\<class_Resource\>\` **create_placeholder**() \|const\|
:ref:\`🔗\<class_CubemapArray_method_create_placeholder\>\`

Creates a placeholder version of this resource
(:ref:\`PlaceholderCubemapArray\<class_PlaceholderCubemapArray\>\`).
:::
::::::
:::::::
