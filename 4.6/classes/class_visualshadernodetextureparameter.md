:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodetextureparameter .section}
[]{#class-visualshadernodetextureparameter}

# VisualShaderNodeTextureParameter

**Inherits:**
:ref:\`VisualShaderNodeParameter\<class_VisualShaderNodeParameter\>\`
**\<** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`VisualShaderNodeCubemapParameter\<class_VisualShaderNodeCubemapParameter\>\`,
:ref:\`VisualShaderNodeTexture2DArrayParameter\<class_VisualShaderNodeTexture2DArrayParameter\>\`,
:ref:\`VisualShaderNodeTexture2DParameter\<class_VisualShaderNodeTexture2DParameter\>\`,
:ref:\`VisualShaderNodeTexture3DParameter\<class_VisualShaderNodeTexture3DParameter\>\`,
:ref:\`VisualShaderNodeTextureParameterTriplanar\<class_VisualShaderNodeTextureParameterTriplanar\>\`

Performs a uniform texture lookup within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Performs a lookup operation on the texture provided as a uniform for the
shader.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------- -------------------------
  :ref:\`ColorDefault\<enum_VisualShaderNodeTextureParameter_ColorDefault\>\`     :ref:\`color_default\<class_VisualShaderNodeTextureParameter_property_color_default\>\`     `0`{.docutils .literal}
  :ref:\`TextureFilter\<enum_VisualShaderNodeTextureParameter_TextureFilter\>\`   :ref:\`texture_filter\<class_VisualShaderNodeTextureParameter_property_texture_filter\>\`   `0`{.docutils .literal}
  :ref:\`TextureRepeat\<enum_VisualShaderNodeTextureParameter_TextureRepeat\>\`   :ref:\`texture_repeat\<class_VisualShaderNodeTextureParameter_property_texture_repeat\>\`   `0`{.docutils .literal}
  :ref:\`TextureSource\<enum_VisualShaderNodeTextureParameter_TextureSource\>\`   :ref:\`texture_source\<class_VisualShaderNodeTextureParameter_property_texture_source\>\`   `0`{.docutils .literal}
  :ref:\`TextureType\<enum_VisualShaderNodeTextureParameter_TextureType\>\`       :ref:\`texture_type\<class_VisualShaderNodeTextureParameter_property_texture_type\>\`       `0`{.docutils .literal}
  ------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **TextureType**:
:ref:\`🔗\<enum_VisualShaderNodeTextureParameter_TextureType\>\`

:ref:\`TextureType\<enum_VisualShaderNodeTextureParameter_TextureType\>\`
**TYPE_DATA** = `0`{.docutils .literal}

No hints are added to the uniform declaration.

:ref:\`TextureType\<enum_VisualShaderNodeTextureParameter_TextureType\>\`
**TYPE_COLOR** = `1`{.docutils .literal}

Adds `source_color`{.docutils .literal} as hint to the uniform
declaration for proper conversion from nonlinear sRGB encoding to linear
encoding.

:ref:\`TextureType\<enum_VisualShaderNodeTextureParameter_TextureType\>\`
**TYPE_NORMAL_MAP** = `2`{.docutils .literal}

Adds `hint_normal`{.docutils .literal} as hint to the uniform
declaration, which internally converts the texture for proper usage as
normal map.

:ref:\`TextureType\<enum_VisualShaderNodeTextureParameter_TextureType\>\`
**TYPE_ANISOTROPY** = `3`{.docutils .literal}

Adds `hint_anisotropy`{.docutils .literal} as hint to the uniform
declaration to use for a flowmap.

:ref:\`TextureType\<enum_VisualShaderNodeTextureParameter_TextureType\>\`
**TYPE_MAX** = `4`{.docutils .literal}

Represents the size of the
:ref:\`TextureType\<enum_VisualShaderNodeTextureParameter_TextureType\>\`
enum.

------------------------------------------------------------------------

enum **ColorDefault**:
:ref:\`🔗\<enum_VisualShaderNodeTextureParameter_ColorDefault\>\`

:ref:\`ColorDefault\<enum_VisualShaderNodeTextureParameter_ColorDefault\>\`
**COLOR_DEFAULT_WHITE** = `0`{.docutils .literal}

Defaults to fully opaque white color.

:ref:\`ColorDefault\<enum_VisualShaderNodeTextureParameter_ColorDefault\>\`
**COLOR_DEFAULT_BLACK** = `1`{.docutils .literal}

Defaults to fully opaque black color.

:ref:\`ColorDefault\<enum_VisualShaderNodeTextureParameter_ColorDefault\>\`
**COLOR_DEFAULT_TRANSPARENT** = `2`{.docutils .literal}

Defaults to fully transparent black color.

:ref:\`ColorDefault\<enum_VisualShaderNodeTextureParameter_ColorDefault\>\`
**COLOR_DEFAULT_MAX** = `3`{.docutils .literal}

Represents the size of the
:ref:\`ColorDefault\<enum_VisualShaderNodeTextureParameter_ColorDefault\>\`
enum.

------------------------------------------------------------------------

enum **TextureFilter**:
:ref:\`🔗\<enum_VisualShaderNodeTextureParameter_TextureFilter\>\`

:ref:\`TextureFilter\<enum_VisualShaderNodeTextureParameter_TextureFilter\>\`
**FILTER_DEFAULT** = `0`{.docutils .literal}

Sample the texture using the filter determined by the node this shader
is attached to.

:ref:\`TextureFilter\<enum_VisualShaderNodeTextureParameter_TextureFilter\>\`
**FILTER_NEAREST** = `1`{.docutils .literal}

The texture filter reads from the nearest pixel only. This makes the
texture look pixelated from up close, and grainy from a distance (due to
mipmaps not being sampled).

:ref:\`TextureFilter\<enum_VisualShaderNodeTextureParameter_TextureFilter\>\`
**FILTER_LINEAR** = `2`{.docutils .literal}

The texture filter blends between the nearest 4 pixels. This makes the
texture look smooth from up close, and grainy from a distance (due to
mipmaps not being sampled).

:ref:\`TextureFilter\<enum_VisualShaderNodeTextureParameter_TextureFilter\>\`
**FILTER_NEAREST_MIPMAP** = `3`{.docutils .literal}

The texture filter reads from the nearest pixel and blends between the
nearest 2 mipmaps (or uses the nearest mipmap if
:ref:\`ProjectSettings.rendering/textures/default_filters/use_nearest_mipmap_filter\<class_ProjectSettings_property_rendering/textures/default_filters/use_nearest_mipmap_filter\>\`
is `true`{.docutils .literal}). This makes the texture look pixelated
from up close, and smooth from a distance.

Use this for non-pixel art textures that may be viewed at a low scale
(e.g. due to :ref:\`Camera2D\<class_Camera2D\>\` zoom or sprite
scaling), as mipmaps are important to smooth out pixels that are smaller
than on-screen pixels.

:ref:\`TextureFilter\<enum_VisualShaderNodeTextureParameter_TextureFilter\>\`
**FILTER_LINEAR_MIPMAP** = `4`{.docutils .literal}

The texture filter blends between the nearest 4 pixels and between the
nearest 2 mipmaps (or uses the nearest mipmap if
:ref:\`ProjectSettings.rendering/textures/default_filters/use_nearest_mipmap_filter\<class_ProjectSettings_property_rendering/textures/default_filters/use_nearest_mipmap_filter\>\`
is `true`{.docutils .literal}). This makes the texture look smooth from
up close, and smooth from a distance.

Use this for non-pixel art textures that may be viewed at a low scale
(e.g. due to :ref:\`Camera2D\<class_Camera2D\>\` zoom or sprite
scaling), as mipmaps are important to smooth out pixels that are smaller
than on-screen pixels.

:ref:\`TextureFilter\<enum_VisualShaderNodeTextureParameter_TextureFilter\>\`
**FILTER_NEAREST_MIPMAP_ANISOTROPIC** = `5`{.docutils .literal}

The texture filter reads from the nearest pixel and blends between 2
mipmaps (or uses the nearest mipmap if
:ref:\`ProjectSettings.rendering/textures/default_filters/use_nearest_mipmap_filter\<class_ProjectSettings_property_rendering/textures/default_filters/use_nearest_mipmap_filter\>\`
is `true`{.docutils .literal}) based on the angle between the surface
and the camera view. This makes the texture look pixelated from up
close, and smooth from a distance. Anisotropic filtering improves
texture quality on surfaces that are almost in line with the camera, but
is slightly slower. The anisotropic filtering level can be changed by
adjusting
:ref:\`ProjectSettings.rendering/textures/default_filters/anisotropic_filtering_level\<class_ProjectSettings_property_rendering/textures/default_filters/anisotropic_filtering_level\>\`.

**Note:** This texture filter is rarely useful in 2D projects.
:ref:\`FILTER_NEAREST_MIPMAP\<class_VisualShaderNodeTextureParameter_constant_FILTER_NEAREST_MIPMAP\>\`
is usually more appropriate in this case.

:ref:\`TextureFilter\<enum_VisualShaderNodeTextureParameter_TextureFilter\>\`
**FILTER_LINEAR_MIPMAP_ANISOTROPIC** = `6`{.docutils .literal}

The texture filter blends between the nearest 4 pixels and blends
between 2 mipmaps (or uses the nearest mipmap if
:ref:\`ProjectSettings.rendering/textures/default_filters/use_nearest_mipmap_filter\<class_ProjectSettings_property_rendering/textures/default_filters/use_nearest_mipmap_filter\>\`
is `true`{.docutils .literal}) based on the angle between the surface
and the camera view. This makes the texture look smooth from up close,
and smooth from a distance. Anisotropic filtering improves texture
quality on surfaces that are almost in line with the camera, but is
slightly slower. The anisotropic filtering level can be changed by
adjusting
:ref:\`ProjectSettings.rendering/textures/default_filters/anisotropic_filtering_level\<class_ProjectSettings_property_rendering/textures/default_filters/anisotropic_filtering_level\>\`.

**Note:** This texture filter is rarely useful in 2D projects.
:ref:\`FILTER_LINEAR_MIPMAP\<class_VisualShaderNodeTextureParameter_constant_FILTER_LINEAR_MIPMAP\>\`
is usually more appropriate in this case.

:ref:\`TextureFilter\<enum_VisualShaderNodeTextureParameter_TextureFilter\>\`
**FILTER_MAX** = `7`{.docutils .literal}

Represents the size of the
:ref:\`TextureFilter\<enum_VisualShaderNodeTextureParameter_TextureFilter\>\`
enum.

------------------------------------------------------------------------

enum **TextureRepeat**:
:ref:\`🔗\<enum_VisualShaderNodeTextureParameter_TextureRepeat\>\`

:ref:\`TextureRepeat\<enum_VisualShaderNodeTextureParameter_TextureRepeat\>\`
**REPEAT_DEFAULT** = `0`{.docutils .literal}

Sample the texture using the repeat mode determined by the node this
shader is attached to.

:ref:\`TextureRepeat\<enum_VisualShaderNodeTextureParameter_TextureRepeat\>\`
**REPEAT_ENABLED** = `1`{.docutils .literal}

Texture will repeat normally.

:ref:\`TextureRepeat\<enum_VisualShaderNodeTextureParameter_TextureRepeat\>\`
**REPEAT_DISABLED** = `2`{.docutils .literal}

Texture will not repeat.

:ref:\`TextureRepeat\<enum_VisualShaderNodeTextureParameter_TextureRepeat\>\`
**REPEAT_MAX** = `3`{.docutils .literal}

Represents the size of the
:ref:\`TextureRepeat\<enum_VisualShaderNodeTextureParameter_TextureRepeat\>\`
enum.

------------------------------------------------------------------------

enum **TextureSource**:
:ref:\`🔗\<enum_VisualShaderNodeTextureParameter_TextureSource\>\`

:ref:\`TextureSource\<enum_VisualShaderNodeTextureParameter_TextureSource\>\`
**SOURCE_NONE** = `0`{.docutils .literal}

The texture source is not specified in the shader.

:ref:\`TextureSource\<enum_VisualShaderNodeTextureParameter_TextureSource\>\`
**SOURCE_SCREEN** = `1`{.docutils .literal}

The texture source is the screen texture which captures all opaque
objects drawn this frame.

:ref:\`TextureSource\<enum_VisualShaderNodeTextureParameter_TextureSource\>\`
**SOURCE_DEPTH** = `2`{.docutils .literal}

The texture source is the depth texture from the depth prepass.

:ref:\`TextureSource\<enum_VisualShaderNodeTextureParameter_TextureSource\>\`
**SOURCE_NORMAL_ROUGHNESS** = `3`{.docutils .literal}

The texture source is the normal-roughness buffer from the depth
prepass.

:ref:\`TextureSource\<enum_VisualShaderNodeTextureParameter_TextureSource\>\`
**SOURCE_MAX** = `4`{.docutils .literal}

Represents the size of the
:ref:\`TextureSource\<enum_VisualShaderNodeTextureParameter_TextureSource\>\`
enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`ColorDefault\<enum_VisualShaderNodeTextureParameter_ColorDefault\>\`
**color_default** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeTextureParameter_property_color_default\>\`

- \|void\| **set_color_default**(value:
  :ref:\`ColorDefault\<enum_VisualShaderNodeTextureParameter_ColorDefault\>\`)
- :ref:\`ColorDefault\<enum_VisualShaderNodeTextureParameter_ColorDefault\>\`
  **get_color_default**()

Sets the default color if no texture is assigned to the uniform.

------------------------------------------------------------------------

:ref:\`TextureFilter\<enum_VisualShaderNodeTextureParameter_TextureFilter\>\`
**texture_filter** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeTextureParameter_property_texture_filter\>\`

- \|void\| **set_texture_filter**(value:
  :ref:\`TextureFilter\<enum_VisualShaderNodeTextureParameter_TextureFilter\>\`)
- :ref:\`TextureFilter\<enum_VisualShaderNodeTextureParameter_TextureFilter\>\`
  **get_texture_filter**()

Sets the texture filtering mode.

------------------------------------------------------------------------

:ref:\`TextureRepeat\<enum_VisualShaderNodeTextureParameter_TextureRepeat\>\`
**texture_repeat** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeTextureParameter_property_texture_repeat\>\`

- \|void\| **set_texture_repeat**(value:
  :ref:\`TextureRepeat\<enum_VisualShaderNodeTextureParameter_TextureRepeat\>\`)
- :ref:\`TextureRepeat\<enum_VisualShaderNodeTextureParameter_TextureRepeat\>\`
  **get_texture_repeat**()

Sets the texture repeating mode.

------------------------------------------------------------------------

:ref:\`TextureSource\<enum_VisualShaderNodeTextureParameter_TextureSource\>\`
**texture_source** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeTextureParameter_property_texture_source\>\`

- \|void\| **set_texture_source**(value:
  :ref:\`TextureSource\<enum_VisualShaderNodeTextureParameter_TextureSource\>\`)
- :ref:\`TextureSource\<enum_VisualShaderNodeTextureParameter_TextureSource\>\`
  **get_texture_source**()

Sets the texture source mode. Used for reading from the screen, depth,
or normal_roughness texture.

------------------------------------------------------------------------

:ref:\`TextureType\<enum_VisualShaderNodeTextureParameter_TextureType\>\`
**texture_type** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeTextureParameter_property_texture_type\>\`

- \|void\| **set_texture_type**(value:
  :ref:\`TextureType\<enum_VisualShaderNodeTextureParameter_TextureType\>\`)
- :ref:\`TextureType\<enum_VisualShaderNodeTextureParameter_TextureType\>\`
  **get_texture_type**()

Defines the type of data provided by the source texture.
:::
:::::::
::::::::
