:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodeuintop .section}
[]{#class-visualshadernodeuintop}

# VisualShaderNodeUIntOp

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

An unsigned integer scalar operator to be used within the visual shader
graph.

::: {#description .classref-introduction-group .section}
## Description

Applies
:ref:\`operator\<class_VisualShaderNodeUIntOp_property_operator\>\` to
two unsigned integer inputs: `a`{.docutils .literal} and `b`{.docutils
.literal}.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------- --------------------------------------------------------------------- -------------------------
  :ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\`   :ref:\`operator\<class_VisualShaderNodeUIntOp_property_operator\>\`   `0`{.docutils .literal}
  ----------------------------------------------------------- --------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Operator**: :ref:\`🔗\<enum_VisualShaderNodeUIntOp_Operator\>\`

:ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\` **OP_ADD** =
`0`{.docutils .literal}

Sums two numbers using `a + b`{.docutils .literal}.

:ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\` **OP_SUB** =
`1`{.docutils .literal}

Subtracts two numbers using `a - b`{.docutils .literal}.

:ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\` **OP_MUL** =
`2`{.docutils .literal}

Multiplies two numbers using `a * b`{.docutils .literal}.

:ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\` **OP_DIV** =
`3`{.docutils .literal}

Divides two numbers using `a / b`{.docutils .literal}.

:ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\` **OP_MOD** =
`4`{.docutils .literal}

Calculates the remainder of two numbers using `a % b`{.docutils
.literal}.

:ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\` **OP_MAX** =
`5`{.docutils .literal}

Returns the greater of two numbers. Translates to `max(a, b)`{.docutils
.literal} in the Godot Shader Language.

:ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\` **OP_MIN** =
`6`{.docutils .literal}

Returns the lesser of two numbers. Translates to `max(a, b)`{.docutils
.literal} in the Godot Shader Language.

:ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\`
**OP_BITWISE_AND** = `7`{.docutils .literal}

Returns the result of bitwise `AND`{.docutils .literal} operation on the
integer. Translates to `a & b`{.docutils .literal} in the Godot Shader
Language.

:ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\`
**OP_BITWISE_OR** = `8`{.docutils .literal}

Returns the result of bitwise `OR`{.docutils .literal} operation for two
integers. Translates to `a | b`{.docutils .literal} in the Godot Shader
Language.

:ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\`
**OP_BITWISE_XOR** = `9`{.docutils .literal}

Returns the result of bitwise `XOR`{.docutils .literal} operation for
two integers. Translates to `a ^ b`{.docutils .literal} in the Godot
Shader Language.

:ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\`
**OP_BITWISE_LEFT_SHIFT** = `10`{.docutils .literal}

Returns the result of bitwise left shift operation on the integer.
Translates to `a << b`{.docutils .literal} in the Godot Shader Language.

:ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\`
**OP_BITWISE_RIGHT_SHIFT** = `11`{.docutils .literal}

Returns the result of bitwise right shift operation on the integer.
Translates to `a >> b`{.docutils .literal} in the Godot Shader Language.

:ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\`
**OP_ENUM_SIZE** = `12`{.docutils .literal}

Represents the size of the
:ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\` **operator** =
`0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeUIntOp_property_operator\>\`

- \|void\| **set_operator**(value:
  :ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\`)
- :ref:\`Operator\<enum_VisualShaderNodeUIntOp_Operator\>\`
  **get_operator**()

An operator to be applied to the inputs.
:::
:::::::
::::::::
