github_url
:   hide

# VisualShaderNodeUIntFunc {#class_VisualShaderNodeUIntFunc}

**Inherits:** [VisualShaderNode](#class_VisualShaderNode) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

An unsigned scalar integer function to be used within the visual shader graph.

## Description

Accept an unsigned integer scalar (`x`) to the input port and transform it according to [function](#class_VisualShaderNodeUIntFunc_property_function).

## Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_VisualShaderNodeUIntFunc_Function}
:::

enum **Function**: [🔗](#enum_VisualShaderNodeUIntFunc_Function)

::: {#class_VisualShaderNodeUIntFunc_constant_FUNC_NEGATE}
:::

[Function](#enum_VisualShaderNodeUIntFunc_Function) **FUNC_NEGATE** = `0`

Negates the `x` using `-(x)`.

::: {#class_VisualShaderNodeUIntFunc_constant_FUNC_BITWISE_NOT}
:::

[Function](#enum_VisualShaderNodeUIntFunc_Function) **FUNC_BITWISE_NOT** = `1`

Returns the result of bitwise `NOT` operation on the integer. Translates to `~a` in the Godot Shader Language.

::: {#class_VisualShaderNodeUIntFunc_constant_FUNC_MAX}
:::

[Function](#enum_VisualShaderNodeUIntFunc_Function) **FUNC_MAX** = `2`

Represents the size of the [Function](#enum_VisualShaderNodeUIntFunc_Function) enum.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_VisualShaderNodeUIntFunc_property_function}
:::

[Function](#enum_VisualShaderNodeUIntFunc_Function) **function** = `0` [🔗](#class_VisualShaderNodeUIntFunc_property_function)

- void (No return value.) **set_function**(value: [Function](#enum_VisualShaderNodeUIntFunc_Function))
- [Function](#enum_VisualShaderNodeUIntFunc_Function) **get_function**()

A function to be applied to the scalar.
