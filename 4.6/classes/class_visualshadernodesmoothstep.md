:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodesmoothstep .section}
[]{#class-visualshadernodesmoothstep}

# VisualShaderNodeSmoothStep

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Calculates a SmoothStep function within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Translates to `smoothstep(edge0, edge1, x)`{.docutils .literal} in the
shader language.

Returns `0.0`{.docutils .literal} if `x`{.docutils .literal} is smaller
than `edge0`{.docutils .literal} and `1.0`{.docutils .literal} if
`x`{.docutils .literal} is larger than `edge1`{.docutils .literal}.
Otherwise, the return value is interpolated between `0.0`{.docutils
.literal} and `1.0`{.docutils .literal} using Hermite polynomials.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------- ----------------------------------------------------------------------- -------------------------
  :ref:\`OpType\<enum_VisualShaderNodeSmoothStep_OpType\>\`   :ref:\`op_type\<class_VisualShaderNodeSmoothStep_property_op_type\>\`   `0`{.docutils .literal}
  ----------------------------------------------------------- ----------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **OpType**: :ref:\`🔗\<enum_VisualShaderNodeSmoothStep_OpType\>\`

:ref:\`OpType\<enum_VisualShaderNodeSmoothStep_OpType\>\`
**OP_TYPE_SCALAR** = `0`{.docutils .literal}

A floating-point scalar type.

:ref:\`OpType\<enum_VisualShaderNodeSmoothStep_OpType\>\`
**OP_TYPE_VECTOR_2D** = `1`{.docutils .literal}

A 2D vector type.

:ref:\`OpType\<enum_VisualShaderNodeSmoothStep_OpType\>\`
**OP_TYPE_VECTOR_2D_SCALAR** = `2`{.docutils .literal}

The `x`{.docutils .literal} port uses a 2D vector type. The first two
ports use a floating-point scalar type.

:ref:\`OpType\<enum_VisualShaderNodeSmoothStep_OpType\>\`
**OP_TYPE_VECTOR_3D** = `3`{.docutils .literal}

A 3D vector type.

:ref:\`OpType\<enum_VisualShaderNodeSmoothStep_OpType\>\`
**OP_TYPE_VECTOR_3D_SCALAR** = `4`{.docutils .literal}

The `x`{.docutils .literal} port uses a 3D vector type. The first two
ports use a floating-point scalar type.

:ref:\`OpType\<enum_VisualShaderNodeSmoothStep_OpType\>\`
**OP_TYPE_VECTOR_4D** = `5`{.docutils .literal}

A 4D vector type.

:ref:\`OpType\<enum_VisualShaderNodeSmoothStep_OpType\>\`
**OP_TYPE_VECTOR_4D_SCALAR** = `6`{.docutils .literal}

The `a`{.docutils .literal} and `b`{.docutils .literal} ports use a 4D
vector type. The `weight`{.docutils .literal} port uses a scalar type.

:ref:\`OpType\<enum_VisualShaderNodeSmoothStep_OpType\>\`
**OP_TYPE_MAX** = `7`{.docutils .literal}

Represents the size of the
:ref:\`OpType\<enum_VisualShaderNodeSmoothStep_OpType\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`OpType\<enum_VisualShaderNodeSmoothStep_OpType\>\` **op_type** =
`0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeSmoothStep_property_op_type\>\`

- \|void\| **set_op_type**(value:
  :ref:\`OpType\<enum_VisualShaderNodeSmoothStep_OpType\>\`)
- :ref:\`OpType\<enum_VisualShaderNodeSmoothStep_OpType\>\`
  **get_op_type**()

A type of operands and returned value.
:::
:::::::
::::::::
