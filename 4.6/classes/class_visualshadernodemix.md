:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodemix .section}
[]{#class-visualshadernodemix}

# VisualShaderNodeMix

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Linearly interpolates between two values within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Translates to `mix(a, b, weight)`{.docutils .literal} in the shader
language.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------- ---------------------------------------------------------------- -------------------------
  :ref:\`OpType\<enum_VisualShaderNodeMix_OpType\>\`   :ref:\`op_type\<class_VisualShaderNodeMix_property_op_type\>\`   `0`{.docutils .literal}
  ---------------------------------------------------- ---------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **OpType**: :ref:\`🔗\<enum_VisualShaderNodeMix_OpType\>\`

:ref:\`OpType\<enum_VisualShaderNodeMix_OpType\>\` **OP_TYPE_SCALAR** =
`0`{.docutils .literal}

A floating-point scalar.

:ref:\`OpType\<enum_VisualShaderNodeMix_OpType\>\` **OP_TYPE_VECTOR_2D**
= `1`{.docutils .literal}

A 2D vector type.

:ref:\`OpType\<enum_VisualShaderNodeMix_OpType\>\`
**OP_TYPE_VECTOR_2D_SCALAR** = `2`{.docutils .literal}

The `a`{.docutils .literal} and `b`{.docutils .literal} ports use a 2D
vector type. The `weight`{.docutils .literal} port uses a scalar type.

:ref:\`OpType\<enum_VisualShaderNodeMix_OpType\>\` **OP_TYPE_VECTOR_3D**
= `3`{.docutils .literal}

A 3D vector type.

:ref:\`OpType\<enum_VisualShaderNodeMix_OpType\>\`
**OP_TYPE_VECTOR_3D_SCALAR** = `4`{.docutils .literal}

The `a`{.docutils .literal} and `b`{.docutils .literal} ports use a 3D
vector type. The `weight`{.docutils .literal} port uses a scalar type.

:ref:\`OpType\<enum_VisualShaderNodeMix_OpType\>\` **OP_TYPE_VECTOR_4D**
= `5`{.docutils .literal}

A 4D vector type.

:ref:\`OpType\<enum_VisualShaderNodeMix_OpType\>\`
**OP_TYPE_VECTOR_4D_SCALAR** = `6`{.docutils .literal}

The `a`{.docutils .literal} and `b`{.docutils .literal} ports use a 4D
vector type. The `weight`{.docutils .literal} port uses a scalar type.

:ref:\`OpType\<enum_VisualShaderNodeMix_OpType\>\` **OP_TYPE_MAX** =
`7`{.docutils .literal}

Represents the size of the
:ref:\`OpType\<enum_VisualShaderNodeMix_OpType\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`OpType\<enum_VisualShaderNodeMix_OpType\>\` **op_type** =
`0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeMix_property_op_type\>\`

- \|void\| **set_op_type**(value:
  :ref:\`OpType\<enum_VisualShaderNodeMix_OpType\>\`)
- :ref:\`OpType\<enum_VisualShaderNodeMix_OpType\>\` **get_op_type**()

A type of operands and returned value.
:::
:::::::
::::::::
