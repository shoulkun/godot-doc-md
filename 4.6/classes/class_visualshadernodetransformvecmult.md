:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodetransformvecmult .section}
[]{#class-visualshadernodetransformvecmult}

# VisualShaderNodeTransformVecMult

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Multiplies a :ref:\`Transform3D\<class_Transform3D\>\` and a
:ref:\`Vector3\<class_Vector3\>\` within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

A multiplication operation on a transform (4×4 matrix) and a vector,
with support for different multiplication operators.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------------------- ------------------------------------------------------------------------------- -------------------------
  :ref:\`Operator\<enum_VisualShaderNodeTransformVecMult_Operator\>\`   :ref:\`operator\<class_VisualShaderNodeTransformVecMult_property_operator\>\`   `0`{.docutils .literal}
  --------------------------------------------------------------------- ------------------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Operator**:
:ref:\`🔗\<enum_VisualShaderNodeTransformVecMult_Operator\>\`

:ref:\`Operator\<enum_VisualShaderNodeTransformVecMult_Operator\>\`
**OP_AxB** = `0`{.docutils .literal}

Multiplies transform `a`{.docutils .literal} by the vector `b`{.docutils
.literal}.

:ref:\`Operator\<enum_VisualShaderNodeTransformVecMult_Operator\>\`
**OP_BxA** = `1`{.docutils .literal}

Multiplies vector `b`{.docutils .literal} by the transform `a`{.docutils
.literal}.

:ref:\`Operator\<enum_VisualShaderNodeTransformVecMult_Operator\>\`
**OP_3x3_AxB** = `2`{.docutils .literal}

Multiplies transform `a`{.docutils .literal} by the vector `b`{.docutils
.literal}, skipping the last row and column of the transform.

:ref:\`Operator\<enum_VisualShaderNodeTransformVecMult_Operator\>\`
**OP_3x3_BxA** = `3`{.docutils .literal}

Multiplies vector `b`{.docutils .literal} by the transform `a`{.docutils
.literal}, skipping the last row and column of the transform.

:ref:\`Operator\<enum_VisualShaderNodeTransformVecMult_Operator\>\`
**OP_MAX** = `4`{.docutils .literal}

Represents the size of the
:ref:\`Operator\<enum_VisualShaderNodeTransformVecMult_Operator\>\`
enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Operator\<enum_VisualShaderNodeTransformVecMult_Operator\>\`
**operator** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeTransformVecMult_property_operator\>\`

- \|void\| **set_operator**(value:
  :ref:\`Operator\<enum_VisualShaderNodeTransformVecMult_Operator\>\`)
- :ref:\`Operator\<enum_VisualShaderNodeTransformVecMult_Operator\>\`
  **get_operator**()

The multiplication type to be performed.
:::
:::::::
::::::::
