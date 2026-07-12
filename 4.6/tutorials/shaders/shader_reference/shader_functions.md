::::::::::::::::::: {#built-in-functions .document}
[]{#doc-shader-functions}

# Built-in functions {#built-in-functions .title}

Godot supports a large number of built-in functions, conforming roughly
to the GLSL ES 3.0 specification.

::: {.admonition .note}
Note

The following type aliases only used in documentation to reduce
repetitive function declarations. They can each refer to any of several
actual types.

  -----------------------------------------------------------------------------
  alias             actual types                            glsl documentation
                                                            alias
  ----------------- --------------------------------------- -------------------
  vec_type          float, vec2, vec3, or vec4              genType

  vec_int_type      int, ivec2, ivec3, or ivec4             genIType

  vec_uint_type     uint, uvec2, uvec3, or uvec4            genUType

  vec_bool_type     bool, bvec2, bvec3, or bvec4            genBType

  mat_type          mat2, mat3, or mat4                     mat

  gvec4_type        vec4, ivec4, or uvec4                   gvec4

  gsampler2D        sampler2D, isampler2D, or uSampler2D    gsampler2D

  gsampler2DArray   sampler2DArray, isampler2DArray, or     gsampler2DArray
                    uSampler2DArray                         

  gsampler3D        sampler3D, isampler3D, or uSampler3D    gsampler3D
  -----------------------------------------------------------------------------

If any of these are specified for multiple parameters, they must all be
the same type unless otherwise noted.
:::

::: {#shading-componentwise .admonition .note}
Note

Many functions that accept one or more vectors or matrices perform the
described function on each component of the vector/matrix. Some
examples:

  Operation                                                                                                    Equivalent Scalar Operation
  ------------------------------------------------------------------------------------------------------------ -------------------------------------------------------------
  `sqrt(vec2(4, 64))`{.docutils .literal}                                                                      `vec2(sqrt(4), sqrt(64))`{.docutils .literal}
  `min(vec2(3, 4), 1)`{.docutils .literal}                                                                     `vec2(min(3, 1), min(4, 1))`{.docutils .literal}
  `min(vec3(1, 2, `{.docutils .literal}[`3),vec3(5,`{.docutils .literal}](.pre)` 1, 3))`{.docutils .literal}   `vec3(min(1, 5), min(2, 1), min(3, 3))`{.docutils .literal}
  `pow(vec3(3, 8, 5 ), 2)`{.docutils .literal}                                                                 `vec3(pow(3, 2), pow(8, 2), pow(5, 2))`{.docutils .literal}
  `pow(vec3(3, 8, 5), vec3(1, 2, 4))`{.docutils .literal}                                                      `vec3(pow(3, 1), pow(8, 2), pow(5, 4))`{.docutils .literal}

The [GLSL Language
Specification](http://www.opengl.org/registry/doc/GLSLangSpec.4.30.6.pdf){.reference
.external} says under section 5.10 Vector and Matrix Operations:

> With a few exceptions, operations are component-wise. Usually, when an
> operator operates on a vector or matrix, it is operating independently
> on each component of the vector or matrix, in a component-wise
> fashion. \[\...\] The exceptions are matrix multiplied by vector,
> vector multiplied by matrix, and matrix multiplied by matrix. These do
> not operate component-wise, but rather perform the correct linear
> algebraic multiply.
:::

These function descriptions are adapted and modified from [official
OpenGL
documentation](https://registry.khronos.org/OpenGL-Refpages/gl4/){.reference
.external} originally published by Khronos Group under the [Open
Publication License](https://opencontent.org/openpub){.reference
.external}. Each function description links to the corresponding
official OpenGL documentation. Modification history for this page can be
found on
[GitHub](https://github.com/godotengine/godot-docs/blob/master/tutorials/shaders/shader_reference/shader_functions.rst){.reference
.external}.

------------------------------------------------------------------------

:::: {#trigonometric-functions .classref-reftable-group .section}
# Trigonometric functions

+----------------------------------+------------------------------------------------------+-----------------------+
| Return Type                      | Function                                             | Description / Return  |
|                                  |                                                      | value                 |
+==================================+======================================================+=======================+
| \|vec_type\|                     | :ref:\`radians\<shader_func_radians\>\`(\|vec_type\| | Convert degrees to    |
|                                  | degrees)                                             | radians.              |
+----------------------------------+------------------------------------------------------+-----------------------+
| \|vec_type\|                     | :ref:\`degrees\<shader_func_degrees\>\`(\|vec_type\| | Convert radians to    |
|                                  | radians)                                             | degrees.              |
+----------------------------------+------------------------------------------------------+-----------------------+
| \|vec_type\|                     | :ref:\`sin\<shader_func_sin\>\`(\|vec_type\| x)      | Sine.                 |
+----------------------------------+------------------------------------------------------+-----------------------+
| \|vec_type\|                     | :ref:\`cos\<shader_func_cos\>\`(\|vec_type\| x)      | Cosine.               |
+----------------------------------+------------------------------------------------------+-----------------------+
| \|vec_type\|                     | :ref:\`tan\<shader_func_tan\>\`(\|vec_type\| x)      | Tangent.              |
+----------------------------------+------------------------------------------------------+-----------------------+
| \|vec_type\|                     | :ref:\`asin\<shader_func_asin\>\`(\|vec_type\| x)    | Arc sine.             |
+----------------------------------+------------------------------------------------------+-----------------------+
| \|vec_type\|                     | :ref:\`acos\<shader_func_acos\>\`(\|vec_type\| x)    | Arc cosine.           |
+----------------------------------+------------------------------------------------------+-----------------------+
| ::::: {.first .last .line-block} | ::::: {.first .last .line-block}                     | Arc tangent.          |
| ::: line                         | ::: line                                             |                       |
| \|vec_type\|                     | :ref:\`atan\<shader_func_atan\>\`(\|vec_type\|       |                       |
| :::                              | y_over_x)                                            |                       |
|                                  | :::                                                  |                       |
| ::: line                         |                                                      |                       |
| \|vec_type\|                     | ::: line                                             |                       |
| :::                              | :ref:\`atan\<shader_func_atan2\>\`(\|vec_type\| y,   |                       |
| :::::                            | \|vec_type\| x)                                      |                       |
|                                  | :::                                                  |                       |
|                                  | :::::                                                |                       |
+----------------------------------+------------------------------------------------------+-----------------------+
| \|vec_type\|                     | :ref:\`sinh\<shader_func_sinh\>\`(\|vec_type\| x)    | Hyperbolic sine.      |
+----------------------------------+------------------------------------------------------+-----------------------+
| \|vec_type\|                     | :ref:\`cosh\<shader_func_cosh\>\`(\|vec_type\| x)    | Hyperbolic cosine.    |
+----------------------------------+------------------------------------------------------+-----------------------+
| \|vec_type\|                     | :ref:\`tanh\<shader_func_tanh\>\`(\|vec_type\| x)    | Hyperbolic tangent.   |
+----------------------------------+------------------------------------------------------+-----------------------+
| \|vec_type\|                     | :ref:\`asinh\<shader_func_asinh\>\`(\|vec_type\| x)  | Arc hyperbolic sine.  |
+----------------------------------+------------------------------------------------------+-----------------------+
| \|vec_type\|                     | :ref:\`acosh\<shader_func_acosh\>\`(\|vec_type\| x)  | Arc hyperbolic        |
|                                  |                                                      | cosine.               |
+----------------------------------+------------------------------------------------------+-----------------------+
| \|vec_type\|                     | :ref:\`atanh\<shader_func_atanh\>\`(\|vec_type\| x)  | Arc hyperbolic        |
|                                  |                                                      | tangent.              |
+----------------------------------+------------------------------------------------------+-----------------------+

::: {#trigonometric-function-descriptions .classref-descriptions-group .section}
## Trigonometric function descriptions

\|vec_type\| **radians**(\|vec_type\| degrees)
:ref:\`🔗\<shader_func_radians\>\`

> \|componentwise\|
>
> Converts a quantity specified in degrees into radians, with the
> formula `degrees * (PI / 180)`{.docutils .literal}.
>
>   ---------------- ---------------------------------------------------------------
>   param degrees:   The quantity, in degrees, to be converted to radians.
>   return:          The input `degrees`{.docutils .literal} converted to radians.
>   ---------------- ---------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/radians.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/radians.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **degrees**(\|vec_type\| radians)
:ref:\`🔗\<shader_func_degrees\>\`

> \|componentwise\|
>
> Converts a quantity specified in radians into degrees, with the
> formula `radians * (180 / PI)`{.docutils .literal}
>
>   ---------------- ---------------------------------------------------------------
>   param radians:   The quantity, in radians, to be converted to degrees.
>   return:          The input `radians`{.docutils .literal} converted to degrees.
>   ---------------- ---------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/degrees.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/degrees.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **sin**(\|vec_type\| angle) :ref:\`🔗\<shader_func_sin\>\`

> \|componentwise\|
>
> Returns the trigonometric sine of `angle`{.docutils .literal}.
>
>   -------------- --------------------------------------------------------
>   param angle:   The quantity, in radians, of which to return the sine.
>   return:        The sine of `angle`{.docutils .literal}.
>   -------------- --------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/sin.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/sin.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **cos**(\|vec_type\| angle) :ref:\`🔗\<shader_func_cos\>\`

> \|componentwise\|
>
> Returns the trigonometric cosine of `angle`{.docutils .literal}.
>
>   -------------- ----------------------------------------------------------
>   param angle:   The quantity, in radians, of which to return the cosine.
>   return:        The cosine of `angle`{.docutils .literal}.
>   -------------- ----------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/cos.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/cos.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **tan**(\|vec_type\| angle) :ref:\`🔗\<shader_func_tan\>\`

> \|componentwise\|
>
> Returns the trigonometric tangent of `angle`{.docutils .literal}.
>
>   -------------- -----------------------------------------------------------
>   param angle:   The quantity, in radians, of which to return the tangent.
>   return:        The tangent of `angle`{.docutils .literal}.
>   -------------- -----------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/tan.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/tan.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **asin**(\|vec_type\| x) :ref:\`🔗\<shader_func_asin\>\`

> \|componentwise\|
>
> Arc sine, or inverse sine. Calculates the angle whose sine is
> `x`{.docutils .literal} and is in the range [`[-PI/2,`{.docutils
> .literal}](.pre)` PI/2]`{.docutils .literal}. The result is undefined
> if `x < `{.docutils .literal}[`-1`{.docutils .literal}](.pre) or
> `x > 1`{.docutils .literal}.
>
>   ---------- ----------------------------------------------------------------
>   param x:   The value whose arc sine to return.
>   return:    The angle whose trigonometric sine is `x`{.docutils .literal}.
>   ---------- ----------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/asin.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/asin.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **acos**(\|vec_type\| x) :ref:\`🔗\<shader_func_acos\>\`

> \|componentwise\|
>
> Arc cosine, or inverse cosine. Calculates the angle whose cosine is
> `x`{.docutils .literal} and is in the range `[0, PI]`{.docutils
> .literal}.
>
> The result is undefined if `x < `{.docutils .literal}[`-1`{.docutils
> .literal}](.pre) or `x > 1`{.docutils .literal}.
>
>   ---------- ------------------------------------------------------------------
>   param x:   The value whose arc cosine to return.
>   return:    The angle whose trigonometric cosine is `x`{.docutils .literal}.
>   ---------- ------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/acos.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/acos.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **atan**(\|vec_type\| y_over_x)
:ref:\`🔗\<shader_func_atan\>\`

> \|componentwise\|
>
> Calculates the arc tangent given a tangent value of `y/x`{.docutils
> .literal}.
>
> ::: {.admonition .note}
> Note
>
> Because of the sign ambiguity, the function cannot determine with
> certainty in which quadrant the angle falls only by its tangent value.
> If you need to know the quadrant, use :ref:\`atan(vec_type y, vec_type
> x)\<shader_func_atan2\>\`.
> :::
>
>   ----------------- --------------------------------------------------------------------------------------------------------------------------------------------------------
>   param y_over_x:   The fraction whose arc tangent to return.
>   return:           The trigonometric arc-tangent of `y_over_x`{.docutils .literal} and is in the range [`[-PI/2,`{.docutils .literal}](.pre)` PI/2]`{.docutils .literal}.
>   ----------------- --------------------------------------------------------------------------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/atan.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/atan.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **atan**(\|vec_type\| y, \|vec_type\| x)
:ref:\`🔗\<shader_func_atan2\>\`

> \|componentwise\|
>
> Calculates the arc tangent given a numerator and denominator. The
> signs of `y`{.docutils .literal} and `x`{.docutils .literal} are used
> to determine the quadrant that the angle lies in. The result is
> undefined if `x == 0`{.docutils .literal}.
>
> Equivalent to :ref:\`atan2() \<class_@GlobalScope_method_atan2\>\` in
> GDScript.
>
>   ---------- -----------------------------------------------------------------------------------------------------------------------------------------------
>   param y:   The numerator of the fraction whose arc tangent to return.
>   param x:   The denominator of the fraction whose arc tangent to return.
>   return:    The trigonometric arc tangent of `y/x`{.docutils .literal} and is in the range [`[-PI,`{.docutils .literal}](.pre)` PI]`{.docutils .literal}.
>   ---------- -----------------------------------------------------------------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/atan.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/atan.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **sinh**(\|vec_type\| x) :ref:\`🔗\<shader_func_sinh\>\`

> \|componentwise\|
>
> Calculates the hyperbolic sine using `(e^x - `{.docutils
> .literal}[`e^-x)/2`{.docutils .literal}](.pre).
>
>   ---------- -------------------------------------------------
>   param x:   The value whose hyperbolic sine to return.
>   return:    The hyperbolic sine of `x`{.docutils .literal}.
>   ---------- -------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/sinh.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/sinh.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **cosh**(\|vec_type\| x) :ref:\`🔗\<shader_func_cosh\>\`

> \|componentwise\|
>
> Calculates the hyperbolic cosine using `(e^x + `{.docutils
> .literal}[`e^-x)/2`{.docutils .literal}](.pre).
>
>   ---------- ---------------------------------------------------
>   param x:   The value whose hyperbolic cosine to return.
>   return:    The hyperbolic cosine of `x`{.docutils .literal}.
>   ---------- ---------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/cosh.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/cosh.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **tanh**(\|vec_type\| x) :ref:\`🔗\<shader_func_tanh\>\`

> \|componentwise\|
>
> Calculates the hyperbolic tangent using [`sinh(x)/cosh(x)`{.docutils
> .literal}](.pre).
>
>   ---------- ----------------------------------------------------
>   param x:   The value whose hyperbolic tangent to return.
>   return:    The hyperbolic tangent of `x`{.docutils .literal}.
>   ---------- ----------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/tanh.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/tanh.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **asinh**(\|vec_type\| x) :ref:\`🔗\<shader_func_asinh\>\`

> \|componentwise\|
>
> Calculates the arc hyperbolic sine of `x`{.docutils .literal}, or the
> inverse of `sinh`{.docutils .literal}.
>
>   ---------- -----------------------------------------------------
>   param x:   The value whose arc hyperbolic sine to return.
>   return:    The arc hyperbolic sine of `x`{.docutils .literal}.
>   ---------- -----------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/asinh.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/asinh.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **acosh**(\|vec_type\| x) :ref:\`🔗\<shader_func_acosh\>\`

> \|componentwise\|
>
> Calculates the arc hyperbolic cosine of `x`{.docutils .literal}, or
> the non-negative inverse of `cosh`{.docutils .literal}. The result is
> undefined if `x < 1`{.docutils .literal}.
>
>   ---------- -------------------------------------------------------
>   param x:   The value whose arc hyperbolic cosine to return.
>   return:    The arc hyperbolic cosine of `x`{.docutils .literal}.
>   ---------- -------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/acosh.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/acosh.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **atanh**(\|vec_type\| x) :ref:\`🔗\<shader_func_atanh\>\`

> \|componentwise\|
>
> Calculates the arc hyperbolic tangent of `x`{.docutils .literal}, or
> the inverse of `tanh`{.docutils .literal}. The result is undefined if
> `abs(x) > 1`{.docutils .literal}.
>
>   ---------- --------------------------------------------------------
>   param x:   The value whose arc hyperbolic tangent to return.
>   return:    The arc hyperbolic tangent of `x`{.docutils .literal}.
>   ---------- --------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/atanh.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/atanh.xhtml){.reference
> .external}
:::
::::

------------------------------------------------------------------------

:::: {#exponential-and-math-functions .classref-reftable-group .section}
# Exponential and math functions

+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| Return Type                          | Function                                                                  | Description / Return value    |
+======================================+===========================================================================+===============================+
| \|vec_type\|                         | :ref:\`pow\<shader_func_pow\>\`(\|vec_type\| x, \|vec_type\| y)           | Power (undefined if           |
|                                      |                                                                           | `x < 0`{.docutils .literal}   |
|                                      |                                                                           | or if `x == 0`{.docutils      |
|                                      |                                                                           | .literal} and                 |
|                                      |                                                                           | `y <= 0`{.docutils            |
|                                      |                                                                           | .literal}).                   |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_type\|                         | :ref:\`exp\<shader_func_exp\>\`(\|vec_type\| x)                           | Base-e exponential.           |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_type\|                         | :ref:\`exp2\<shader_func_exp2\>\`(\|vec_type\| x)                         | Base-2 exponential.           |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_type\|                         | :ref:\`log\<shader_func_log\>\`(\|vec_type\| x)                           | Natural (base-e) logarithm.   |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_type\|                         | :ref:\`log2\<shader_func_log2\>\`(\|vec_type\| x)                         | Base-2 logarithm.             |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_type\|                         | :ref:\`sqrt\<shader_func_sqrt\>\`(\|vec_type\| x)                         | Square root.                  |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_type\|                         | :ref:\`inversesqrt\<shader_func_inversesqrt\>\`(\|vec_type\| x)           | Inverse square root.          |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| ::::: {.first .last .line-block}     | ::::: {.first .last .line-block}                                          | Absolute value (returns       |
| ::: line                             | ::: line                                                                  | positive value if negative).  |
| \|vec_type\|                         | :ref:\`abs\<shader_func_abs\>\`(\|vec_type\| x)                           |                               |
| :::                                  | :::                                                                       |                               |
|                                      |                                                                           |                               |
| ::: line                             | ::: line                                                                  |                               |
| \|vec_int_type\|                     | :ref:\`abs\<shader_func_abs\>\`(\|vec_int_type\| x)                       |                               |
| :::                                  | :::                                                                       |                               |
| :::::                                | :::::                                                                     |                               |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_type\|                         | :ref:\`sign\<shader_func_sign\>\`(\|vec_type\| x)                         | Returns `1.0`{.docutils       |
|                                      |                                                                           | .literal} if positive,        |
|                                      |                                                                           | [`-1.0`{.docutils             |
|                                      |                                                                           | .literal}](.pre) if negative, |
|                                      |                                                                           | `0.0`{.docutils .literal}     |
|                                      |                                                                           | otherwise.                    |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_int_type\|                     | :ref:\`sign\<shader_func_sign\>\`(\|vec_int_type\| x)                     | Returns `1`{.docutils         |
|                                      |                                                                           | .literal} if positive,        |
|                                      |                                                                           | [`-1`{.docutils               |
|                                      |                                                                           | .literal}](.pre) if negative, |
|                                      |                                                                           | `0`{.docutils .literal}       |
|                                      |                                                                           | otherwise.                    |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_type\|                         | :ref:\`floor\<shader_func_floor\>\`(\|vec_type\| x)                       | Rounds to the integer below.  |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_type\|                         | :ref:\`round\<shader_func_round\>\`(\|vec_type\| x)                       | Rounds to the nearest         |
|                                      |                                                                           | integer.                      |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_type\|                         | :ref:\`roundEven\<shader_func_roundEven\>\`(\|vec_type\| x)               | Rounds to the nearest even    |
|                                      |                                                                           | integer.                      |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_type\|                         | :ref:\`trunc\<shader_func_trunc\>\`(\|vec_type\| x)                       | Truncation.                   |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_type\|                         | :ref:\`ceil\<shader_func_ceil\>\`(\|vec_type\| x)                         | Rounds to the integer above.  |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_type\|                         | :ref:\`fract\<shader_func_fract\>\`(\|vec_type\| x)                       | Fractional (returns           |
|                                      |                                                                           | `x - floor(x)`{.docutils      |
|                                      |                                                                           | .literal}).                   |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| ::::: {.first .last .line-block}     | ::::: {.first .last .line-block}                                          | Modulo (division remainder).  |
| ::: line                             | ::: line                                                                  |                               |
| \|vec_type\|                         | :ref:\`mod\<shader_func_mod\>\`(\|vec_type\| x, \|vec_type\| y)           |                               |
| :::                                  | :::                                                                       |                               |
|                                      |                                                                           |                               |
| ::: line                             | ::: line                                                                  |                               |
| \|vec_type\|                         | :ref:\`mod\<shader_func_mod\>\`(\|vec_type\| x, float y)                  |                               |
| :::                                  | :::                                                                       |                               |
| :::::                                | :::::                                                                     |                               |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_type\|                         | :ref:\`modf\<shader_func_modf\>\`(\|vec_type\| x, out \|vec_type\| i)     | Fractional of `x`{.docutils   |
|                                      |                                                                           | .literal}, with `i`{.docutils |
|                                      |                                                                           | .literal} as integer part.    |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| ::::::::: {.first .last .line-block} | ::::::::: {.first .last .line-block}                                      | Lowest value between          |
| ::: line                             | ::: line                                                                  | `a`{.docutils .literal} and   |
| \|vec_type\|                         | :ref:\`min\<shader_func_min\>\`(\|vec_type\| a, \|vec_type\| b)           | `b`{.docutils .literal}.      |
| :::                                  | :::                                                                       |                               |
|                                      |                                                                           |                               |
| ::: line                             | ::: line                                                                  |                               |
| \|vec_type\|                         | :ref:\`min\<shader_func_min\>\`(\|vec_type\| a, float b)                  |                               |
| :::                                  | :::                                                                       |                               |
|                                      |                                                                           |                               |
| ::: line                             | ::: line                                                                  |                               |
| \|vec_int_type\|                     | :ref:\`min\<shader_func_min\>\`(\|vec_int_type\| a, \|vec_int_type\| b)   |                               |
| :::                                  | :::                                                                       |                               |
|                                      |                                                                           |                               |
| ::: line                             | ::: line                                                                  |                               |
| \|vec_int_type\|                     | :ref:\`min\<shader_func_min\>\`(\|vec_int_type\| a, int b)                |                               |
| :::                                  | :::                                                                       |                               |
|                                      |                                                                           |                               |
| ::: line                             | ::: line                                                                  |                               |
| \|vec_uint_type\|                    | :ref:\`min\<shader_func_min\>\`(\|vec_uint_type\| a, \|vec_uint_type\| b) |                               |
| :::                                  | :::                                                                       |                               |
|                                      |                                                                           |                               |
| ::: line                             | ::: line                                                                  |                               |
| \|vec_uint_type\|                    | :ref:\`min\<shader_func_min\>\`(\|vec_uint_type\| a, uint b)              |                               |
| :::                                  | :::                                                                       |                               |
| :::::::::                            | :::::::::                                                                 |                               |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| ::::::::: {.first .last .line-block} | ::::::::: {.first .last .line-block}                                      | Highest value between         |
| ::: line                             | ::: line                                                                  | `a`{.docutils .literal} and   |
| \|vec_type\|                         | :ref:\`max\<shader_func_max\>\`(\|vec_type\| a, \|vec_type\| b)           | `b`{.docutils .literal}.      |
| :::                                  | :::                                                                       |                               |
|                                      |                                                                           |                               |
| ::: line                             | ::: line                                                                  |                               |
| \|vec_type\|                         | :ref:\`max\<shader_func_max\>\`(\|vec_type\| a, float b)                  |                               |
| :::                                  | :::                                                                       |                               |
|                                      |                                                                           |                               |
| ::: line                             | ::: line                                                                  |                               |
| \|vec_int_type\|                     | :ref:\`max\<shader_func_max\>\`(\|vec_int_type\| a, \|vec_int_type\| b)   |                               |
| :::                                  | :::                                                                       |                               |
|                                      |                                                                           |                               |
| ::: line                             | ::: line                                                                  |                               |
| \|vec_int_type\|                     | :ref:\`max\<shader_func_max\>\`(\|vec_int_type\| a, int b)                |                               |
| :::                                  | :::                                                                       |                               |
|                                      |                                                                           |                               |
| ::: line                             | ::: line                                                                  |                               |
| \|vec_uint_type\|                    | :ref:\`max\<shader_func_max\>\`(\|vec_uint_type\| a, \|vec_uint_type\| b) |                               |
| :::                                  | :::                                                                       |                               |
|                                      |                                                                           |                               |
| ::: line                             | ::: line                                                                  |                               |
| \|vec_uint_type\|                    | :ref:\`max\<shader_func_max\>\`(\|vec_uint_type\| a, uint b)              |                               |
| :::                                  | :::                                                                       |                               |
| :::::::::                            | :::::::::                                                                 |                               |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| ::::::::: {.first .last .line-block} | ::::::::: {.first .last .line-block}                                      | Clamps `x`{.docutils          |
| ::: line                             | ::: line                                                                  | .literal} between             |
| \|vec_type\|                         | :ref:\`clamp\<shader_func_clamp\>\`(\|vec_type\| x, \|vec_type\| min,     | `min`{.docutils .literal} and |
| :::                                  | \|vec_type\| max)                                                         | `max`{.docutils .literal}     |
|                                      | :::                                                                       | (inclusive).                  |
| ::: line                             |                                                                           |                               |
| \|vec_type\|                         | ::: line                                                                  |                               |
| :::                                  | :ref:\`clamp\<shader_func_clamp\>\`(\|vec_type\| x, float min, float max) |                               |
|                                      | :::                                                                       |                               |
| ::: line                             |                                                                           |                               |
| \|vec_int_type\|                     | ::: line                                                                  |                               |
| :::                                  | :ref:\`clamp\<shader_func_clamp\>\`(\|vec_int_type\| x, \|vec_int_type\|  |                               |
|                                      | min, \|vec_int_type\| max)                                                |                               |
| ::: line                             | :::                                                                       |                               |
| \|vec_int_type\|                     |                                                                           |                               |
| :::                                  | ::: line                                                                  |                               |
|                                      | :ref:\`clamp\<shader_func_clamp\>\`(\|vec_int_type\| x, int min, int max) |                               |
| ::: line                             | :::                                                                       |                               |
| \|vec_uint_type\|                    |                                                                           |                               |
| :::                                  | ::: line                                                                  |                               |
|                                      | :ref:\`clamp\<shader_func_clamp\>\`(\|vec_uint_type\| x,                  |                               |
| ::: line                             | \|vec_uint_type\| min, \|vec_uint_type\| max)                             |                               |
| \|vec_uint_type\|                    | :::                                                                       |                               |
| :::                                  |                                                                           |                               |
| :::::::::                            | ::: line                                                                  |                               |
|                                      | :ref:\`clamp\<shader_func_clamp\>\`(\|vec_uint_type\| x, uint min, uint   |                               |
|                                      | max)                                                                      |                               |
|                                      | :::                                                                       |                               |
|                                      | :::::::::                                                                 |                               |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| :::::: {.first .last .line-block}    | :::::: {.first .last .line-block}                                         | Linear interpolate between    |
| ::: line                             | ::: line                                                                  | `a`{.docutils .literal} and   |
| \|vec_type\|                         | :ref:\`mix\<shader_func_mix\>\`(\|vec_type\| a, \|vec_type\| b,           | `b`{.docutils .literal} by    |
| :::                                  | \|vec_type\| c)                                                           | `c`{.docutils .literal}.      |
|                                      | :::                                                                       |                               |
| ::: line                             |                                                                           |                               |
| \|vec_type\|                         | ::: line                                                                  |                               |
| :::                                  | :ref:\`mix\<shader_func_mix\>\`(\|vec_type\| a, \|vec_type\| b, float c)  |                               |
|                                      | :::                                                                       |                               |
| ::: line                             |                                                                           |                               |
| \|vec_type\|                         | ::: line                                                                  |                               |
| :::                                  | :ref:\`mix\<shader_func_mix\>\`(\|vec_type\| a, \|vec_type\| b,           |                               |
| ::::::                               | \|vec_bool_type\| c)                                                      |                               |
|                                      | :::                                                                       |                               |
|                                      | ::::::                                                                    |                               |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_type\|                         | :ref:\`fma\<shader_func_fma\>\`(\|vec_type\| a, \|vec_type\| b,           | Fused multiply-add operation: |
|                                      | \|vec_type\| c)                                                           | `(a * b + c)`{.docutils       |
|                                      |                                                                           | .literal}                     |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| ::::: {.first .last .line-block}     | ::::: {.first .last .line-block}                                          | `b < a ? 0.0 : 1.0`{.docutils |
| ::: line                             | ::: line                                                                  | .literal}                     |
| \|vec_type\|                         | :ref:\`step\<shader_func_step\>\`(\|vec_type\| a, \|vec_type\| b)         |                               |
| :::                                  | :::                                                                       |                               |
|                                      |                                                                           |                               |
| ::: line                             | ::: line                                                                  |                               |
| \|vec_type\|                         | :ref:\`step\<shader_func_step\>\`(float a, \|vec_type\| b)                |                               |
| :::                                  | :::                                                                       |                               |
| :::::                                | :::::                                                                     |                               |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| ::::: {.first .last .line-block}     | ::::: {.first .last .line-block}                                          | Hermite interpolate between   |
| ::: line                             | ::: line                                                                  | `a`{.docutils .literal} and   |
| \|vec_type\|                         | :ref:\`smoothstep\<shader_func_smoothstep\>\`(\|vec_type\| a,             | `b`{.docutils .literal} by    |
| :::                                  | \|vec_type\| b, \|vec_type\| c)                                           | `c`{.docutils .literal}.      |
|                                      | :::                                                                       |                               |
| ::: line                             |                                                                           |                               |
| \|vec_type\|                         | ::: line                                                                  |                               |
| :::                                  | :ref:\`smoothstep\<shader_func_smoothstep\>\`(float a, float b,           |                               |
| :::::                                | \|vec_type\| c)                                                           |                               |
|                                      | :::                                                                       |                               |
|                                      | :::::                                                                     |                               |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_bool_type\|                    | :ref:\`isnan\<shader_func_isnan\>\`(\|vec_type\| x)                       | Returns `true`{.docutils      |
|                                      |                                                                           | .literal} if scalar or vector |
|                                      |                                                                           | component is `NaN`{.docutils  |
|                                      |                                                                           | .literal}.                    |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_bool_type\|                    | :ref:\`isinf\<shader_func_isinf\>\`(\|vec_type\| x)                       | Returns `true`{.docutils      |
|                                      |                                                                           | .literal} if scalar or vector |
|                                      |                                                                           | component is `INF`{.docutils  |
|                                      |                                                                           | .literal}.                    |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_int_type\|                     | :ref:\`floatBitsToInt\<shader_func_floatBitsToInt\>\`(\|vec_type\| x)     | `float`{.docutils .literal}   |
|                                      |                                                                           | to `int`{.docutils .literal}  |
|                                      |                                                                           | bit copying, no conversion.   |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_uint_type\|                    | :ref:\`floatBitsToUint\<shader_func_floatBitsToUint\>\`(\|vec_type\| x)   | `float`{.docutils .literal}   |
|                                      |                                                                           | to `uint`{.docutils .literal} |
|                                      |                                                                           | bit copying, no conversion.   |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_type\|                         | :ref:\`intBitsToFloat\<shader_func_intBitsToFloat\>\`(\|vec_int_type\| x) | `int`{.docutils .literal} to  |
|                                      |                                                                           | `float`{.docutils .literal}   |
|                                      |                                                                           | bit copying, no conversion.   |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+
| \|vec_type\|                         | :ref:\`uintBitsToFloat\<shader_func_uintBitsToFloat\>\`(\|vec_uint_type\| | `uint`{.docutils .literal} to |
|                                      | x)                                                                        | `float`{.docutils .literal}   |
|                                      |                                                                           | bit copying, no conversion.   |
+--------------------------------------+---------------------------------------------------------------------------+-------------------------------+

::: {#exponential-and-math-function-descriptions .classref-descriptions-group .section}
## Exponential and math function descriptions

\|vec_type\| **pow**(\|vec_type\| x, \|vec_type\| y)
:ref:\`🔗\<shader_func_pow\>\`

> \|componentwise\|
>
> Raises `x`{.docutils .literal} to the power of `y`{.docutils
> .literal}.
>
> The result is undefined if `x < 0`{.docutils .literal} or if
> `x == 0`{.docutils .literal} and `y <= 0`{.docutils .literal}.
>
>   ---------- -----------------------------------------------------------------------------------
>   param x:   The value to be raised to the power `y`{.docutils .literal}.
>   param y:   The power to which `x`{.docutils .literal} will be raised.
>   return:    The value of `x`{.docutils .literal} raised to the `y`{.docutils .literal} power.
>   ---------- -----------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/pow.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/pow.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **exp**(\|vec_type\| x) :ref:\`🔗\<shader_func_exp\>\`

> \|componentwise\|
>
> Raises `e`{.docutils .literal} to the power of `x`{.docutils
> .literal}, or the the natural exponentiation.
>
> Equivalent to `pow(e, x)`{.docutils .literal}.
>
>   ---------- --------------------------------------------------------
>   param x:   The value to exponentiate.
>   return:    The natural exponentiation of `x`{.docutils .literal}.
>   ---------- --------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/exp.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/exp.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **exp2**(\|vec_type\| x) :ref:\`🔗\<shader_func_exp2\>\`

> \|componentwise\|
>
> Raises `2`{.docutils .literal} to the power of `x`{.docutils
> .literal}.
>
> Equivalent to `pow(2.0, x)`{.docutils .literal}.
>
>   ---------- -------------------------------------------------------------------------
>   param x:   The value of the power to which `2`{.docutils .literal} will be raised.
>   return:    `2`{.docutils .literal} raised to the power of x.
>   ---------- -------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/exp2.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/exp2.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **log**(\|vec_type\| x) :ref:\`🔗\<shader_func_log\>\`

> \|componentwise\|
>
> Returns the natural logarithm of `x`{.docutils .literal}, i.e. the
> value `y`{.docutils .literal} which satisfies
> `x == pow(e, y)`{.docutils .literal}. The result is undefined if
> `x <= 0`{.docutils .literal}.
>
>   ---------- ---------------------------------------------------
>   param x:   The value of which to take the natural logarithm.
>   return:    The natural logarithm of `x`{.docutils .literal}.
>   ---------- ---------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/log.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/log.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **log2**(\|vec_type\| x) :ref:\`🔗\<shader_func_log2\>\`

> \|componentwise\|
>
> Returns the base-2 logarithm of `x`{.docutils .literal}, i.e. the
> value `y`{.docutils .literal} which satisfies
> `x == pow(2, y)`{.docutils .literal}. The result is undefined if
> `x <= 0`{.docutils .literal}.
>
>   ---------- --------------------------------------------------
>   param x:   The value of which to take the base-2 logarithm.
>   return:    The base-2 logarithm of `x`{.docutils .literal}.
>   ---------- --------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/log2.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/log2.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **sqrt**(\|vec_type\| x) :ref:\`🔗\<shader_func_sqrt\>\`

> \|componentwise\|
>
> Returns the square root of `x`{.docutils .literal}. The result is
> undefined if `x < 0`{.docutils .literal}.
>
>   ---------- ---------------------------------------------
>   param x:   The value of which to take the square root.
>   return:    The square root of `x`{.docutils .literal}.
>   ---------- ---------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/sqrt.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/sqrt.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **inversesqrt**(\|vec_type\| x)
:ref:\`🔗\<shader_func_inversesqrt\>\`

> \|componentwise\|
>
> Returns the inverse of the square root of `x`{.docutils .literal}, or
> `1.0 / sqrt(x)`{.docutils .literal}. The result is undefined if
> `x <= 0`{.docutils .literal}.
>
>   ---------- ------------------------------------------------------------
>   param x:   The value of which to take the inverse of the square root.
>   return:    The inverse of the square root of `x`{.docutils .literal}.
>   ---------- ------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/inversesqrt.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/inversesqrt.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **abs**(\|vec_type\| x) :ref:\`🔗\<shader_func_abs\>\`

\|vec_int_type\| **abs**(\|vec_int_type\| x)
:ref:\`🔗\<shader_func_abs\>\`

> \|componentwise\|
>
> Returns the absolute value of `x`{.docutils .literal}. Returns
> `x`{.docutils .literal} if `x`{.docutils .literal} is positive,
> otherwise returns [`-1`{.docutils .literal}](.pre)` * x`{.docutils
> .literal}.
>
>   ---------- ------------------------------------------------
>   param x:   The value of which to return the absolute.
>   return:    The absolute value of `x`{.docutils .literal}.
>   ---------- ------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/abs.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/abs.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **sign**(\|vec_type\| x) :ref:\`🔗\<shader_func_sign\>\`

\|vec_int_type\| **sign**(\|vec_int_type\| x)
:ref:\`🔗\<shader_func_sign\>\`

> \|componentwise\|
>
> Returns [`-1`{.docutils .literal}](.pre) if `x < 0`{.docutils
> .literal}, `0`{.docutils .literal} if `x == 0`{.docutils .literal},
> and `1`{.docutils .literal} if `x > 0`{.docutils .literal}.
>
>   ---------- -------------------------------------------
>   param x:   The value from which to extract the sign.
>   return:    The sign of `x`{.docutils .literal}.
>   ---------- -------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/sign.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/sign.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **floor**(\|vec_type\| x) :ref:\`🔗\<shader_func_floor\>\`

> \|componentwise\|
>
> Returns a value equal to the nearest integer that is less than or
> equal to `x`{.docutils .literal}.
>
>   ---------- ----------------------------------------------------------------------------
>   param x:   The value to floor.
>   return:    The nearest integer that is less than or equal to `x`{.docutils .literal}.
>   ---------- ----------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/floor.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/floor.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **round**(\|vec_type\| x) :ref:\`🔗\<shader_func_round\>\`

> \|componentwise\|
>
> Rounds `x`{.docutils .literal} to the nearest integer.
>
> ::: {.admonition .note}
> Note
>
> Rounding of values with a fractional part of `0.5`{.docutils .literal}
> is implementation-dependent. This includes the possibility that
> `round(x)`{.docutils .literal} returns the same value as
> [``` roundEven(x)``for ```{.docutils
> .literal}](.pre)```  all values of ``x ```{.docutils .literal}.
> :::
>
>   ---------- ---------------------
>   param x:   The value to round.
>   return:    The rounded value.
>   ---------- ---------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/round.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/round.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **roundEven**(\|vec_type\| x)
:ref:\`🔗\<shader_func_roundEven\>\`

> \|componentwise\|
>
> Rounds `x`{.docutils .literal} to the nearest integer. A value with a
> fractional part of `0.5`{.docutils .literal} will always round toward
> the nearest even integer. For example, both `3.5`{.docutils .literal}
> and `4.5`{.docutils .literal} will round to `4.0`{.docutils .literal}.
>
>   ---------- ---------------------
>   param x:   The value to round.
>   return:    The rounded value.
>   ---------- ---------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/roundEven.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/roundEven.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **trunc**(\|vec_type\| x) :ref:\`🔗\<shader_func_trunc\>\`

> \|componentwise\|
>
> Truncates `x`{.docutils .literal}. Returns a value equal to the
> nearest integer to `x`{.docutils .literal} whose absolute value is not
> larger than the absolute value of `x`{.docutils .literal}.
>
>   ---------- ------------------------
>   param x:   The value to evaluate.
>   return:    The truncated value.
>   ---------- ------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/trunc.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/trunc.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **ceil**(\|vec_type\| x) :ref:\`🔗\<shader_func_ceil\>\`

> \|componentwise\|
>
> Returns a value equal to the nearest integer that is greater than or
> equal to `x`{.docutils .literal}.
>
>   ---------- ------------------------
>   param x:   The value to evaluate.
>   return:    The ceiling-ed value.
>   ---------- ------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/ceil.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/ceil.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **fract**(\|vec_type\| x) :ref:\`🔗\<shader_func_fract\>\`

> \|componentwise\|
>
> Returns the fractional part of `x`{.docutils .literal}.
>
> This is calculated as `x - floor(x)`{.docutils .literal}.
>
>   ---------- -------------------------------------------------
>   param x:   The value to evaluate.
>   return:    The fractional part of `x`{.docutils .literal}.
>   ---------- -------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/fract.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/fract.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **mod**(\|vec_type\| x, \|vec_type\| y)
:ref:\`🔗\<shader_func_mod\>\`

\|vec_type\| **mod**(\|vec_type\| x, float y)
:ref:\`🔗\<shader_func_mod\>\`

> \|componentwise\|
>
> Returns the value of `x modulo y`{.docutils .literal}. This is also
> sometimes called the remainder.
>
> This is computed as `x - y * floor(x/y)`{.docutils .literal}.
>
>   ---------- ------------------------------------------------
>   param x:   The value to evaluate.
>   return:    The value of `x modulo y`{.docutils .literal}.
>   ---------- ------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/mod.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/mod.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **modf**(\|vec_type\| x, out \|vec_type\| i)
:ref:\`🔗\<shader_func_modf\>\`

> \|componentwise\|
>
> Separates a floating-point value `x`{.docutils .literal} into its
> integer and fractional parts.
>
> The fractional part of the number is returned from the function. The
> integer part (as a floating-point quantity) is returned in the output
> parameter `i`{.docutils .literal}.
>
>   -------------- -----------------------------------------------------------------------
>   param x:       The value to separate.
>   param out i:   A variable that receives the integer part of `x`{.docutils .literal}.
>   return:        The fractional part of the number.
>   -------------- -----------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/modf.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/modf.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **min**(\|vec_type\| a, \|vec_type\| b)
:ref:\`🔗\<shader_func_min\>\`

\|vec_type\| **min**(\|vec_type\| a, float b)
:ref:\`🔗\<shader_func_min\>\`

\|vec_int_type\| **min**(\|vec_int_type\| a, \|vec_int_type\| b)
:ref:\`🔗\<shader_func_min\>\`

\|vec_int_type\| **min**(\|vec_int_type\| a, int b)
:ref:\`🔗\<shader_func_min\>\`

\|vec_uint_type\| **min**(\|vec_uint_type\| a, \|vec_uint_type\| b)
:ref:\`🔗\<shader_func_min\>\`

\|vec_uint_type\| **min**(\|vec_uint_type\| a, uint b)
:ref:\`🔗\<shader_func_min\>\`

> \|componentwise\|
>
> Returns the minimum of two values `a`{.docutils .literal} and
> `b`{.docutils .literal}.
>
> Returns `b`{.docutils .literal} if `b < a`{.docutils .literal},
> otherwise returns `a`{.docutils .literal}.
>
>   ---------- ------------------------------
>   param a:   The first value to compare.
>   param b:   The second value to compare.
>   return:    The minimum value.
>   ---------- ------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/min.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/min.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **max**(\|vec_type\| a, \|vec_type\| b)
:ref:\`🔗\<shader_func_max\>\`

\|vec_type\| **max**(\|vec_type\| a, float b)
:ref:\`🔗\<shader_func_max\>\`

\|vec_uint_type\| **max**(\|vec_uint_type\| a, \|vec_uint_type\| b)
:ref:\`🔗\<shader_func_max\>\`

\|vec_uint_type\| **max**(\|vec_uint_type\| a, uint b)
:ref:\`🔗\<shader_func_max\>\`

\|vec_int_type\| **max**(\|vec_int_type\| a, \|vec_int_type\| b)
:ref:\`🔗\<shader_func_max\>\`

\|vec_int_type\| **max**(\|vec_int_type\| a, int b)
:ref:\`🔗\<shader_func_max\>\`

> \|componentwise\|
>
> Returns the maximum of two values `a`{.docutils .literal} and
> `b`{.docutils .literal}.
>
> It returns `b`{.docutils .literal} if `b > a`{.docutils .literal},
> otherwise it returns `a`{.docutils .literal}.
>
>   ---------- ------------------------------
>   param a:   The first value to compare.
>   param b:   The second value to compare.
>   return:    The maximum value.
>   ---------- ------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/max.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/max.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **clamp**(\|vec_type\| x, \|vec_type\| minVal, \|vec_type\|
maxVal) :ref:\`🔗\<shader_func_clamp\>\`

\|vec_type\| **clamp**(\|vec_type\| x, float minVal, float maxVal)
:ref:\`🔗\<shader_func_clamp\>\`

\|vec_int_type\| **clamp**(\|vec_int_type\| x, \|vec_int_type\| minVal,
\|vec_int_type\| maxVal) :ref:\`🔗\<shader_func_clamp\>\`

\|vec_int_type\| **clamp**(\|vec_int_type\| x, int minVal, int maxVal)
:ref:\`🔗\<shader_func_clamp\>\`

\|vec_uint_type\| **clamp**(\|vec_uint_type\| x, \|vec_uint_type\|
minVal, \|vec_uint_type\| maxVal) :ref:\`🔗\<shader_func_clamp\>\`

\|vec_uint_type\| **clamp**(\|vec_uint_type\| x, uint minVal, uint
maxVal) :ref:\`🔗\<shader_func_clamp\>\`

> \|componentwise\|
>
> Returns the value of `x`{.docutils .literal} constrained to the range
> `minVal`{.docutils .literal} to `maxVal`{.docutils .literal}.
>
> The returned value is computed as
> `min(max(x, minVal), maxVal)`{.docutils .literal}.
>
>   --------------- -----------------------------------------------------------------------------
>   param x:        The value to constrain.
>   param minVal:   The lower end of the range into which to constrain `x`{.docutils .literal}.
>   param maxVal:   The upper end of the range into which to constrain `x`{.docutils .literal}.
>   return:         The clamped value.
>   --------------- -----------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/clamp.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/clamp.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **mix**(\|vec_type\| a, \|vec_type\| b, \|vec_type\| c)
:ref:\`🔗\<shader_func_mix\>\`

\|vec_type\| **mix**(\|vec_type\| a, \|vec_type\| b, float c)
:ref:\`🔗\<shader_func_mix\>\`

> \|componentwise\|
>
> Performs a linear interpolation between `a`{.docutils .literal} and
> `b`{.docutils .literal} using `c`{.docutils .literal} to weight
> between them.
>
> Computed as `a * (1 - c) + b * c`{.docutils .literal}.
>
> Equivalent to :ref:\`lerp() \<class_@GlobalScope_method_lerp\>\` in
> GDScript.
>
>   ---------- ----------------------------------------------------------------------------------------------
>   param a:   The start of the range in which to interpolate.
>   param b:   The end of the range in which to interpolate.
>   param c:   The value to use to interpolate between `a`{.docutils .literal} and `b`{.docutils .literal}.
>   return:    The interpolated value.
>   ---------- ----------------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/mix.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/mix.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **mix**(\|vec_type\| a, \|vec_type\| b, \|vec_bool_type\|
c) :ref:\`🔗\<shader_func_mix\>\`

> Selects either value `a`{.docutils .literal} or value `b`{.docutils
> .literal} based on the value of `c`{.docutils .literal}. For a
> component of `c`{.docutils .literal} that is false, the corresponding
> component of `a`{.docutils .literal} is returned. For a component of
> `c`{.docutils .literal} that is true, the corresponding component of
> `b`{.docutils .literal} is returned. Components of `a`{.docutils
> .literal} and `b`{.docutils .literal} that are not selected are
> allowed to be invalid floating-point values and will have no effect on
> the results.
>
> If `a`{.docutils .literal}, `b`{.docutils .literal}, and `c`{.docutils
> .literal} are vector types the operation is performed
> :ref:\`component-wise \<shading_componentwise\>\`. ie.
> `mix(vec2(42, 314), vec2(9.8, 6e23), bvec2(true, `{.docutils
> .literal}[`false)))`{.docutils .literal}](.pre) will return
> `vec2(9.8, 314)`{.docutils .literal}.
>
>   ---------- ---------------------------------------------------------------------------------------
>   param a:   Value returned when `c`{.docutils .literal} is false.
>   param b:   Value returned when `c`{.docutils .literal} is true.
>   param c:   The value used to select between `a`{.docutils .literal} and `b`{.docutils .literal}.
>   return:    The interpolated value.
>   ---------- ---------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/mix.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/mix.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **fma**(\|vec_type\| a, \|vec_type\| b, \|vec_type\| c)
:ref:\`🔗\<shader_func_fma\>\`

> \|componentwise\|
>
> Performs, where possible, a fused multiply-add operation, returning
> `a * b + c`{.docutils .literal}. In use cases where the return value
> is eventually consumed by a variable declared as precise:
>
> > - `fma()`{.docutils .literal} is considered a single operation,
> >   whereas the expression `a * b + c`{.docutils .literal} consumed by
> >   a variable declared as precise is considered two operations.
> > - The precision of `fma()`{.docutils .literal} can differ from the
> >   precision of the expression `a * b + c`{.docutils .literal}.
> > - `fma()`{.docutils .literal} will be computed with the same
> >   precision as any other `fma()`{.docutils .literal} consumed by a
> >   precise variable, giving invariant results for the same input
> >   values of a, b and c.
>
> Otherwise, in the absence of precise consumption, there are no special
> constraints on the number of operations or difference in precision
> between `fma()`{.docutils .literal} and the expression
> `a * b + c`{.docutils .literal}.
>
>   ---------- -----------------------------------------------
>   param a:   The first value to be multiplied.
>   param b:   The second value to be multiplied.
>   param c:   The value to be added to the result.
>   return:    The value of `a * b + c`{.docutils .literal}.
>   ---------- -----------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/fma.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/fma.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **step**(\|vec_type\| a, \|vec_type\| b)
:ref:\`🔗\<shader_func_step\>\`

\|vec_type\| **step**(float a, \|vec_type\| b)
:ref:\`🔗\<shader_func_step\>\`

> \|componentwise\|
>
> Generates a step function by comparing b to a.
>
> Equivalent to
> `if (b < a) { return 0.0; } else { return 1.0; }`{.docutils .literal}.
> For element i of the return value, 0.0 is returned if b\[i\] \<
> a\[i\], and 1.0 is returned otherwise.
>
>   ---------- ---------------------------------------------------------
>   param a:   The location of the edge of the step function.
>   param b:   The value to be used to generate the step function.
>   return:    `0.0`{.docutils .literal} or `1.0`{.docutils .literal}.
>   ---------- ---------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/step.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/step.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **smoothstep**(\|vec_type\| a, \|vec_type\| b, \|vec_type\|
c) :ref:\`🔗\<shader_func_smoothstep\>\`

\|vec_type\| **smoothstep**(float a, float b, \|vec_type\| c)
:ref:\`🔗\<shader_func_smoothstep\>\`

> \|componentwise\|
>
> Performs smooth Hermite interpolation between `0`{.docutils .literal}
> and `1`{.docutils .literal} when a \< c \< b. This is useful in cases
> where a threshold function with a smooth transition is desired.
>
> Smoothstep is equivalent to:
>
> ``` literal-block
>
> vec_type t;
> t = clamp((c - a) / (b - a), 0.0, 1.0);
> return t * t * (3.0 - 2.0 * t);
> ```
>
> Results are undefined if `a >= b`{.docutils .literal}.
>
>   ---------- ------------------------------------------------------
>   param a:   The value of the lower edge of the Hermite function.
>   param b:   The value of the upper edge of the Hermite function.
>   param c:   The source value for interpolation.
>   return:    The interpolated value.
>   ---------- ------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/smoothstep.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/smoothstep.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_bool_type\| **isnan**(\|vec_type\| x)
:ref:\`🔗\<shader_func_isnan\>\`

> \|componentwise\|
>
> For each element i of the result, returns `true`{.docutils .literal}
> if x\[i\] is positive or negative floating-point NaN (Not a Number)
> and false otherwise.
>
>   ---------- ------------------------------------------------------------
>   param x:   The value to test for NaN.
>   return:    `true`{.docutils .literal} or `false`{.docutils .literal}.
>   ---------- ------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/isnan.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/isnan.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_bool_type\| **isinf**(\|vec_type\| x)
:ref:\`🔗\<shader_func_isinf\>\`

> \|componentwise\|
>
> For each element i of the result, returns `true`{.docutils .literal}
> if x\[i\] is positive or negative floating-point infinity and false
> otherwise.
>
>   ---------- ------------------------------------------------------------
>   param x:   The value to test for infinity.
>   return:    `true`{.docutils .literal} or `false`{.docutils .literal}.
>   ---------- ------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/isinf.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/isinf.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_int_type\| **floatBitsToInt**(\|vec_type\| x)
:ref:\`🔗\<shader_func_floatBitsToInt\>\`

> \|componentwise\|
>
> Returns the encoding of the floating-point parameters as
> `int`{.docutils .literal}.
>
> The floating-point bit-level representation is preserved.
>
>   ---------- ---------------------------------------------------------
>   param x:   The value whose floating-point encoding to return.
>   return:    The floating-point encoding of `x`{.docutils .literal}.
>   ---------- ---------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/floatBitsToInt.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/floatBitsToInt.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_uint_type\| **floatBitsToUint**(\|vec_type\| x)
:ref:\`🔗\<shader_func_floatBitsToUint\>\`

> \|componentwise\|
>
> Returns the encoding of the floating-point parameters as
> `uint`{.docutils .literal}.
>
> The floating-point bit-level representation is preserved.
>
>   ---------- ---------------------------------------------------------
>   param x:   The value whose floating-point encoding to return.
>   return:    The floating-point encoding of `x`{.docutils .literal}.
>   ---------- ---------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/floatBitsToInt.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/floatBitsToInt.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **intBitsToFloat**(\|vec_int_type\| x)
:ref:\`🔗\<shader_func_intBitsToFloat\>\`

> \|componentwise\|
>
> Converts a bit encoding to a floating-point value. Opposite of
> floatBitsToInt\<shader_func_floatBitsToInt\>
>
> If the encoding of a `NaN`{.docutils .literal} is passed in
> `x`{.docutils .literal}, it will not signal and the resulting value
> will be undefined.
>
> If the encoding of a floating-point infinity is passed in parameter
> `x`{.docutils .literal}, the resulting floating-point value is the
> corresponding (positive or negative) floating-point infinity.
>
>   ---------- -------------------------------------------------------
>   param x:   The bit encoding to return as a floating-point value.
>   return:    A floating-point value.
>   ---------- -------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/intBitsToFloat.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/intBitsToFloat.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **uintBitsToFloat**(\|vec_uint_type\| x)
:ref:\`🔗\<shader_func_uintBitsToFloat\>\`

> \|componentwise\|
>
> Converts a bit encoding to a floating-point value. Opposite of
> floatBitsToUint\<shader_func_floatBitsToUint\>
>
> If the encoding of a `NaN`{.docutils .literal} is passed in
> `x`{.docutils .literal}, it will not signal and the resulting value
> will be undefined.
>
> If the encoding of a floating-point infinity is passed in parameter
> `x`{.docutils .literal}, the resulting floating-point value is the
> corresponding (positive or negative) floating-point infinity.
>
>   ---------- -------------------------------------------------------
>   param x:   The bit encoding to return as a floating-point value.
>   return:    A floating-point value.
>   ---------- -------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/intBitsToFloat.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/intBitsToFloat.xhtml){.reference
> .external}
:::
::::

------------------------------------------------------------------------

:::: {#geometric-functions .classref-reftable-group .section}
# Geometric functions

  -------------- ---------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------
  float          :ref:\`length\<shader_func_length\>\`(\|vec_type\| x)                                                Vector length.
  float          :ref:\`distance\<shader_func_distance\>\`(\|vec_type\| a, \|vec_type\| b)                            Distance between vectors i.e `length(a - b)`{.docutils .literal}.
  float          :ref:\`dot\<shader_func_dot\>\`(\|vec_type\| a, \|vec_type\| b)                                      Dot product.
  vec3           :ref:\`cross\<shader_func_cross\>\`(vec3 a, vec3 b)                                                  Cross product.
  \|vec_type\|   :ref:\`normalize\<shader_func_normalize\>\`(\|vec_type\| x)                                          Normalize to unit length.
  vec3           :ref:\`reflect\<shader_func_reflect\>\`(vec3 I, vec3 N)                                              Reflect.
  vec3           :ref:\`refract\<shader_func_refract\>\`(vec3 I, vec3 N, float eta)                                   Refract.
  \|vec_type\|   :ref:\`faceforward\<shader_func_faceforward\>\`(\|vec_type\| N, \|vec_type\| I, \|vec_type\| Nref)   If `dot(Nref, I)`{.docutils .literal} \< 0, return `N`{.docutils .literal}, otherwise [`-N`{.docutils .literal}](.pre).
  \|mat_type\|   :ref:\`matrixCompMult\<shader_func_matrixCompMult\>\`(\|mat_type\| x, \|mat_type\| y)                Matrix component multiplication.
  \|mat_type\|   :ref:\`outerProduct\<shader_func_outerProduct\>\`(\|vec_type\| column, \|vec_type\| row)             Matrix outer product.
  \|mat_type\|   :ref:\`transpose\<shader_func_transpose\>\`(\|mat_type\| m)                                          Transpose matrix.
  float          :ref:\`determinant\<shader_func_determinant\>\`(\|mat_type\| m)                                      Matrix determinant.
  \|mat_type\|   :ref:\`inverse\<shader_func_inverse\>\`(\|mat_type\| m)                                              Inverse matrix.
  -------------- ---------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------

::: {#geometric-function-descriptions .classref-descriptions-group .section}
## Geometric function descriptions

float **length**(\|vec_type\| x) :ref:\`🔗\<shader_func_length\>\`

> Returns the length of the vector. ie.
> `sqrt(x[0] * x[0] + x[1] * x[1] + ... + x[n] * x[n])`{.docutils
> .literal}
>
>   ---------- ---------------------------
>   param x:   The vector
>   return:    The length of the vector.
>   ---------- ---------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/length.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/length.xhtml){.reference
> .external}

------------------------------------------------------------------------

float **distance**(\|vec_type\| a, \|vec_type\| b)
:ref:\`🔗\<shader_func_distance\>\`

> Returns the distance between the two points a and b.
>
> i.e., `length(b - a);`{.docutils .literal}
>
>   ---------- ----------------------------------------
>   param a:   The first point.
>   param b:   The second point.
>   return:    The scalar distance between the points
>   ---------- ----------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/distance.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/distance.xhtml){.reference
> .external}

------------------------------------------------------------------------

float **dot**(\|vec_type\| a, \|vec_type\| b)
:ref:\`🔗\<shader_func_dot\>\`

> Returns the dot product of two vectors, `a`{.docutils .literal} and
> `b`{.docutils .literal}. i.e., `a.x * b.x + a.y * b.y + ...`{.docutils
> .literal}
>
>   ---------- --------------------
>   param a:   The first vector.
>   param b:   The second vector.
>   return:    The dot product.
>   ---------- --------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/dot.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/dot.xhtml){.reference
> .external}

------------------------------------------------------------------------

vec3 **cross**(vec3 a, vec3 b) :ref:\`🔗\<shader_func_cross\>\`

> Returns the cross product of two vectors. i.e.:
>
> ``` {.code .glsl .literal-block}
>
> vec2( a.y * b.z - b.y * a.z,
>       a.z * b.x - b.z * a.x,
>       a.x * b.z - b.x * a.y)
> ```
>
>   ---------- ---------------------------------------------------------------------------
>   param a:   The first vector.
>   param b:   The second vector.
>   return:    The cross product of `a`{.docutils .literal} and `b`{.docutils .literal}.
>   ---------- ---------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/cross.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/cross.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **normalize**(\|vec_type\| x)
:ref:\`🔗\<shader_func_normalize\>\`

> Returns a vector with the same direction as `x`{.docutils .literal}
> but with length `1.0`{.docutils .literal}.
>
>   ---------- --------------------------
>   param x:   The vector to normalize.
>   return:    The normalized vector.
>   ---------- --------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/normalize.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/normalize.xhtml){.reference
> .external}

------------------------------------------------------------------------

vec3 **reflect**(vec3 I, vec3 N) :ref:\`🔗\<shader_func_reflect\>\`

> Calculate the reflection direction for an incident vector.
>
> For a given incident vector `I`{.docutils .literal} and surface normal
> `N`{.docutils .literal} reflect returns the reflection direction
> calculated as `I - 2.0 * dot(N, I) * N`{.docutils .literal}.
>
> ::: {.admonition .note}
> Note
>
> `N`{.docutils .literal} should be normalized in order to achieve the
> desired result.
> :::
>
>   ---------- ------------------------
>   param I:   The incident vector.
>   param N:   The normal vector.
>   return:    The reflection vector.
>   ---------- ------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/reflect.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/reflect.xhtml){.reference
> .external}

------------------------------------------------------------------------

vec3 **refract**(vec3 I, vec3 N, float eta)
:ref:\`🔗\<shader_func_refract\>\`

> Calculate the refraction direction for an incident vector.
>
> For a given incident vector `I`{.docutils .literal}, surface normal
> `N`{.docutils .literal} and ratio of indices of refraction,
> `eta`{.docutils .literal}, refract returns the refraction vector,
> `R`{.docutils .literal}.
>
> `R`{.docutils .literal} is calculated as:
>
> ``` {.code .glsl .literal-block}
>
> k = 1.0 - eta * eta * (1.0 - dot(N, I) * dot(N, I));
> if (k < 0.0)
>     R = genType(0.0);       // or genDType(0.0)
> else
>     R = eta * I - (eta * dot(N, I) + sqrt(k)) * N;
> ```
>
> ::: {.admonition .note}
> Note
>
> The input parameters I and N should be normalized in order to achieve
> the desired result.
> :::
>
>   ------------ -------------------------------------
>   param I:     The incident vector.
>   param N:     The normal vector.
>   param eta:   The ratio of indices of refraction.
>   return:      The refraction vector.
>   ------------ -------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/refract.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/refract.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **faceforward**(\|vec_type\| N, \|vec_type\| I,
\|vec_type\| Nref) :ref:\`🔗\<shader_func_faceforward\>\`

> Returns a vector pointing in the same direction as another.
>
> Orients a vector to point away from a surface as defined by its
> normal. If `dot(Nref, I) < 0`{.docutils .literal} faceforward returns
> `N`{.docutils .literal}, otherwise it returns [`-N`{.docutils
> .literal}](.pre).
>
>   ------------- -----------------------
>   param N:      The vector to orient.
>   param I:      The incident vector.
>   param Nref:   The reference vector.
>   return:       The oriented vector.
>   ------------- -----------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/faceforward.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/faceforward.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|mat_type\| **matrixCompMult**(\|mat_type\| x, \|mat_type\| y)
:ref:\`🔗\<shader_func_matrixCompMult\>\`

> Perform a :ref:\`component-wise \<shading_componentwise\>\`
> multiplication of two matrices.
>
> Performs a component-wise multiplication of two matrices, yielding a
> result matrix where each component, [`result[i][j]`{.docutils
> .literal}]{.pre} is computed as the scalar product of
> [`x[i][j]`{.docutils .literal}]{.pre} and [`y[i][j]`{.docutils
> .literal}]{.pre}.
>
>   ---------- ---------------------------------
>   param x:   The first matrix multiplicand.
>   param y:   The second matrix multiplicand.
>   return:    The resultant matrix.
>   ---------- ---------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/matrixCompMult.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/matrixCompMult.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|mat_type\| **outerProduct**(\|vec_type\| column, \|vec_type\| row)
:ref:\`🔗\<shader_func_outerProduct\>\`

> Calculate the outer product of a pair of vectors.
>
> Does a linear algebraic matrix multiply `column * row`{.docutils
> .literal}, yielding a matrix whose number of rows is the number of
> components in `column`{.docutils .literal} and whose number of columns
> is the number of components in `row`{.docutils .literal}.
>
>   --------------- ---------------------------------------
>   param column:   The column vector for multiplication.
>   param row:      The row vector for multiplication.
>   return:         The outer product matrix.
>   --------------- ---------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/outerProduct.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/outerProduct.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|mat_type\| **transpose**(\|mat_type\| m)
:ref:\`🔗\<shader_func_transpose\>\`

> Calculate the transpose of a matrix.
>
>   ---------- ---------------------------------------------------------------------------------
>   param m:   The matrix to transpose.
>   return:    A new matrix that is the transpose of the input matrix `m`{.docutils .literal}.
>   ---------- ---------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/transpose.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/transpose.xhtml){.reference
> .external}

------------------------------------------------------------------------

float **determinant**(\|mat_type\| m)
:ref:\`🔗\<shader_func_determinant\>\`

> Calculate the determinant of a matrix.
>
>   ---------- --------------------------------------------------------------
>   param m:   The matrix.
>   return:    The determinant of the input matrix `m`{.docutils .literal}.
>   ---------- --------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/determinant.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/determinant.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|mat_type\| **inverse**(\|mat_type\| m)
:ref:\`🔗\<shader_func_inverse\>\`

> Calculate the inverse of a matrix.
>
> The values in the returned matrix are undefined if `m`{.docutils
> .literal} is singular or poorly-conditioned (nearly singular).
>
>   ---------- --------------------------------------------------------------------------------
>   param m:   The matrix of which to take the inverse.
>   return:    A new matrix which is the inverse of the input matrix `m`{.docutils .literal}.
>   ---------- --------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/inverse.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/inverse.xhtml){.reference
> .external}
:::
::::

------------------------------------------------------------------------

:::: {#comparison-functions .classref-reftable-group .section}
# Comparison functions

  ------------------- -------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------
  \|vec_bool_type\|   :ref:\`lessThan\<shader_func_lessThan\>\`(\|vec_type\| x, \|vec_type\| y)                    Bool vector comparison on \< int/uint/float vectors.
  \|vec_bool_type\|   :ref:\`greaterThan\<shader_func_greaterThan\>\`(\|vec_type\| x, \|vec_type\| y)              Bool vector comparison on \> int/uint/float vectors.
  \|vec_bool_type\|   :ref:\`lessThanEqual\<shader_func_lessThanEqual\>\`(\|vec_type\| x, \|vec_type\| y)          Bool vector comparison on \<= int/uint/float vectors.
  \|vec_bool_type\|   :ref:\`greaterThanEqual\<shader_func_greaterThanEqual\>\`( \|vec_type\| x, \|vec_type\| y)   Bool vector comparison on \>= int/uint/float vectors.
  \|vec_bool_type\|   :ref:\`equal\<shader_func_equal\>\`(\|vec_type\| x, \|vec_type\| y)                          Bool vector comparison on == int/uint/float vectors.
  \|vec_bool_type\|   :ref:\`notEqual\<shader_func_notEqual\>\`(\|vec_type\| x, \|vec_type\| y)                    Bool vector comparison on != int/uint/float vectors.
  bool                :ref:\`any\<shader_func_any\>\`(\|vec_bool_type\| x)                                         `true`{.docutils .literal} if any component is `true`{.docutils .literal}, `false`{.docutils .literal} otherwise.
  bool                :ref:\`all\<shader_func_all\>\`(\|vec_bool_type\| x)                                         `true`{.docutils .literal} if all components are `true`{.docutils .literal}, `false`{.docutils .literal} otherwise.
  \|vec_bool_type\|   :ref:\`not\<shader_func_not\>\`(\|vec_bool_type\| x)                                         Invert boolean vector.
  ------------------- -------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------

::: {#comparison-function-descriptions .classref-descriptions-group .section}
## Comparison function descriptions

\|vec_bool_type\| **lessThan**(\|vec_type\| x, \|vec_type\| y)
:ref:\`🔗\<shader_func_lessThan\>\`

> Performs a :ref:\`component-wise\<shading_componentwise\>\` less-than
> comparison of two vectors.
>
>   ---------- ------------------------------------------------------------------------------------------------------------------
>   param x:   The first vector to compare.
>   param y:   The second vector to compare.
>   return:    A boolean vector in which each element `i`{.docutils .literal} is computed as `x[i] < y[i]`{.docutils .literal}.
>   ---------- ------------------------------------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/lessThan.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/lessThan.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_bool_type\| **greaterThan**(\|vec_type\| x, \|vec_type\| y)
:ref:\`🔗\<shader_func_greaterThan\>\`

> Performs a :ref:\`component-wise\<shading_componentwise\>\`
> greater-than comparison of two vectors.
>
>   ---------- ------------------------------------------------------------------------------------------------------------------
>   param x:   The first vector to compare.
>   param y:   The second vector to compare.
>   return:    A boolean vector in which each element `i`{.docutils .literal} is computed as `x[i] > y[i]`{.docutils .literal}.
>   ---------- ------------------------------------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/greaterThan.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/greaterThan.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_bool_type\| **lessThanEqual**(\|vec_type\| x, \|vec_type\| y)
:ref:\`🔗\<shader_func_lessThanEqual\>\`

> Performs a :ref:\`component-wise\<shading_componentwise\>\`
> less-than-or-equal comparison of two vectors.
>
>   ---------- -------------------------------------------------------------------------------------------------------------------
>   param x:   The first vector to compare.
>   param y:   The second vector to compare.
>   return:    A boolean vector in which each element `i`{.docutils .literal} is computed as `x[i] <= y[i]`{.docutils .literal}.
>   ---------- -------------------------------------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/lessThanEqual.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/lessThanEqual.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_bool_type\| **greaterThanEqual**(\|vec_type\| x, \|vec_type\| y)
:ref:\`🔗\<shader_func_greaterThanEqual\>\`

> Performs a :ref:\`component-wise\<shading_componentwise\>\`
> greater-than-or-equal comparison of two vectors.
>
>   ---------- -------------------------------------------------------------------------------------------------------------------
>   param x:   The first vector to compare.
>   param y:   The second vector to compare.
>   return:    A boolean vector in which each element `i`{.docutils .literal} is computed as `x[i] >= y[i]`{.docutils .literal}.
>   ---------- -------------------------------------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/greaterThanEqual.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/greaterThanEqual.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_bool_type\| **equal**(\|vec_type\| x, \|vec_type\| y)
:ref:\`🔗\<shader_func_equal\>\`

> Performs a :ref:\`component-wise\<shading_componentwise\>\` equal-to
> comparison of two vectors.
>
>   ---------- -------------------------------------------------------------------------------------------------------------------
>   param x:   The first vector to compare.
>   param y:   The second vector to compare.
>   return:    A boolean vector in which each element `i`{.docutils .literal} is computed as `x[i] == y[i]`{.docutils .literal}.
>   ---------- -------------------------------------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/equal.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/equal.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_bool_type\| **notEqual**(\|vec_type\| x, \|vec_type\| y)
:ref:\`🔗\<shader_func_notEqual\>\`

> Performs a :ref:\`component-wise\<shading_componentwise\>\`
> not-equal-to comparison of two vectors.
>
>   ---------- -------------------------------------------------------------------------------------------------------------------
>   param x:   The first vector for comparison.
>   param y:   The second vector for comparison.
>   return:    A boolean vector in which each element `i`{.docutils .literal} is computed as `x[i] != y[i]`{.docutils .literal}.
>   ---------- -------------------------------------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/notEqual.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/notEqual.xhtml){.reference
> .external}

------------------------------------------------------------------------

bool **any**(\|vec_bool_type\| x) :ref:\`🔗\<shader_func_any\>\`

> Returns `true`{.docutils .literal} if any element of a boolean vector
> is `true`{.docutils .literal}, `false`{.docutils .literal} otherwise.
>
> Functionally equivalent to:
>
> ``` literal-block
>
> bool any(bvec x) {     // bvec can be bvec2, bvec3 or bvec4
>     bool result = false;
>     int i;
>     for (i = 0; i < x.length(); ++i) {
>         result |= x[i];
>     }
>     return result;
> }
> ```
>
>   ---------- -------------------------------------------------------
>   param x:   The vector to be tested for truth.
>   return:    True if any element of x is true and false otherwise.
>   ---------- -------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/any.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/any.xhtml){.reference
> .external}

------------------------------------------------------------------------

bool **all**(\|vec_bool_type\| x) :ref:\`🔗\<shader_func_all\>\`

> Returns `true`{.docutils .literal} if all elements of a boolean vector
> are `true`{.docutils .literal}, `false`{.docutils .literal} otherwise.
>
> Functionally equivalent to:
>
> ``` literal-block
>
> bool all(bvec x)       // bvec can be bvec2, bvec3 or bvec4
> {
>     bool result = true;
>     int i;
>     for (i = 0; i < x.length(); ++i)
>     {
>         result &= x[i];
>     }
>     return result;
> }
> ```
>
>   ---------- -------------------------------------------------------------------------------------------------------------------------------------------------
>   param x:   The vector to be tested for truth.
>   return:    `true`{.docutils .literal} if all elements of `x`{.docutils .literal} are `true`{.docutils .literal} and `false`{.docutils .literal} otherwise.
>   ---------- -------------------------------------------------------------------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/all.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/all.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_bool_type\| **not**(\|vec_bool_type\| x)
:ref:\`🔗\<shader_func_not\>\`

> Logically invert a boolean vector.
>
>   ---------- -----------------------------------------------------------------------
>   param x:   The vector to be inverted.
>   return:    A new boolean vector for which each element i is computed as !x\[i\].
>   ---------- -----------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/not.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/not.xhtml){.reference
> .external}
:::
::::

------------------------------------------------------------------------

:::: {#texture-functions .classref-reftable-group .section}
# Texture functions

+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| :::::::: {.first .last .line-block}  | :::::::: {.first .last .line-block}                                               | Get the size of a     |
| ::: line                             | ::: line                                                                          | texture.              |
| ivec2                                | :ref:\`textureSize\<shader_func_textureSize\>\`(\|gsampler2D\| s, int lod)        |                       |
| :::                                  | :::                                                                               | For performance       |
|                                      |                                                                                   | reasons, this         |
| ::: line                             | ::: line                                                                          | function should be    |
| ivec2                                | :ref:\`textureSize\<shader_func_textureSize\>\`(samplerCube s, int lod)           | avoided as it always  |
| :::                                  | :::                                                                               | performs a full       |
|                                      |                                                                                   | texture read. When    |
| ::: line                             | ::: line                                                                          | possible, you should  |
| ivec2                                | :ref:\`textureSize\<shader_func_textureSize\>\`(samplerCubeArray s, int lod)      | pass the texture size |
| :::                                  | :::                                                                               | as a uniform instead. |
|                                      |                                                                                   |                       |
| ::: line                             | ::: line                                                                          |                       |
| ivec3                                | :ref:\`textureSize\<shader_func_textureSize\>\`(\|gsampler2DArray\| s, int lod)   |                       |
| :::                                  | :::                                                                               |                       |
|                                      |                                                                                   |                       |
| ::: line                             | ::: line                                                                          |                       |
| ivec3                                | :ref:\`textureSize\<shader_func_textureSize\>\`(\|gsampler3D\| s, int lod)        |                       |
| :::                                  | :::                                                                               |                       |
| ::::::::                             | ::::::::                                                                          |                       |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| ::::::: {.first .last .line-block}   | ::::::: {.first .last .line-block}                                                | Compute the           |
| ::: line                             | ::: line                                                                          | level-of-detail that  |
| vec2                                 | :ref:\`textureQueryLod\<shader_func_textureQueryLod\>\`(\|gsampler2D\| s, vec2 p) | would be used to      |
| :::                                  | :::                                                                               | sample from a         |
|                                      |                                                                                   | texture.              |
| ::: line                             | ::: line                                                                          |                       |
| vec3                                 | :ref:\`textureQueryLod\<shader_func_textureQueryLod\>\`(\|gsampler2DArray\| s,    |                       |
| :::                                  | vec2 p)                                                                           |                       |
|                                      | :::                                                                               |                       |
| ::: line                             |                                                                                   |                       |
| vec2                                 | ::: line                                                                          |                       |
| :::                                  | :ref:\`textureQueryLod\<shader_func_textureQueryLod\>\`(\|gsampler3D\| s, vec3 p) |                       |
|                                      | :::                                                                               |                       |
| ::: line                             |                                                                                   |                       |
| vec2                                 | ::: line                                                                          |                       |
| :::                                  | :ref:\`textureQueryLod\<shader_func_textureQueryLod\>\`(samplerCube s, vec3 p)    |                       |
| :::::::                              | :::                                                                               |                       |
|                                      | :::::::                                                                           |                       |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| ::::::: {.first .last .line-block}   | ::::::: {.first .last .line-block}                                                | Get the number of     |
| ::: line                             | ::: line                                                                          | accessible mipmap     |
| int                                  | :ref:\`textureQueryLevels\<shader_func_textureQueryLevels\>\`(\|gsampler2D\| s)   | levels of a texture.  |
| :::                                  | :::                                                                               |                       |
|                                      |                                                                                   |                       |
| ::: line                             | ::: line                                                                          |                       |
| int                                  | :ref:\`textureQueryLevels\<shader_func_textureQueryLevels\>\`(\|gsampler2DArray\| |                       |
| :::                                  | s)                                                                                |                       |
|                                      | :::                                                                               |                       |
| ::: line                             |                                                                                   |                       |
| int                                  | ::: line                                                                          |                       |
| :::                                  | :ref:\`textureQueryLevels\<shader_func_textureQueryLevels\>\`(\|gsampler3D\| s)   |                       |
|                                      | :::                                                                               |                       |
| ::: line                             |                                                                                   |                       |
| int                                  | ::: line                                                                          |                       |
| :::                                  | :ref:\`textureQueryLevels\<shader_func_textureQueryLevels\>\`(samplerCube s)      |                       |
| :::::::                              | :::                                                                               |                       |
|                                      | :::::::                                                                           |                       |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| ::::::::: {.first .last .line-block} | ::::::::: {.first .last .line-block}                                              | Performs a texture    |
| ::: line                             | ::: line                                                                          | read.                 |
| \|gvec4_type\|                       | :ref:\`texture\<shader_func_texture\>\`(\|gsampler2D\| s, vec2 p \[, float bias\] |                       |
| :::                                  | )                                                                                 |                       |
|                                      | :::                                                                               |                       |
| ::: line                             |                                                                                   |                       |
| \|gvec4_type\|                       | ::: line                                                                          |                       |
| :::                                  | :ref:\`texture\<shader_func_texture\>\`(\|gsampler2DArray\| s, vec3 p \[, float   |                       |
|                                      | bias\] )                                                                          |                       |
| ::: line                             | :::                                                                               |                       |
| \|gvec4_type\|                       |                                                                                   |                       |
| :::                                  | ::: line                                                                          |                       |
|                                      | :ref:\`texture\<shader_func_texture\>\`(\|gsampler3D\| s, vec3 p \[, float bias\] |                       |
| ::: line                             | )                                                                                 |                       |
| vec4                                 | :::                                                                               |                       |
| :::                                  |                                                                                   |                       |
|                                      | ::: line                                                                          |                       |
| ::: line                             | :ref:\`texture\<shader_func_texture\>\`(samplerCube s, vec3 p \[, float bias\] )  |                       |
| vec4                                 | :::                                                                               |                       |
| :::                                  |                                                                                   |                       |
|                                      | ::: line                                                                          |                       |
| ::: line                             | :ref:\`texture\<shader_func_texture\>\`(samplerCubeArray s, vec4 p \[, float      |                       |
| vec4                                 | bias\] )                                                                          |                       |
| :::                                  | :::                                                                               |                       |
| :::::::::                            |                                                                                   |                       |
|                                      | ::: line                                                                          |                       |
|                                      | :ref:\`texture\<shader_func_texture\>\`(samplerExternalOES s, vec2 p \[, float    |                       |
|                                      | bias\] )                                                                          |                       |
|                                      | :::                                                                               |                       |
|                                      | :::::::::                                                                         |                       |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| :::::: {.first .last .line-block}    | :::::: {.first .last .line-block}                                                 | Performs a texture    |
| ::: line                             | ::: line                                                                          | read with projection. |
| \|gvec4_type\|                       | :ref:\`textureProj\<shader_func_textureProj\>\`(\|gsampler2D\| s, vec3 p \[,      |                       |
| :::                                  | float bias\] )                                                                    |                       |
|                                      | :::                                                                               |                       |
| ::: line                             |                                                                                   |                       |
| \|gvec4_type\|                       | ::: line                                                                          |                       |
| :::                                  | :ref:\`textureProj\<shader_func_textureProj\>\`(\|gsampler2D\| s, vec4 p \[,      |                       |
|                                      | float bias\] )                                                                    |                       |
| ::: line                             | :::                                                                               |                       |
| \|gvec4_type\|                       |                                                                                   |                       |
| :::                                  | ::: line                                                                          |                       |
| ::::::                               | :ref:\`textureProj\<shader_func_textureProj\>\`(\|gsampler3D\| s, vec4 p \[,      |                       |
|                                      | float bias\] )                                                                    |                       |
|                                      | :::                                                                               |                       |
|                                      | ::::::                                                                            |                       |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| :::::::: {.first .last .line-block}  | :::::::: {.first .last .line-block}                                               | Performs a texture    |
| ::: line                             | ::: line                                                                          | read at custom        |
| \|gvec4_type\|                       | :ref:\`textureLod\<shader_func_textureLod\>\`(\|gsampler2D\| s, vec2 p, float     | mipmap.               |
| :::                                  | lod)                                                                              |                       |
|                                      | :::                                                                               |                       |
| ::: line                             |                                                                                   |                       |
| \|gvec4_type\|                       | ::: line                                                                          |                       |
| :::                                  | :ref:\`textureLod\<shader_func_textureLod\>\`(\|gsampler2DArray\| s, vec3 p,      |                       |
|                                      | float lod)                                                                        |                       |
| ::: line                             | :::                                                                               |                       |
| \|gvec4_type\|                       |                                                                                   |                       |
| :::                                  | ::: line                                                                          |                       |
|                                      | :ref:\`textureLod\<shader_func_textureLod\>\`(\|gsampler3D\| s, vec3 p, float     |                       |
| ::: line                             | lod)                                                                              |                       |
| vec4                                 | :::                                                                               |                       |
| :::                                  |                                                                                   |                       |
|                                      | ::: line                                                                          |                       |
| ::: line                             | :ref:\`textureLod\<shader_func_textureLod\>\`(samplerCube s, vec3 p, float lod)   |                       |
| vec4                                 | :::                                                                               |                       |
| :::                                  |                                                                                   |                       |
| ::::::::                             | ::: line                                                                          |                       |
|                                      | :ref:\`textureLod\<shader_func_textureLod\>\`(samplerCubeArray s, vec4 p, float   |                       |
|                                      | lod)                                                                              |                       |
|                                      | :::                                                                               |                       |
|                                      | ::::::::                                                                          |                       |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| :::::: {.first .last .line-block}    | :::::: {.first .last .line-block}                                                 | Performs a texture    |
| ::: line                             | ::: line                                                                          | read with             |
| \|gvec4_type\|                       | :ref:\`textureProjLod\<shader_func_textureProjLod\>\`(\|gsampler2D\| s, vec3 p,   | projection/LOD.       |
| :::                                  | float lod)                                                                        |                       |
|                                      | :::                                                                               |                       |
| ::: line                             |                                                                                   |                       |
| \|gvec4_type\|                       | ::: line                                                                          |                       |
| :::                                  | :ref:\`textureProjLod\<shader_func_textureProjLod\>\`(\|gsampler2D\| s, vec4 p,   |                       |
|                                      | float lod)                                                                        |                       |
| ::: line                             | :::                                                                               |                       |
| \|gvec4_type\|                       |                                                                                   |                       |
| :::                                  | ::: line                                                                          |                       |
| ::::::                               | :ref:\`textureProjLod\<shader_func_textureProjLod\>\`(\|gsampler3D\| s, vec4 p,   |                       |
|                                      | float lod)                                                                        |                       |
|                                      | :::                                                                               |                       |
|                                      | ::::::                                                                            |                       |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| :::::::: {.first .last .line-block}  | :::::::: {.first .last .line-block}                                               | Performs a texture    |
| ::: line                             | ::: line                                                                          | read with explicit    |
| \|gvec4_type\|                       | :ref:\`textureGrad\<shader_func_textureGrad\>\`(\|gsampler2D\| s, vec2 p, vec2    | gradients.            |
| :::                                  | dPdx, vec2 dPdy)                                                                  |                       |
|                                      | :::                                                                               |                       |
| ::: line                             |                                                                                   |                       |
| \|gvec4_type\|                       | ::: line                                                                          |                       |
| :::                                  | :ref:\`textureGrad\<shader_func_textureGrad\>\`(\|gsampler2DArray\| s, vec3 p,    |                       |
|                                      | vec2 dPdx, vec2 dPdy)                                                             |                       |
| ::: line                             | :::                                                                               |                       |
| \|gvec4_type\|                       |                                                                                   |                       |
| :::                                  | ::: line                                                                          |                       |
|                                      | :ref:\`textureGrad\<shader_func_textureGrad\>\`(\|gsampler3D\| s, vec3 p, vec2    |                       |
| ::: line                             | dPdx, vec2 dPdy)                                                                  |                       |
| vec4                                 | :::                                                                               |                       |
| :::                                  |                                                                                   |                       |
|                                      | ::: line                                                                          |                       |
| ::: line                             | :ref:\`textureGrad\<shader_func_textureGrad\>\`(samplerCube s, vec3 p, vec3 dPdx, |                       |
| vec4                                 | vec3 dPdy)                                                                        |                       |
| :::                                  | :::                                                                               |                       |
| ::::::::                             |                                                                                   |                       |
|                                      | ::: line                                                                          |                       |
|                                      | :ref:\`textureGrad\<shader_func_textureGrad\>\`(samplerCubeArray s, vec3 p, vec3  |                       |
|                                      | dPdx, vec3 dPdy)                                                                  |                       |
|                                      | :::                                                                               |                       |
|                                      | ::::::::                                                                          |                       |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| :::::: {.first .last .line-block}    | :::::: {.first .last .line-block}                                                 | Performs a texture    |
| ::: line                             | ::: line                                                                          | read with             |
| \|gvec4_type\|                       | :ref:\`textureProjGrad\<shader_func_textureProjGrad\>\`(\|gsampler2D\| s, vec3 p, | projection/LOD and    |
| :::                                  | vec2 dPdx, vec2 dPdy)                                                             | with explicit         |
|                                      | :::                                                                               |                       |
| ::: line                             |                                                                                   |                       |
| \|gvec4_type\|                       | ::: line                                                                          |                       |
| :::                                  | :ref:\`textureProjGrad\<shader_func_textureProjGrad\>\`(\|gsampler2D\| s, vec4 p, |                       |
|                                      | vec2 dPdx, vec2 dPdy)                                                             |                       |
| ::: line                             | :::                                                                               |                       |
| \|gvec4_type\|                       |                                                                                   |                       |
| :::                                  | ::: line                                                                          |                       |
| ::::::                               | :ref:\`textureProjGrad\<shader_func_textureProjGrad\>\`(\|gsampler3D\| s, vec4 p, |                       |
|                                      | vec3 dPdx, vec3 dPdy)                                                             |                       |
|                                      | :::                                                                               |                       |
|                                      | ::::::                                                                            |                       |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| :::::: {.first .last .line-block}    | :::::: {.first .last .line-block}                                                 | Fetches a single      |
| ::: line                             | ::: line                                                                          | texel using integer   |
| \|gvec4_type\|                       | :ref:\`texelFetch\<shader_func_texelFetch\>\`(\|gsampler2D\| s, ivec2 p, int lod) | coordinates.          |
| :::                                  | :::                                                                               |                       |
|                                      |                                                                                   |                       |
| ::: line                             | ::: line                                                                          |                       |
| \|gvec4_type\|                       | :ref:\`texelFetch\<shader_func_texelFetch\>\`(\|gsampler2DArray\| s, ivec3 p, int |                       |
| :::                                  | lod)                                                                              |                       |
|                                      | :::                                                                               |                       |
| ::: line                             |                                                                                   |                       |
| \|gvec4_type\|                       | ::: line                                                                          |                       |
| :::                                  | :ref:\`texelFetch\<shader_func_texelFetch\>\`(\|gsampler3D\| s, ivec3 p, int lod) |                       |
| ::::::                               | :::                                                                               |                       |
|                                      | ::::::                                                                            |                       |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| :::::: {.first .last .line-block}    | :::::: {.first .last .line-block}                                                 | Gathers four texels   |
| ::: line                             | ::: line                                                                          | from a texture.       |
| \|gvec4_type\|                       | :ref:\`textureGather\<shader_func_textureGather\>\`(\|gsampler2D\| s, vec2 p \[,  |                       |
| :::                                  | int comps\] )                                                                     |                       |
|                                      | :::                                                                               |                       |
| ::: line                             |                                                                                   |                       |
| \|gvec4_type\|                       | ::: line                                                                          |                       |
| :::                                  | :ref:\`textureGather\<shader_func_textureGather\>\`(\|gsampler2DArray\| s, vec3 p |                       |
|                                      | \[, int comps\] )                                                                 |                       |
| ::: line                             | :::                                                                               |                       |
| vec4                                 |                                                                                   |                       |
| :::                                  | ::: line                                                                          |                       |
| ::::::                               | :ref:\`textureGather\<shader_func_textureGather\>\`(samplerCube s, vec3 p \[, int |                       |
|                                      | comps\] )                                                                         |                       |
|                                      | :::                                                                               |                       |
|                                      | ::::::                                                                            |                       |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| \|vec_type\|                         | :ref:\`dFdx\<shader_func_dFdx\>\`(\|vec_type\| p)                                 | Derivative with       |
|                                      |                                                                                   | respect to            |
|                                      |                                                                                   | `x`{.docutils         |
|                                      |                                                                                   | .literal} window      |
|                                      |                                                                                   | coordinate, automatic |
|                                      |                                                                                   | granularity.          |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| \|vec_type\|                         | :ref:\`dFdxCoarse\<shader_func_dFdxCoarse\>\`(\|vec_type\| p)                     | Derivative with       |
|                                      |                                                                                   | respect to            |
|                                      |                                                                                   | `x`{.docutils         |
|                                      |                                                                                   | .literal} window      |
|                                      |                                                                                   | coordinate, course    |
|                                      |                                                                                   | granularity.          |
|                                      |                                                                                   |                       |
|                                      |                                                                                   | Not available when    |
|                                      |                                                                                   | using the             |
|                                      |                                                                                   | Compatibility         |
|                                      |                                                                                   | renderer.             |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| \|vec_type\|                         | :ref:\`dFdxFine\<shader_func_dFdxFine\>\`(\|vec_type\| p)                         | Derivative with       |
|                                      |                                                                                   | respect to            |
|                                      |                                                                                   | `x`{.docutils         |
|                                      |                                                                                   | .literal} window      |
|                                      |                                                                                   | coordinate, fine      |
|                                      |                                                                                   | granularity.          |
|                                      |                                                                                   |                       |
|                                      |                                                                                   | Not available when    |
|                                      |                                                                                   | using the             |
|                                      |                                                                                   | Compatibility         |
|                                      |                                                                                   | renderer.             |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| \|vec_type\|                         | :ref:\`dFdy\<shader_func_dFdy\>\`(\|vec_type\| p)                                 | Derivative with       |
|                                      |                                                                                   | respect to            |
|                                      |                                                                                   | `y`{.docutils         |
|                                      |                                                                                   | .literal} window      |
|                                      |                                                                                   | coordinate, automatic |
|                                      |                                                                                   | granularity.          |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| \|vec_type\|                         | :ref:\`dFdyCoarse\<shader_func_dFdyCoarse\>\`(\|vec_type\| p)                     | Derivative with       |
|                                      |                                                                                   | respect to            |
|                                      |                                                                                   | `y`{.docutils         |
|                                      |                                                                                   | .literal} window      |
|                                      |                                                                                   | coordinate, course    |
|                                      |                                                                                   | granularity.          |
|                                      |                                                                                   |                       |
|                                      |                                                                                   | Not available when    |
|                                      |                                                                                   | using the             |
|                                      |                                                                                   | Compatibility         |
|                                      |                                                                                   | renderer.             |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| \|vec_type\|                         | :ref:\`dFdyFine\<shader_func_dFdyFine\>\`(\|vec_type\| p)                         | Derivative with       |
|                                      |                                                                                   | respect to            |
|                                      |                                                                                   | `y`{.docutils         |
|                                      |                                                                                   | .literal} window      |
|                                      |                                                                                   | coordinate, fine      |
|                                      |                                                                                   | granularity.          |
|                                      |                                                                                   |                       |
|                                      |                                                                                   | Not available when    |
|                                      |                                                                                   | using the             |
|                                      |                                                                                   | Compatibility         |
|                                      |                                                                                   | renderer.             |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| \|vec_type\|                         | :ref:\`fwidth\<shader_func_fwidth\>\`(\|vec_type\| p)                             | Sum of absolute       |
|                                      |                                                                                   | derivative in         |
|                                      |                                                                                   | `x`{.docutils         |
|                                      |                                                                                   | .literal} and         |
|                                      |                                                                                   | `y`{.docutils         |
|                                      |                                                                                   | .literal}.            |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| \|vec_type\|                         | :ref:\`fwidthCoarse\<shader_func_fwidthCoarse\>\`(\|vec_type\| p)                 | Sum of absolute       |
|                                      |                                                                                   | derivative in         |
|                                      |                                                                                   | `x`{.docutils         |
|                                      |                                                                                   | .literal} and         |
|                                      |                                                                                   | `y`{.docutils         |
|                                      |                                                                                   | .literal}.            |
|                                      |                                                                                   |                       |
|                                      |                                                                                   | Not available when    |
|                                      |                                                                                   | using the             |
|                                      |                                                                                   | Compatibility         |
|                                      |                                                                                   | renderer.             |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+
| \|vec_type\|                         | :ref:\`fwidthFine\<shader_func_fwidthFine\>\`(\|vec_type\| p)                     | Sum of absolute       |
|                                      |                                                                                   | derivative in         |
|                                      |                                                                                   | `x`{.docutils         |
|                                      |                                                                                   | .literal} and         |
|                                      |                                                                                   | `y`{.docutils         |
|                                      |                                                                                   | .literal}.            |
|                                      |                                                                                   |                       |
|                                      |                                                                                   | Not available when    |
|                                      |                                                                                   | using the             |
|                                      |                                                                                   | Compatibility         |
|                                      |                                                                                   | renderer.             |
+--------------------------------------+-----------------------------------------------------------------------------------+-----------------------+

::: {#texture-function-descriptions .classref-descriptions-group .section}
## Texture function descriptions

ivec2 **textureSize**(\|gsampler2D\| s, int lod)
:ref:\`🔗\<shader_func_textureSize\>\`

ivec2 **textureSize**(samplerCube s, int lod)
:ref:\`🔗\<shader_func_textureSize\>\`

ivec2 **textureSize**(samplerCubeArray s, int lod)
:ref:\`🔗\<shader_func_textureSize\>\`

ivec3 **textureSize**(\|gsampler2DArray\| s, int lod)
:ref:\`🔗\<shader_func_textureSize\>\`

ivec3 **textureSize**(\|gsampler3D\| s, int lod)
:ref:\`🔗\<shader_func_textureSize\>\`

> Retrieves the dimensions of a level of a texture.
>
> Returns the dimensions of level `lod`{.docutils .literal} (if present)
> of the texture bound to sampler.
>
> The components in the return value are filled in, in order, with the
> width, height and depth of the texture. For the array forms, the last
> component of the return value is the number of layers in the texture
> array.
>
>   ------------ -------------------------------------------------------------------------------------------------
>   param s:     The sampler to which the texture whose dimensions to retrieve is bound.
>   param lod:   The level of the texture for which to retrieve the dimensions.
>   return:      The dimensions of level `lod`{.docutils .literal} (if present) of the texture bound to sampler.
>   ------------ -------------------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureSize.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureSize.xhtml){.reference
> .external}

------------------------------------------------------------------------

vec2 **textureQueryLod**(\|gsampler2D\| s, vec2 p)
:ref:\`🔗\<shader_func_textureQueryLod\>\`

vec2 **textureQueryLod**(\|gsampler2DArray\| s, vec2 p)
:ref:\`🔗\<shader_func_textureQueryLod\>\`

vec2 **textureQueryLod**(\|gsampler3D\| s, vec3 p)
:ref:\`🔗\<shader_func_textureQueryLod\>\`

vec2 **textureQueryLod**(samplerCube s, vec3 p)
:ref:\`🔗\<shader_func_textureQueryLod\>\`

> ::: {.admonition .note}
> Note
>
> Available only in the fragment shader.
> :::
>
> Compute the level-of-detail that would be used to sample from a
> texture.
>
> The mipmap array(s) that would be accessed is returned in the x
> component of the return value. The computed level-of-detail relative
> to the base level is returned in the y component of the return value.
>
> If called on an incomplete texture, the result of the operation is
> undefined.
>
>   ---------- ----------------------------------------------------------------------------------
>   param s:   The sampler to which the texture whose level-of-detail will be queried is bound.
>   param p:   The texture coordinates at which the level-of-detail will be queried.
>   return:    See description.
>   ---------- ----------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureQueryLod.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureQueryLod.xhtml){.reference
> .external}

------------------------------------------------------------------------

int **textureQueryLevels**(\|gsampler2D\| s)
:ref:\`🔗\<shader_func_textureQueryLevels\>\`

int **textureQueryLevels**(\|gsampler2DArray\| s)
:ref:\`🔗\<shader_func_textureQueryLevels\>\`

int **textureQueryLevels**(\|gsampler3D\| s)
:ref:\`🔗\<shader_func_textureQueryLevels\>\`

int **textureQueryLevels**(samplerCube s)
:ref:\`🔗\<shader_func_textureQueryLevels\>\`

> Compute the number of accessible mipmap levels of a texture.
>
> If called on an incomplete texture, or if no texture is associated
> with sampler, `0`{.docutils .literal} is returned.
>
>   ---------- -------------------------------------------------------------------------------------
>   param s:   The sampler to which the texture whose mipmap level count will be queried is bound.
>   return:    The number of accessible mipmap levels in the texture, or `0`{.docutils .literal}.
>   ---------- -------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureQueryLevels.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureQueryLevels.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|gvec4_type\| **texture**(\|gsampler2D\| s, vec2 p \[, float bias\] )
:ref:\`🔗\<shader_func_texture\>\`

\|gvec4_type\| **texture**(\|gsampler2DArray\| s, vec3 p \[, float
bias\] ) :ref:\`🔗\<shader_func_texture\>\`

\|gvec4_type\| **texture**(\|gsampler3D\| s, vec3 p \[, float bias\] )
:ref:\`🔗\<shader_func_texture\>\`

vec4 **texture**(samplerCube s, vec3 p \[, float bias\] )
:ref:\`🔗\<shader_func_texture\>\`

vec4 **texture**(samplerCubeArray s, vec4 p \[, float bias\] )
:ref:\`🔗\<shader_func_texture\>\`

vec4 **texture**(samplerExternalOES s, vec2 p \[, float bias\] )
:ref:\`🔗\<shader_func_texture\>\`

> Retrieves texels from a texture.
>
> Samples texels from the texture bound to `s`{.docutils .literal} at
> texture coordinate `p`{.docutils .literal}. An optional bias,
> specified in `bias`{.docutils .literal} is included in the
> level-of-detail computation that is used to choose mipmap(s) from
> which to sample.
>
> For shadow forms, the last component of `p`{.docutils .literal} is
> used as Dsub and the array layer is specified in the second to last
> component of `p`{.docutils .literal}. (The second component of
> `p`{.docutils .literal} is unused for 1D shadow lookups.)
>
> For non-shadow variants, the array layer comes from the last component
> of P.
>
>   ------------- --------------------------------------------------------------------------------
>   param s:      The sampler to which the texture from which texels will be retrieved is bound.
>   param p:      The texture coordinates at which texture will be sampled.
>   param bias:   An optional bias to be applied during level-of-detail computation.
>   return:       A texel.
>   ------------- --------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/texture.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/texture.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|gvec4_type\| **textureProj**(\|gsampler2D\| s, vec3 p \[, float bias\]
) :ref:\`🔗\<shader_func_textureProj\>\`

\|gvec4_type\| **textureProj**(\|gsampler2D\| s, vec4 p \[, float bias\]
) :ref:\`🔗\<shader_func_textureProj\>\`

\|gvec4_type\| **textureProj**(\|gsampler3D\| s, vec4 p \[, float bias\]
) :ref:\`🔗\<shader_func_textureProj\>\`

> Perform a texture lookup with projection.
>
> The texture coordinates consumed from `p`{.docutils .literal}, not
> including the last component of `p`{.docutils .literal}, are divided
> by the last component of `p`{.docutils .literal}. The resulting 3rd
> component of `p`{.docutils .literal} in the shadow forms is used as
> Dref. After these values are computed, the texture lookup proceeds as
> in texture.
>
>   ------------- --------------------------------------------------------------------------------
>   param s:      The sampler to which the texture from which texels will be retrieved is bound.
>   param p:      The texture coordinates at which texture will be sampled.
>   param bias:   Optional bias to be applied during level-of-detail computation.
>   return:       A texel.
>   ------------- --------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureProj.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureProj.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|gvec4_type\| **textureLod**(\|gsampler2D\| s, vec2 p, float lod)
:ref:\`🔗\<shader_func_textureLod\>\`

\|gvec4_type\| **textureLod**(\|gsampler2DArray\| s, vec3 p, float lod)
:ref:\`🔗\<shader_func_textureLod\>\`

\|gvec4_type\| **textureLod**(\|gsampler3D\| s, vec3 p, float lod)
:ref:\`🔗\<shader_func_textureLod\>\`

vec4 **textureLod**(samplerCube s, vec3 p, float lod)
:ref:\`🔗\<shader_func_textureLod\>\`

vec4 **textureLod**(samplerCubeArray s, vec4 p, float lod)
:ref:\`🔗\<shader_func_textureLod\>\`

> Performs a texture lookup at coordinate `p`{.docutils .literal} from
> the texture bound to sampler with an explicit level-of-detail as
> specified in `lod`{.docutils .literal}. `lod`{.docutils .literal}
> specifies λbase and sets the partial derivatives as follows:
>
> ``` literal-block
>
> δu/δx=0, δv/δx=0, δw/δx=0
> δu/δy=0, δv/δy=0, δw/δy=0
> ```
>
>   ------------ --------------------------------------------------------------------------------
>   param s:     The sampler to which the texture from which texels will be retrieved is bound.
>   param p:     The texture coordinates at which texture will be sampled.
>   param lod:   The explicit level-of-detail.
>   return:      A texel.
>   ------------ --------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureLod.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureLod.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|gvec4_type\| **textureProjLod**(\|gsampler2D\| s, vec3 p, float lod)
:ref:\`🔗\<shader_func_textureProjLod\>\`

\|gvec4_type\| **textureProjLod**(\|gsampler2D\| s, vec4 p, float lod)
:ref:\`🔗\<shader_func_textureProjLod\>\`

\|gvec4_type\| **textureProjLod**(\|gsampler3D\| s, vec4 p, float lod)
:ref:\`🔗\<shader_func_textureProjLod\>\`

> Performs a texture lookup with projection from an explicitly specified
> level-of-detail.
>
> The texture coordinates consumed from P, not including the last
> component of `p`{.docutils .literal}, are divided by the last
> component of `p`{.docutils .literal}. The resulting 3rd component of
> `p`{.docutils .literal} in the shadow forms is used as Dref. After
> these values are computed, the texture lookup proceeds as in
> textureLod\<shader_func_textureLod\>, with `lod`{.docutils .literal}
> used to specify the level-of-detail from which the texture will be
> sampled.
>
>   ------------ --------------------------------------------------------------------------------
>   param s:     The sampler to which the texture from which texels will be retrieved is bound.
>   param p:     The texture coordinates at which texture will be sampled.
>   param lod:   The explicit level-of-detail from which to fetch texels.
>   return:      a texel
>   ------------ --------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureProjLod.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureProjLod.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|gvec4_type\| **textureGrad**(\|gsampler2D\| s, vec2 p, vec2 dPdx, vec2
dPdy) :ref:\`🔗\<shader_func_textureGrad\>\`

\|gvec4_type\| **textureGrad**(\|gsampler2DArray\| s, vec3 p, vec2 dPdx,
vec2 dPdy) :ref:\`🔗\<shader_func_textureGrad\>\`

\|gvec4_type\| **textureGrad**(\|gsampler3D\| s, vec3 p, vec2 dPdx, vec2
dPdy) :ref:\`🔗\<shader_func_textureGrad\>\`

vec4 **textureGrad**(samplerCube s, vec3 p, vec3 dPdx, vec3 dPdy)
:ref:\`🔗\<shader_func_textureGrad\>\`

vec4 **textureGrad**(samplerCubeArray s, vec3 p, vec3 dPdx, vec3 dPdy)
:ref:\`🔗\<shader_func_textureGrad\>\`

> 
>
> Performs a texture lookup at coordinate `p`{.docutils .literal} from the texture bound to sampler with explicit texture coordinate gradiends as specified in `dPdx`{.docutils .literal} and `dPdy`{.docutils .literal}. Set:
>
> :   - `δs/δx=δp/δx`{.docutils .literal} for a 1D texture,
>       `δp.s/δx`{.docutils .literal} otherwise
>     - `δs/δy=δp/δy`{.docutils .literal} for a 1D texture,
>       `δp.s/δy`{.docutils .literal} otherwise
>     - `δt/δx=0.0`{.docutils .literal} for a 1D texture,
>       `δp.t/δx`{.docutils .literal} otherwise
>     - `δt/δy=0.0`{.docutils .literal} for a 1D texture,
>       `δp.t/δy`{.docutils .literal} otherwise
>     - `δr/δx=0.0`{.docutils .literal} for a 1D or 2D texture,
>       `δp.p/δx`{.docutils .literal} otherwise
>     - `δr/δy=0.0`{.docutils .literal} for a 1D or 2D texture,
>       `δp.p/δy`{.docutils .literal} otherwise
>
> For the cube version, the partial derivatives of `p`{.docutils
> .literal} are assumed to be in the coordinate system used before
> texture coordinates are projected onto the appropriate cube face.
>
>   ------------- --------------------------------------------------------------------------------
>   param s:      The sampler to which the texture from which texels will be retrieved is bound.
>   param p:      The texture coordinates at which texture will be sampled.
>   param dPdx:   The partial derivative of P with respect to window x.
>   param dPdy:   The partial derivative of P with respect to window y.
>   return:       A texel.
>   ------------- --------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureGrad.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureGrad.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|gvec4_type\| **textureProjGrad**(\|gsampler2D\| s, vec3 p, vec2 dPdx,
vec2 dPdy) :ref:\`🔗\<shader_func_textureProjGrad\>\`

\|gvec4_type\| **textureProjGrad**(\|gsampler2D\| s, vec4 p, vec2 dPdx,
vec2 dPdy) :ref:\`🔗\<shader_func_textureProjGrad\>\`

\|gvec4_type\| **textureProjGrad**(\|gsampler3D\| s, vec4 p, vec3 dPdx,
vec3 dPdy) :ref:\`🔗\<shader_func_textureProjGrad\>\`

> Perform a texture lookup with projection and explicit gradients.
>
> The texture coordinates consumed from `p`{.docutils .literal}, not
> including the last component of `p`{.docutils .literal}, are divided
> by the last component of `p`{.docutils .literal}. After these values
> are computed, the texture lookup proceeds as in
> textureGrad\<shader_func_textureGrad\>, passing `dPdx`{.docutils
> .literal} and `dPdy`{.docutils .literal} as gradients.
>
>   ------------- --------------------------------------------------------------------------------
>   param s:      The sampler to which the texture from which texels will be retrieved is bound.
>   param p:      The texture coordinates at which texture will be sampled.
>   param dPdx:   The partial derivative of `p`{.docutils .literal} with respect to window x.
>   param dPdy:   The partial derivative of `p`{.docutils .literal} with respect to window y.
>   return:       A texel.
>   ------------- --------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureProjGrad.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureProjGrad.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|gvec4_type\| **texelFetch**(\|gsampler2D\| s, ivec2 p, int lod)
:ref:\`🔗\<shader_func_texelFetch\>\`

\|gvec4_type\| **texelFetch**(\|gsampler2DArray\| s, ivec3 p, int lod)
:ref:\`🔗\<shader_func_texelFetch\>\`

\|gvec4_type\| **texelFetch**(\|gsampler3D\| s, ivec3 p, int lod)
:ref:\`🔗\<shader_func_texelFetch\>\`

> Performs a lookup of a single texel from texture coordinate
> `p`{.docutils .literal} in the texture bound to sampler.
>
>   ------------ ----------------------------------------------------------------------------------------
>   param s:     The sampler to which the texture from which texels will be retrieved is bound.
>   param p:     The texture coordinates at which texture will be sampled.
>   param lod:   Specifies the level-of-detail within the texture from which the texel will be fetched.
>   return:      A texel.
>   ------------ ----------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/texelFetch.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/texelFetch.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|gvec4_type\| **textureGather**(\|gsampler2D\| s, vec2 p \[, int
comps\] ) :ref:\`🔗\<shader_func_textureGather\>\`

\|gvec4_type\| **textureGather**(\|gsampler2DArray\| s, vec3 p \[, int
comps\] ) :ref:\`🔗\<shader_func_textureGather\>\`

vec4 **textureGather**(samplerCube s, vec3 p \[, int comps\] )
:ref:\`🔗\<shader_func_textureGather\>\`

> Gathers four texels from a texture.
>
> Returns the value:
>
> ``` literal-block
>
> vec4(Sample_i0_j1(p, base).comps,
>      Sample_i1_j1(p, base).comps,
>      Sample_i1_j0(p, base).comps,
>      Sample_i0_j0(p, base).comps);
> ```
>
>   -------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------
>   param s:       The sampler to which the texture from which texels will be retrieved is bound.
>   param p:       The texture coordinates at which texture will be sampled.
>   param comps:   *optional* the component of the source texture (0 -\> x, 1 -\> y, 2 -\> z, 3 -\> w) that will be used to generate the resulting vector. Zero if not specified.
>   return:        The gathered texel.
>   -------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureGather.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/textureGather.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **dFdx**(\|vec_type\| p) :ref:\`🔗\<shader_func_dFdx\>\`

> ::: {.admonition .note}
> Note
>
> Available only in the fragment shader.
> :::
>
> Returns the partial derivative of `p`{.docutils .literal} with respect
> to the window x coordinate using local differencing.
>
> Returns either :ref:\`dFdxCoarse\<shader_func_dFdxCoarse\>\` or
> :ref:\`dFdxFine\<shader_func_dfdxFine\>\`. The implementation may
> choose which calculation to perform based upon factors such as
> performance or the value of the API
> `GL_FRAGMENT_SHADER_DERIVATIVE_HINT`{.docutils .literal} hint.
>
> ::: {.admonition .warning}
> Warning
>
> Expressions that imply higher order derivatives such as
> `dFdx(dFdx(n))`{.docutils .literal} have undefined results, as do
> mixed-order derivatives such as `dFdx(dFdy(n))`{.docutils .literal}.
> :::
>
> +----------+-----------------------------------------------------------+
> | param p: | The expression of which to take the partial derivative.   |
> |          |                                                           |
> |          | ::: {.admonition .note}                                   |
> |          | Note                                                      |
> |          |                                                           |
> |          | It is assumed that the expression `p`{.docutils .literal} |
> |          | is continuous and therefore expressions evaluated via     |
> |          | non-uniform control flow may be undefined.                |
> |          | :::                                                       |
> +----------+-----------------------------------------------------------+
> | return:  | The partial derivative of `p`{.docutils .literal}.        |
> +----------+-----------------------------------------------------------+
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/dFdx.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/dFdx.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **dFdxCoarse**(\|vec_type\| p)
:ref:\`🔗\<shader_func_dFdxCoarse\>\`

> ::: {.admonition .note}
> Note
>
> Available only in the fragment shader. Not available when using the
> Compatibility renderer.
> :::
>
> Returns the partial derivative of `p`{.docutils .literal} with respect
> to the window x coordinate.
>
> Calculates derivatives using local differencing based on the value of
> `p`{.docutils .literal} for the current fragment\'s neighbors, and
> will possibly, but not necessarily, include the value for the current
> fragment. That is, over a given area, the implementation can compute
> derivatives in fewer unique locations than would be allowed for the
> corresponding :ref:\`dFdxFine\<shader_func_dFdxFine\>\` function.
>
> ::: {.admonition .warning}
> Warning
>
> Expressions that imply higher order derivatives such as
> `dFdx(dFdx(n))`{.docutils .literal} have undefined results, as do
> mixed-order derivatives such as `dFdx(dFdy(n))`{.docutils .literal}.
> :::
>
> +----------+-----------------------------------------------------------+
> | param p: | The expression of which to take the partial derivative.   |
> |          |                                                           |
> |          | ::: {.admonition .note}                                   |
> |          | Note                                                      |
> |          |                                                           |
> |          | It is assumed that the expression `p`{.docutils .literal} |
> |          | is continuous and therefore expressions evaluated via     |
> |          | non-uniform control flow may be undefined.                |
> |          | :::                                                       |
> +----------+-----------------------------------------------------------+
> | return:  | The partial derivative of `p`{.docutils .literal}.        |
> +----------+-----------------------------------------------------------+
>
> [https://registry.khronos.org/OpenGL-Refpages/gl4/html/dFdx.xhtml](https://registry.khronos.org/OpenGL-Refpages/gl4/html/dFdx.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **dFdxFine**(\|vec_type\| p)
:ref:\`🔗\<shader_func_dFdxFine\>\`

> ::: {.admonition .note}
> Note
>
> Available only in the fragment shader. Not available when using the
> Compatibility renderer.
> :::
>
> Returns the partial derivative of `p`{.docutils .literal} with respect
> to the window x coordinate.
>
> Calculates derivatives using local differencing based on the value of
> `p`{.docutils .literal} for the current fragment and its immediate
> neighbor(s).
>
> ::: {.admonition .warning}
> Warning
>
> Expressions that imply higher order derivatives such as
> `dFdx(dFdx(n))`{.docutils .literal} have undefined results, as do
> mixed-order derivatives such as `dFdx(dFdy(n))`{.docutils .literal}.
> :::
>
> +----------+-----------------------------------------------------------+
> | param p: | The expression of which to take the partial derivative.   |
> |          |                                                           |
> |          | ::: {.admonition .note}                                   |
> |          | Note                                                      |
> |          |                                                           |
> |          | It is assumed that the expression `p`{.docutils .literal} |
> |          | is continuous and therefore expressions evaluated via     |
> |          | non-uniform control flow may be undefined.                |
> |          | :::                                                       |
> +----------+-----------------------------------------------------------+
> | return:  | The partial derivative of `p`{.docutils .literal}.        |
> +----------+-----------------------------------------------------------+
>
> [https://registry.khronos.org/OpenGL-Refpages/gl4/html/dFdx.xhtml](https://registry.khronos.org/OpenGL-Refpages/gl4/html/dFdx.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **dFdy**(\|vec_type\| p) :ref:\`🔗\<shader_func_dFdy\>\`

> ::: {.admonition .note}
> Note
>
> Available only in the fragment shader.
> :::
>
> Returns the partial derivative of `p`{.docutils .literal} with respect
> to the window y coordinate using local differencing.
>
> Returns either :ref:\`dFdyCoarse\<shader_func_dFdyCoarse\>\` or
> :ref:\`dFdyFine\<shader_func_dfdyFine\>\`. The implementation may
> choose which calculation to perform based upon factors such as
> performance or the value of the API
> `GL_FRAGMENT_SHADER_DERIVATIVE_HINT`{.docutils .literal} hint.
>
> ::: {.admonition .warning}
> Warning
>
> Expressions that imply higher order derivatives such as
> `dFdx(dFdx(n))`{.docutils .literal} have undefined results, as do
> mixed-order derivatives such as `dFdx(dFdy(n))`{.docutils .literal}.
> :::
>
> +----------+-----------------------------------------------------------+
> | param p: | The expression of which to take the partial derivative.   |
> |          |                                                           |
> |          | ::: {.admonition .note}                                   |
> |          | Note                                                      |
> |          |                                                           |
> |          | It is assumed that the expression `p`{.docutils .literal} |
> |          | is continuous and therefore expressions evaluated via     |
> |          | non-uniform control flow may be undefined.                |
> |          | :::                                                       |
> +----------+-----------------------------------------------------------+
> | return:  | The partial derivative of `p`{.docutils .literal}.        |
> +----------+-----------------------------------------------------------+
>
> [https://registry.khronos.org/OpenGL-Refpages/gl4/html/dFdx.xhtml](https://registry.khronos.org/OpenGL-Refpages/gl4/html/dFdx.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **dFdyCoarse**(\|vec_type\| p)
:ref:\`🔗\<shader_func_dFdyCoarse\>\`

> ::: {.admonition .note}
> Note
>
> Available only in the fragment shader. Not available when using the
> Compatibility renderer.
> :::
>
> Returns the partial derivative of `p`{.docutils .literal} with respect
> to the window y coordinate.
>
> Calculates derivatives using local differencing based on the value of
> `p`{.docutils .literal} for the current fragment\'s neighbors, and
> will possibly, but not necessarily, include the value for the current
> fragment. That is, over a given area, the implementation can compute
> derivatives in fewer unique locations than would be allowed for the
> corresponding dFdyFine and dFdyFine functions.
>
> ::: {.admonition .warning}
> Warning
>
> Expressions that imply higher order derivatives such as
> `dFdx(dFdx(n))`{.docutils .literal} have undefined results, as do
> mixed-order derivatives such as `dFdx(dFdy(n))`{.docutils .literal}.
> :::
>
> +----------+-----------------------------------------------------------+
> | param p: | The expression of which to take the partial derivative.   |
> |          |                                                           |
> |          | ::: {.admonition .note}                                   |
> |          | Note                                                      |
> |          |                                                           |
> |          | It is assumed that the expression `p`{.docutils .literal} |
> |          | is continuous and therefore expressions evaluated via     |
> |          | non-uniform control flow may be undefined.                |
> |          | :::                                                       |
> +----------+-----------------------------------------------------------+
> | return:  | The partial derivative of `p`{.docutils .literal}.        |
> +----------+-----------------------------------------------------------+
>
> [https://registry.khronos.org/OpenGL-Refpages/gl4/html/dFdx.xhtml](https://registry.khronos.org/OpenGL-Refpages/gl4/html/dFdx.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **dFdyFine**(\|vec_type\| p)
:ref:\`🔗\<shader_func_dFdyFine\>\`

> ::: {.admonition .note}
> Note
>
> Available only in the fragment shader. Not available when using the
> Compatibility renderer.
> :::
>
> Returns the partial derivative of `p`{.docutils .literal} with respect
> to the window y coordinate.
>
> Calculates derivatives using local differencing based on the value of
> `p`{.docutils .literal} for the current fragment and its immediate
> neighbor(s).
>
> ::: {.admonition .warning}
> Warning
>
> Expressions that imply higher order derivatives such as
> `dFdx(dFdx(n))`{.docutils .literal} have undefined results, as do
> mixed-order derivatives such as `dFdx(dFdy(n))`{.docutils .literal}.
> :::
>
> +----------+-----------------------------------------------------------+
> | param p: | The expression of which to take the partial derivative.   |
> |          |                                                           |
> |          | ::: {.admonition .note}                                   |
> |          | Note                                                      |
> |          |                                                           |
> |          | It is assumed that the expression `p`{.docutils .literal} |
> |          | is continuous and therefore expressions evaluated via     |
> |          | non-uniform control flow may be undefined.                |
> |          | :::                                                       |
> +----------+-----------------------------------------------------------+
> | return:  | The partial derivative of `p`{.docutils .literal}.        |
> +----------+-----------------------------------------------------------+
>
> [https://registry.khronos.org/OpenGL-Refpages/gl4/html/dFdx.xhtml](https://registry.khronos.org/OpenGL-Refpages/gl4/html/dFdx.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **fwidth**(\|vec_type\| p)
:ref:\`🔗\<shader_func_fwidth\>\`

> Returns the sum of the absolute value of derivatives in x and y.
>
> Uses local differencing for the input argument `p`{.docutils
> .literal}.
>
> Equivalent to `abs(dFdx(p)) + abs(dFdy(p))`{.docutils .literal}.
>
>   ---------- ---------------------------------------------------------
>   param p:   The expression of which to take the partial derivative.
>   return:    The partial derivative.
>   ---------- ---------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/fwidth.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/fwidth.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **fwidthCoarse**(\|vec_type\| p)
:ref:\`🔗\<shader_func_fwidthCoarse\>\`

> ::: {.admonition .note}
> Note
>
> Available only in the fragment shader. Not available when using the
> Compatibility renderer.
> :::
>
> Returns the sum of the absolute value of derivatives in x and y.
>
> Uses local differencing for the input argument p.
>
> Equivalent to `abs(dFdxCoarse(p)) + abs(dFdyCoarse(p))`{.docutils
> .literal}.
>
>   ---------- ---------------------------------------------------------
>   param p:   The expression of which to take the partial derivative.
>   return:    The partial derivative.
>   ---------- ---------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/fwidth.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/fwidth.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **fwidthFine**(\|vec_type\| p)
:ref:\`🔗\<shader_func_fwidthFine\>\`

> ::: {.admonition .note}
> Note
>
> Available only in the fragment shader. Not available when using the
> Compatibility renderer.
> :::
>
> Returns the sum of the absolute value of derivatives in x and y.
>
> Uses local differencing for the input argument p.
>
> Equivalent to `abs(dFdxFine(p)) + abs(dFdyFine(p))`{.docutils
> .literal}.
>
>   ---------- ---------------------------------------------------------
>   param p:   The expression of which to take the partial derivative.
>   return:    The partial derivative.
>   ---------- ---------------------------------------------------------
>
> [https://registry.khronos.org/OpenGL-Refpages/gl4/html/fwidth.xhtml](https://registry.khronos.org/OpenGL-Refpages/gl4/html/fwidth.xhtml){.reference
> .external}
:::
::::

------------------------------------------------------------------------

:::: {#packing-and-unpacking-functions .classref-reftable-group .section}
# Packing and unpacking functions

These functions convert floating-point numbers into various sized
integers and then pack those integers into a single 32bit unsigned
integer. The \'unpack\' functions perform the opposite operation,
returning the original floating-point numbers.

+----------------------------------+--------------------------------------------------------------+-----------------------+
| ::::: {.first .last .line-block} | ::::: {.first .last .line-block}                             | Convert two 32-bit    |
| ::: line                         | ::: line                                                     | floats to 16 bit      |
| uint                             | :ref:\`packHalf2x16\<shader_func_packHalf2x16\>\`(vec2 v)    | floats and pack them. |
| :::                              | :::                                                          |                       |
|                                  |                                                              |                       |
| ::: line                         | ::: line                                                     |                       |
| vec2                             | :ref:\`unpackHalf2x16\<shader_func_unpackHalf2x16\>\`(uint   |                       |
| :::                              | v)                                                           |                       |
| :::::                            | :::                                                          |                       |
|                                  | :::::                                                        |                       |
+----------------------------------+--------------------------------------------------------------+-----------------------+
| ::::: {.first .last .line-block} | ::::: {.first .last .line-block}                             | Convert two           |
| ::: line                         | ::: line                                                     | normalized (range     |
| uint                             | :ref:\`packUnorm2x16\<shader_func_packUnorm2x16\>\`(vec2 v)  | 0..1) 32-bit floats   |
| :::                              | :::                                                          | to 16-bit unsigned    |
|                                  |                                                              | ints and pack them.   |
| ::: line                         | ::: line                                                     |                       |
| vec2                             | :ref:\`unpackUnorm2x16\<shader_func_unpackUnorm2x16\>\`(uint |                       |
| :::                              | v)                                                           |                       |
| :::::                            | :::                                                          |                       |
|                                  | :::::                                                        |                       |
+----------------------------------+--------------------------------------------------------------+-----------------------+
| ::::: {.first .last .line-block} | ::::: {.first .last .line-block}                             | Convert two signed    |
| ::: line                         | ::: line                                                     | normalized (range     |
| uint                             | :ref:\`packSnorm2x16\<shader_func_packSnorm2x16\>\`(vec2 v)  | -1..1) 32-bit floats  |
| :::                              | :::                                                          | to 16-bit signed ints |
|                                  |                                                              | and pack them.        |
| ::: line                         | ::: line                                                     |                       |
| vec2                             | :ref:\`unpackSnorm2x16\<shader_func_unpackSnorm2x16\>\`(uint |                       |
| :::                              | v)                                                           |                       |
| :::::                            | :::                                                          |                       |
|                                  | :::::                                                        |                       |
+----------------------------------+--------------------------------------------------------------+-----------------------+
| ::::: {.first .last .line-block} | ::::: {.first .last .line-block}                             | Convert four          |
| ::: line                         | ::: line                                                     | normalized (range     |
| uint                             | :ref:\`packUnorm4x8\<shader_func_packUnorm4x8\>\`(vec4 v)    | 0..1) 32-bit floats   |
| :::                              | :::                                                          | into 8-bit unsigned   |
|                                  |                                                              | ints and pack them.   |
| ::: line                         | ::: line                                                     |                       |
| vec4                             | :ref:\`unpackUnorm4x8\<shader_func_unpackUnorm4x8\>\`(uint   |                       |
| :::                              | v)                                                           |                       |
| :::::                            | :::                                                          |                       |
|                                  | :::::                                                        |                       |
+----------------------------------+--------------------------------------------------------------+-----------------------+
| ::::: {.first .last .line-block} | ::::: {.first .last .line-block}                             | Convert four signed   |
| ::: line                         | ::: line                                                     | normalized (range     |
| uint                             | :ref:\`packSnorm4x8\<shader_func_packSnorm4x8\>\`(vec4 v)    | -1..1) 32-bit floats  |
| :::                              | :::                                                          | into 8-bit signed     |
|                                  |                                                              | ints and pack them.   |
| ::: line                         | ::: line                                                     |                       |
| vec4                             | :ref:\`unpackSnorm4x8\<shader_func_unpackSnorm4x8\>\`(uint   |                       |
| :::                              | v)                                                           |                       |
| :::::                            | :::                                                          |                       |
|                                  | :::::                                                        |                       |
+----------------------------------+--------------------------------------------------------------+-----------------------+

::: {#packing-and-unpacking-function-descriptions .classref-descriptions-group .section}
## Packing and unpacking function descriptions

uint **packHalf2x16**(vec2 v) :ref:\`🔗\<shader_func_packHalf2x16\>\`

> Converts two 32-bit floating-point quantities to 16-bit floating-point
> quantities and packs them into a single 32-bit integer.
>
> Returns an unsigned integer obtained by converting the components of a
> two-component floating-point vector to the 16-bit floating-point
> representation found in the OpenGL Specification, and then packing
> these two 16-bit integers into a 32-bit unsigned integer. The first
> vector component specifies the 16 least-significant bits of the
> result; the second component specifies the 16 most-significant bits.
>
>   ---------- ----------------------------------------------------------------------------------------------------------------------------
>   param v:   A vector of two 32-bit floating-point values that are to be converted to 16-bit representation and packed into the result.
>   return:    The packed value.
>   ---------- ----------------------------------------------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/packHalf2x16.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/packHalf2x16.xhtml){.reference
> .external}

------------------------------------------------------------------------

vec2 **unpackHalf2x16**(uint v)
:ref:\`🔗\<shader_func_unpackHalf2x16\>\`

> Inverse of :ref:\`packHalf2x16\<shader_func_packHalf2x16\>\`.
>
> Unpacks a 32-bit integer into two 16-bit floating-point values,
> converts them to 32-bit floating-point values, and puts them into a
> vector. The first component of the vector is obtained from the 16
> least-significant bits of `v`{.docutils .literal}; the second
> component is obtained from the 16 most-significant bits of
> `v`{.docutils .literal}.
>
>   ---------- ------------------------------------------------------------------------------------
>   param v:   A single 32-bit unsigned integer containing 2 packed 16-bit floating-point values.
>   return:    Two unpacked floating-point values.
>   ---------- ------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/unpackHalf2x16.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/unpackHalf2x16.xhtml){.reference
> .external}

------------------------------------------------------------------------

uint **packUnorm2x16**(vec2 v) :ref:\`🔗\<shader_func_packUnorm2x16\>\`

> Pack floating-point values into an unsigned integer.
>
> Converts each component of the normalized floating-point value v into
> 16-bit integer values and then packs the results into a 32-bit
> unsigned integer.
>
> The conversion for component c of `v`{.docutils .literal} to
> fixed-point is performed as follows:
>
> ``` literal-block
>
> round(clamp(c, 0.0, 1.0) * 65535.0)
> ```
>
> The first component of the vector will be written to the least
> significant bits of the output; the last component will be written to
> the most significant bits.
>
>   ---------- -----------------------------------------------------------------------
>   param v:   A vector of values to be packed into an unsigned integer.
>   return:    Unsigned 32 bit integer containing the packed encoding of the vector.
>   ---------- -----------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/packUnorm.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/packUnorm.xhtml){.reference
> .external}

------------------------------------------------------------------------

vec2 **unpackUnorm2x16**(uint v)
:ref:\`🔗\<shader_func_unpackUnorm2x16\>\`

> Unpack floating-point values from an unsigned integer.
>
> Unpack single 32-bit unsigned integers into a pair of 16-bit unsigned
> integers. Then, each component is converted to a normalized
> floating-point value to generate the returned two-component vector.
>
> The conversion for unpacked fixed point value f to floating-point is
> performed as follows:
>
> > f / 65535.0
>
> The first component of the returned vector will be extracted from the
> least significant bits of the input; the last component will be
> extracted from the most significant bits.
>
>   ---------- --------------------------------------------------------------
>   param v:   An unsigned integer containing packed floating-point values.
>   ---------- --------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/unpackUnorm.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/unpackUnorm.xhtml){.reference
> .external}

------------------------------------------------------------------------

uint **packSnorm2x16**(vec2 v) :ref:\`🔗\<shader_func_packSnorm2x16\>\`

> Packs floating-point values into an unsigned integer.
>
> Convert each component of the normalized floating-point value
> `v`{.docutils .literal} into 16-bit integer values and then packs the
> results into a 32-bit unsigned integer.
>
> The conversion for component c of `v`{.docutils .literal} to
> fixed-point is performed as follows:
>
> ``` literal-block
>
> round(clamp(c, -1.0, 1.0) * 32767.0)
> ```
>
> The first component of the vector will be written to the least
> significant bits of the output; the last component will be written to
> the most significant bits.
>
>   ---------- -----------------------------------------------------------------------
>   param v:   A vector of values to be packed into an unsigned integer.
>   return:    Unsigned 32 bit integer containing the packed encoding of the vector.
>   ---------- -----------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/packUnorm.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/packUnorm.xhtml){.reference
> .external}

------------------------------------------------------------------------

vec2 **unpackSnorm2x16**(uint v)
:ref:\`🔗\<shader_func_unpackSnorm2x16\>\`

> Unpacks floating-point values from an unsigned integer.
>
> Unpacks single 32-bit unsigned integers into a pair of 16-bit signed
> integers. Then, each component is converted to a normalized
> floating-point value to generate the returned two-component vector.
>
> The conversion for unpacked fixed point value f to floating-point is
> performed as follows:
>
> > clamp(f / 32727.0, -1.0, 1.0)
>
> The first component of the returned vector will be extracted from the
> least significant bits of the input; the last component will be
> extracted from the most significant bits.
>
>   ---------- --------------------------------------------------------------
>   param v:   An unsigned integer containing packed floating-point values.
>   ---------- --------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/unpackUnorm.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/unpackUnorm.xhtml){.reference
> .external}

------------------------------------------------------------------------

uint **packUnorm4x8**(vec4 v) :ref:\`🔗\<shader_func_packUnorm4x8\>\`

> Packs floating-point values into an unsigned integer.
>
> Converts each component of the normalized floating-point value
> `v`{.docutils .literal} into 16-bit integer values and then packs the
> results into a 32-bit unsigned integer.
>
> The conversion for component c of `v`{.docutils .literal} to
> fixed-point is performed as follows:
>
> ``` literal-block
>
> round(clamp(c, 0.0, 1.0) * 255.0)
> ```
>
> The first component of the vector will be written to the least
> significant bits of the output; the last component will be written to
> the most significant bits.
>
>   ---------- -----------------------------------------------------------------------
>   param v:   A vector of values to be packed into an unsigned integer.
>   return:    Unsigned 32 bit integer containing the packed encoding of the vector.
>   ---------- -----------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/packUnorm.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/packUnorm.xhtml){.reference
> .external}

------------------------------------------------------------------------

vec4 **unpackUnorm4x8**(uint v)
:ref:\`🔗\<shader_func_unpackUnorm4x8\>\`

> Unpacks floating-point values from an unsigned integer.
>
> Unpacks single 32-bit unsigned integers into four 8-bit unsigned
> integers. Then, each component is converted to a normalized
> floating-point value to generate the returned four-component vector.
>
> The conversion for unpacked fixed point value f to floating-point is
> performed as follows:
>
> > f / 255.0
>
> The first component of the returned vector will be extracted from the
> least significant bits of the input; the last component will be
> extracted from the most significant bits.
>
>   ---------- --------------------------------------------------------------
>   param v:   An unsigned integer containing packed floating-point values.
>   ---------- --------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/unpackUnorm.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/unpackUnorm.xhtml){.reference
> .external}

------------------------------------------------------------------------

uint **packSnorm4x8**(vec4 v) :ref:\`🔗\<shader_func_packSnorm4x8\>\`

> Packs floating-point values into an unsigned integer.
>
> Convert each component of the normalized floating-point value
> `v`{.docutils .literal} into 16-bit integer values and then packs the
> results into a 32-bit unsigned integer.
>
> The conversion for component c of `v`{.docutils .literal} to
> fixed-point is performed as follows:
>
> ``` literal-block
>
> round(clamp(c, -1.0, 1.0) * 127.0)
> ```
>
> The first component of the vector will be written to the least
> significant bits of the output; the last component will be written to
> the most significant bits.
>
>   ---------- -----------------------------------------------------------------------
>   param v:   A vector of values to be packed into an unsigned integer.
>   return:    Unsigned 32 bit integer containing the packed encoding of the vector.
>   ---------- -----------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/packUnorm.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/packUnorm.xhtml){.reference
> .external}

------------------------------------------------------------------------

vec4 **unpackSnorm4x8**(uint v)
:ref:\`🔗\<shader_func_unpackSnorm4x8\>\`

> Unpack floating-point values from an unsigned integer.
>
> Unpack single 32-bit unsigned integers into four 8-bit signed
> integers. Then, each component is converted to a normalized
> floating-point value to generate the returned four-component vector.
>
> The conversion for unpacked fixed point value f to floating-point is
> performed as follows:
>
> > clamp(f / 127.0, -1.0, 1.0)
>
> The first component of the returned vector will be extracted from the
> least significant bits of the input; the last component will be
> extracted from the most significant bits.
>
>   ---------- --------------------------------------------------------------
>   param v:   An unsigned integer containing packed floating-point values.
>   ---------- --------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/unpackUnorm.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/unpackUnorm.xhtml){.reference
> .external}
:::
::::

------------------------------------------------------------------------

:::: {#bitwise-functions .classref-reftable-group .section}
# Bitwise functions

+----------------------------------+---------------------------------------------------------------------------+-----------------------+
| ::::: {.first .last .line-block} | ::::: {.first .last .line-block}                                          | Extracts a range of   |
| ::: line                         | ::: line                                                                  | bits from an integer. |
| \|vec_int_type\|                 | :ref:\`bitfieldExtract\<shader_func_bitfieldExtract\>\`(\|vec_int_type\|  |                       |
| :::                              | value, int offset, int bits)                                              |                       |
|                                  | :::                                                                       |                       |
| ::: line                         |                                                                           |                       |
| \|vec_uint_type\|                | ::: line                                                                  |                       |
| :::                              | :ref:\`bitfieldExtract\<shader_func_bitfieldExtract\>\`(\|vec_uint_type\| |                       |
| :::::                            | value, int offset, int bits)                                              |                       |
|                                  | :::                                                                       |                       |
|                                  | :::::                                                                     |                       |
+----------------------------------+---------------------------------------------------------------------------+-----------------------+
| ::::: {.first .last .line-block} | ::::: {.first .last .line-block}                                          | Insert a range of     |
| ::: line                         | ::: line                                                                  | bits into an integer. |
| \|vec_int_type\|                 | :ref:\`bitfieldInsert\<shader_func_bitfieldInsert\>\`(\|vec_int_type\|    |                       |
| :::                              | base, \|vec_int_type\| insert, int offset, int bits)                      |                       |
|                                  | :::                                                                       |                       |
| ::: line                         |                                                                           |                       |
| \|vec_uint_type\|                | ::: line                                                                  |                       |
| :::                              | :ref:\`bitfieldInsert\<shader_func_bitfieldInsert\>\`(\|vec_uint_type\|   |                       |
| :::::                            | base, \|vec_uint_type\| insert, int offset, int bits)                     |                       |
|                                  | :::                                                                       |                       |
|                                  | :::::                                                                     |                       |
+----------------------------------+---------------------------------------------------------------------------+-----------------------+
| ::::: {.first .last .line-block} | ::::: {.first .last .line-block}                                          | Reverse the order of  |
| ::: line                         | ::: line                                                                  | bits in an integer.   |
| \|vec_int_type\|                 | :ref:\`bitfieldReverse\<shader_func_bitfieldReverse\>\`(\|vec_int_type\|  |                       |
| :::                              | value)                                                                    |                       |
|                                  | :::                                                                       |                       |
| ::: line                         |                                                                           |                       |
| \|vec_uint_type\|                | ::: line                                                                  |                       |
| :::                              | :ref:\`bitfieldReverse\<shader_func_bitfieldReverse\>\`(\|vec_uint_type\| |                       |
| :::::                            | value)                                                                    |                       |
|                                  | :::                                                                       |                       |
|                                  | :::::                                                                     |                       |
+----------------------------------+---------------------------------------------------------------------------+-----------------------+
| ::::: {.first .last .line-block} | ::::: {.first .last .line-block}                                          | Counts the number of  |
| ::: line                         | ::: line                                                                  | 1 bits in an integer. |
| \|vec_int_type\|                 | :ref:\`bitCount\<shader_func_bitCount\>\`(\|vec_int_type\| value)         |                       |
| :::                              | :::                                                                       |                       |
|                                  |                                                                           |                       |
| ::: line                         | ::: line                                                                  |                       |
| \|vec_uint_type\|                | :ref:\`bitCount\<shader_func_bitCount\>\`(\|vec_uint_type\| value)        |                       |
| :::                              | :::                                                                       |                       |
| :::::                            | :::::                                                                     |                       |
+----------------------------------+---------------------------------------------------------------------------+-----------------------+
| ::::: {.first .last .line-block} | ::::: {.first .last .line-block}                                          | Find the index of the |
| ::: line                         | ::: line                                                                  | least significant bit |
| \|vec_int_type\|                 | :ref:\`findLSB\<shader_func_findLSB\>\`(\|vec_int_type\| value)           | set to 1 in an        |
| :::                              | :::                                                                       | integer.              |
|                                  |                                                                           |                       |
| ::: line                         | ::: line                                                                  |                       |
| \|vec_uint_type\|                | :ref:\`findLSB\<shader_func_findLSB\>\`(\|vec_uint_type\| value)          |                       |
| :::                              | :::                                                                       |                       |
| :::::                            | :::::                                                                     |                       |
+----------------------------------+---------------------------------------------------------------------------+-----------------------+
| ::::: {.first .last .line-block} | ::::: {.first .last .line-block}                                          | Find the index of the |
| ::: line                         | ::: line                                                                  | most significant bit  |
| \|vec_int_type\|                 | :ref:\`findMSB\<shader_func_findMSB\>\`(\|vec_int_type\| value)           | set to 1 in an        |
| :::                              | :::                                                                       | integer.              |
|                                  |                                                                           |                       |
| ::: line                         | ::: line                                                                  |                       |
| \|vec_uint_type\|                | :ref:\`findMSB\<shader_func_findMSB\>\`(\|vec_uint_type\| value)          |                       |
| :::                              | :::                                                                       |                       |
| :::::                            | :::::                                                                     |                       |
+----------------------------------+---------------------------------------------------------------------------+-----------------------+
| ::::: {.first .last .line-block} | ::::: {.first .last .line-block}                                          | Multiplies two 32-bit |
| ::: line                         | ::: line                                                                  | numbers and produce a |
| \|void\|                         | :ref:\`imulExtended\<shader_func_imulExtended\>\`(\|vec_int_type\| x,     | 64-bit result.        |
| :::                              | \|vec_int_type\| y, out \|vec_int_type\| msb, out \|vec_int_type\| lsb)   |                       |
|                                  | :::                                                                       |                       |
| ::: line                         |                                                                           |                       |
| \|void\|                         | ::: line                                                                  |                       |
| :::                              | :ref:\`umulExtended\<shader_func_umulExtended\>\`(\|vec_uint_type\| x,    |                       |
| :::::                            | \|vec_uint_type\| y, out \|vec_uint_type\| msb, out \|vec_uint_type\|     |                       |
|                                  | lsb)                                                                      |                       |
|                                  | :::                                                                       |                       |
|                                  | :::::                                                                     |                       |
+----------------------------------+---------------------------------------------------------------------------+-----------------------+
| \|vec_uint_type\|                | :ref:\`uaddCarry\<shader_func_uaddCarry\>\`(\|vec_uint_type\| x,          | Adds two unsigned     |
|                                  | \|vec_uint_type\| y, out \|vec_uint_type\| carry)                         | integers and          |
|                                  |                                                                           | generates carry.      |
+----------------------------------+---------------------------------------------------------------------------+-----------------------+
| \|vec_uint_type\|                | :ref:\`usubBorrow\<shader_func_usubBorrow\>\`(\|vec_uint_type\| x,        | Subtracts two         |
|                                  | \|vec_uint_type\| y, out \|vec_uint_type\| borrow)                        | unsigned integers and |
|                                  |                                                                           | generates borrow.     |
+----------------------------------+---------------------------------------------------------------------------+-----------------------+
| \|vec_type\|                     | :ref:\`ldexp\<shader_func_ldexp\>\`(\|vec_type\| x, out \|vec_int_type\|  | Assemble a            |
|                                  | exp)                                                                      | floating-point number |
|                                  |                                                                           | from a value and      |
|                                  |                                                                           | exponent.             |
+----------------------------------+---------------------------------------------------------------------------+-----------------------+
| \|vec_type\|                     | :ref:\`frexp\<shader_func_frexp\>\`(\|vec_type\| x, out \|vec_int_type\|  | Splits a              |
|                                  | exp)                                                                      | floating-point number |
|                                  |                                                                           | (`x`{.docutils        |
|                                  |                                                                           | .literal}) into       |
|                                  |                                                                           | significand integral  |
|                                  |                                                                           | components            |
+----------------------------------+---------------------------------------------------------------------------+-----------------------+

::: {#bitwise-function-descriptions .classref-descriptions-group .section}
## Bitwise function descriptions

\|vec_int_type\| **bitfieldExtract**(\|vec_int_type\| value, int offset,
int bits) :ref:\`🔗\<shader_func_bitfieldExtract\>\`

> Extracts a subset of the bits of `value`{.docutils .literal} and
> returns it in the least significant bits of the result. The range of
> bits extracted is `[offset, offset + bits - 1]`{.docutils .literal}.
>
> The most significant bits of the result will be set to zero.
>
> ::: {.admonition .note}
> Note
>
> If bits is zero, the result will be zero.
> :::
>
> ::: {.admonition .warning}
> Warning
>
> The result will be undefined if:
>
> - offset or bits is negative.
> - if the sum of offset and bits is greater than the number of bits
>   used to store the operand.
> :::
>
>   --------------- -----------------------------------------
>   param value:    The integer from which to extract bits.
>   param offset:   The index of the first bit to extract.
>   param bits:     The number of bits to extract.
>   return:         Integer with the requested bits.
>   --------------- -----------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/bitfieldExtract.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/bitfieldExtract.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_uint_type\| **bitfieldExtract**(\|vec_uint_type\| value, int
offset, int bits) :ref:\`🔗\<shader_func_bitfieldExtract\>\`

> \|componentwise\|
>
> Extracts a subset of the bits of `value`{.docutils .literal} and
> returns it in the least significant bits of the result. The range of
> bits extracted is `[offset, offset + bits - 1]`{.docutils .literal}.
>
> The most significant bits will be set to the value of
> `offset + base - 1`{.docutils .literal} (i.e., it is sign extended to
> the width of the return type).
>
> ::: {.admonition .note}
> Note
>
> If bits is zero, the result will be zero.
> :::
>
> ::: {.admonition .warning}
> Warning
>
> The result will be undefined if:
>
> - offset or bits is negative.
> - if the sum of offset and bits is greater than the number of bits
>   used to store the operand.
> :::
>
>   --------------- -----------------------------------------
>   param value:    The integer from which to extract bits.
>   param offset:   The index of the first bit to extract.
>   param bits:     The number of bits to extract.
>   return:         Integer with the requested bits.
>   --------------- -----------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/bitfieldExtract.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/bitfieldExtract.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_uint_type\| **bitfieldExtract**(\|vec_uint_type\| value, int
offset, int bits) :ref:\`🔗\<shader_func_bitfieldInsert\>\`

\|vec_uint_type\| **bitfieldInsert**(\|vec_uint_type\| base,
\|vec_uint_type\| insert, int offset, int bits)
:ref:\`🔗\<shader_func_bitfieldInsert\>\`

> \|componentwise\|
>
> Inserts the `bits`{.docutils .literal} least significant bits of
> `insert`{.docutils .literal} into `base`{.docutils .literal} at offset
> `offset`{.docutils .literal}.
>
> The returned value will have bits \[offset, offset + bits + 1\] taken
> from \[0, bits - 1\] of `insert`{.docutils .literal} and all other
> bits taken directly from the corresponding bits of base.
>
> ::: {.admonition .note}
> Note
>
> If bits is zero, the result will be the original value of base.
> :::
>
> ::: {.admonition .warning}
> Warning
>
> The result will be undefined if:
>
> - offset or bits is negative.
> - if the sum of offset and bits is greater than the number of bits
>   used to store the operand.
> :::
>
>   --------------- ----------------------------------------------------------------
>   param base:     The integer into which to insert `insert`{.docutils .literal}.
>   param insert:   The value of the bits to insert.
>   param offset:   The index of the first bit to insert.
>   param bits:     The number of bits to insert.
>   return:         `base`{.docutils .literal} with inserted bits.
>   --------------- ----------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/bitfieldInsert.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/bitfieldInsert.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_int_type\| **bitfieldReverse**(\|vec_int_type\| value)
:ref:\`🔗\<shader_func_bitfieldReverse\>\`

\|vec_uint_type\| **bitfieldReverse**(\|vec_uint_type\| value)
:ref:\`🔗\<shader_func_bitfieldReverse\>\`

> \|componentwise\|
>
> Reverse the order of bits in an integer.
>
> The bit numbered `n`{.docutils .literal} will be taken from bit
> `(bits - 1) - n`{.docutils .literal} of `value`{.docutils .literal},
> where bits is the total number of bits used to represent
> `value`{.docutils .literal}.
>
>   -------------- ---------------------------------------------------------
>   param value:   The value whose bits to reverse.
>   return:        `value`{.docutils .literal} but with its bits reversed.
>   -------------- ---------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/bitfieldReverse.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/bitfieldReverse.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_int_type\| **bitCount**(\|vec_int_type\| value)
:ref:\`🔗\<shader_func_bitCount\>\`

\|vec_uint_type\| **bitCount**(\|vec_uint_type\| value)
:ref:\`🔗\<shader_func_bitCount\>\`

> \|componentwise\|
>
> Counts the number of 1 bits in an integer.
>
>   -------------- ---------------------------------------------------------------------------------------------------
>   param value:   The value whose bits to count.
>   return:        The number of bits that are set to 1 in the binary representation of `value`{.docutils .literal}.
>   -------------- ---------------------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/bitCount.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/bitCount.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_int_type\| **findLSB**(\|vec_int_type\| value)
:ref:\`🔗\<shader_func_findLSB\>\`

\|vec_uint_type\| **findLSB**(\|vec_uint_type\| value)
:ref:\`🔗\<shader_func_findLSB\>\`

> \|componentwise\|
>
> Find the index of the least significant bit set to `1`{.docutils
> .literal}.
>
> ::: {.admonition .note}
> Note
>
> If `value`{.docutils .literal} is zero, [`-1`{.docutils
> .literal}](.pre) will be returned.
> :::
>
>   -------------- -----------------------------------------------------------------------------------------------------
>   param value:   The value whose bits to scan.
>   return:        The bit number of the least significant bit that is set to 1 in the binary representation of value.
>   -------------- -----------------------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/findLSB.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/findLSB.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_int_type\| **findMSB**(\|vec_int_type\| value)
:ref:\`🔗\<shader_func_findMSB\>\`

\|vec_uint_type\| **findMSB**(\|vec_uint_type\| value)
:ref:\`🔗\<shader_func_findMSB\>\`

> \|componentwise\|
>
> Find the index of the most significant bit set to 1.
>
> ::: {.admonition .note}
> Note
>
> For signed integer types, the sign bit is checked first and then:
>
> :   - For positive integers, the result will be the bit number of the
>       most significant bit that is set to 1.
>     - For negative integers, the result will be the bit number of the
>       most significant bit set to 0.
> :::
>
> ::: {.admonition .note}
> Note
>
> For a value of zero or negative 1, -1 will be returned.
> :::
>
>   -------------- ----------------------------------------------------------------------------------------------------
>   param value:   The value whose bits to scan.
>   return:        The bit number of the most significant bit that is set to 1 in the binary representation of value.
>   -------------- ----------------------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/findMSB.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/findMSB.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|void\| **imulExtended**(\|vec_int_type\| x, \|vec_int_type\| y, out
\|vec_int_type\| msb, out \|vec_int_type\| lsb)
:ref:\`🔗\<shader_func_imulExtended\>\`

> \|componentwise\|
>
> Perform 32-bit by 32-bit signed multiplication to produce a 64-bit
> result.
>
> The 32 least significant bits of this product are returned in
> `lsb`{.docutils .literal} and the 32 most significant bits are
> returned in `msb`{.docutils .literal}.
>
>   ------------ --------------------------------------------------------------------
>   param x:     The first multiplicand.
>   param y:     The second multiplicand.
>   param msb:   The variable to receive the most significant word of the product.
>   param lsb:   The variable to receive the least significant word of the product.
>   ------------ --------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/umulExtended.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/umulExtended.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|void\| **umulExtended**(\|vec_uint_type\| x, \|vec_uint_type\| y, out
\|vec_uint_type\| msb, out \|vec_uint_type\| lsb)
:ref:\`🔗\<shader_func_umulExtended\>\`

> \|componentwise\|
>
> Perform 32-bit by 32-bit unsigned multiplication to produce a 64-bit
> result.
>
> The 32 least significant bits of this product are returned in
> `lsb`{.docutils .literal} and the 32 most significant bits are
> returned in `msb`{.docutils .literal}.
>
>   ------------ --------------------------------------------------------------------
>   param x:     The first multiplicand.
>   param y:     The second multiplicand.
>   param msb:   The variable to receive the most significant word of the product.
>   param lsb:   The variable to receive the least significant word of the product.
>   ------------ --------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/umulExtended.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/umulExtended.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_uint_type\| **uaddCarry**(\|vec_uint_type\| x, \|vec_uint_type\|
y, out \|vec_uint_type\| carry) :ref:\`🔗\<shader_func_uaddCarry\>\`

> \|componentwise\|
>
> Add unsigned integers and generate carry.
>
> adds two 32-bit unsigned integer variables (scalars or vectors) and
> generates a 32-bit unsigned integer result, along with a carry output.
> The value carry is .
>
>   -------------- -----------------------------------------------
>   param x:       The first operand.
>   param y:       The second operand.
>   param carry:   0 if the sum is less than 2^32^, otherwise 1.
>   return:        `(x + y) % 2^32`{.docutils .literal}.
>   -------------- -----------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/uaddCarry.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/uaddCarry.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_uint_type\| **usubBorrow**(\|vec_uint_type\| x, \|vec_uint_type\|
y, out \|vec_uint_type\| borrow) :ref:\`🔗\<shader_func_usubBorrow\>\`

> \|componentwise\|
>
> Subtract unsigned integers and generate borrow.
>
>   --------------- ---------------------------------------------------------------------------------------------------------------------------------
>   param x:        The first operand.
>   param y:        The second operand.
>   param borrow:   `0`{.docutils .literal} if `x >= y`{.docutils .literal}, otherwise `1`{.docutils .literal}.
>   return:         The difference of `x`{.docutils .literal} and `y`{.docutils .literal} if non-negative, or 2^32^ plus that difference otherwise.
>   --------------- ---------------------------------------------------------------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/usubBorrow.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/usubBorrow.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **ldexp**(\|vec_type\| x, out \|vec_int_type\| exp)
:ref:\`🔗\<shader_func_ldexp\>\`

> \|componentwise\|
>
> Assembles a floating-point number from a value and exponent.
>
> ::: {.admonition .warning}
> Warning
>
> If this product is too large to be represented in the floating-point
> type, the result is undefined.
> :::
>
>   ------------ --------------------------------------------------
>   param x:     The value to be used as a source of significand.
>   param exp:   The value to be used as a source of exponent.
>   return:      `x * 2^exp`{.docutils .literal}
>   ------------ --------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/ldexp.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/ldexp.xhtml){.reference
> .external}

------------------------------------------------------------------------

\|vec_type\| **frexp**(\|vec_type\| x, out \|vec_int_type\| exp)
:ref:\`🔗\<shader_func_frexp\>\`

> \|componentwise\|
>
> Extracts `x`{.docutils .literal} into a floating-point significand in
> the range `[0.5, 1.0)`{.docutils .literal} and in integral exponent of
> two, such that:
>
> ``` literal-block
>
> x = significand * 2 ^ exponent
> ```
>
> For a floating-point value of zero, the significand and exponent are
> both zero.
>
> ::: {.admonition .warning}
> Warning
>
> For a floating-point value that is an infinity or a floating-point
> NaN, the results are undefined.
> :::
>
>   ------------ ---------------------------------------------------------------------------
>   param x:     The value from which significand and exponent are to be extracted.
>   param exp:   The variable into which to place the exponent of `x`{.docutils .literal}.
>   return:      The significand of `x`{.docutils .literal}.
>   ------------ ---------------------------------------------------------------------------
>
> [https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/frexp.xhtml](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/frexp.xhtml){.reference
> .external}

------------------------------------------------------------------------
:::
::::
:::::::::::::::::::
