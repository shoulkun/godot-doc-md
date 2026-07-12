:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodefloatop .section}
[]{#class-visualshadernodefloatop}

# VisualShaderNodeFloatOp

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A floating-point scalar operator to be used within the visual shader
graph.

::: {#description .classref-introduction-group .section}
## Description

Applies
:ref:\`operator\<class_VisualShaderNodeFloatOp_property_operator\>\` to
two floating-point inputs: `a`{.docutils .literal} and `b`{.docutils
.literal}.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------ ---------------------------------------------------------------------- -------------------------
  :ref:\`Operator\<enum_VisualShaderNodeFloatOp_Operator\>\`   :ref:\`operator\<class_VisualShaderNodeFloatOp_property_operator\>\`   `0`{.docutils .literal}
  ------------------------------------------------------------ ---------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Operator**: :ref:\`🔗\<enum_VisualShaderNodeFloatOp_Operator\>\`

:ref:\`Operator\<enum_VisualShaderNodeFloatOp_Operator\>\` **OP_ADD** =
`0`{.docutils .literal}

Sums two numbers using `a + b`{.docutils .literal}.

:ref:\`Operator\<enum_VisualShaderNodeFloatOp_Operator\>\` **OP_SUB** =
`1`{.docutils .literal}

Subtracts two numbers using `a - b`{.docutils .literal}.

:ref:\`Operator\<enum_VisualShaderNodeFloatOp_Operator\>\` **OP_MUL** =
`2`{.docutils .literal}

Multiplies two numbers using `a * b`{.docutils .literal}.

:ref:\`Operator\<enum_VisualShaderNodeFloatOp_Operator\>\` **OP_DIV** =
`3`{.docutils .literal}

Divides two numbers using `a / b`{.docutils .literal}.

:ref:\`Operator\<enum_VisualShaderNodeFloatOp_Operator\>\` **OP_MOD** =
`4`{.docutils .literal}

Calculates the remainder of two numbers. Translates to
`mod(a, b)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Operator\<enum_VisualShaderNodeFloatOp_Operator\>\` **OP_POW** =
`5`{.docutils .literal}

Raises the `a`{.docutils .literal} to the power of `b`{.docutils
.literal}. Translates to `pow(a, b)`{.docutils .literal} in the Godot
Shader Language.

:ref:\`Operator\<enum_VisualShaderNodeFloatOp_Operator\>\` **OP_MAX** =
`6`{.docutils .literal}

Returns the greater of two numbers. Translates to `max(a, b)`{.docutils
.literal} in the Godot Shader Language.

:ref:\`Operator\<enum_VisualShaderNodeFloatOp_Operator\>\` **OP_MIN** =
`7`{.docutils .literal}

Returns the lesser of two numbers. Translates to `min(a, b)`{.docutils
.literal} in the Godot Shader Language.

:ref:\`Operator\<enum_VisualShaderNodeFloatOp_Operator\>\` **OP_ATAN2**
= `8`{.docutils .literal}

Returns the arc-tangent of the parameters. Translates to
`atan(a, b)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Operator\<enum_VisualShaderNodeFloatOp_Operator\>\` **OP_STEP** =
`9`{.docutils .literal}

Generates a step function by comparing `b`{.docutils .literal}(x) to
`a`{.docutils .literal}(edge). Returns 0.0 if `x`{.docutils .literal} is
smaller than `edge`{.docutils .literal} and otherwise 1.0. Translates to
`step(a, b)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Operator\<enum_VisualShaderNodeFloatOp_Operator\>\`
**OP_ENUM_SIZE** = `10`{.docutils .literal}

Represents the size of the
:ref:\`Operator\<enum_VisualShaderNodeFloatOp_Operator\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Operator\<enum_VisualShaderNodeFloatOp_Operator\>\` **operator**
= `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeFloatOp_property_operator\>\`

- \|void\| **set_operator**(value:
  :ref:\`Operator\<enum_VisualShaderNodeFloatOp_Operator\>\`)
- :ref:\`Operator\<enum_VisualShaderNodeFloatOp_Operator\>\`
  **get_operator**()

An operator to be applied to the inputs.
:::
:::::::
::::::::
