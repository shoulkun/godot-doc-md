::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#visualshadernodecolorconstant .section}
[]{#class-visualshadernodecolorconstant}

# VisualShaderNodeColorConstant

**Inherits:**
:ref:\`VisualShaderNodeConstant\<class_VisualShaderNodeConstant\>\`
**\<** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A :ref:\`Color\<class_Color\>\` constant to be used within the visual
shader graph.

::: {#description .classref-introduction-group .section}
## Description

Has two output ports representing RGB and alpha channels of
:ref:\`Color\<class_Color\>\`.

Translated to `vec3 rgb`{.docutils .literal} and `float alpha`{.docutils
.literal} in the shader language.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ---------------------------------------------------------------------------- -----------------------------------------
  :ref:\`Color\<class_Color\>\`   :ref:\`constant\<class_VisualShaderNodeColorConstant_property_constant\>\`   `Color(1, 1, 1, 1)`{.docutils .literal}
  ------------------------------- ---------------------------------------------------------------------------- -----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Color\<class_Color\>\` **constant** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeColorConstant_property_constant\>\`

- \|void\| **set_constant**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_constant**()

A :ref:\`Color\<class_Color\>\` constant which represents a state of
this node.
:::
::::::
:::::::
