::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#visualshadernodevarying .section}
[]{#class-visualshadernodevarying}

# VisualShaderNodeVarying

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`VisualShaderNodeVaryingGetter\<class_VisualShaderNodeVaryingGetter\>\`,
:ref:\`VisualShaderNodeVaryingSetter\<class_VisualShaderNodeVaryingSetter\>\`

A visual shader node that represents a \"varying\" shader value.

::: {#description .classref-introduction-group .section}
## Description

Varying values are shader variables that can be passed between shader
functions, e.g. from Vertex shader to Fragment shader.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------- ------------------------------------------------------------------------------ --------------------------------
  :ref:\`String\<class_String\>\`                         :ref:\`varying_name\<class_VisualShaderNodeVarying_property_varying_name\>\`   `"[None]"`{.docutils .literal}
  :ref:\`VaryingType\<enum_VisualShader_VaryingType\>\`   :ref:\`varying_type\<class_VisualShaderNodeVarying_property_varying_type\>\`   `0`{.docutils .literal}
  ------------------------------------------------------- ------------------------------------------------------------------------------ --------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **varying_name** = `"[None]"`{.docutils
.literal}
:ref:\`🔗\<class_VisualShaderNodeVarying_property_varying_name\>\`

- \|void\| **set_varying_name**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_varying_name**()

Name of the variable. Must be unique.

------------------------------------------------------------------------

:ref:\`VaryingType\<enum_VisualShader_VaryingType\>\` **varying_type** =
`0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeVarying_property_varying_type\>\`

- \|void\| **set_varying_type**(value:
  :ref:\`VaryingType\<enum_VisualShader_VaryingType\>\`)
- :ref:\`VaryingType\<enum_VisualShader_VaryingType\>\`
  **get_varying_type**()

Type of the variable. Determines where the variable can be accessed.
:::
::::::
:::::::
