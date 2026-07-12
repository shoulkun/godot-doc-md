::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#visualshadernodevec4parameter .section}
[]{#class-visualshadernodevec4parameter}

# VisualShaderNodeVec4Parameter

**Inherits:**
:ref:\`VisualShaderNodeParameter\<class_VisualShaderNodeParameter\>\`
**\<** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A 4D vector parameter to be used within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Translated to `uniform vec4`{.docutils .literal} in the shader language.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ------------------------------------------------------------------------------------------------------ -------------------------------------------
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`default_value\<class_VisualShaderNodeVec4Parameter_property_default_value\>\`                   `Vector4(0, 0, 0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`default_value_enabled\<class_VisualShaderNodeVec4Parameter_property_default_value_enabled\>\`   `false`{.docutils .literal}
  ----------------------------------- ------------------------------------------------------------------------------------------------------ -------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector4\<class_Vector4\>\` **default_value** =
`Vector4(0, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeVec4Parameter_property_default_value\>\`

- \|void\| **set_default_value**(value:
  :ref:\`Vector4\<class_Vector4\>\`)
- :ref:\`Vector4\<class_Vector4\>\` **get_default_value**()

A default value to be assigned within the shader.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **default_value_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeVec4Parameter_property_default_value_enabled\>\`

- \|void\| **set_default_value_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_default_value_enabled**()

Enables usage of the
:ref:\`default_value\<class_VisualShaderNodeVec4Parameter_property_default_value\>\`.
:::
::::::
:::::::
