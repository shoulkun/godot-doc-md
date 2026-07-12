:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodetexture .section}
[]{#class-visualshadernodetexture}

# VisualShaderNodeTexture

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Performs a 2D texture lookup within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Performs a lookup operation on the provided texture, with support for
multiple texture sources to choose from.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------ ------------------------------------------------------------------------------ -------------------------
  :ref:\`Source\<enum_VisualShaderNodeTexture_Source\>\`             :ref:\`source\<class_VisualShaderNodeTexture_property_source\>\`               `0`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                              :ref:\`texture\<class_VisualShaderNodeTexture_property_texture\>\`              
  :ref:\`TextureType\<enum_VisualShaderNodeTexture_TextureType\>\`   :ref:\`texture_type\<class_VisualShaderNodeTexture_property_texture_type\>\`   `0`{.docutils .literal}
  ------------------------------------------------------------------ ------------------------------------------------------------------------------ -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Source**: :ref:\`🔗\<enum_VisualShaderNodeTexture_Source\>\`

:ref:\`Source\<enum_VisualShaderNodeTexture_Source\>\`
**SOURCE_TEXTURE** = `0`{.docutils .literal}

Use the texture given as an argument for this function.

:ref:\`Source\<enum_VisualShaderNodeTexture_Source\>\` **SOURCE_SCREEN**
= `1`{.docutils .literal}

Use the current viewport\'s texture as the source.

:ref:\`Source\<enum_VisualShaderNodeTexture_Source\>\`
**SOURCE_2D_TEXTURE** = `2`{.docutils .literal}

Use the texture from this shader\'s texture built-in (e.g. a texture of
a :ref:\`Sprite2D\<class_Sprite2D\>\`).

:ref:\`Source\<enum_VisualShaderNodeTexture_Source\>\`
**SOURCE_2D_NORMAL** = `3`{.docutils .literal}

Use the texture from this shader\'s normal map built-in.

:ref:\`Source\<enum_VisualShaderNodeTexture_Source\>\` **SOURCE_DEPTH**
= `4`{.docutils .literal}

Use the depth texture captured during the depth prepass. Only available
when the depth prepass is used (i.e. in spatial shaders and in the
forward_plus or gl_compatibility renderers).

:ref:\`Source\<enum_VisualShaderNodeTexture_Source\>\` **SOURCE_PORT** =
`5`{.docutils .literal}

Use the texture provided in the input port for this function.

:ref:\`Source\<enum_VisualShaderNodeTexture_Source\>\`
**SOURCE_3D_NORMAL** = `6`{.docutils .literal}

Use the normal buffer captured during the depth prepass. Only available
when the normal-roughness buffer is available (i.e. in spatial shaders
and in the forward_plus renderer).

:ref:\`Source\<enum_VisualShaderNodeTexture_Source\>\`
**SOURCE_ROUGHNESS** = `7`{.docutils .literal}

Use the roughness buffer captured during the depth prepass. Only
available when the normal-roughness buffer is available (i.e. in spatial
shaders and in the forward_plus renderer).

:ref:\`Source\<enum_VisualShaderNodeTexture_Source\>\` **SOURCE_MAX** =
`8`{.docutils .literal}

Represents the size of the
:ref:\`Source\<enum_VisualShaderNodeTexture_Source\>\` enum.

------------------------------------------------------------------------

enum **TextureType**:
:ref:\`🔗\<enum_VisualShaderNodeTexture_TextureType\>\`

:ref:\`TextureType\<enum_VisualShaderNodeTexture_TextureType\>\`
**TYPE_DATA** = `0`{.docutils .literal}

No hints are added to the uniform declaration.

:ref:\`TextureType\<enum_VisualShaderNodeTexture_TextureType\>\`
**TYPE_COLOR** = `1`{.docutils .literal}

Adds `source_color`{.docutils .literal} as hint to the uniform
declaration for proper conversion from nonlinear sRGB encoding to linear
encoding.

:ref:\`TextureType\<enum_VisualShaderNodeTexture_TextureType\>\`
**TYPE_NORMAL_MAP** = `2`{.docutils .literal}

Adds `hint_normal`{.docutils .literal} as hint to the uniform
declaration, which internally converts the texture for proper usage as
normal map.

:ref:\`TextureType\<enum_VisualShaderNodeTexture_TextureType\>\`
**TYPE_MAX** = `3`{.docutils .literal}

Represents the size of the
:ref:\`TextureType\<enum_VisualShaderNodeTexture_TextureType\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Source\<enum_VisualShaderNodeTexture_Source\>\` **source** =
`0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeTexture_property_source\>\`

- \|void\| **set_source**(value:
  :ref:\`Source\<enum_VisualShaderNodeTexture_Source\>\`)
- :ref:\`Source\<enum_VisualShaderNodeTexture_Source\>\`
  **get_source**()

Determines the source for the lookup.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture**
:ref:\`🔗\<class_VisualShaderNodeTexture_property_texture\>\`

- \|void\| **set_texture**(value: :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**()

The source texture, if needed for the selected
:ref:\`source\<class_VisualShaderNodeTexture_property_source\>\`.

------------------------------------------------------------------------

:ref:\`TextureType\<enum_VisualShaderNodeTexture_TextureType\>\`
**texture_type** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeTexture_property_texture_type\>\`

- \|void\| **set_texture_type**(value:
  :ref:\`TextureType\<enum_VisualShaderNodeTexture_TextureType\>\`)
- :ref:\`TextureType\<enum_VisualShaderNodeTexture_TextureType\>\`
  **get_texture_type**()

Specifies the type of the texture if
:ref:\`source\<class_VisualShaderNodeTexture_property_source\>\` is set
to
:ref:\`SOURCE_TEXTURE\<class_VisualShaderNodeTexture_constant_SOURCE_TEXTURE\>\`.
:::
:::::::
::::::::
