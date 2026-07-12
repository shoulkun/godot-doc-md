::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#visualshadernodetransformparameter .section}
[]{#class-visualshadernodetransformparameter}

# VisualShaderNodeTransformParameter

**Inherits:**
:ref:\`VisualShaderNodeParameter\<class_VisualShaderNodeParameter\>\`
**\<** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A :ref:\`Transform3D\<class_Transform3D\>\` parameter for use within the
visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Translated to `uniform mat4`{.docutils .literal} in the shader language.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------- ----------------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------
  :ref:\`Transform3D\<class_Transform3D\>\`   :ref:\`default_value\<class_VisualShaderNodeTransformParameter_property_default_value\>\`                   `Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                 :ref:\`default_value_enabled\<class_VisualShaderNodeTransformParameter_property_default_value_enabled\>\`   `false`{.docutils .literal}
  ------------------------------------------- ----------------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Transform3D\<class_Transform3D\>\` **default_value** =
`Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeTransformParameter_property_default_value\>\`

- \|void\| **set_default_value**(value:
  :ref:\`Transform3D\<class_Transform3D\>\`)
- :ref:\`Transform3D\<class_Transform3D\>\` **get_default_value**()

A default value to be assigned within the shader.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **default_value_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeTransformParameter_property_default_value_enabled\>\`

- \|void\| **set_default_value_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_default_value_enabled**()

Enables usage of the
:ref:\`default_value\<class_VisualShaderNodeTransformParameter_property_default_value\>\`.
:::
::::::
:::::::
