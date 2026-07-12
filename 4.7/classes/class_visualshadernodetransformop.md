github_url
:   hide

# VisualShaderNodeTransformOp {#class_VisualShaderNodeTransformOp}

**Inherits:** [VisualShaderNode](#class_VisualShaderNode) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

A [Transform3D](#class_Transform3D) operator to be used within the visual shader graph.

## Description

Applies [operator](#class_VisualShaderNodeTransformOp_property_operator) to two transform (4×4 matrices) inputs.

## Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_VisualShaderNodeTransformOp_Operator}
:::

enum **Operator**: [🔗](#enum_VisualShaderNodeTransformOp_Operator)

::: {#class_VisualShaderNodeTransformOp_constant_OP_AxB}
:::

[Operator](#enum_VisualShaderNodeTransformOp_Operator) **OP_AxB** = `0`

Multiplies transform `a` by the transform `b`.

::: {#class_VisualShaderNodeTransformOp_constant_OP_BxA}
:::

[Operator](#enum_VisualShaderNodeTransformOp_Operator) **OP_BxA** = `1`

Multiplies transform `b` by the transform `a`.

::: {#class_VisualShaderNodeTransformOp_constant_OP_AxB_COMP}
:::

[Operator](#enum_VisualShaderNodeTransformOp_Operator) **OP_AxB_COMP** = `2`

Performs a component-wise multiplication of transform `a` by the transform `b`.

::: {#class_VisualShaderNodeTransformOp_constant_OP_BxA_COMP}
:::

[Operator](#enum_VisualShaderNodeTransformOp_Operator) **OP_BxA_COMP** = `3`

Performs a component-wise multiplication of transform `b` by the transform `a`.

::: {#class_VisualShaderNodeTransformOp_constant_OP_ADD}
:::

[Operator](#enum_VisualShaderNodeTransformOp_Operator) **OP_ADD** = `4`

Adds two transforms.

::: {#class_VisualShaderNodeTransformOp_constant_OP_A_MINUS_B}
:::

[Operator](#enum_VisualShaderNodeTransformOp_Operator) **OP_A_MINUS_B** = `5`

Subtracts the transform `a` from the transform `b`.

::: {#class_VisualShaderNodeTransformOp_constant_OP_B_MINUS_A}
:::

[Operator](#enum_VisualShaderNodeTransformOp_Operator) **OP_B_MINUS_A** = `6`

Subtracts the transform `b` from the transform `a`.

::: {#class_VisualShaderNodeTransformOp_constant_OP_A_DIV_B}
:::

[Operator](#enum_VisualShaderNodeTransformOp_Operator) **OP_A_DIV_B** = `7`

Divides the transform `a` by the transform `b`.

::: {#class_VisualShaderNodeTransformOp_constant_OP_B_DIV_A}
:::

[Operator](#enum_VisualShaderNodeTransformOp_Operator) **OP_B_DIV_A** = `8`

Divides the transform `b` by the transform `a`.

::: {#class_VisualShaderNodeTransformOp_constant_OP_MAX}
:::

[Operator](#enum_VisualShaderNodeTransformOp_Operator) **OP_MAX** = `9`

Represents the size of the [Operator](#enum_VisualShaderNodeTransformOp_Operator) enum.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_VisualShaderNodeTransformOp_property_operator}
:::

[Operator](#enum_VisualShaderNodeTransformOp_Operator) **operator** = `0` [🔗](#class_VisualShaderNodeTransformOp_property_operator)

- void (No return value.) **set_operator**(value: [Operator](#enum_VisualShaderNodeTransformOp_Operator))
- [Operator](#enum_VisualShaderNodeTransformOp_Operator) **get_operator**()

The type of the operation to be performed on the transforms.
