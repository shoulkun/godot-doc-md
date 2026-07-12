::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#rdshaderfile .section}
[]{#class-rdshaderfile}

# RDShaderFile

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Compiled shader file in SPIR-V form (used by
:ref:\`RenderingDevice\<class_RenderingDevice\>\`). Not to be confused
with Godot\'s own :ref:\`Shader\<class_Shader\>\`.

::: {#description .classref-introduction-group .section}
## Description

Compiled shader file in SPIR-V form.

See also :ref:\`RDShaderSource\<class_RDShaderSource\>\`.
**RDShaderFile** is only meant to be used with the
:ref:\`RenderingDevice\<class_RenderingDevice\>\` API. It should not be
confused with Godot\'s own :ref:\`Shader\<class_Shader\>\` resource,
which is what Godot\'s various nodes use for high-level shader
programming.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- --------------------------------------------------------------- --------------------------
  :ref:\`String\<class_String\>\`   :ref:\`base_error\<class_RDShaderFile_property_base_error\>\`   `""`{.docutils .literal}
  --------------------------------- --------------------------------------------------------------- --------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`RDShaderSPIRV\<class_RDShaderSPIRV\>\`                              :ref:\`get_spirv\<class_RDShaderFile_method_get_spirv\>\`(version: :ref:\`StringName\<class_StringName\>\` = &\"\") \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]   :ref:\`get_version_list\<class_RDShaderFile_method_get_version_list\>\`() \|const\|
  \|void\|                                                                   :ref:\`set_bytecode\<class_RDShaderFile_method_set_bytecode\>\`(bytecode: :ref:\`RDShaderSPIRV\<class_RDShaderSPIRV\>\`, version: :ref:\`StringName\<class_StringName\>\` = &\"\")
  -------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **base_error** = `""`{.docutils
.literal} :ref:\`🔗\<class_RDShaderFile_property_base_error\>\`

- \|void\| **set_base_error**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_base_error**()

The base compilation error message, which indicates errors not related
to a specific shader stage if non-empty. If empty, shader compilation is
not necessarily successful (check
:ref:\`RDShaderSPIRV\<class_RDShaderSPIRV\>\`\'s error message members).
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`RDShaderSPIRV\<class_RDShaderSPIRV\>\` **get_spirv**(version:
:ref:\`StringName\<class_StringName\>\` = &\"\") \|const\|
:ref:\`🔗\<class_RDShaderFile_method_get_spirv\>\`

Returns the SPIR-V intermediate representation for the specified shader
`version`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]
**get_version_list**() \|const\|
:ref:\`🔗\<class_RDShaderFile_method_get_version_list\>\`

Returns the list of compiled versions for this shader.

------------------------------------------------------------------------

\|void\| **set_bytecode**(bytecode:
:ref:\`RDShaderSPIRV\<class_RDShaderSPIRV\>\`, version:
:ref:\`StringName\<class_StringName\>\` = &\"\")
:ref:\`🔗\<class_RDShaderFile_method_set_bytecode\>\`

Sets the SPIR-V `bytecode`{.docutils .literal} that will be compiled for
the specified `version`{.docutils .literal}.
:::
::::::::
:::::::::
