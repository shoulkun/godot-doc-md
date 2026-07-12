github_url
:   hide

# RDShaderSource {#class_RDShaderSource}

**Inherits:** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Shader source code (used by [RenderingDevice](#class_RenderingDevice)).

## Description

Shader source code in text form.

See also [RDShaderFile](#class_RDShaderFile). **RDShaderSource** is only meant to be used with the [RenderingDevice](#class_RenderingDevice) API. It should not be confused with Godot\'s own [Shader](#class_Shader) resource, which is what Godot\'s various nodes use for high-level shader programming.

## Properties

## Methods

------------------------------------------------------------------------

## Property Descriptions

::: {#class_RDShaderSource_property_language}
:::

[ShaderLanguage](#enum_RenderingDevice_ShaderLanguage) **language** = `0` [🔗](#class_RDShaderSource_property_language)

- void (No return value.) **set_language**(value: [ShaderLanguage](#enum_RenderingDevice_ShaderLanguage))
- [ShaderLanguage](#enum_RenderingDevice_ShaderLanguage) **get_language**()

The language the shader is written in.

------------------------------------------------------------------------

::: {#class_RDShaderSource_property_source_any_hit}
:::

[String](#class_String) **source_any_hit** = `""` [🔗](#class_RDShaderSource_property_source_any_hit)

- void (No return value.) **set_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), source: [String](#class_String))
- [String](#class_String) **get_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

Source code for the shader\'s any hit stage.

------------------------------------------------------------------------

::: {#class_RDShaderSource_property_source_closest_hit}
:::

[String](#class_String) **source_closest_hit** = `""` [🔗](#class_RDShaderSource_property_source_closest_hit)

- void (No return value.) **set_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), source: [String](#class_String))
- [String](#class_String) **get_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

Source code for the shader\'s closest hit stage.

------------------------------------------------------------------------

::: {#class_RDShaderSource_property_source_compute}
:::

[String](#class_String) **source_compute** = `""` [🔗](#class_RDShaderSource_property_source_compute)

- void (No return value.) **set_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), source: [String](#class_String))
- [String](#class_String) **get_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

Source code for the shader\'s compute stage.

------------------------------------------------------------------------

::: {#class_RDShaderSource_property_source_fragment}
:::

[String](#class_String) **source_fragment** = `""` [🔗](#class_RDShaderSource_property_source_fragment)

- void (No return value.) **set_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), source: [String](#class_String))
- [String](#class_String) **get_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

Source code for the shader\'s fragment stage.

------------------------------------------------------------------------

::: {#class_RDShaderSource_property_source_intersection}
:::

[String](#class_String) **source_intersection** = `""` [🔗](#class_RDShaderSource_property_source_intersection)

- void (No return value.) **set_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), source: [String](#class_String))
- [String](#class_String) **get_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

Source code for the shader\'s intersection stage.

------------------------------------------------------------------------

::: {#class_RDShaderSource_property_source_miss}
:::

[String](#class_String) **source_miss** = `""` [🔗](#class_RDShaderSource_property_source_miss)

- void (No return value.) **set_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), source: [String](#class_String))
- [String](#class_String) **get_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

Source code for the shader\'s miss stage.

------------------------------------------------------------------------

::: {#class_RDShaderSource_property_source_raygen}
:::

[String](#class_String) **source_raygen** = `""` [🔗](#class_RDShaderSource_property_source_raygen)

- void (No return value.) **set_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), source: [String](#class_String))
- [String](#class_String) **get_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

Source code for the shader\'s ray generation stage.

------------------------------------------------------------------------

::: {#class_RDShaderSource_property_source_tesselation_control}
:::

[String](#class_String) **source_tesselation_control** = `""` [🔗](#class_RDShaderSource_property_source_tesselation_control)

- void (No return value.) **set_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), source: [String](#class_String))
- [String](#class_String) **get_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

Source code for the shader\'s tessellation control stage.

------------------------------------------------------------------------

::: {#class_RDShaderSource_property_source_tesselation_evaluation}
:::

[String](#class_String) **source_tesselation_evaluation** = `""` [🔗](#class_RDShaderSource_property_source_tesselation_evaluation)

- void (No return value.) **set_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), source: [String](#class_String))
- [String](#class_String) **get_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

Source code for the shader\'s tessellation evaluation stage.

------------------------------------------------------------------------

::: {#class_RDShaderSource_property_source_vertex}
:::

[String](#class_String) **source_vertex** = `""` [🔗](#class_RDShaderSource_property_source_vertex)

- void (No return value.) **set_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), source: [String](#class_String))
- [String](#class_String) **get_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.)

Source code for the shader\'s vertex stage.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_RDShaderSource_method_get_stage_source}
:::

[String](#class_String) **get_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RDShaderSource_method_get_stage_source)

Returns source code for the specified shader `stage`. Equivalent to getting one of [source_compute](#class_RDShaderSource_property_source_compute), [source_fragment](#class_RDShaderSource_property_source_fragment), [source_tesselation_control](#class_RDShaderSource_property_source_tesselation_control), [source_tesselation_evaluation](#class_RDShaderSource_property_source_tesselation_evaluation) or [source_vertex](#class_RDShaderSource_property_source_vertex).

------------------------------------------------------------------------

::: {#class_RDShaderSource_method_set_stage_source}
:::

void (No return value.) **set_stage_source**(stage: [ShaderStage](#enum_RenderingDevice_ShaderStage), source: [String](#class_String)) [🔗](#class_RDShaderSource_method_set_stage_source)

Sets `source` code for the specified shader `stage`. Equivalent to setting one of [source_compute](#class_RDShaderSource_property_source_compute), [source_fragment](#class_RDShaderSource_property_source_fragment), [source_tesselation_control](#class_RDShaderSource_property_source_tesselation_control), [source_tesselation_evaluation](#class_RDShaderSource_property_source_tesselation_evaluation) or [source_vertex](#class_RDShaderSource_property_source_vertex).

\*\*Note:\*\* If you set the compute shader source code using this method directly, remember to remove the Godot-specific hint `#[compute]`.
