::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#visualshadernodetexture3d .section}
[]{#class-visualshadernodetexture3d}

# VisualShaderNodeTexture3D

**Inherits:**
:ref:\`VisualShaderNodeSample3D\<class_VisualShaderNodeSample3D\>\`
**\<** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Performs a 3D texture lookup within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Performs a lookup operation on the provided texture, with support for
multiple texture sources to choose from.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------- ----------------------------------------------------------------------
  :ref:\`Texture3D\<class_Texture3D\>\`   :ref:\`texture\<class_VisualShaderNodeTexture3D_property_texture\>\`
  --------------------------------------- ----------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Texture3D\<class_Texture3D\>\` **texture**
:ref:\`🔗\<class_VisualShaderNodeTexture3D_property_texture\>\`

- \|void\| **set_texture**(value: :ref:\`Texture3D\<class_Texture3D\>\`)
- :ref:\`Texture3D\<class_Texture3D\>\` **get_texture**()

A source texture. Used if
:ref:\`VisualShaderNodeSample3D.source\<class_VisualShaderNodeSample3D_property_source\>\`
is set to
:ref:\`VisualShaderNodeSample3D.SOURCE_TEXTURE\<class_VisualShaderNodeSample3D_constant_SOURCE_TEXTURE\>\`.
:::
::::::
:::::::
