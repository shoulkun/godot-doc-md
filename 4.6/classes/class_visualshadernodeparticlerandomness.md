:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodeparticlerandomness .section}
[]{#class-visualshadernodeparticlerandomness}

# VisualShaderNodeParticleRandomness

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Visual shader node for randomizing particle values.

::: {#description .classref-introduction-group .section}
## Description

Randomness node will output pseudo-random values of the given type based
on the specified minimum and maximum values.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------- ------------------------------------------------------------------------------- -------------------------
  :ref:\`OpType\<enum_VisualShaderNodeParticleRandomness_OpType\>\`   :ref:\`op_type\<class_VisualShaderNodeParticleRandomness_property_op_type\>\`   `0`{.docutils .literal}
  ------------------------------------------------------------------- ------------------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **OpType**:
:ref:\`🔗\<enum_VisualShaderNodeParticleRandomness_OpType\>\`

:ref:\`OpType\<enum_VisualShaderNodeParticleRandomness_OpType\>\`
**OP_TYPE_SCALAR** = `0`{.docutils .literal}

A floating-point scalar.

:ref:\`OpType\<enum_VisualShaderNodeParticleRandomness_OpType\>\`
**OP_TYPE_VECTOR_2D** = `1`{.docutils .literal}

A 2D vector type.

:ref:\`OpType\<enum_VisualShaderNodeParticleRandomness_OpType\>\`
**OP_TYPE_VECTOR_3D** = `2`{.docutils .literal}

A 3D vector type.

:ref:\`OpType\<enum_VisualShaderNodeParticleRandomness_OpType\>\`
**OP_TYPE_VECTOR_4D** = `3`{.docutils .literal}

A 4D vector type.

:ref:\`OpType\<enum_VisualShaderNodeParticleRandomness_OpType\>\`
**OP_TYPE_MAX** = `4`{.docutils .literal}

Represents the size of the
:ref:\`OpType\<enum_VisualShaderNodeParticleRandomness_OpType\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`OpType\<enum_VisualShaderNodeParticleRandomness_OpType\>\`
**op_type** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeParticleRandomness_property_op_type\>\`

- \|void\| **set_op_type**(value:
  :ref:\`OpType\<enum_VisualShaderNodeParticleRandomness_OpType\>\`)
- :ref:\`OpType\<enum_VisualShaderNodeParticleRandomness_OpType\>\`
  **get_op_type**()

A type of operands and returned value.
:::
:::::::
::::::::
