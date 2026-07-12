::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#visualshadernodetexture2darray .section}
[]{#class-visualshadernodetexture2darray}

# VisualShaderNodeTexture2DArray

**Inherits:**
:ref:\`VisualShaderNodeSample3D\<class_VisualShaderNodeSample3D\>\`
**\<** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A 2D texture uniform array to be used within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Translated to `uniform sampler2DArray`{.docutils .literal} in the shader
language.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------- ---------------------------------------------------------------------------------------
  :ref:\`TextureLayered\<class_TextureLayered\>\`   :ref:\`texture_array\<class_VisualShaderNodeTexture2DArray_property_texture_array\>\`
  ------------------------------------------------- ---------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`TextureLayered\<class_TextureLayered\>\` **texture_array**
:ref:\`🔗\<class_VisualShaderNodeTexture2DArray_property_texture_array\>\`

- \|void\| **set_texture_array**(value:
  :ref:\`TextureLayered\<class_TextureLayered\>\`)
- :ref:\`TextureLayered\<class_TextureLayered\>\`
  **get_texture_array**()

A source texture array. Used if
:ref:\`VisualShaderNodeSample3D.source\<class_VisualShaderNodeSample3D_property_source\>\`
is set to
:ref:\`VisualShaderNodeSample3D.SOURCE_TEXTURE\<class_VisualShaderNodeSample3D_constant_SOURCE_TEXTURE\>\`.
:::
::::::
:::::::
