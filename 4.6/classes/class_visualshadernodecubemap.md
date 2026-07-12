:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodecubemap .section}
[]{#class-visualshadernodecubemap}

# VisualShaderNodeCubemap

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A :ref:\`Cubemap\<class_Cubemap\>\` sampling node to be used within the
visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Translated to `texture(cubemap, vec3)`{.docutils .literal} in the shader
language. Returns a color vector and alpha channel as scalar.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------ ------------------------------------------------------------------------------ -------------------------
  :ref:\`TextureLayered\<class_TextureLayered\>\`                    :ref:\`cube_map\<class_VisualShaderNodeCubemap_property_cube_map\>\`            
  :ref:\`Source\<enum_VisualShaderNodeCubemap_Source\>\`             :ref:\`source\<class_VisualShaderNodeCubemap_property_source\>\`               `0`{.docutils .literal}
  :ref:\`TextureType\<enum_VisualShaderNodeCubemap_TextureType\>\`   :ref:\`texture_type\<class_VisualShaderNodeCubemap_property_texture_type\>\`   `0`{.docutils .literal}
  ------------------------------------------------------------------ ------------------------------------------------------------------------------ -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Source**: :ref:\`🔗\<enum_VisualShaderNodeCubemap_Source\>\`

:ref:\`Source\<enum_VisualShaderNodeCubemap_Source\>\`
**SOURCE_TEXTURE** = `0`{.docutils .literal}

Use the :ref:\`Cubemap\<class_Cubemap\>\` set via
:ref:\`cube_map\<class_VisualShaderNodeCubemap_property_cube_map\>\`. If
this is set to
:ref:\`source\<class_VisualShaderNodeCubemap_property_source\>\`, the
`samplerCube`{.docutils .literal} port is ignored.

:ref:\`Source\<enum_VisualShaderNodeCubemap_Source\>\` **SOURCE_PORT** =
`1`{.docutils .literal}

Use the :ref:\`Cubemap\<class_Cubemap\>\` sampler reference passed via
the `samplerCube`{.docutils .literal} port. If this is set to
:ref:\`source\<class_VisualShaderNodeCubemap_property_source\>\`, the
:ref:\`cube_map\<class_VisualShaderNodeCubemap_property_cube_map\>\`
texture is ignored.

:ref:\`Source\<enum_VisualShaderNodeCubemap_Source\>\` **SOURCE_MAX** =
`2`{.docutils .literal}

Represents the size of the
:ref:\`Source\<enum_VisualShaderNodeCubemap_Source\>\` enum.

------------------------------------------------------------------------

enum **TextureType**:
:ref:\`🔗\<enum_VisualShaderNodeCubemap_TextureType\>\`

:ref:\`TextureType\<enum_VisualShaderNodeCubemap_TextureType\>\`
**TYPE_DATA** = `0`{.docutils .literal}

No hints are added to the uniform declaration.

:ref:\`TextureType\<enum_VisualShaderNodeCubemap_TextureType\>\`
**TYPE_COLOR** = `1`{.docutils .literal}

Adds `source_color`{.docutils .literal} as hint to the uniform
declaration for proper conversion from nonlinear sRGB encoding to linear
encoding.

:ref:\`TextureType\<enum_VisualShaderNodeCubemap_TextureType\>\`
**TYPE_NORMAL_MAP** = `2`{.docutils .literal}

Adds `hint_normal`{.docutils .literal} as hint to the uniform
declaration, which internally converts the texture for proper usage as
normal map.

:ref:\`TextureType\<enum_VisualShaderNodeCubemap_TextureType\>\`
**TYPE_MAX** = `3`{.docutils .literal}

Represents the size of the
:ref:\`TextureType\<enum_VisualShaderNodeCubemap_TextureType\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`TextureLayered\<class_TextureLayered\>\` **cube_map**
:ref:\`🔗\<class_VisualShaderNodeCubemap_property_cube_map\>\`

- \|void\| **set_cube_map**(value:
  :ref:\`TextureLayered\<class_TextureLayered\>\`)
- :ref:\`TextureLayered\<class_TextureLayered\>\` **get_cube_map**()

The :ref:\`Cubemap\<class_Cubemap\>\` texture to sample when using
:ref:\`SOURCE_TEXTURE\<class_VisualShaderNodeCubemap_constant_SOURCE_TEXTURE\>\`
as :ref:\`source\<class_VisualShaderNodeCubemap_property_source\>\`.

------------------------------------------------------------------------

:ref:\`Source\<enum_VisualShaderNodeCubemap_Source\>\` **source** =
`0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeCubemap_property_source\>\`

- \|void\| **set_source**(value:
  :ref:\`Source\<enum_VisualShaderNodeCubemap_Source\>\`)
- :ref:\`Source\<enum_VisualShaderNodeCubemap_Source\>\`
  **get_source**()

Defines which source should be used for the sampling.

------------------------------------------------------------------------

:ref:\`TextureType\<enum_VisualShaderNodeCubemap_TextureType\>\`
**texture_type** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeCubemap_property_texture_type\>\`

- \|void\| **set_texture_type**(value:
  :ref:\`TextureType\<enum_VisualShaderNodeCubemap_TextureType\>\`)
- :ref:\`TextureType\<enum_VisualShaderNodeCubemap_TextureType\>\`
  **get_texture_type**()

Defines the type of data provided by the source texture.
:::
:::::::
::::::::
