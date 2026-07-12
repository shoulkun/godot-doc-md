github_url
:   hide

# RDShaderSPIRV {#class_RDShaderSPIRV}

**Inherits:** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

SPIR-V intermediate representation as part of an [RDShaderFile](#class_RDShaderFile) (used by [RenderingDevice](#class_RenderingDevice)).

## Description

**RDShaderSPIRV** represents an [RDShaderFile](#class_RDShaderFile)\'s [SPIR-V](https://www.khronos.org/spir/) code for various shader stages, as well as possible compilation error messages. SPIR-V is a low-level intermediate shader representation. This intermediate representation is not used directly by GPUs for rendering, but it can be compiled into binary shaders that GPUs can understand. Unlike compiled shaders, SPIR-V is portable across GPU models and driver versions.

This object is used by [RenderingDevice](#class_RenderingDevice).

## Properties

## Methods

------------------------------------------------------------------------

## Property Descriptions

::: {#class_RDShaderSPIRV_property_bytecode_any_hit}
:::

[PackedByteArray](#class_PackedByteArray) **bytecode_any_hit** = `PackedByteArray()` [🔗](#class_RDShaderSPIRV_property_bytecode_any_hit)

- void (No return value.) **set_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), bytecode: [PackedByteArray](#class_PackedByteArray))
- [PackedByteArray](#class_PackedByteArray) **get_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The SPIR-V bytecode for the any hit shader stage.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedByteArray](#class_PackedByteArray) for more details.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_bytecode_closest_hit}
:::

[PackedByteArray](#class_PackedByteArray) **bytecode_closest_hit** = `PackedByteArray()` [🔗](#class_RDShaderSPIRV_property_bytecode_closest_hit)

- void (No return value.) **set_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), bytecode: [PackedByteArray](#class_PackedByteArray))
- [PackedByteArray](#class_PackedByteArray) **get_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The SPIR-V bytecode for the closest hit shader stage.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedByteArray](#class_PackedByteArray) for more details.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_bytecode_compute}
:::

[PackedByteArray](#class_PackedByteArray) **bytecode_compute** = `PackedByteArray()` [🔗](#class_RDShaderSPIRV_property_bytecode_compute)

- void (No return value.) **set_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), bytecode: [PackedByteArray](#class_PackedByteArray))
- [PackedByteArray](#class_PackedByteArray) **get_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The SPIR-V bytecode for the compute shader stage.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedByteArray](#class_PackedByteArray) for more details.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_bytecode_fragment}
:::

[PackedByteArray](#class_PackedByteArray) **bytecode_fragment** = `PackedByteArray()` [🔗](#class_RDShaderSPIRV_property_bytecode_fragment)

- void (No return value.) **set_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), bytecode: [PackedByteArray](#class_PackedByteArray))
- [PackedByteArray](#class_PackedByteArray) **get_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The SPIR-V bytecode for the fragment shader stage.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedByteArray](#class_PackedByteArray) for more details.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_bytecode_intersection}
:::

[PackedByteArray](#class_PackedByteArray) **bytecode_intersection** = `PackedByteArray()` [🔗](#class_RDShaderSPIRV_property_bytecode_intersection)

- void (No return value.) **set_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), bytecode: [PackedByteArray](#class_PackedByteArray))
- [PackedByteArray](#class_PackedByteArray) **get_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The SPIR-V bytecode for the intersection shader stage.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedByteArray](#class_PackedByteArray) for more details.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_bytecode_miss}
:::

[PackedByteArray](#class_PackedByteArray) **bytecode_miss** = `PackedByteArray()` [🔗](#class_RDShaderSPIRV_property_bytecode_miss)

- void (No return value.) **set_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), bytecode: [PackedByteArray](#class_PackedByteArray))
- [PackedByteArray](#class_PackedByteArray) **get_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The SPIR-V bytecode for the miss shader stage.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedByteArray](#class_PackedByteArray) for more details.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_bytecode_raygen}
:::

[PackedByteArray](#class_PackedByteArray) **bytecode_raygen** = `PackedByteArray()` [🔗](#class_RDShaderSPIRV_property_bytecode_raygen)

- void (No return value.) **set_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), bytecode: [PackedByteArray](#class_PackedByteArray))
- [PackedByteArray](#class_PackedByteArray) **get_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The SPIR-V bytecode for the ray generation shader stage.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedByteArray](#class_PackedByteArray) for more details.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_bytecode_tesselation_control}
:::

[PackedByteArray](#class_PackedByteArray) **bytecode_tesselation_control** = `PackedByteArray()` [🔗](#class_RDShaderSPIRV_property_bytecode_tesselation_control)

- void (No return value.) **set_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), bytecode: [PackedByteArray](#class_PackedByteArray))
- [PackedByteArray](#class_PackedByteArray) **get_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The SPIR-V bytecode for the tessellation control shader stage.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedByteArray](#class_PackedByteArray) for more details.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_bytecode_tesselation_evaluation}
:::

[PackedByteArray](#class_PackedByteArray) **bytecode_tesselation_evaluation** = `PackedByteArray()` [🔗](#class_RDShaderSPIRV_property_bytecode_tesselation_evaluation)

- void (No return value.) **set_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), bytecode: [PackedByteArray](#class_PackedByteArray))
- [PackedByteArray](#class_PackedByteArray) **get_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The SPIR-V bytecode for the tessellation evaluation shader stage.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedByteArray](#class_PackedByteArray) for more details.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_bytecode_vertex}
:::

[PackedByteArray](#class_PackedByteArray) **bytecode_vertex** = `PackedByteArray()` [🔗](#class_RDShaderSPIRV_property_bytecode_vertex)

- void (No return value.) **set_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), bytecode: [PackedByteArray](#class_PackedByteArray))
- [PackedByteArray](#class_PackedByteArray) **get_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The SPIR-V bytecode for the vertex shader stage.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedByteArray](#class_PackedByteArray) for more details.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_compile_error_any_hit}
:::

[String](#class_String) **compile_error_any_hit** = `""` [🔗](#class_RDShaderSPIRV_property_compile_error_any_hit)

- void (No return value.) **set_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), compile_error: [String](#class_String))
- [String](#class_String) **get_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The compilation error message for the any hit shader stage (set by the SPIR-V compiler and Godot). If empty, shader compilation was successful.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_compile_error_closest_hit}
:::

[String](#class_String) **compile_error_closest_hit** = `""` [🔗](#class_RDShaderSPIRV_property_compile_error_closest_hit)

- void (No return value.) **set_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), compile_error: [String](#class_String))
- [String](#class_String) **get_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The compilation error message for the closest hit shader stage (set by the SPIR-V compiler and Godot). If empty, shader compilation was successful.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_compile_error_compute}
:::

[String](#class_String) **compile_error_compute** = `""` [🔗](#class_RDShaderSPIRV_property_compile_error_compute)

- void (No return value.) **set_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), compile_error: [String](#class_String))
- [String](#class_String) **get_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The compilation error message for the compute shader stage (set by the SPIR-V compiler and Godot). If empty, shader compilation was successful.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_compile_error_fragment}
:::

[String](#class_String) **compile_error_fragment** = `""` [🔗](#class_RDShaderSPIRV_property_compile_error_fragment)

- void (No return value.) **set_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), compile_error: [String](#class_String))
- [String](#class_String) **get_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The compilation error message for the fragment shader stage (set by the SPIR-V compiler and Godot). If empty, shader compilation was successful.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_compile_error_intersection}
:::

[String](#class_String) **compile_error_intersection** = `""` [🔗](#class_RDShaderSPIRV_property_compile_error_intersection)

- void (No return value.) **set_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), compile_error: [String](#class_String))
- [String](#class_String) **get_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The compilation error message for the intersection shader stage (set by the SPIR-V compiler and Godot). If empty, shader compilation was successful.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_compile_error_miss}
:::

[String](#class_String) **compile_error_miss** = `""` [🔗](#class_RDShaderSPIRV_property_compile_error_miss)

- void (No return value.) **set_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), compile_error: [String](#class_String))
- [String](#class_String) **get_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The compilation error message for the miss shader stage (set by the SPIR-V compiler and Godot). If empty, shader compilation was successful.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_compile_error_raygen}
:::

[String](#class_String) **compile_error_raygen** = `""` [🔗](#class_RDShaderSPIRV_property_compile_error_raygen)

- void (No return value.) **set_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), compile_error: [String](#class_String))
- [String](#class_String) **get_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The compilation error message for the ray generation shader stage (set by the SPIR-V compiler and Godot). If empty, shader compilation was successful.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_compile_error_tesselation_control}
:::

[String](#class_String) **compile_error_tesselation_control** = `""` [🔗](#class_RDShaderSPIRV_property_compile_error_tesselation_control)

- void (No return value.) **set_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), compile_error: [String](#class_String))
- [String](#class_String) **get_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The compilation error message for the tessellation control shader stage (set by the SPIR-V compiler and Godot). If empty, shader compilation was successful.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_compile_error_tesselation_evaluation}
:::

[String](#class_String) **compile_error_tesselation_evaluation** = `""` [🔗](#class_RDShaderSPIRV_property_compile_error_tesselation_evaluation)

- void (No return value.) **set_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), compile_error: [String](#class_String))
- [String](#class_String) **get_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The compilation error message for the tessellation evaluation shader stage (set by the SPIR-V compiler and Godot). If empty, shader compilation was successful.

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_property_compile_error_vertex}
:::

[String](#class_String) **compile_error_vertex** = `""` [🔗](#class_RDShaderSPIRV_property_compile_error_vertex)

- void (No return value.) **set_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), compile_error: [String](#class_String))
- [String](#class_String) **get_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

The compilation error message for the vertex shader stage (set by the SPIR-V compiler and Godot). If empty, shader compilation was successful.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_RDShaderSPIRV_method_get_stage_bytecode}
:::

[PackedByteArray](#class_PackedByteArray) **get_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RDShaderSPIRV_method_get_stage_bytecode)

Equivalent to getting one of [bytecode_compute](#class_RDShaderSPIRV_property_bytecode_compute), [bytecode_fragment](#class_RDShaderSPIRV_property_bytecode_fragment), [bytecode_tesselation_control](#class_RDShaderSPIRV_property_bytecode_tesselation_control), [bytecode_tesselation_evaluation](#class_RDShaderSPIRV_property_bytecode_tesselation_evaluation), [bytecode_vertex](#class_RDShaderSPIRV_property_bytecode_vertex).

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_method_get_stage_compile_error}
:::

[String](#class_String) **get_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RDShaderSPIRV_method_get_stage_compile_error)

Returns the compilation error message for the given shader `stage`. Equivalent to getting one of [compile_error_compute](#class_RDShaderSPIRV_property_compile_error_compute), [compile_error_fragment](#class_RDShaderSPIRV_property_compile_error_fragment), [compile_error_tesselation_control](#class_RDShaderSPIRV_property_compile_error_tesselation_control), [compile_error_tesselation_evaluation](#class_RDShaderSPIRV_property_compile_error_tesselation_evaluation), [compile_error_vertex](#class_RDShaderSPIRV_property_compile_error_vertex).

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_method_set_stage_bytecode}
:::

void (No return value.) **set_stage_bytecode**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), bytecode: [PackedByteArray](#class_PackedByteArray)) [🔗](#class_RDShaderSPIRV_method_set_stage_bytecode)

Sets the SPIR-V `bytecode` for the given shader `stage`. Equivalent to setting one of [bytecode_compute](#class_RDShaderSPIRV_property_bytecode_compute), [bytecode_fragment](#class_RDShaderSPIRV_property_bytecode_fragment), [bytecode_tesselation_control](#class_RDShaderSPIRV_property_bytecode_tesselation_control), [bytecode_tesselation_evaluation](#class_RDShaderSPIRV_property_bytecode_tesselation_evaluation), [bytecode_vertex](#class_RDShaderSPIRV_property_bytecode_vertex).

------------------------------------------------------------------------

::: {#class_RDShaderSPIRV_method_set_stage_compile_error}
:::

void (No return value.) **set_stage_compile_error**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), compile_error: [String](#class_String)) [🔗](#class_RDShaderSPIRV_method_set_stage_compile_error)

Sets the compilation error message for the given shader `stage` to `compile_error`. Equivalent to setting one of [compile_error_compute](#class_RDShaderSPIRV_property_compile_error_compute), [compile_error_fragment](#class_RDShaderSPIRV_property_compile_error_fragment), [compile_error_tesselation_control](#class_RDShaderSPIRV_property_compile_error_tesselation_control), [compile_error_tesselation_evaluation](#class_RDShaderSPIRV_property_compile_error_tesselation_evaluation), [compile_error_vertex](#class_RDShaderSPIRV_property_compile_error_vertex).
