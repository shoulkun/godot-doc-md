github_url
:   hide

# VisualShaderNodeInput {#class_VisualShaderNodeInput}

**Inherits:** [VisualShaderNode](#class_VisualShaderNode) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Represents the input shader parameter within the visual shader graph.

## Description

Gives access to input variables (built-ins) available for the shader. See the shading reference for the list of available built-ins for each shader type (check `Tutorials` section for link).

## Tutorials

- [Shading reference index](tutorials/shaders/shader_reference/index.md)

## Properties

## Methods

------------------------------------------------------------------------

## Signals

::: {#class_VisualShaderNodeInput_signal_input_type_changed}
:::

**input_type_changed**() [🔗](#class_VisualShaderNodeInput_signal_input_type_changed)

Emitted when input is changed via [input_name](#class_VisualShaderNodeInput_property_input_name).

------------------------------------------------------------------------

## Property Descriptions

::: {#class_VisualShaderNodeInput_property_input_name}
:::

[String](#class_String) **input_name** = `"[None]"` [🔗](#class_VisualShaderNodeInput_property_input_name)

- void (No return value.) **set_input_name**(value: [String](#class_String))
- [String](#class_String) **get_input_name**()

One of the several input constants in lower-case style like: \"vertex\" (`VERTEX`) or \"point_size\" (`POINT_SIZE`).

------------------------------------------------------------------------

## Method Descriptions

::: {#class_VisualShaderNodeInput_method_get_input_real_name}
:::

[String](#class_String) **get_input_real_name**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_VisualShaderNodeInput_method_get_input_real_name)

Returns a translated name of the current constant in the Godot Shader Language. E.g. `"ALBEDO"` if the [input_name](#class_VisualShaderNodeInput_property_input_name) equal to `"albedo"`.
