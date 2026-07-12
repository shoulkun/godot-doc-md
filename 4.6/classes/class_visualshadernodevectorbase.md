:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodevectorbase .section}
[]{#class-visualshadernodevectorbase}

# VisualShaderNodeVectorBase

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`VisualShaderNodeFaceForward\<class_VisualShaderNodeFaceForward\>\`,
:ref:\`VisualShaderNodeVectorCompose\<class_VisualShaderNodeVectorCompose\>\`,
:ref:\`VisualShaderNodeVectorDecompose\<class_VisualShaderNodeVectorDecompose\>\`,
:ref:\`VisualShaderNodeVectorDistance\<class_VisualShaderNodeVectorDistance\>\`,
:ref:\`VisualShaderNodeVectorFunc\<class_VisualShaderNodeVectorFunc\>\`,
:ref:\`VisualShaderNodeVectorLen\<class_VisualShaderNodeVectorLen\>\`,
:ref:\`VisualShaderNodeVectorOp\<class_VisualShaderNodeVectorOp\>\`,
:ref:\`VisualShaderNodeVectorRefract\<class_VisualShaderNodeVectorRefract\>\`

A base type for the nodes that perform vector operations within the
visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

This is an abstract class. See the derived types for descriptions of the
possible operations.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------- ----------------------------------------------------------------------- -------------------------
  :ref:\`OpType\<enum_VisualShaderNodeVectorBase_OpType\>\`   :ref:\`op_type\<class_VisualShaderNodeVectorBase_property_op_type\>\`   `1`{.docutils .literal}
  ----------------------------------------------------------- ----------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **OpType**: :ref:\`🔗\<enum_VisualShaderNodeVectorBase_OpType\>\`

:ref:\`OpType\<enum_VisualShaderNodeVectorBase_OpType\>\`
**OP_TYPE_VECTOR_2D** = `0`{.docutils .literal}

A 2D vector type.

:ref:\`OpType\<enum_VisualShaderNodeVectorBase_OpType\>\`
**OP_TYPE_VECTOR_3D** = `1`{.docutils .literal}

A 3D vector type.

:ref:\`OpType\<enum_VisualShaderNodeVectorBase_OpType\>\`
**OP_TYPE_VECTOR_4D** = `2`{.docutils .literal}

A 4D vector type.

:ref:\`OpType\<enum_VisualShaderNodeVectorBase_OpType\>\`
**OP_TYPE_MAX** = `3`{.docutils .literal}

Represents the size of the
:ref:\`OpType\<enum_VisualShaderNodeVectorBase_OpType\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`OpType\<enum_VisualShaderNodeVectorBase_OpType\>\` **op_type** =
`1`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeVectorBase_property_op_type\>\`

- \|void\| **set_op_type**(value:
  :ref:\`OpType\<enum_VisualShaderNodeVectorBase_OpType\>\`)
- :ref:\`OpType\<enum_VisualShaderNodeVectorBase_OpType\>\`
  **get_op_type**()

A vector type that this operation is performed on.
:::
:::::::
::::::::
