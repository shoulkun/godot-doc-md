:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodevectorfunc .section}
[]{#class-visualshadernodevectorfunc}

# VisualShaderNodeVectorFunc

**Inherits:**
:ref:\`VisualShaderNodeVectorBase\<class_VisualShaderNodeVectorBase\>\`
**\<** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A vector function to be used within the visual shader graph.

::: {#description .classref-introduction-group .section}
## Description

A visual shader node able to perform different functions using vectors.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------------- ------------------------------------------------------------------------- -------------------------
  :ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`   :ref:\`function\<class_VisualShaderNodeVectorFunc_property_function\>\`   `0`{.docutils .literal}
  --------------------------------------------------------------- ------------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Function**:
:ref:\`🔗\<enum_VisualShaderNodeVectorFunc_Function\>\`

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_NORMALIZE** = `0`{.docutils .literal}

Normalizes the vector so that it has a length of `1`{.docutils .literal}
but points in the same direction.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_SATURATE** = `1`{.docutils .literal}

Clamps the value between `0.0`{.docutils .literal} and `1.0`{.docutils
.literal}.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_NEGATE** = `2`{.docutils .literal}

Returns the opposite value of the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_RECIPROCAL** = `3`{.docutils .literal}

Returns `1/vector`{.docutils .literal}.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_ABS** = `4`{.docutils .literal}

Returns the absolute value of the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_ACOS** = `5`{.docutils .literal}

Returns the arc-cosine of the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_ACOSH** = `6`{.docutils .literal}

Returns the inverse hyperbolic cosine of the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_ASIN** = `7`{.docutils .literal}

Returns the arc-sine of the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_ASINH** = `8`{.docutils .literal}

Returns the inverse hyperbolic sine of the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_ATAN** = `9`{.docutils .literal}

Returns the arc-tangent of the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_ATANH** = `10`{.docutils .literal}

Returns the inverse hyperbolic tangent of the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_CEIL** = `11`{.docutils .literal}

Finds the nearest integer that is greater than or equal to the
parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_COS** = `12`{.docutils .literal}

Returns the cosine of the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_COSH** = `13`{.docutils .literal}

Returns the hyperbolic cosine of the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_DEGREES** = `14`{.docutils .literal}

Converts a quantity in radians to degrees.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_EXP** = `15`{.docutils .literal}

Base-e Exponential.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_EXP2** = `16`{.docutils .literal}

Base-2 Exponential.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_FLOOR** = `17`{.docutils .literal}

Finds the nearest integer less than or equal to the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_FRACT** = `18`{.docutils .literal}

Computes the fractional part of the argument.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_INVERSE_SQRT** = `19`{.docutils .literal}

Returns the inverse of the square root of the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_LOG** = `20`{.docutils .literal}

Natural logarithm.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_LOG2** = `21`{.docutils .literal}

Base-2 logarithm.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_RADIANS** = `22`{.docutils .literal}

Converts a quantity in degrees to radians.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_ROUND** = `23`{.docutils .literal}

Finds the nearest integer to the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_ROUNDEVEN** = `24`{.docutils .literal}

Finds the nearest even integer to the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_SIGN** = `25`{.docutils .literal}

Extracts the sign of the parameter, i.e. returns [`-1`{.docutils
.literal}](.pre) if the parameter is negative, `1`{.docutils .literal}
if it\'s positive and `0`{.docutils .literal} otherwise.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_SIN** = `26`{.docutils .literal}

Returns the sine of the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_SINH** = `27`{.docutils .literal}

Returns the hyperbolic sine of the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_SQRT** = `28`{.docutils .literal}

Returns the square root of the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_TAN** = `29`{.docutils .literal}

Returns the tangent of the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_TANH** = `30`{.docutils .literal}

Returns the hyperbolic tangent of the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_TRUNC** = `31`{.docutils .literal}

Returns a value equal to the nearest integer to the parameter whose
absolute value is not larger than the absolute value of the parameter.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_ONEMINUS** = `32`{.docutils .literal}

Returns `1.0 - vector`{.docutils .literal}.

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**FUNC_MAX** = `33`{.docutils .literal}

Represents the size of the
:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
**function** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeVectorFunc_property_function\>\`

- \|void\| **set_function**(value:
  :ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`)
- :ref:\`Function\<enum_VisualShaderNodeVectorFunc_Function\>\`
  **get_function**()

The function to be performed.
:::
:::::::
::::::::
