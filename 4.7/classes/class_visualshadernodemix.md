github_url
:   hide

# VisualShaderNodeMix {#class_VisualShaderNodeMix}

**Inherits:** [VisualShaderNode](#class_VisualShaderNode) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Linearly interpolates between two values within the visual shader graph.

## Description

Translates to `mix(a, b, weight)` in the shader language.

## Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_VisualShaderNodeMix_OpType}
:::

enum **OpType**: [🔗](#enum_VisualShaderNodeMix_OpType)

::: {#class_VisualShaderNodeMix_constant_OP_TYPE_SCALAR}
:::

[OpType](#enum_VisualShaderNodeMix_OpType) **OP_TYPE_SCALAR** = `0`

A floating-point scalar.

::: {#class_VisualShaderNodeMix_constant_OP_TYPE_VECTOR_2D}
:::

[OpType](#enum_VisualShaderNodeMix_OpType) **OP_TYPE_VECTOR_2D** = `1`

A 2D vector type.

::: {#class_VisualShaderNodeMix_constant_OP_TYPE_VECTOR_2D_SCALAR}
:::

[OpType](#enum_VisualShaderNodeMix_OpType) **OP_TYPE_VECTOR_2D_SCALAR** = `2`

The `a` and `b` ports use a 2D vector type. The `weight` port uses a scalar type.

::: {#class_VisualShaderNodeMix_constant_OP_TYPE_VECTOR_3D}
:::

[OpType](#enum_VisualShaderNodeMix_OpType) **OP_TYPE_VECTOR_3D** = `3`

A 3D vector type.

::: {#class_VisualShaderNodeMix_constant_OP_TYPE_VECTOR_3D_SCALAR}
:::

[OpType](#enum_VisualShaderNodeMix_OpType) **OP_TYPE_VECTOR_3D_SCALAR** = `4`

The `a` and `b` ports use a 3D vector type. The `weight` port uses a scalar type.

::: {#class_VisualShaderNodeMix_constant_OP_TYPE_VECTOR_4D}
:::

[OpType](#enum_VisualShaderNodeMix_OpType) **OP_TYPE_VECTOR_4D** = `5`

A 4D vector type.

::: {#class_VisualShaderNodeMix_constant_OP_TYPE_VECTOR_4D_SCALAR}
:::

[OpType](#enum_VisualShaderNodeMix_OpType) **OP_TYPE_VECTOR_4D_SCALAR** = `6`

The `a` and `b` ports use a 4D vector type. The `weight` port uses a scalar type.

::: {#class_VisualShaderNodeMix_constant_OP_TYPE_MAX}
:::

[OpType](#enum_VisualShaderNodeMix_OpType) **OP_TYPE_MAX** = `7`

Represents the size of the [OpType](#enum_VisualShaderNodeMix_OpType) enum.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_VisualShaderNodeMix_property_op_type}
:::

[OpType](#enum_VisualShaderNodeMix_OpType) **op_type** = `0` [🔗](#class_VisualShaderNodeMix_property_op_type)

- void (No return value.) **set_op_type**(value: [OpType](#enum_VisualShaderNodeMix_OpType))
- [OpType](#enum_VisualShaderNodeMix_OpType) **get_op_type**()

A type of operands and returned value.
