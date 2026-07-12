github_url
:   hide

# VisualShaderNodeSwitch {#class_VisualShaderNodeSwitch}

**Inherits:** [VisualShaderNode](#class_VisualShaderNode) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

A selector function for use within the visual shader graph.

## Description

Returns an associated value of the [op_type](#class_VisualShaderNodeSwitch_property_op_type) type if the provided boolean value is `true` or `false`.

## Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_VisualShaderNodeSwitch_OpType}
:::

enum **OpType**: [🔗](#enum_VisualShaderNodeSwitch_OpType)

::: {#class_VisualShaderNodeSwitch_constant_OP_TYPE_FLOAT}
:::

[OpType](#enum_VisualShaderNodeSwitch_OpType) **OP_TYPE_FLOAT** = `0`

A floating-point scalar.

::: {#class_VisualShaderNodeSwitch_constant_OP_TYPE_INT}
:::

[OpType](#enum_VisualShaderNodeSwitch_OpType) **OP_TYPE_INT** = `1`

An integer scalar.

::: {#class_VisualShaderNodeSwitch_constant_OP_TYPE_UINT}
:::

[OpType](#enum_VisualShaderNodeSwitch_OpType) **OP_TYPE_UINT** = `2`

An unsigned integer scalar.

::: {#class_VisualShaderNodeSwitch_constant_OP_TYPE_VECTOR_2D}
:::

[OpType](#enum_VisualShaderNodeSwitch_OpType) **OP_TYPE_VECTOR_2D** = `3`

A 2D vector type.

::: {#class_VisualShaderNodeSwitch_constant_OP_TYPE_VECTOR_3D}
:::

[OpType](#enum_VisualShaderNodeSwitch_OpType) **OP_TYPE_VECTOR_3D** = `4`

A 3D vector type.

::: {#class_VisualShaderNodeSwitch_constant_OP_TYPE_VECTOR_4D}
:::

[OpType](#enum_VisualShaderNodeSwitch_OpType) **OP_TYPE_VECTOR_4D** = `5`

A 4D vector type.

::: {#class_VisualShaderNodeSwitch_constant_OP_TYPE_BOOLEAN}
:::

[OpType](#enum_VisualShaderNodeSwitch_OpType) **OP_TYPE_BOOLEAN** = `6`

A boolean type.

::: {#class_VisualShaderNodeSwitch_constant_OP_TYPE_TRANSFORM}
:::

[OpType](#enum_VisualShaderNodeSwitch_OpType) **OP_TYPE_TRANSFORM** = `7`

A transform type.

::: {#class_VisualShaderNodeSwitch_constant_OP_TYPE_MAX}
:::

[OpType](#enum_VisualShaderNodeSwitch_OpType) **OP_TYPE_MAX** = `8`

Represents the size of the [OpType](#enum_VisualShaderNodeSwitch_OpType) enum.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_VisualShaderNodeSwitch_property_op_type}
:::

[OpType](#enum_VisualShaderNodeSwitch_OpType) **op_type** = `0` [🔗](#class_VisualShaderNodeSwitch_property_op_type)

- void (No return value.) **set_op_type**(value: [OpType](#enum_VisualShaderNodeSwitch_OpType))
- [OpType](#enum_VisualShaderNodeSwitch_OpType) **get_op_type**()

A type of operands and returned value.
