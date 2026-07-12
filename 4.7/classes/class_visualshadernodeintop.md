github_url
:   hide

# VisualShaderNodeIntOp {#class_VisualShaderNodeIntOp}

**Inherits:** [VisualShaderNode](#class_VisualShaderNode) **\<** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

An integer scalar operator to be used within the visual shader graph.

## Description

Applies [operator](#class_VisualShaderNodeIntOp_property_operator) to two integer inputs: `a` and `b`.

## Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_VisualShaderNodeIntOp_Operator}
:::

enum **Operator**: [🔗](#enum_VisualShaderNodeIntOp_Operator)

::: {#class_VisualShaderNodeIntOp_constant_OP_ADD}
:::

[Operator](#enum_VisualShaderNodeIntOp_Operator) **OP_ADD** = `0`

Sums two numbers using `a + b`.

::: {#class_VisualShaderNodeIntOp_constant_OP_SUB}
:::

[Operator](#enum_VisualShaderNodeIntOp_Operator) **OP_SUB** = `1`

Subtracts two numbers using `a - b`.

::: {#class_VisualShaderNodeIntOp_constant_OP_MUL}
:::

[Operator](#enum_VisualShaderNodeIntOp_Operator) **OP_MUL** = `2`

Multiplies two numbers using `a * b`.

::: {#class_VisualShaderNodeIntOp_constant_OP_DIV}
:::

[Operator](#enum_VisualShaderNodeIntOp_Operator) **OP_DIV** = `3`

Divides two numbers using `a / b`.

::: {#class_VisualShaderNodeIntOp_constant_OP_MOD}
:::

[Operator](#enum_VisualShaderNodeIntOp_Operator) **OP_MOD** = `4`

Calculates the remainder of two numbers using `a % b`.

::: {#class_VisualShaderNodeIntOp_constant_OP_MAX}
:::

[Operator](#enum_VisualShaderNodeIntOp_Operator) **OP_MAX** = `5`

Returns the greater of two numbers. Translates to `max(a, b)` in the Godot Shader Language.

::: {#class_VisualShaderNodeIntOp_constant_OP_MIN}
:::

[Operator](#enum_VisualShaderNodeIntOp_Operator) **OP_MIN** = `6`

Returns the lesser of two numbers. Translates to `max(a, b)` in the Godot Shader Language.

::: {#class_VisualShaderNodeIntOp_constant_OP_BITWISE_AND}
:::

[Operator](#enum_VisualShaderNodeIntOp_Operator) **OP_BITWISE_AND** = `7`

Returns the result of bitwise `AND` operation on the integer. Translates to `a & b` in the Godot Shader Language.

::: {#class_VisualShaderNodeIntOp_constant_OP_BITWISE_OR}
:::

[Operator](#enum_VisualShaderNodeIntOp_Operator) **OP_BITWISE_OR** = `8`

Returns the result of bitwise `OR` operation for two integers. Translates to `a | b` in the Godot Shader Language.

::: {#class_VisualShaderNodeIntOp_constant_OP_BITWISE_XOR}
:::

[Operator](#enum_VisualShaderNodeIntOp_Operator) **OP_BITWISE_XOR** = `9`

Returns the result of bitwise `XOR` operation for two integers. Translates to `a ^ b` in the Godot Shader Language.

::: {#class_VisualShaderNodeIntOp_constant_OP_BITWISE_LEFT_SHIFT}
:::

[Operator](#enum_VisualShaderNodeIntOp_Operator) **OP_BITWISE_LEFT_SHIFT** = `10`

Returns the result of bitwise left shift operation on the integer. Translates to `a << b` in the Godot Shader Language.

::: {#class_VisualShaderNodeIntOp_constant_OP_BITWISE_RIGHT_SHIFT}
:::

[Operator](#enum_VisualShaderNodeIntOp_Operator) **OP_BITWISE_RIGHT_SHIFT** = `11`

Returns the result of bitwise right shift operation on the integer. Translates to `a >> b` in the Godot Shader Language.

::: {#class_VisualShaderNodeIntOp_constant_OP_ENUM_SIZE}
:::

[Operator](#enum_VisualShaderNodeIntOp_Operator) **OP_ENUM_SIZE** = `12`

Represents the size of the [Operator](#enum_VisualShaderNodeIntOp_Operator) enum.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_VisualShaderNodeIntOp_property_operator}
:::

[Operator](#enum_VisualShaderNodeIntOp_Operator) **operator** = `0` [🔗](#class_VisualShaderNodeIntOp_property_operator)

- void (No return value.) **set_operator**(value: [Operator](#enum_VisualShaderNodeIntOp_Operator))
- [Operator](#enum_VisualShaderNodeIntOp_Operator) **get_operator**()

An operator to be applied to the inputs.
