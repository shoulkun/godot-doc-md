github_url
:   hide

# VisualShaderNodeTransformFunc {#class_VisualShaderNodeTransformFunc}

**Inherits:** [VisualShaderNode](#class_VisualShaderNode) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Computes a [Transform3D](#class_Transform3D) function within the visual shader graph.

## Description

Computes an inverse or transpose function on the provided [Transform3D](#class_Transform3D).

## Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_VisualShaderNodeTransformFunc_Function}
:::

enum **Function**: [🔗](#enum_VisualShaderNodeTransformFunc_Function)

::: {#class_VisualShaderNodeTransformFunc_constant_FUNC_INVERSE}
:::

[Function](#enum_VisualShaderNodeTransformFunc_Function) **FUNC_INVERSE** = `0`

Perform the inverse operation on the [Transform3D](#class_Transform3D) matrix.

::: {#class_VisualShaderNodeTransformFunc_constant_FUNC_TRANSPOSE}
:::

[Function](#enum_VisualShaderNodeTransformFunc_Function) **FUNC_TRANSPOSE** = `1`

Perform the transpose operation on the [Transform3D](#class_Transform3D) matrix.

::: {#class_VisualShaderNodeTransformFunc_constant_FUNC_MAX}
:::

[Function](#enum_VisualShaderNodeTransformFunc_Function) **FUNC_MAX** = `2`

Represents the size of the [Function](#enum_VisualShaderNodeTransformFunc_Function) enum.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_VisualShaderNodeTransformFunc_property_function}
:::

[Function](#enum_VisualShaderNodeTransformFunc_Function) **function** = `0` [🔗](#class_VisualShaderNodeTransformFunc_property_function)

- void (No return value.) **set_function**(value: [Function](#enum_VisualShaderNodeTransformFunc_Function))
- [Function](#enum_VisualShaderNodeTransformFunc_Function) **get_function**()

The function to be computed.
