::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#visualshadernodecolorparameter .section}
[]{#class-visualshadernodecolorparameter}

# VisualShaderNodeColorParameter

**Inherits:**
:ref:\`VisualShaderNodeParameter\<class_VisualShaderNodeParameter\>\`
**\<** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A :ref:\`Color\<class_Color\>\` parameter to be used within the visual
shader graph.

::: {#description .classref-introduction-group .section}
## Description

Translated to `uniform vec4`{.docutils .literal} in the shader language.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------------------------------------------- -----------------------------------------
  :ref:\`Color\<class_Color\>\`   :ref:\`default_value\<class_VisualShaderNodeColorParameter_property_default_value\>\`                   `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`default_value_enabled\<class_VisualShaderNodeColorParameter_property_default_value_enabled\>\`   `false`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------------------------------------------- -----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Color\<class_Color\>\` **default_value** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeColorParameter_property_default_value\>\`

- \|void\| **set_default_value**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_default_value**()

A default value to be assigned within the shader.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **default_value_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeColorParameter_property_default_value_enabled\>\`

- \|void\| **set_default_value_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_default_value_enabled**()

Enables usage of the
:ref:\`default_value\<class_VisualShaderNodeColorParameter_property_default_value\>\`.
:::
::::::
:::::::
