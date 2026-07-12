github_url
:   hide

# VisualShaderNodeStep {#class_VisualShaderNodeStep}

**Inherits:** [VisualShaderNode](#class_VisualShaderNode) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Calculates a Step function within the visual shader graph.

## Description

Translates to `step(edge, x)` in the shader language.

Returns `0.0` if `x` is smaller than `edge` and `1.0` otherwise.

## Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_VisualShaderNodeStep_OpType}
:::

enum **OpType**: [🔗](#enum_VisualShaderNodeStep_OpType)

::: {#class_VisualShaderNodeStep_constant_OP_TYPE_SCALAR}
:::

[OpType](#enum_VisualShaderNodeStep_OpType) **OP_TYPE_SCALAR** = `0`

A floating-point scalar type.

::: {#class_VisualShaderNodeStep_constant_OP_TYPE_VECTOR_2D}
:::

[OpType](#enum_VisualShaderNodeStep_OpType) **OP_TYPE_VECTOR_2D** = `1`

A 2D vector type.

::: {#class_VisualShaderNodeStep_constant_OP_TYPE_VECTOR_2D_SCALAR}
:::

[OpType](#enum_VisualShaderNodeStep_OpType) **OP_TYPE_VECTOR_2D_SCALAR** = `2`

The `x` port uses a 2D vector type, while the `edge` port uses a floating-point scalar type.

::: {#class_VisualShaderNodeStep_constant_OP_TYPE_VECTOR_3D}
:::

[OpType](#enum_VisualShaderNodeStep_OpType) **OP_TYPE_VECTOR_3D** = `3`

A 3D vector type.

::: {#class_VisualShaderNodeStep_constant_OP_TYPE_VECTOR_3D_SCALAR}
:::

[OpType](#enum_VisualShaderNodeStep_OpType) **OP_TYPE_VECTOR_3D_SCALAR** = `4`

The `x` port uses a 3D vector type, while the `edge` port uses a floating-point scalar type.

::: {#class_VisualShaderNodeStep_constant_OP_TYPE_VECTOR_4D}
:::

[OpType](#enum_VisualShaderNodeStep_OpType) **OP_TYPE_VECTOR_4D** = `5`

A 4D vector type.

::: {#class_VisualShaderNodeStep_constant_OP_TYPE_VECTOR_4D_SCALAR}
:::

[OpType](#enum_VisualShaderNodeStep_OpType) **OP_TYPE_VECTOR_4D_SCALAR** = `6`

The `a` and `b` ports use a 4D vector type. The `weight` port uses a scalar type.

::: {#class_VisualShaderNodeStep_constant_OP_TYPE_MAX}
:::

[OpType](#enum_VisualShaderNodeStep_OpType) **OP_TYPE_MAX** = `7`

Represents the size of the [OpType](#enum_VisualShaderNodeStep_OpType) enum.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_VisualShaderNodeStep_property_op_type}
:::

[OpType](#enum_VisualShaderNodeStep_OpType) **op_type** = `0` [🔗](#class_VisualShaderNodeStep_property_op_type)

- void (No return value.) **set_op_type**(value: [OpType](#enum_VisualShaderNodeStep_OpType))
- [OpType](#enum_VisualShaderNodeStep_OpType) **get_op_type**()

A type of operands and returned value.
