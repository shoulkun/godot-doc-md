github_url
:   hide

# VisualShaderNodeIs {#class_VisualShaderNodeIs}

**Inherits:** [VisualShaderNode](#class_VisualShaderNode) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

A boolean comparison operator to be used within the visual shader graph.

## Description

Returns the boolean result of the comparison between `INF` or `NaN` and a scalar parameter.

## Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_VisualShaderNodeIs_Function}
:::

enum **Function**: [🔗](#enum_VisualShaderNodeIs_Function)

::: {#class_VisualShaderNodeIs_constant_FUNC_IS_INF}
:::

[Function](#enum_VisualShaderNodeIs_Function) **FUNC_IS_INF** = `0`

Comparison with `INF` (Infinity).

::: {#class_VisualShaderNodeIs_constant_FUNC_IS_NAN}
:::

[Function](#enum_VisualShaderNodeIs_Function) **FUNC_IS_NAN** = `1`

Comparison with `NaN` (Not a Number; indicates invalid numeric results, such as division by zero).

::: {#class_VisualShaderNodeIs_constant_FUNC_MAX}
:::

[Function](#enum_VisualShaderNodeIs_Function) **FUNC_MAX** = `2`

Represents the size of the [Function](#enum_VisualShaderNodeIs_Function) enum.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_VisualShaderNodeIs_property_function}
:::

[Function](#enum_VisualShaderNodeIs_Function) **function** = `0` [🔗](#class_VisualShaderNodeIs_property_function)

- void (No return value.) **set_function**(value: [Function](#enum_VisualShaderNodeIs_Function))
- [Function](#enum_VisualShaderNodeIs_Function) **get_function**()

The comparison function.
