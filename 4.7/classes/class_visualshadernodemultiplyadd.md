github_url
:   hide

# VisualShaderNodeMultiplyAdd {#class_VisualShaderNodeMultiplyAdd}

**Inherits:** [VisualShaderNode](#class_VisualShaderNode) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Performs a fused multiply-add operation within the visual shader graph.

## Description

Uses three operands to compute `(a * b + c)` expression.

## Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_VisualShaderNodeMultiplyAdd_OpType}
:::

enum **OpType**: [🔗](#enum_VisualShaderNodeMultiplyAdd_OpType)

::: {#class_VisualShaderNodeMultiplyAdd_constant_OP_TYPE_SCALAR}
:::

[OpType](#enum_VisualShaderNodeMultiplyAdd_OpType) **OP_TYPE_SCALAR** = `0`

A floating-point scalar type.

::: {#class_VisualShaderNodeMultiplyAdd_constant_OP_TYPE_VECTOR_2D}
:::

[OpType](#enum_VisualShaderNodeMultiplyAdd_OpType) **OP_TYPE_VECTOR_2D** = `1`

A 2D vector type.

::: {#class_VisualShaderNodeMultiplyAdd_constant_OP_TYPE_VECTOR_3D}
:::

[OpType](#enum_VisualShaderNodeMultiplyAdd_OpType) **OP_TYPE_VECTOR_3D** = `2`

A 3D vector type.

::: {#class_VisualShaderNodeMultiplyAdd_constant_OP_TYPE_VECTOR_4D}
:::

[OpType](#enum_VisualShaderNodeMultiplyAdd_OpType) **OP_TYPE_VECTOR_4D** = `3`

A 4D vector type.

::: {#class_VisualShaderNodeMultiplyAdd_constant_OP_TYPE_MAX}
:::

[OpType](#enum_VisualShaderNodeMultiplyAdd_OpType) **OP_TYPE_MAX** = `4`

Represents the size of the [OpType](#enum_VisualShaderNodeMultiplyAdd_OpType) enum.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_VisualShaderNodeMultiplyAdd_property_op_type}
:::

[OpType](#enum_VisualShaderNodeMultiplyAdd_OpType) **op_type** = `0` [🔗](#class_VisualShaderNodeMultiplyAdd_property_op_type)

- void (No return value.) **set_op_type**(value: [OpType](#enum_VisualShaderNodeMultiplyAdd_OpType))
- [OpType](#enum_VisualShaderNodeMultiplyAdd_OpType) **get_op_type**()

A type of operands and returned value.
