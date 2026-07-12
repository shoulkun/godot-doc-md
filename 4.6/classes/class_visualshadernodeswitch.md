:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodeswitch .section}
[]{#class-visualshadernodeswitch}

# VisualShaderNodeSwitch

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A selector function for use within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Returns an associated value of the
:ref:\`op_type\<class_VisualShaderNodeSwitch_property_op_type\>\` type
if the provided boolean value is `true`{.docutils .literal} or
`false`{.docutils .literal}.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------- ------------------------------------------------------------------- -------------------------
  :ref:\`OpType\<enum_VisualShaderNodeSwitch_OpType\>\`   :ref:\`op_type\<class_VisualShaderNodeSwitch_property_op_type\>\`   `0`{.docutils .literal}
  ------------------------------------------------------- ------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **OpType**: :ref:\`🔗\<enum_VisualShaderNodeSwitch_OpType\>\`

:ref:\`OpType\<enum_VisualShaderNodeSwitch_OpType\>\` **OP_TYPE_FLOAT**
= `0`{.docutils .literal}

A floating-point scalar.

:ref:\`OpType\<enum_VisualShaderNodeSwitch_OpType\>\` **OP_TYPE_INT** =
`1`{.docutils .literal}

An integer scalar.

:ref:\`OpType\<enum_VisualShaderNodeSwitch_OpType\>\` **OP_TYPE_UINT** =
`2`{.docutils .literal}

An unsigned integer scalar.

:ref:\`OpType\<enum_VisualShaderNodeSwitch_OpType\>\`
**OP_TYPE_VECTOR_2D** = `3`{.docutils .literal}

A 2D vector type.

:ref:\`OpType\<enum_VisualShaderNodeSwitch_OpType\>\`
**OP_TYPE_VECTOR_3D** = `4`{.docutils .literal}

A 3D vector type.

:ref:\`OpType\<enum_VisualShaderNodeSwitch_OpType\>\`
**OP_TYPE_VECTOR_4D** = `5`{.docutils .literal}

A 4D vector type.

:ref:\`OpType\<enum_VisualShaderNodeSwitch_OpType\>\`
**OP_TYPE_BOOLEAN** = `6`{.docutils .literal}

A boolean type.

:ref:\`OpType\<enum_VisualShaderNodeSwitch_OpType\>\`
**OP_TYPE_TRANSFORM** = `7`{.docutils .literal}

A transform type.

:ref:\`OpType\<enum_VisualShaderNodeSwitch_OpType\>\` **OP_TYPE_MAX** =
`8`{.docutils .literal}

Represents the size of the
:ref:\`OpType\<enum_VisualShaderNodeSwitch_OpType\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`OpType\<enum_VisualShaderNodeSwitch_OpType\>\` **op_type** =
`0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeSwitch_property_op_type\>\`

- \|void\| **set_op_type**(value:
  :ref:\`OpType\<enum_VisualShaderNodeSwitch_OpType\>\`)
- :ref:\`OpType\<enum_VisualShaderNodeSwitch_OpType\>\`
  **get_op_type**()

A type of operands and returned value.
:::
:::::::
::::::::
