:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodevectorop .section}
[]{#class-visualshadernodevectorop}

# VisualShaderNodeVectorOp

**Inherits:**
:ref:\`VisualShaderNodeVectorBase\<class_VisualShaderNodeVectorBase\>\`
**\<** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A vector operator to be used within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

A visual shader node for use of vector operators. Operates on vector
`a`{.docutils .literal} and vector `b`{.docutils .literal}.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------- ----------------------------------------------------------------------- -------------------------
  :ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\`   :ref:\`operator\<class_VisualShaderNodeVectorOp_property_operator\>\`   `0`{.docutils .literal}
  ------------------------------------------------------------- ----------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Operator**: :ref:\`🔗\<enum_VisualShaderNodeVectorOp_Operator\>\`

:ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\` **OP_ADD** =
`0`{.docutils .literal}

Adds two vectors.

:ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\` **OP_SUB** =
`1`{.docutils .literal}

Subtracts a vector from a vector.

:ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\` **OP_MUL** =
`2`{.docutils .literal}

Multiplies two vectors.

:ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\` **OP_DIV** =
`3`{.docutils .literal}

Divides vector by vector.

:ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\` **OP_MOD** =
`4`{.docutils .literal}

Returns the remainder of the two vectors.

:ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\` **OP_POW** =
`5`{.docutils .literal}

Returns the value of the first parameter raised to the power of the
second, for each component of the vectors.

:ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\` **OP_MAX** =
`6`{.docutils .literal}

Returns the greater of two values, for each component of the vectors.

:ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\` **OP_MIN** =
`7`{.docutils .literal}

Returns the lesser of two values, for each component of the vectors.

:ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\` **OP_CROSS**
= `8`{.docutils .literal}

Calculates the cross product of two vectors.

:ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\` **OP_ATAN2**
= `9`{.docutils .literal}

Returns the arc-tangent of the parameters.

:ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\`
**OP_REFLECT** = `10`{.docutils .literal}

Returns the vector that points in the direction of reflection.
`a`{.docutils .literal} is incident vector and `b`{.docutils .literal}
is the normal vector.

:ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\` **OP_STEP**
= `11`{.docutils .literal}

Vector step operator. Returns `0.0`{.docutils .literal} if `a`{.docutils
.literal} is smaller than `b`{.docutils .literal} and `1.0`{.docutils
.literal} otherwise.

:ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\`
**OP_ENUM_SIZE** = `12`{.docutils .literal}

Represents the size of the
:ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\` **operator**
= `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeVectorOp_property_operator\>\`

- \|void\| **set_operator**(value:
  :ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\`)
- :ref:\`Operator\<enum_VisualShaderNodeVectorOp_Operator\>\`
  **get_operator**()

The operator to be used.
:::
:::::::
::::::::
