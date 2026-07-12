github_url
:   hide

# VisualShaderNodeTransformVecMult {#class_VisualShaderNodeTransformVecMult}

**Inherits:** [VisualShaderNode](#class_VisualShaderNode) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Multiplies a [Transform3D](#class_Transform3D) and a [Vector3](#class_Vector3) within the visual shader graph.

## Description

A multiplication operation on a transform (4×4 matrix) and a vector, with support for different multiplication operators.

## Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_VisualShaderNodeTransformVecMult_Operator}
:::

enum **Operator**: [🔗](#enum_VisualShaderNodeTransformVecMult_Operator)

::: {#class_VisualShaderNodeTransformVecMult_constant_OP_AxB}
:::

[Operator](#enum_VisualShaderNodeTransformVecMult_Operator) **OP_AxB** = `0`

Multiplies transform `a` by the vector `b`.

::: {#class_VisualShaderNodeTransformVecMult_constant_OP_BxA}
:::

[Operator](#enum_VisualShaderNodeTransformVecMult_Operator) **OP_BxA** = `1`

Multiplies vector `b` by the transform `a`.

::: {#class_VisualShaderNodeTransformVecMult_constant_OP_3x3_AxB}
:::

[Operator](#enum_VisualShaderNodeTransformVecMult_Operator) **OP_3x3_AxB** = `2`

Multiplies transform `a` by the vector `b`, skipping the last row and column of the transform.

::: {#class_VisualShaderNodeTransformVecMult_constant_OP_3x3_BxA}
:::

[Operator](#enum_VisualShaderNodeTransformVecMult_Operator) **OP_3x3_BxA** = `3`

Multiplies vector `b` by the transform `a`, skipping the last row and column of the transform.

::: {#class_VisualShaderNodeTransformVecMult_constant_OP_MAX}
:::

[Operator](#enum_VisualShaderNodeTransformVecMult_Operator) **OP_MAX** = `4`

Represents the size of the [Operator](#enum_VisualShaderNodeTransformVecMult_Operator) enum.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_VisualShaderNodeTransformVecMult_property_operator}
:::

[Operator](#enum_VisualShaderNodeTransformVecMult_Operator) **operator** = `0` [🔗](#class_VisualShaderNodeTransformVecMult_property_operator)

- void (No return value.) **set_operator**(value: [Operator](#enum_VisualShaderNodeTransformVecMult_Operator))
- [Operator](#enum_VisualShaderNodeTransformVecMult_Operator) **get_operator**()

The multiplication type to be performed.
