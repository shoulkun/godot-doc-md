::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#rdshadersource .section}
[]{#class-rdshadersource}

# RDShaderSource

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Shader source code (used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`).

::: {#description .classref-introduction-group .section}
## Description

Shader source code in text form.

See also :ref:\`RDShaderFile\<class_RDShaderFile\>\`. **RDShaderSource**
is only meant to be used with the
:ref:\`RenderingDevice\<class_RenderingDevice\>\` API. It should not be
confused with Godot\'s own :ref:\`Shader\<class_Shader\>\` resource,
which is what Godot\'s various nodes use for high-level shader
programming.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------- ------------------------------------------------------------------------------------------------------- --------------------------
  :ref:\`ShaderLanguage\<enum_RenderingDevice_ShaderLanguage\>\`   :ref:\`language\<class_RDShaderSource_property_language\>\`                                             `0`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                  :ref:\`source_compute\<class_RDShaderSource_property_source_compute\>\`                                 `""`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                  :ref:\`source_fragment\<class_RDShaderSource_property_source_fragment\>\`                               `""`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                  :ref:\`source_tesselation_control\<class_RDShaderSource_property_source_tesselation_control\>\`         `""`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                  :ref:\`source_tesselation_evaluation\<class_RDShaderSource_property_source_tesselation_evaluation\>\`   `""`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                  :ref:\`source_vertex\<class_RDShaderSource_property_source_vertex\>\`                                   `""`{.docutils .literal}
  ---------------------------------------------------------------- ------------------------------------------------------------------------------------------------------- --------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`String\<class_String\>\`   :ref:\`get_stage_source\<class_RDShaderSource_method_get_stage_source\>\`(stage: :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|
  \|void\|                          :ref:\`set_stage_source\<class_RDShaderSource_method_set_stage_source\>\`(stage: :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`, source: :ref:\`String\<class_String\>\`)
  --------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`ShaderLanguage\<enum_RenderingDevice_ShaderLanguage\>\`
**language** = `0`{.docutils .literal}
:ref:\`🔗\<class_RDShaderSource_property_language\>\`

- \|void\| **set_language**(value:
  :ref:\`ShaderLanguage\<enum_RenderingDevice_ShaderLanguage\>\`)
- :ref:\`ShaderLanguage\<enum_RenderingDevice_ShaderLanguage\>\`
  **get_language**()

The language the shader is written in.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **source_compute** = `""`{.docutils
.literal} :ref:\`🔗\<class_RDShaderSource_property_source_compute\>\`

- \|void\| **set_stage_source**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`, source:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_stage_source**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|

Source code for the shader\'s compute stage.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **source_fragment** = `""`{.docutils
.literal} :ref:\`🔗\<class_RDShaderSource_property_source_fragment\>\`

- \|void\| **set_stage_source**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`, source:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_stage_source**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|

Source code for the shader\'s fragment stage.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **source_tesselation_control** =
`""`{.docutils .literal}
:ref:\`🔗\<class_RDShaderSource_property_source_tesselation_control\>\`

- \|void\| **set_stage_source**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`, source:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_stage_source**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|

Source code for the shader\'s tessellation control stage.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **source_tesselation_evaluation** =
`""`{.docutils .literal}
:ref:\`🔗\<class_RDShaderSource_property_source_tesselation_evaluation\>\`

- \|void\| **set_stage_source**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`, source:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_stage_source**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|

Source code for the shader\'s tessellation evaluation stage.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **source_vertex** = `""`{.docutils
.literal} :ref:\`🔗\<class_RDShaderSource_property_source_vertex\>\`

- \|void\| **set_stage_source**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`, source:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_stage_source**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|

Source code for the shader\'s vertex stage.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`String\<class_String\>\` **get_stage_source**(stage:
:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|
:ref:\`🔗\<class_RDShaderSource_method_get_stage_source\>\`

Returns source code for the specified shader `stage`{.docutils
.literal}. Equivalent to getting one of
:ref:\`source_compute\<class_RDShaderSource_property_source_compute\>\`,
:ref:\`source_fragment\<class_RDShaderSource_property_source_fragment\>\`,
:ref:\`source_tesselation_control\<class_RDShaderSource_property_source_tesselation_control\>\`,
:ref:\`source_tesselation_evaluation\<class_RDShaderSource_property_source_tesselation_evaluation\>\`
or
:ref:\`source_vertex\<class_RDShaderSource_property_source_vertex\>\`.

------------------------------------------------------------------------

\|void\| **set_stage_source**(stage:
:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`, source:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_RDShaderSource_method_set_stage_source\>\`

Sets `source`{.docutils .literal} code for the specified shader
`stage`{.docutils .literal}. Equivalent to setting one of
:ref:\`source_compute\<class_RDShaderSource_property_source_compute\>\`,
:ref:\`source_fragment\<class_RDShaderSource_property_source_fragment\>\`,
:ref:\`source_tesselation_control\<class_RDShaderSource_property_source_tesselation_control\>\`,
:ref:\`source_tesselation_evaluation\<class_RDShaderSource_property_source_tesselation_evaluation\>\`
or
:ref:\`source_vertex\<class_RDShaderSource_property_source_vertex\>\`.

**Note:** If you set the compute shader source code using this method
directly, remember to remove the Godot-specific hint
`#[compute]`{.docutils .literal}.
:::
::::::::
:::::::::
