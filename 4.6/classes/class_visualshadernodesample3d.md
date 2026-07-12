:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodesample3d .section}
[]{#class-visualshadernodesample3d}

# VisualShaderNodeSample3D

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`VisualShaderNodeTexture2DArray\<class_VisualShaderNodeTexture2DArray\>\`,
:ref:\`VisualShaderNodeTexture3D\<class_VisualShaderNodeTexture3D\>\`

A base node for nodes which samples 3D textures in the visual shader
graph.

::: {#description .classref-introduction-group .section}
## Description

A virtual class, use the descendants instead.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------- ------------------------------------------------------------------- -------------------------
  :ref:\`Source\<enum_VisualShaderNodeSample3D_Source\>\`   :ref:\`source\<class_VisualShaderNodeSample3D_property_source\>\`   `0`{.docutils .literal}
  --------------------------------------------------------- ------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Source**: :ref:\`🔗\<enum_VisualShaderNodeSample3D_Source\>\`

:ref:\`Source\<enum_VisualShaderNodeSample3D_Source\>\`
**SOURCE_TEXTURE** = `0`{.docutils .literal}

Creates internal uniform and provides a way to assign it within node.

:ref:\`Source\<enum_VisualShaderNodeSample3D_Source\>\` **SOURCE_PORT**
= `1`{.docutils .literal}

Use the uniform texture from sampler port.

:ref:\`Source\<enum_VisualShaderNodeSample3D_Source\>\` **SOURCE_MAX** =
`2`{.docutils .literal}

Represents the size of the
:ref:\`Source\<enum_VisualShaderNodeSample3D_Source\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Source\<enum_VisualShaderNodeSample3D_Source\>\` **source** =
`0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeSample3D_property_source\>\`

- \|void\| **set_source**(value:
  :ref:\`Source\<enum_VisualShaderNodeSample3D_Source\>\`)
- :ref:\`Source\<enum_VisualShaderNodeSample3D_Source\>\`
  **get_source**()

An input source type.
:::
:::::::
::::::::
