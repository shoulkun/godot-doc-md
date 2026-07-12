:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodefloatfunc .section}
[]{#class-visualshadernodefloatfunc}

# VisualShaderNodeFloatFunc

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A scalar floating-point function to be used within the visual shader
graph.

::: {#description .classref-introduction-group .section}
## Description

Accept a floating-point scalar (`x`{.docutils .literal}) to the input
port and transform it according to
:ref:\`function\<class_VisualShaderNodeFloatFunc_property_function\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------------- ------------------------------------------------------------------------ --------------------------
  :ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`   :ref:\`function\<class_VisualShaderNodeFloatFunc_property_function\>\`   `13`{.docutils .literal}
  -------------------------------------------------------------- ------------------------------------------------------------------------ --------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Function**:
:ref:\`🔗\<enum_VisualShaderNodeFloatFunc_Function\>\`

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_SIN** = `0`{.docutils .literal}

Returns the sine of the parameter. Translates to `sin(x)`{.docutils
.literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_COS** = `1`{.docutils .literal}

Returns the cosine of the parameter. Translates to `cos(x)`{.docutils
.literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_TAN** = `2`{.docutils .literal}

Returns the tangent of the parameter. Translates to `tan(x)`{.docutils
.literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_ASIN** = `3`{.docutils .literal}

Returns the arc-sine of the parameter. Translates to `asin(x)`{.docutils
.literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_ACOS** = `4`{.docutils .literal}

Returns the arc-cosine of the parameter. Translates to
`acos(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_ATAN** = `5`{.docutils .literal}

Returns the arc-tangent of the parameter. Translates to
`atan(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_SINH** = `6`{.docutils .literal}

Returns the hyperbolic sine of the parameter. Translates to
`sinh(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_COSH** = `7`{.docutils .literal}

Returns the hyperbolic cosine of the parameter. Translates to
`cosh(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_TANH** = `8`{.docutils .literal}

Returns the hyperbolic tangent of the parameter. Translates to
`tanh(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_LOG** = `9`{.docutils .literal}

Returns the natural logarithm of the parameter. Translates to
`log(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_EXP** = `10`{.docutils .literal}

Returns the natural exponentiation of the parameter. Translates to
`exp(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_SQRT** = `11`{.docutils .literal}

Returns the square root of the parameter. Translates to
`sqrt(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_ABS** = `12`{.docutils .literal}

Returns the absolute value of the parameter. Translates to
`abs(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_SIGN** = `13`{.docutils .literal}

Extracts the sign of the parameter. Translates to `sign(x)`{.docutils
.literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_FLOOR** = `14`{.docutils .literal}

Finds the nearest integer less than or equal to the parameter.
Translates to `floor(x)`{.docutils .literal} in the Godot Shader
Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_ROUND** = `15`{.docutils .literal}

Finds the nearest integer to the parameter. Translates to
`round(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_CEIL** = `16`{.docutils .literal}

Finds the nearest integer that is greater than or equal to the
parameter. Translates to `ceil(x)`{.docutils .literal} in the Godot
Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_FRACT** = `17`{.docutils .literal}

Computes the fractional part of the argument. Translates to
`fract(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_SATURATE** = `18`{.docutils .literal}

Clamps the value between `0.0`{.docutils .literal} and `1.0`{.docutils
.literal} using `min(max(x, 0.0), 1.0)`{.docutils .literal}.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_NEGATE** = `19`{.docutils .literal}

Negates the `x`{.docutils .literal} using [`-(x)`{.docutils
.literal}](.pre).

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_ACOSH** = `20`{.docutils .literal}

Returns the arc-hyperbolic-cosine of the parameter. Translates to
`acosh(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_ASINH** = `21`{.docutils .literal}

Returns the arc-hyperbolic-sine of the parameter. Translates to
`asinh(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_ATANH** = `22`{.docutils .literal}

Returns the arc-hyperbolic-tangent of the parameter. Translates to
`atanh(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_DEGREES** = `23`{.docutils .literal}

Convert a quantity in radians to degrees. Translates to
`degrees(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_EXP2** = `24`{.docutils .literal}

Returns 2 raised by the power of the parameter. Translates to
`exp2(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_INVERSE_SQRT** = `25`{.docutils .literal}

Returns the inverse of the square root of the parameter. Translates to
`inversesqrt(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_LOG2** = `26`{.docutils .literal}

Returns the base 2 logarithm of the parameter. Translates to
`log2(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_RADIANS** = `27`{.docutils .literal}

Convert a quantity in degrees to radians. Translates to
`radians(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_RECIPROCAL** = `28`{.docutils .literal}

Finds reciprocal value of dividing 1 by `x`{.docutils .literal} (i.e.
`1 / x`{.docutils .literal}).

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_ROUNDEVEN** = `29`{.docutils .literal}

Finds the nearest even integer to the parameter. Translates to
`roundEven(x)`{.docutils .literal} in the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_TRUNC** = `30`{.docutils .literal}

Returns a value equal to the nearest integer to `x`{.docutils .literal}
whose absolute value is not larger than the absolute value of
`x`{.docutils .literal}. Translates to `trunc(x)`{.docutils .literal} in
the Godot Shader Language.

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_ONEMINUS** = `31`{.docutils .literal}

Subtracts scalar `x`{.docutils .literal} from 1 (i.e. `1 - x`{.docutils
.literal}).

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**FUNC_MAX** = `32`{.docutils .literal}

Represents the size of the
:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
**function** = `13`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeFloatFunc_property_function\>\`

- \|void\| **set_function**(value:
  :ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`)
- :ref:\`Function\<enum_VisualShaderNodeFloatFunc_Function\>\`
  **get_function**()

A function to be applied to the scalar.
:::
:::::::
::::::::
