github_url
:   hide

# VisualShaderNodeVectorOp {#class_VisualShaderNodeVectorOp}

**Inherits:** [VisualShaderNodeVectorBase](#class_VisualShaderNodeVectorBase) **\<** [VisualShaderNode](#class_VisualShaderNode) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

A vector operator to be used within the visual shader graph.

## Description

A visual shader node for use of vector operators. Operates on vector `a` and vector `b`.

## Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_VisualShaderNodeVectorOp_Operator}
:::

enum **Operator**: [🔗](#enum_VisualShaderNodeVectorOp_Operator)

::: {#class_VisualShaderNodeVectorOp_constant_OP_ADD}
:::

[Operator](#enum_VisualShaderNodeVectorOp_Operator) **OP_ADD** = `0`

Adds two vectors.

::: {#class_VisualShaderNodeVectorOp_constant_OP_SUB}
:::

[Operator](#enum_VisualShaderNodeVectorOp_Operator) **OP_SUB** = `1`

Subtracts a vector from a vector.

::: {#class_VisualShaderNodeVectorOp_constant_OP_MUL}
:::

[Operator](#enum_VisualShaderNodeVectorOp_Operator) **OP_MUL** = `2`

Multiplies two vectors.

::: {#class_VisualShaderNodeVectorOp_constant_OP_DIV}
:::

[Operator](#enum_VisualShaderNodeVectorOp_Operator) **OP_DIV** = `3`

Divides vector by vector.

::: {#class_VisualShaderNodeVectorOp_constant_OP_MOD}
:::

[Operator](#enum_VisualShaderNodeVectorOp_Operator) **OP_MOD** = `4`

Returns the remainder of the two vectors.

::: {#class_VisualShaderNodeVectorOp_constant_OP_POW}
:::

[Operator](#enum_VisualShaderNodeVectorOp_Operator) **OP_POW** = `5`

Returns the value of the first parameter raised to the power of the second, for each component of the vectors.

::: {#class_VisualShaderNodeVectorOp_constant_OP_MAX}
:::

[Operator](#enum_VisualShaderNodeVectorOp_Operator) **OP_MAX** = `6`

Returns the greater of two values, for each component of the vectors.

::: {#class_VisualShaderNodeVectorOp_constant_OP_MIN}
:::

[Operator](#enum_VisualShaderNodeVectorOp_Operator) **OP_MIN** = `7`

Returns the lesser of two values, for each component of the vectors.

::: {#class_VisualShaderNodeVectorOp_constant_OP_CROSS}
:::

[Operator](#enum_VisualShaderNodeVectorOp_Operator) **OP_CROSS** = `8`

Calculates the cross product of two vectors.

::: {#class_VisualShaderNodeVectorOp_constant_OP_ATAN2}
:::

[Operator](#enum_VisualShaderNodeVectorOp_Operator) **OP_ATAN2** = `9`

Returns the arc-tangent of the parameters.

::: {#class_VisualShaderNodeVectorOp_constant_OP_REFLECT}
:::

[Operator](#enum_VisualShaderNodeVectorOp_Operator) **OP_REFLECT** = `10`

Returns the vector that points in the direction of reflection. `a` is incident vector and `b` is the normal vector.

::: {#class_VisualShaderNodeVectorOp_constant_OP_STEP}
:::

[Operator](#enum_VisualShaderNodeVectorOp_Operator) **OP_STEP** = `11`

Vector step operator. Returns `0.0` if `a` is smaller than `b` and `1.0` otherwise.

::: {#class_VisualShaderNodeVectorOp_constant_OP_ENUM_SIZE}
:::

[Operator](#enum_VisualShaderNodeVectorOp_Operator) **OP_ENUM_SIZE** = `12`

Represents the size of the [Operator](#enum_VisualShaderNodeVectorOp_Operator) enum.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_VisualShaderNodeVectorOp_property_operator}
:::

[Operator](#enum_VisualShaderNodeVectorOp_Operator) **operator** = `0` [🔗](#class_VisualShaderNodeVectorOp_property_operator)

- void (No return value.) **set_operator**(value: [Operator](#enum_VisualShaderNodeVectorOp_Operator))
- [Operator](#enum_VisualShaderNodeVectorOp_Operator) **get_operator**()

The operator to be used.
