::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#visualshadernoderemap .section}
[]{#class-visualshadernoderemap}

# VisualShaderNodeRemap

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A visual shader node for remap function.

::: {#description .classref-introduction-group .section}
## Description

Remap will transform the input range into output range, e.g. you can
change a [`0..1`{.docutils .literal}](.pre) value to [`-2..2`{.docutils
.literal}](.pre) etc. See
:ref:\`@GlobalScope.remap()\<class_@GlobalScope_method_remap\>\` for
more details.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------ ------------------------------------------------------------------ -------------------------
  :ref:\`OpType\<enum_VisualShaderNodeRemap_OpType\>\`   :ref:\`op_type\<class_VisualShaderNodeRemap_property_op_type\>\`   `0`{.docutils .literal}
  ------------------------------------------------------ ------------------------------------------------------------------ -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **OpType**: :ref:\`🔗\<enum_VisualShaderNodeRemap_OpType\>\`

:ref:\`OpType\<enum_VisualShaderNodeRemap_OpType\>\` **OP_TYPE_SCALAR**
= `0`{.docutils .literal}

A floating-point scalar type.

:ref:\`OpType\<enum_VisualShaderNodeRemap_OpType\>\`
**OP_TYPE_VECTOR_2D** = `1`{.docutils .literal}

A 2D vector type.

:ref:\`OpType\<enum_VisualShaderNodeRemap_OpType\>\`
**OP_TYPE_VECTOR_2D_SCALAR** = `2`{.docutils .literal}

The `value`{.docutils .literal} port uses a 2D vector type, while the
`input min`{.docutils .literal}, `input max`{.docutils .literal},
`output min`{.docutils .literal}, and `output max`{.docutils .literal}
ports use a floating-point scalar type.

:ref:\`OpType\<enum_VisualShaderNodeRemap_OpType\>\`
**OP_TYPE_VECTOR_3D** = `3`{.docutils .literal}

A 3D vector type.

:ref:\`OpType\<enum_VisualShaderNodeRemap_OpType\>\`
**OP_TYPE_VECTOR_3D_SCALAR** = `4`{.docutils .literal}

The `value`{.docutils .literal} port uses a 3D vector type, while the
`input min`{.docutils .literal}, `input max`{.docutils .literal},
`output min`{.docutils .literal}, and `output max`{.docutils .literal}
ports use a floating-point scalar type.

:ref:\`OpType\<enum_VisualShaderNodeRemap_OpType\>\`
**OP_TYPE_VECTOR_4D** = `5`{.docutils .literal}

A 4D vector type.

:ref:\`OpType\<enum_VisualShaderNodeRemap_OpType\>\`
**OP_TYPE_VECTOR_4D_SCALAR** = `6`{.docutils .literal}

The `value`{.docutils .literal} port uses a 4D vector type, while the
`input min`{.docutils .literal}, `input max`{.docutils .literal},
`output min`{.docutils .literal}, and `output max`{.docutils .literal}
ports use a floating-point scalar type.

:ref:\`OpType\<enum_VisualShaderNodeRemap_OpType\>\` **OP_TYPE_MAX** =
`7`{.docutils .literal}

Represents the size of the
:ref:\`OpType\<enum_VisualShaderNodeRemap_OpType\>\` enum.
:::

------------------------------------------------------------------------

:::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`OpType\<enum_VisualShaderNodeRemap_OpType\>\` **op_type** =
`0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeRemap_property_op_type\>\`

- \|void\| **set_op_type**(value:
  :ref:\`OpType\<enum_VisualShaderNodeRemap_OpType\>\`)
- :ref:\`OpType\<enum_VisualShaderNodeRemap_OpType\>\` **get_op_type**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::
::::
::::::::
:::::::::
