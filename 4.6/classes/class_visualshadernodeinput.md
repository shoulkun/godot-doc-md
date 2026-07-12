::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#visualshadernodeinput .section}
[]{#class-visualshadernodeinput}

# VisualShaderNodeInput

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents the input shader parameter within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Gives access to input variables (built-ins) available for the shader.
See the shading reference for the list of available built-ins for each
shader type (check `Tutorials`{.docutils .literal} section for link).
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Shading reference index
  \<../tutorials/shaders/shader_reference/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- ------------------------------------------------------------------------ --------------------------------
  :ref:\`String\<class_String\>\`   :ref:\`input_name\<class_VisualShaderNodeInput_property_input_name\>\`   `"[None]"`{.docutils .literal}
  --------------------------------- ------------------------------------------------------------------------ --------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------- ----------------------------------------------------------------------------------------------------
  :ref:\`String\<class_String\>\`   :ref:\`get_input_real_name\<class_VisualShaderNodeInput_method_get_input_real_name\>\`() \|const\|
  --------------------------------- ----------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**input_type_changed**()
:ref:\`🔗\<class_VisualShaderNodeInput_signal_input_type_changed\>\`

Emitted when input is changed via
:ref:\`input_name\<class_VisualShaderNodeInput_property_input_name\>\`.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **input_name** = `"[None]"`{.docutils
.literal} :ref:\`🔗\<class_VisualShaderNodeInput_property_input_name\>\`

- \|void\| **set_input_name**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_input_name**()

One of the several input constants in lower-case style like: \"vertex\"
(`VERTEX`{.docutils .literal}) or \"point_size\" (`POINT_SIZE`{.docutils
.literal}).
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`String\<class_String\>\` **get_input_real_name**() \|const\|
:ref:\`🔗\<class_VisualShaderNodeInput_method_get_input_real_name\>\`

Returns a translated name of the current constant in the Godot Shader
Language. E.g. `"ALBEDO"`{.docutils .literal} if the
:ref:\`input_name\<class_VisualShaderNodeInput_property_input_name\>\`
equal to `"albedo"`{.docutils .literal}.
:::
::::::::::
:::::::::::
