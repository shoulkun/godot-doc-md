:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodeclamp .section}
[]{#class-visualshadernodeclamp}

# VisualShaderNodeClamp

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Clamps a value within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Constrains a value to lie between `min`{.docutils .literal} and
`max`{.docutils .literal} values.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------ ------------------------------------------------------------------ -------------------------
  :ref:\`OpType\<enum_VisualShaderNodeClamp_OpType\>\`   :ref:\`op_type\<class_VisualShaderNodeClamp_property_op_type\>\`   `0`{.docutils .literal}
  ------------------------------------------------------ ------------------------------------------------------------------ -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **OpType**: :ref:\`🔗\<enum_VisualShaderNodeClamp_OpType\>\`

:ref:\`OpType\<enum_VisualShaderNodeClamp_OpType\>\` **OP_TYPE_FLOAT** =
`0`{.docutils .literal}

A floating-point scalar.

:ref:\`OpType\<enum_VisualShaderNodeClamp_OpType\>\` **OP_TYPE_INT** =
`1`{.docutils .literal}

An integer scalar.

:ref:\`OpType\<enum_VisualShaderNodeClamp_OpType\>\` **OP_TYPE_UINT** =
`2`{.docutils .literal}

An unsigned integer scalar.

:ref:\`OpType\<enum_VisualShaderNodeClamp_OpType\>\`
**OP_TYPE_VECTOR_2D** = `3`{.docutils .literal}

A 2D vector type.

:ref:\`OpType\<enum_VisualShaderNodeClamp_OpType\>\`
**OP_TYPE_VECTOR_3D** = `4`{.docutils .literal}

A 3D vector type.

:ref:\`OpType\<enum_VisualShaderNodeClamp_OpType\>\`
**OP_TYPE_VECTOR_4D** = `5`{.docutils .literal}

A 4D vector type.

:ref:\`OpType\<enum_VisualShaderNodeClamp_OpType\>\` **OP_TYPE_MAX** =
`6`{.docutils .literal}

Represents the size of the
:ref:\`OpType\<enum_VisualShaderNodeClamp_OpType\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`OpType\<enum_VisualShaderNodeClamp_OpType\>\` **op_type** =
`0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeClamp_property_op_type\>\`

- \|void\| **set_op_type**(value:
  :ref:\`OpType\<enum_VisualShaderNodeClamp_OpType\>\`)
- :ref:\`OpType\<enum_VisualShaderNodeClamp_OpType\>\` **get_op_type**()

A type of operands and returned value.
:::
:::::::
::::::::
