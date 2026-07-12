github_url
:   hide

# VisualShaderNodeTexture {#class_VisualShaderNodeTexture}

**Inherits:** [VisualShaderNode](#class_VisualShaderNode) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Performs a 2D texture lookup within the visual shader graph.

## Description

Performs a lookup operation on the provided texture, with support for multiple texture sources to choose from.

## Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_VisualShaderNodeTexture_Source}
:::

enum **Source**: [🔗](#enum_VisualShaderNodeTexture_Source)

::: {#class_VisualShaderNodeTexture_constant_SOURCE_TEXTURE}
:::

[Source](#enum_VisualShaderNodeTexture_Source) **SOURCE_TEXTURE** = `0`

Use the texture given as an argument for this function.

::: {#class_VisualShaderNodeTexture_constant_SOURCE_SCREEN}
:::

[Source](#enum_VisualShaderNodeTexture_Source) **SOURCE_SCREEN** = `1`

Use the current viewport\'s texture as the source.

::: {#class_VisualShaderNodeTexture_constant_SOURCE_2D_TEXTURE}
:::

[Source](#enum_VisualShaderNodeTexture_Source) **SOURCE_2D_TEXTURE** = `2`

Use the texture from this shader\'s texture built-in (e.g. a texture of a [Sprite2D](#class_Sprite2D)).

::: {#class_VisualShaderNodeTexture_constant_SOURCE_2D_NORMAL}
:::

[Source](#enum_VisualShaderNodeTexture_Source) **SOURCE_2D_NORMAL** = `3`

Use the texture from this shader\'s normal map built-in.

::: {#class_VisualShaderNodeTexture_constant_SOURCE_DEPTH}
:::

[Source](#enum_VisualShaderNodeTexture_Source) **SOURCE_DEPTH** = `4`

Use the depth texture captured during the depth prepass. Only available when the depth prepass is used (i.e. in spatial shaders and in the forward_plus or gl_compatibility renderers).

::: {#class_VisualShaderNodeTexture_constant_SOURCE_PORT}
:::

[Source](#enum_VisualShaderNodeTexture_Source) **SOURCE_PORT** = `5`

Use the texture provided in the input port for this function.

::: {#class_VisualShaderNodeTexture_constant_SOURCE_3D_NORMAL}
:::

[Source](#enum_VisualShaderNodeTexture_Source) **SOURCE_3D_NORMAL** = `6`

Use the normal buffer captured during the depth prepass. Only available when the normal-roughness buffer is available (i.e. in spatial shaders and in the forward_plus renderer).

::: {#class_VisualShaderNodeTexture_constant_SOURCE_ROUGHNESS}
:::

[Source](#enum_VisualShaderNodeTexture_Source) **SOURCE_ROUGHNESS** = `7`

Use the roughness buffer captured during the depth prepass. Only available when the normal-roughness buffer is available (i.e. in spatial shaders and in the forward_plus renderer).

::: {#class_VisualShaderNodeTexture_constant_SOURCE_MAX}
:::

[Source](#enum_VisualShaderNodeTexture_Source) **SOURCE_MAX** = `8`

Represents the size of the [Source](#enum_VisualShaderNodeTexture_Source) enum.

------------------------------------------------------------------------

::: {#enum_VisualShaderNodeTexture_TextureType}
:::

enum **TextureType**: [🔗](#enum_VisualShaderNodeTexture_TextureType)

::: {#class_VisualShaderNodeTexture_constant_TYPE_DATA}
:::

[TextureType](#enum_VisualShaderNodeTexture_TextureType) **TYPE_DATA** = `0`

No hints are added to the uniform declaration.

::: {#class_VisualShaderNodeTexture_constant_TYPE_COLOR}
:::

[TextureType](#enum_VisualShaderNodeTexture_TextureType) **TYPE_COLOR** = `1`

Adds `source_color` as hint to the uniform declaration for proper conversion from nonlinear sRGB encoding to linear encoding.

::: {#class_VisualShaderNodeTexture_constant_TYPE_NORMAL_MAP}
:::

[TextureType](#enum_VisualShaderNodeTexture_TextureType) **TYPE_NORMAL_MAP** = `2`

Adds `hint_normal` as hint to the uniform declaration, which internally converts the texture for proper usage as normal map.

::: {#class_VisualShaderNodeTexture_constant_TYPE_MAX}
:::

[TextureType](#enum_VisualShaderNodeTexture_TextureType) **TYPE_MAX** = `3`

Represents the size of the [TextureType](#enum_VisualShaderNodeTexture_TextureType) enum.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_VisualShaderNodeTexture_property_source}
:::

[Source](#enum_VisualShaderNodeTexture_Source) **source** = `0` [🔗](#class_VisualShaderNodeTexture_property_source)

- void (No return value.) **set_source**(value: [Source](#enum_VisualShaderNodeTexture_Source))
- [Source](#enum_VisualShaderNodeTexture_Source) **get_source**()

Determines the source for the lookup.

------------------------------------------------------------------------

::: {#class_VisualShaderNodeTexture_property_texture}
:::

[Texture2D](#class_Texture2D) **texture** [🔗](#class_VisualShaderNodeTexture_property_texture)

- void (No return value.) **set_texture**(value: [Texture2D](#class_Texture2D))
- [Texture2D](#class_Texture2D) **get_texture**()

The source texture, if needed for the selected [source](#class_VisualShaderNodeTexture_property_source).

------------------------------------------------------------------------

::: {#class_VisualShaderNodeTexture_property_texture_type}
:::

[TextureType](#enum_VisualShaderNodeTexture_TextureType) **texture_type** = `0` [🔗](#class_VisualShaderNodeTexture_property_texture_type)

- void (No return value.) **set_texture_type**(value: [TextureType](#enum_VisualShaderNodeTexture_TextureType))
- [TextureType](#enum_VisualShaderNodeTexture_TextureType) **get_texture_type**()

Specifies the type of the texture if [source](#class_VisualShaderNodeTexture_property_source) is set to [SOURCE_TEXTURE](#class_VisualShaderNodeTexture_constant_SOURCE_TEXTURE).
