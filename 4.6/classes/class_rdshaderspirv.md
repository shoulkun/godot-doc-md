::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#rdshaderspirv .section}
[]{#class-rdshaderspirv}

# RDShaderSPIRV

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

SPIR-V intermediate representation as part of an
:ref:\`RDShaderFile\<class_RDShaderFile\>\` (used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`).

::: {#description .classref-introduction-group .section}
## Description

**RDShaderSPIRV** represents an
:ref:\`RDShaderFile\<class_RDShaderFile\>\`\'s
[SPIR-V](https://www.khronos.org/spir/){.reference .external} code for
various shader stages, as well as possible compilation error messages.
SPIR-V is a low-level intermediate shader representation. This
intermediate representation is not used directly by GPUs for rendering,
but it can be compiled into binary shaders that GPUs can understand.
Unlike compiled shaders, SPIR-V is portable across GPU models and driver
versions.

This object is used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------- -------------------------------------------------------------------------------------------------------------------- -----------------------------------------
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`bytecode_compute\<class_RDShaderSPIRV_property_bytecode_compute\>\`                                           `PackedByteArray()`{.docutils .literal}
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`bytecode_fragment\<class_RDShaderSPIRV_property_bytecode_fragment\>\`                                         `PackedByteArray()`{.docutils .literal}
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`bytecode_tesselation_control\<class_RDShaderSPIRV_property_bytecode_tesselation_control\>\`                   `PackedByteArray()`{.docutils .literal}
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`bytecode_tesselation_evaluation\<class_RDShaderSPIRV_property_bytecode_tesselation_evaluation\>\`             `PackedByteArray()`{.docutils .literal}
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`bytecode_vertex\<class_RDShaderSPIRV_property_bytecode_vertex\>\`                                             `PackedByteArray()`{.docutils .literal}
  :ref:\`String\<class_String\>\`                     :ref:\`compile_error_compute\<class_RDShaderSPIRV_property_compile_error_compute\>\`                                 `""`{.docutils .literal}
  :ref:\`String\<class_String\>\`                     :ref:\`compile_error_fragment\<class_RDShaderSPIRV_property_compile_error_fragment\>\`                               `""`{.docutils .literal}
  :ref:\`String\<class_String\>\`                     :ref:\`compile_error_tesselation_control\<class_RDShaderSPIRV_property_compile_error_tesselation_control\>\`         `""`{.docutils .literal}
  :ref:\`String\<class_String\>\`                     :ref:\`compile_error_tesselation_evaluation\<class_RDShaderSPIRV_property_compile_error_tesselation_evaluation\>\`   `""`{.docutils .literal}
  :ref:\`String\<class_String\>\`                     :ref:\`compile_error_vertex\<class_RDShaderSPIRV_property_compile_error_vertex\>\`                                   `""`{.docutils .literal}
  --------------------------------------------------- -------------------------------------------------------------------------------------------------------------------- -----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`get_stage_bytecode\<class_RDShaderSPIRV_method_get_stage_bytecode\>\`(stage: :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|
  :ref:\`String\<class_String\>\`                     :ref:\`get_stage_compile_error\<class_RDShaderSPIRV_method_get_stage_compile_error\>\`(stage: :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|
  \|void\|                                            :ref:\`set_stage_bytecode\<class_RDShaderSPIRV_method_set_stage_bytecode\>\`(stage: :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`, bytecode: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  \|void\|                                            :ref:\`set_stage_compile_error\<class_RDShaderSPIRV_method_set_stage_compile_error\>\`(stage: :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`, compile_error: :ref:\`String\<class_String\>\`)
  --------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **bytecode_compute** =
`PackedByteArray()`{.docutils .literal}
:ref:\`🔗\<class_RDShaderSPIRV_property_bytecode_compute\>\`

- \|void\| **set_stage_bytecode**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`, bytecode:
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
- :ref:\`PackedByteArray\<class_PackedByteArray\>\`
  **get_stage_bytecode**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|

The SPIR-V bytecode for the compute shader stage.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedByteArray\<class_PackedByteArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **bytecode_fragment**
= `PackedByteArray()`{.docutils .literal}
:ref:\`🔗\<class_RDShaderSPIRV_property_bytecode_fragment\>\`

- \|void\| **set_stage_bytecode**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`, bytecode:
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
- :ref:\`PackedByteArray\<class_PackedByteArray\>\`
  **get_stage_bytecode**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|

The SPIR-V bytecode for the fragment shader stage.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedByteArray\<class_PackedByteArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**bytecode_tesselation_control** = `PackedByteArray()`{.docutils
.literal}
:ref:\`🔗\<class_RDShaderSPIRV_property_bytecode_tesselation_control\>\`

- \|void\| **set_stage_bytecode**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`, bytecode:
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
- :ref:\`PackedByteArray\<class_PackedByteArray\>\`
  **get_stage_bytecode**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|

The SPIR-V bytecode for the tessellation control shader stage.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedByteArray\<class_PackedByteArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**bytecode_tesselation_evaluation** = `PackedByteArray()`{.docutils
.literal}
:ref:\`🔗\<class_RDShaderSPIRV_property_bytecode_tesselation_evaluation\>\`

- \|void\| **set_stage_bytecode**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`, bytecode:
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
- :ref:\`PackedByteArray\<class_PackedByteArray\>\`
  **get_stage_bytecode**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|

The SPIR-V bytecode for the tessellation evaluation shader stage.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedByteArray\<class_PackedByteArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **bytecode_vertex** =
`PackedByteArray()`{.docutils .literal}
:ref:\`🔗\<class_RDShaderSPIRV_property_bytecode_vertex\>\`

- \|void\| **set_stage_bytecode**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`, bytecode:
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
- :ref:\`PackedByteArray\<class_PackedByteArray\>\`
  **get_stage_bytecode**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|

The SPIR-V bytecode for the vertex shader stage.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedByteArray\<class_PackedByteArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **compile_error_compute** =
`""`{.docutils .literal}
:ref:\`🔗\<class_RDShaderSPIRV_property_compile_error_compute\>\`

- \|void\| **set_stage_compile_error**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`,
  compile_error: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_stage_compile_error**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|

The compilation error message for the compute shader stage (set by the
SPIR-V compiler and Godot). If empty, shader compilation was successful.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **compile_error_fragment** =
`""`{.docutils .literal}
:ref:\`🔗\<class_RDShaderSPIRV_property_compile_error_fragment\>\`

- \|void\| **set_stage_compile_error**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`,
  compile_error: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_stage_compile_error**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|

The compilation error message for the fragment shader stage (set by the
SPIR-V compiler and Godot). If empty, shader compilation was successful.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **compile_error_tesselation_control** =
`""`{.docutils .literal}
:ref:\`🔗\<class_RDShaderSPIRV_property_compile_error_tesselation_control\>\`

- \|void\| **set_stage_compile_error**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`,
  compile_error: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_stage_compile_error**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|

The compilation error message for the tessellation control shader stage
(set by the SPIR-V compiler and Godot). If empty, shader compilation was
successful.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **compile_error_tesselation_evaluation**
= `""`{.docutils .literal}
:ref:\`🔗\<class_RDShaderSPIRV_property_compile_error_tesselation_evaluation\>\`

- \|void\| **set_stage_compile_error**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`,
  compile_error: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_stage_compile_error**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|

The compilation error message for the tessellation evaluation shader
stage (set by the SPIR-V compiler and Godot). If empty, shader
compilation was successful.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **compile_error_vertex** =
`""`{.docutils .literal}
:ref:\`🔗\<class_RDShaderSPIRV_property_compile_error_vertex\>\`

- \|void\| **set_stage_compile_error**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`,
  compile_error: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_stage_compile_error**(stage:
  :ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|

The compilation error message for the vertex shader stage (set by the
SPIR-V compiler and Godot). If empty, shader compilation was successful.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**get_stage_bytecode**(stage:
:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|
:ref:\`🔗\<class_RDShaderSPIRV_method_get_stage_bytecode\>\`

Equivalent to getting one of
:ref:\`bytecode_compute\<class_RDShaderSPIRV_property_bytecode_compute\>\`,
:ref:\`bytecode_fragment\<class_RDShaderSPIRV_property_bytecode_fragment\>\`,
:ref:\`bytecode_tesselation_control\<class_RDShaderSPIRV_property_bytecode_tesselation_control\>\`,
:ref:\`bytecode_tesselation_evaluation\<class_RDShaderSPIRV_property_bytecode_tesselation_evaluation\>\`,
:ref:\`bytecode_vertex\<class_RDShaderSPIRV_property_bytecode_vertex\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_stage_compile_error**(stage:
:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`) \|const\|
:ref:\`🔗\<class_RDShaderSPIRV_method_get_stage_compile_error\>\`

Returns the compilation error message for the given shader
`stage`{.docutils .literal}. Equivalent to getting one of
:ref:\`compile_error_compute\<class_RDShaderSPIRV_property_compile_error_compute\>\`,
:ref:\`compile_error_fragment\<class_RDShaderSPIRV_property_compile_error_fragment\>\`,
:ref:\`compile_error_tesselation_control\<class_RDShaderSPIRV_property_compile_error_tesselation_control\>\`,
:ref:\`compile_error_tesselation_evaluation\<class_RDShaderSPIRV_property_compile_error_tesselation_evaluation\>\`,
:ref:\`compile_error_vertex\<class_RDShaderSPIRV_property_compile_error_vertex\>\`.

------------------------------------------------------------------------

\|void\| **set_stage_bytecode**(stage:
:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`, bytecode:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_RDShaderSPIRV_method_set_stage_bytecode\>\`

Sets the SPIR-V `bytecode`{.docutils .literal} for the given shader
`stage`{.docutils .literal}. Equivalent to setting one of
:ref:\`bytecode_compute\<class_RDShaderSPIRV_property_bytecode_compute\>\`,
:ref:\`bytecode_fragment\<class_RDShaderSPIRV_property_bytecode_fragment\>\`,
:ref:\`bytecode_tesselation_control\<class_RDShaderSPIRV_property_bytecode_tesselation_control\>\`,
:ref:\`bytecode_tesselation_evaluation\<class_RDShaderSPIRV_property_bytecode_tesselation_evaluation\>\`,
:ref:\`bytecode_vertex\<class_RDShaderSPIRV_property_bytecode_vertex\>\`.

------------------------------------------------------------------------

\|void\| **set_stage_compile_error**(stage:
:ref:\`ShaderStage\<enum_RenderingDevice_ShaderStage\>\`, compile_error:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_RDShaderSPIRV_method_set_stage_compile_error\>\`

Sets the compilation error message for the given shader
`stage`{.docutils .literal} to `compile_error`{.docutils .literal}.
Equivalent to setting one of
:ref:\`compile_error_compute\<class_RDShaderSPIRV_property_compile_error_compute\>\`,
:ref:\`compile_error_fragment\<class_RDShaderSPIRV_property_compile_error_fragment\>\`,
:ref:\`compile_error_tesselation_control\<class_RDShaderSPIRV_property_compile_error_tesselation_control\>\`,
:ref:\`compile_error_tesselation_evaluation\<class_RDShaderSPIRV_property_compile_error_tesselation_evaluation\>\`,
:ref:\`compile_error_vertex\<class_RDShaderSPIRV_property_compile_error_vertex\>\`.
:::
::::::::
:::::::::
