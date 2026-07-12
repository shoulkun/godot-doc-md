:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodederivativefunc .section}
[]{#class-visualshadernodederivativefunc}

# VisualShaderNodeDerivativeFunc

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Calculates a derivative within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

This node is only available in `Fragment`{.docutils .literal} and
`Light`{.docutils .literal} visual shaders.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------------------- ------------------------------------------------------------------------------- -------------------------
  :ref:\`Function\<enum_VisualShaderNodeDerivativeFunc_Function\>\`     :ref:\`function\<class_VisualShaderNodeDerivativeFunc_property_function\>\`     `0`{.docutils .literal}
  :ref:\`OpType\<enum_VisualShaderNodeDerivativeFunc_OpType\>\`         :ref:\`op_type\<class_VisualShaderNodeDerivativeFunc_property_op_type\>\`       `0`{.docutils .literal}
  :ref:\`Precision\<enum_VisualShaderNodeDerivativeFunc_Precision\>\`   :ref:\`precision\<class_VisualShaderNodeDerivativeFunc_property_precision\>\`   `0`{.docutils .literal}
  --------------------------------------------------------------------- ------------------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **OpType**:
:ref:\`🔗\<enum_VisualShaderNodeDerivativeFunc_OpType\>\`

:ref:\`OpType\<enum_VisualShaderNodeDerivativeFunc_OpType\>\`
**OP_TYPE_SCALAR** = `0`{.docutils .literal}

A floating-point scalar.

:ref:\`OpType\<enum_VisualShaderNodeDerivativeFunc_OpType\>\`
**OP_TYPE_VECTOR_2D** = `1`{.docutils .literal}

A 2D vector type.

:ref:\`OpType\<enum_VisualShaderNodeDerivativeFunc_OpType\>\`
**OP_TYPE_VECTOR_3D** = `2`{.docutils .literal}

A 3D vector type.

:ref:\`OpType\<enum_VisualShaderNodeDerivativeFunc_OpType\>\`
**OP_TYPE_VECTOR_4D** = `3`{.docutils .literal}

A 4D vector type.

:ref:\`OpType\<enum_VisualShaderNodeDerivativeFunc_OpType\>\`
**OP_TYPE_MAX** = `4`{.docutils .literal}

Represents the size of the
:ref:\`OpType\<enum_VisualShaderNodeDerivativeFunc_OpType\>\` enum.

------------------------------------------------------------------------

enum **Function**:
:ref:\`🔗\<enum_VisualShaderNodeDerivativeFunc_Function\>\`

:ref:\`Function\<enum_VisualShaderNodeDerivativeFunc_Function\>\`
**FUNC_SUM** = `0`{.docutils .literal}

Sum of absolute derivative in `x`{.docutils .literal} and `y`{.docutils
.literal}.

:ref:\`Function\<enum_VisualShaderNodeDerivativeFunc_Function\>\`
**FUNC_X** = `1`{.docutils .literal}

Derivative in `x`{.docutils .literal} using local differencing.

:ref:\`Function\<enum_VisualShaderNodeDerivativeFunc_Function\>\`
**FUNC_Y** = `2`{.docutils .literal}

Derivative in `y`{.docutils .literal} using local differencing.

:ref:\`Function\<enum_VisualShaderNodeDerivativeFunc_Function\>\`
**FUNC_MAX** = `3`{.docutils .literal}

Represents the size of the
:ref:\`Function\<enum_VisualShaderNodeDerivativeFunc_Function\>\` enum.

------------------------------------------------------------------------

enum **Precision**:
:ref:\`🔗\<enum_VisualShaderNodeDerivativeFunc_Precision\>\`

:ref:\`Precision\<enum_VisualShaderNodeDerivativeFunc_Precision\>\`
**PRECISION_NONE** = `0`{.docutils .literal}

No precision is specified, the GPU driver is allowed to use whatever
level of precision it chooses. This is the default option and is
equivalent to using `dFdx()`{.docutils .literal} or `dFdy()`{.docutils
.literal} in text shaders.

:ref:\`Precision\<enum_VisualShaderNodeDerivativeFunc_Precision\>\`
**PRECISION_COARSE** = `1`{.docutils .literal}

The derivative will be calculated using the current fragment\'s
neighbors (which may not include the current fragment). This tends to be
faster than using
:ref:\`PRECISION_FINE\<class_VisualShaderNodeDerivativeFunc_constant_PRECISION_FINE\>\`,
but may not be suitable when more precision is needed. This is
equivalent to using `dFdxCoarse()`{.docutils .literal} or
`dFdyCoarse()`{.docutils .literal} in text shaders.

:ref:\`Precision\<enum_VisualShaderNodeDerivativeFunc_Precision\>\`
**PRECISION_FINE** = `2`{.docutils .literal}

The derivative will be calculated using the current fragment and its
immediate neighbors. This tends to be slower than using
:ref:\`PRECISION_COARSE\<class_VisualShaderNodeDerivativeFunc_constant_PRECISION_COARSE\>\`,
but may be necessary when more precision is needed. This is equivalent
to using `dFdxFine()`{.docutils .literal} or `dFdyFine()`{.docutils
.literal} in text shaders.

:ref:\`Precision\<enum_VisualShaderNodeDerivativeFunc_Precision\>\`
**PRECISION_MAX** = `3`{.docutils .literal}

Represents the size of the
:ref:\`Precision\<enum_VisualShaderNodeDerivativeFunc_Precision\>\`
enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Function\<enum_VisualShaderNodeDerivativeFunc_Function\>\`
**function** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeDerivativeFunc_property_function\>\`

- \|void\| **set_function**(value:
  :ref:\`Function\<enum_VisualShaderNodeDerivativeFunc_Function\>\`)
- :ref:\`Function\<enum_VisualShaderNodeDerivativeFunc_Function\>\`
  **get_function**()

A derivative function type.

------------------------------------------------------------------------

:ref:\`OpType\<enum_VisualShaderNodeDerivativeFunc_OpType\>\`
**op_type** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeDerivativeFunc_property_op_type\>\`

- \|void\| **set_op_type**(value:
  :ref:\`OpType\<enum_VisualShaderNodeDerivativeFunc_OpType\>\`)
- :ref:\`OpType\<enum_VisualShaderNodeDerivativeFunc_OpType\>\`
  **get_op_type**()

A type of operands and returned value.

------------------------------------------------------------------------

:ref:\`Precision\<enum_VisualShaderNodeDerivativeFunc_Precision\>\`
**precision** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeDerivativeFunc_property_precision\>\`

- \|void\| **set_precision**(value:
  :ref:\`Precision\<enum_VisualShaderNodeDerivativeFunc_Precision\>\`)
- :ref:\`Precision\<enum_VisualShaderNodeDerivativeFunc_Precision\>\`
  **get_precision**()

Sets the level of precision to use for the derivative function. When
using the Compatibility renderer, this setting has no effect.
:::
:::::::
::::::::
