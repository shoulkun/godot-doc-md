:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodetransformop .section}
[]{#class-visualshadernodetransformop}

# VisualShaderNodeTransformOp

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A :ref:\`Transform3D\<class_Transform3D\>\` operator to be used within
the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

Applies
:ref:\`operator\<class_VisualShaderNodeTransformOp_property_operator\>\`
to two transform (4×4 matrices) inputs.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------- -------------------------------------------------------------------------- -------------------------
  :ref:\`Operator\<enum_VisualShaderNodeTransformOp_Operator\>\`   :ref:\`operator\<class_VisualShaderNodeTransformOp_property_operator\>\`   `0`{.docutils .literal}
  ---------------------------------------------------------------- -------------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Operator**:
:ref:\`🔗\<enum_VisualShaderNodeTransformOp_Operator\>\`

:ref:\`Operator\<enum_VisualShaderNodeTransformOp_Operator\>\`
**OP_AxB** = `0`{.docutils .literal}

Multiplies transform `a`{.docutils .literal} by the transform
`b`{.docutils .literal}.

:ref:\`Operator\<enum_VisualShaderNodeTransformOp_Operator\>\`
**OP_BxA** = `1`{.docutils .literal}

Multiplies transform `b`{.docutils .literal} by the transform
`a`{.docutils .literal}.

:ref:\`Operator\<enum_VisualShaderNodeTransformOp_Operator\>\`
**OP_AxB_COMP** = `2`{.docutils .literal}

Performs a component-wise multiplication of transform `a`{.docutils
.literal} by the transform `b`{.docutils .literal}.

:ref:\`Operator\<enum_VisualShaderNodeTransformOp_Operator\>\`
**OP_BxA_COMP** = `3`{.docutils .literal}

Performs a component-wise multiplication of transform `b`{.docutils
.literal} by the transform `a`{.docutils .literal}.

:ref:\`Operator\<enum_VisualShaderNodeTransformOp_Operator\>\`
**OP_ADD** = `4`{.docutils .literal}

Adds two transforms.

:ref:\`Operator\<enum_VisualShaderNodeTransformOp_Operator\>\`
**OP_A_MINUS_B** = `5`{.docutils .literal}

Subtracts the transform `a`{.docutils .literal} from the transform
`b`{.docutils .literal}.

:ref:\`Operator\<enum_VisualShaderNodeTransformOp_Operator\>\`
**OP_B_MINUS_A** = `6`{.docutils .literal}

Subtracts the transform `b`{.docutils .literal} from the transform
`a`{.docutils .literal}.

:ref:\`Operator\<enum_VisualShaderNodeTransformOp_Operator\>\`
**OP_A_DIV_B** = `7`{.docutils .literal}

Divides the transform `a`{.docutils .literal} by the transform
`b`{.docutils .literal}.

:ref:\`Operator\<enum_VisualShaderNodeTransformOp_Operator\>\`
**OP_B_DIV_A** = `8`{.docutils .literal}

Divides the transform `b`{.docutils .literal} by the transform
`a`{.docutils .literal}.

:ref:\`Operator\<enum_VisualShaderNodeTransformOp_Operator\>\`
**OP_MAX** = `9`{.docutils .literal}

Represents the size of the
:ref:\`Operator\<enum_VisualShaderNodeTransformOp_Operator\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Operator\<enum_VisualShaderNodeTransformOp_Operator\>\`
**operator** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeTransformOp_property_operator\>\`

- \|void\| **set_operator**(value:
  :ref:\`Operator\<enum_VisualShaderNodeTransformOp_Operator\>\`)
- :ref:\`Operator\<enum_VisualShaderNodeTransformOp_Operator\>\`
  **get_operator**()

The type of the operation to be performed on the transforms.
:::
:::::::
::::::::
