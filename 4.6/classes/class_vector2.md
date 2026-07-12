:::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::::::: {#vector2 .section}
[]{#class-vector2}

# Vector2

A 2D vector using floating-point coordinates.

::: {#description .classref-introduction-group .section}
## Description

A 2-element structure that can be used to represent 2D coordinates or
any other pair of numeric values.

It uses floating-point coordinates. By default, these floating-point
values use 32-bit precision, unlike :ref:\`float\<class_float\>\` which
is always 64-bit. If double precision is needed, compile the engine with
the option `precision=double`{.docutils .literal}.

See :ref:\`Vector2i\<class_Vector2i\>\` for its integer counterpart.

**Note:** In a boolean context, a Vector2 will evaluate to
`false`{.docutils .literal} if it\'s equal to `Vector2(0, 0)`{.docutils
.literal}. Otherwise, a Vector2 will always evaluate to `true`{.docutils
.literal}.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Math documentation index \<../tutorials/math/index\>\`
- :doc:\`Vector math \<../tutorials/math/vector_math\>\`
- :doc:\`Advanced vector math \<../tutorials/math/vectors_advanced\>\`
- [3Blue1Brown Essence of Linear
  Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab){.reference
  .external}
- [Matrix Transform
  Demo](https://godotengine.org/asset-library/asset/2787){.reference
  .external}
- [All 2D
  Demos](https://github.com/godotengine/godot-demo-projects/tree/master/2d){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ---------------------------------------- ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`x\<class_Vector2_property_x\>\`   `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`y\<class_Vector2_property_y\>\`   `0.0`{.docutils .literal}
  ------------------------------- ---------------------------------------- ---------------------------
:::

::: {#constructors .classref-reftable-group .section}
## Constructors

  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`Vector2\<class_Vector2_constructor_Vector2\>\`()
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`Vector2\<class_Vector2_constructor_Vector2\>\`(from: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`Vector2\<class_Vector2_constructor_Vector2\>\`(from: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`Vector2\<class_Vector2_constructor_Vector2\>\`(x: :ref:\`float\<class_float\>\`, y: :ref:\`float\<class_float\>\`)
  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`abs\<class_Vector2_method_abs\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`angle\<class_Vector2_method_angle\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`angle_to\<class_Vector2_method_angle_to\>\`(to: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`angle_to_point\<class_Vector2_method_angle_to_point\>\`(to: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`aspect\<class_Vector2_method_aspect\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`bezier_derivative\<class_Vector2_method_bezier_derivative\>\`(control_1: :ref:\`Vector2\<class_Vector2\>\`, control_2: :ref:\`Vector2\<class_Vector2\>\`, end: :ref:\`Vector2\<class_Vector2\>\`, t: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`bezier_interpolate\<class_Vector2_method_bezier_interpolate\>\`(control_1: :ref:\`Vector2\<class_Vector2\>\`, control_2: :ref:\`Vector2\<class_Vector2\>\`, end: :ref:\`Vector2\<class_Vector2\>\`, t: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`bounce\<class_Vector2_method_bounce\>\`(n: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`ceil\<class_Vector2_method_ceil\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`clamp\<class_Vector2_method_clamp\>\`(min: :ref:\`Vector2\<class_Vector2\>\`, max: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`clampf\<class_Vector2_method_clampf\>\`(min: :ref:\`float\<class_float\>\`, max: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`cross\<class_Vector2_method_cross\>\`(with: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`cubic_interpolate\<class_Vector2_method_cubic_interpolate\>\`(b: :ref:\`Vector2\<class_Vector2\>\`, pre_a: :ref:\`Vector2\<class_Vector2\>\`, post_b: :ref:\`Vector2\<class_Vector2\>\`, weight: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`cubic_interpolate_in_time\<class_Vector2_method_cubic_interpolate_in_time\>\`(b: :ref:\`Vector2\<class_Vector2\>\`, pre_a: :ref:\`Vector2\<class_Vector2\>\`, post_b: :ref:\`Vector2\<class_Vector2\>\`, weight: :ref:\`float\<class_float\>\`, b_t: :ref:\`float\<class_float\>\`, pre_a_t: :ref:\`float\<class_float\>\`, post_b_t: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`direction_to\<class_Vector2_method_direction_to\>\`(to: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`distance_squared_to\<class_Vector2_method_distance_squared_to\>\`(to: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`distance_to\<class_Vector2_method_distance_to\>\`(to: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`dot\<class_Vector2_method_dot\>\`(with: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`floor\<class_Vector2_method_floor\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`from_angle\<class_Vector2_method_from_angle\>\`(angle: :ref:\`float\<class_float\>\`) \|static\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_equal_approx\<class_Vector2_method_is_equal_approx\>\`(to: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_finite\<class_Vector2_method_is_finite\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_normalized\<class_Vector2_method_is_normalized\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_zero_approx\<class_Vector2_method_is_zero_approx\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`length\<class_Vector2_method_length\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`length_squared\<class_Vector2_method_length_squared\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`lerp\<class_Vector2_method_lerp\>\`(to: :ref:\`Vector2\<class_Vector2\>\`, weight: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`limit_length\<class_Vector2_method_limit_length\>\`(length: :ref:\`float\<class_float\>\` = 1.0) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`max\<class_Vector2_method_max\>\`(with: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`max_axis_index\<class_Vector2_method_max_axis_index\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`maxf\<class_Vector2_method_maxf\>\`(with: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`min\<class_Vector2_method_min\>\`(with: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`min_axis_index\<class_Vector2_method_min_axis_index\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`minf\<class_Vector2_method_minf\>\`(with: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`move_toward\<class_Vector2_method_move_toward\>\`(to: :ref:\`Vector2\<class_Vector2\>\`, delta: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`normalized\<class_Vector2_method_normalized\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`orthogonal\<class_Vector2_method_orthogonal\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`posmod\<class_Vector2_method_posmod\>\`(mod: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`posmodv\<class_Vector2_method_posmodv\>\`(modv: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`project\<class_Vector2_method_project\>\`(b: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`reflect\<class_Vector2_method_reflect\>\`(line: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`rotated\<class_Vector2_method_rotated\>\`(angle: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`round\<class_Vector2_method_round\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`sign\<class_Vector2_method_sign\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`slerp\<class_Vector2_method_slerp\>\`(to: :ref:\`Vector2\<class_Vector2\>\`, weight: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`slide\<class_Vector2_method_slide\>\`(n: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`snapped\<class_Vector2_method_snapped\>\`(step: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`snappedf\<class_Vector2_method_snappedf\>\`(step: :ref:\`float\<class_float\>\`) \|const\|
  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  ----------------------------------- ------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`         :ref:\`operator !=\<class_Vector2_operator_neq_Vector2\>\`(right: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`operator \*\<class_Vector2_operator_mul_Transform2D\>\`(right: :ref:\`Transform2D\<class_Transform2D\>\`)
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`operator \*\<class_Vector2_operator_mul_Vector2\>\`(right: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`operator \*\<class_Vector2_operator_mul_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`operator \*\<class_Vector2_operator_mul_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`operator +\<class_Vector2_operator_sum_Vector2\>\`(right: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`operator -\<class_Vector2_operator_dif_Vector2\>\`(right: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`operator /\<class_Vector2_operator_div_Vector2\>\`(right: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`operator /\<class_Vector2_operator_div_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`operator /\<class_Vector2_operator_div_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`         :ref:\`operator \\\<\<class_Vector2_operator_lt_Vector2\>\`(right: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`bool\<class_bool\>\`         :ref:\`operator \\\<=\<class_Vector2_operator_lte_Vector2\>\`(right: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`bool\<class_bool\>\`         :ref:\`operator ==\<class_Vector2_operator_eq_Vector2\>\`(right: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`bool\<class_bool\>\`         :ref:\`operator \>\<class_Vector2_operator_gt_Vector2\>\`(right: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`bool\<class_bool\>\`         :ref:\`operator \>=\<class_Vector2_operator_gte_Vector2\>\`(right: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`float\<class_float\>\`       :ref:\`operator \[\]\<class_Vector2_operator_idx_int\>\`(index: :ref:\`int\<class_int\>\`)
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`operator unary+\<class_Vector2_operator_unplus\>\`()
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`operator unary-\<class_Vector2_operator_unminus\>\`()
  ----------------------------------- ------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Axis**: :ref:\`🔗\<enum_Vector2_Axis\>\`

:ref:\`Axis\<enum_Vector2_Axis\>\` **AXIS_X** = `0`{.docutils .literal}

Enumerated value for the X axis. Returned by
:ref:\`max_axis_index()\<class_Vector2_method_max_axis_index\>\` and
:ref:\`min_axis_index()\<class_Vector2_method_min_axis_index\>\`.

:ref:\`Axis\<enum_Vector2_Axis\>\` **AXIS_Y** = `1`{.docutils .literal}

Enumerated value for the Y axis. Returned by
:ref:\`max_axis_index()\<class_Vector2_method_max_axis_index\>\` and
:ref:\`min_axis_index()\<class_Vector2_method_min_axis_index\>\`.
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**ZERO** = `Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Vector2_constant_ZERO\>\`

Zero vector, a vector with all components set to `0`{.docutils
.literal}.

**ONE** = `Vector2(1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Vector2_constant_ONE\>\`

One vector, a vector with all components set to `1`{.docutils .literal}.

**INF** = `Vector2(inf, inf)`{.docutils .literal}
:ref:\`🔗\<class_Vector2_constant_INF\>\`

Infinity vector, a vector with all components set to
:ref:\`@GDScript.INF\<class_@GDScript_constant_INF\>\`.

**LEFT** = [`Vector2(-1,`{.docutils .literal}](.pre)` 0)`{.docutils
.literal} :ref:\`🔗\<class_Vector2_constant_LEFT\>\`

Left unit vector. Represents the direction of left.

**RIGHT** = `Vector2(1, 0)`{.docutils .literal}
:ref:\`🔗\<class_Vector2_constant_RIGHT\>\`

Right unit vector. Represents the direction of right.

**UP** = `Vector2(0, `{.docutils .literal}[`-1)`{.docutils
.literal}](.pre) :ref:\`🔗\<class_Vector2_constant_UP\>\`

Up unit vector. Y is down in 2D, so this vector points -Y.

**DOWN** = `Vector2(0, 1)`{.docutils .literal}
:ref:\`🔗\<class_Vector2_constant_DOWN\>\`

Down unit vector. Y is down in 2D, so this vector points +Y.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **x** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_Vector2_property_x\>\`

The vector\'s X component. Also accessible by using the index position
`[0]`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **y** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_Vector2_property_y\>\`

The vector\'s Y component. Also accessible by using the index position
`[1]`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`Vector2\<class_Vector2\>\` **Vector2**()
:ref:\`🔗\<class_Vector2_constructor_Vector2\>\`

Constructs a default-initialized **Vector2** with all components set to
`0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **Vector2**(from:
:ref:\`Vector2\<class_Vector2\>\`)

Constructs a **Vector2** as a copy of the given **Vector2**.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **Vector2**(from:
:ref:\`Vector2i\<class_Vector2i\>\`)

Constructs a new **Vector2** from :ref:\`Vector2i\<class_Vector2i\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **Vector2**(x:
:ref:\`float\<class_float\>\`, y: :ref:\`float\<class_float\>\`)

Constructs a new **Vector2** from the given `x`{.docutils .literal} and
`y`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Vector2\<class_Vector2\>\` **abs**() \|const\|
:ref:\`🔗\<class_Vector2_method_abs\>\`

Returns a new vector with all components in absolute values (i.e.
positive).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angle**() \|const\|
:ref:\`🔗\<class_Vector2_method_angle\>\`

Returns this vector\'s angle with respect to the positive X axis, or
`(1, 0)`{.docutils .literal} vector, in radians.

For example, `Vector2.RIGHT.angle()`{.docutils .literal} will return
zero, `Vector2.DOWN.angle()`{.docutils .literal} will return
`PI / 2`{.docutils .literal} (a quarter turn, or 90 degrees), and
`Vector2(1, `{.docutils .literal}[`-1).angle()`{.docutils
.literal}](.pre) will return [`-PI`{.docutils
.literal}](.pre)` / 4`{.docutils .literal} (a negative eighth turn, or
-45 degrees).

This is equivalent to calling
:ref:\`@GlobalScope.atan2()\<class_@GlobalScope_method_atan2\>\` with
:ref:\`y\<class_Vector2_property_y\>\` and
:ref:\`x\<class_Vector2_property_x\>\`.

[Illustration of the returned
angle.](https://raw.githubusercontent.com/godotengine/godot-docs/master/img/vector2_angle.png){.reference
.external}

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angle_to**(to:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_angle_to\>\`

Returns the signed angle to the given vector, in radians. The result
ranges from [`-PI`{.docutils .literal}](.pre) to `PI`{.docutils
.literal} (inclusive).

[Illustration of the returned
angle.](https://raw.githubusercontent.com/godotengine/godot-docs/master/img/vector2_angle_to.png){.reference
.external}

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angle_to_point**(to:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_angle_to_point\>\`

Returns the signed angle between the X axis and the line from this
vector to point `to`{.docutils .literal}, in radians. The result ranges
from [`-PI`{.docutils .literal}](.pre) to `PI`{.docutils .literal}
(inclusive).

`a.angle_to_point(b)`{.docutils .literal} is equivalent to
`(b - `{.docutils .literal}[`a).angle()`{.docutils .literal}](.pre). See
also :ref:\`angle()\<class_Vector2_method_angle\>\`.

[Illustration of the returned
angle.](https://raw.githubusercontent.com/godotengine/godot-docs/master/img/vector2_angle_to_point.png){.reference
.external}

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **aspect**() \|const\|
:ref:\`🔗\<class_Vector2_method_aspect\>\`

Returns this vector\'s aspect ratio, which is
:ref:\`x\<class_Vector2_property_x\>\` divided by
:ref:\`y\<class_Vector2_property_y\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **bezier_derivative**(control_1:
:ref:\`Vector2\<class_Vector2\>\`, control_2:
:ref:\`Vector2\<class_Vector2\>\`, end:
:ref:\`Vector2\<class_Vector2\>\`, t: :ref:\`float\<class_float\>\`)
\|const\| :ref:\`🔗\<class_Vector2_method_bezier_derivative\>\`

Returns the derivative at the given `t`{.docutils .literal} on the
[Bézier
curve](https://en.wikipedia.org/wiki/B%C3%A9zier_curve){.reference
.external} defined by this vector and the given `control_1`{.docutils
.literal}, `control_2`{.docutils .literal}, and `end`{.docutils
.literal} points.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **bezier_interpolate**(control_1:
:ref:\`Vector2\<class_Vector2\>\`, control_2:
:ref:\`Vector2\<class_Vector2\>\`, end:
:ref:\`Vector2\<class_Vector2\>\`, t: :ref:\`float\<class_float\>\`)
\|const\| :ref:\`🔗\<class_Vector2_method_bezier_interpolate\>\`

Returns the point at the given `t`{.docutils .literal} on the [Bézier
curve](https://en.wikipedia.org/wiki/B%C3%A9zier_curve){.reference
.external} defined by this vector and the given `control_1`{.docutils
.literal}, `control_2`{.docutils .literal}, and `end`{.docutils
.literal} points.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **bounce**(n:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_bounce\>\`

Returns the vector \"bounced off\" from a line defined by the given
normal `n`{.docutils .literal} perpendicular to the line.

**Note:** :ref:\`bounce()\<class_Vector2_method_bounce\>\` performs the
operation that most engines and frameworks call `reflect()`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **ceil**() \|const\|
:ref:\`🔗\<class_Vector2_method_ceil\>\`

Returns a new vector with all components rounded up (towards positive
infinity).

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **clamp**(min:
:ref:\`Vector2\<class_Vector2\>\`, max:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_clamp\>\`

Returns a new vector with all components clamped between the components
of `min`{.docutils .literal} and `max`{.docutils .literal}, by running
:ref:\`@GlobalScope.clamp()\<class_@GlobalScope_method_clamp\>\` on
each component.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **clampf**(min:
:ref:\`float\<class_float\>\`, max: :ref:\`float\<class_float\>\`)
\|const\| :ref:\`🔗\<class_Vector2_method_clampf\>\`

Returns a new vector with all components clamped between `min`{.docutils
.literal} and `max`{.docutils .literal}, by running
:ref:\`@GlobalScope.clamp()\<class_@GlobalScope_method_clamp\>\` on
each component.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **cross**(with:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_cross\>\`

Returns the 2D analog of the cross product for this vector and
`with`{.docutils .literal}.

This is the signed area of the parallelogram formed by the two vectors.
If the second vector is clockwise from the first vector, then the cross
product is the positive area. If counter-clockwise, the cross product is
the negative area. If the two vectors are parallel this returns zero,
making it useful for testing if two vectors are parallel.

**Note:** Cross product is not defined in 2D mathematically. This method
embeds the 2D vectors in the XY plane of 3D space and uses their cross
product\'s Z component as the analog.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **cubic_interpolate**(b:
:ref:\`Vector2\<class_Vector2\>\`, pre_a:
:ref:\`Vector2\<class_Vector2\>\`, post_b:
:ref:\`Vector2\<class_Vector2\>\`, weight:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_cubic_interpolate\>\`

Performs a cubic interpolation between this vector and `b`{.docutils
.literal} using `pre_a`{.docutils .literal} and `post_b`{.docutils
.literal} as handles, and returns the result at position
`weight`{.docutils .literal}. `weight`{.docutils .literal} is on the
range of 0.0 to 1.0, representing the amount of interpolation.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **cubic_interpolate_in_time**(b:
:ref:\`Vector2\<class_Vector2\>\`, pre_a:
:ref:\`Vector2\<class_Vector2\>\`, post_b:
:ref:\`Vector2\<class_Vector2\>\`, weight:
:ref:\`float\<class_float\>\`, b_t: :ref:\`float\<class_float\>\`,
pre_a_t: :ref:\`float\<class_float\>\`, post_b_t:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_cubic_interpolate_in_time\>\`

Performs a cubic interpolation between this vector and `b`{.docutils
.literal} using `pre_a`{.docutils .literal} and `post_b`{.docutils
.literal} as handles, and returns the result at position
`weight`{.docutils .literal}. `weight`{.docutils .literal} is on the
range of 0.0 to 1.0, representing the amount of interpolation.

It can perform smoother interpolation than
:ref:\`cubic_interpolate()\<class_Vector2_method_cubic_interpolate\>\`
by the time values.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **direction_to**(to:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_direction_to\>\`

Returns the normalized vector pointing from this vector to
`to`{.docutils .literal}.

`a.direction_to(b)`{.docutils .literal} is equivalent to
`(b - `{.docutils .literal}[`a).normalized()`{.docutils
.literal}](.pre). See also
:ref:\`normalized()\<class_Vector2_method_normalized\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **distance_squared_to**(to:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_distance_squared_to\>\`

Returns the squared distance between this vector and `to`{.docutils
.literal}.

This method runs faster than
:ref:\`distance_to()\<class_Vector2_method_distance_to\>\`, so prefer it
if you need to compare vectors or need the squared distance for some
formula.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **distance_to**(to:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_distance_to\>\`

Returns the distance between this vector and `to`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **dot**(with:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_dot\>\`

Returns the dot product of this vector and `with`{.docutils .literal}.
This can be used to compare the angle between two vectors. For example,
this can be used to determine whether an enemy is facing the player.

The dot product will be `0`{.docutils .literal} for a right angle (90
degrees), greater than 0 for angles narrower than 90 degrees and lower
than 0 for angles wider than 90 degrees.

When using unit (normalized) vectors, the result will always be between
[`-1.0`{.docutils .literal}](.pre) (180 degree angle) when the vectors
are facing opposite directions, and `1.0`{.docutils .literal} (0 degree
angle) when the vectors are aligned.

**Note:** `a.dot(b)`{.docutils .literal} is equivalent to
`b.dot(a)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **floor**() \|const\|
:ref:\`🔗\<class_Vector2_method_floor\>\`

Returns a new vector with all components rounded down (towards negative
infinity).

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **from_angle**(angle:
:ref:\`float\<class_float\>\`) \|static\|
:ref:\`🔗\<class_Vector2_method_from_angle\>\`

Creates a **Vector2** rotated to the given `angle`{.docutils .literal}
in radians. This is equivalent to doing
`Vector2(cos(angle), sin(angle))`{.docutils .literal} or
`Vector2.RIGHT.rotated(angle)`{.docutils .literal}.

``` literal-block

print(Vector2.from_angle(0)) # Prints (1.0, 0.0)
print(Vector2(1, 0).angle()) # Prints 0.0, which is the angle used above.
print(Vector2.from_angle(PI / 2)) # Prints (0.0, 1.0)
```

**Note:** The length of the returned **Vector2** is *approximately*
`1.0`{.docutils .literal}, but is is not guaranteed to be exactly
`1.0`{.docutils .literal} due to floating-point precision issues. Call
:ref:\`normalized()\<class_Vector2_method_normalized\>\` on the returned
**Vector2** if you require a unit vector.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_equal_approx**(to:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_is_equal_approx\>\`

Returns `true`{.docutils .literal} if this vector and `to`{.docutils
.literal} are approximately equal, by running
:ref:\`@GlobalScope.is_equal_approx()\<class_@GlobalScope_method_is_equal_approx\>\`
on each component.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_finite**() \|const\|
:ref:\`🔗\<class_Vector2_method_is_finite\>\`

Returns `true`{.docutils .literal} if this vector is finite, by calling
:ref:\`@GlobalScope.is_finite()\<class_@GlobalScope_method_is_finite\>\`
on each component.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_normalized**() \|const\|
:ref:\`🔗\<class_Vector2_method_is_normalized\>\`

Returns `true`{.docutils .literal} if the vector is normalized, i.e. its
length is approximately equal to 1.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_zero_approx**() \|const\|
:ref:\`🔗\<class_Vector2_method_is_zero_approx\>\`

Returns `true`{.docutils .literal} if this vector\'s values are
approximately zero, by running
:ref:\`@GlobalScope.is_zero_approx()\<class_@GlobalScope_method_is_zero_approx\>\`
on each component.

This method is faster than using
:ref:\`is_equal_approx()\<class_Vector2_method_is_equal_approx\>\` with
one value as a zero vector.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **length**() \|const\|
:ref:\`🔗\<class_Vector2_method_length\>\`

Returns the length (magnitude) of this vector.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **length_squared**() \|const\|
:ref:\`🔗\<class_Vector2_method_length_squared\>\`

Returns the squared length (squared magnitude) of this vector.

This method runs faster than
:ref:\`length()\<class_Vector2_method_length\>\`, so prefer it if you
need to compare vectors or need the squared distance for some formula.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **lerp**(to:
:ref:\`Vector2\<class_Vector2\>\`, weight:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_lerp\>\`

Returns the result of the linear interpolation between this vector and
`to`{.docutils .literal} by amount `weight`{.docutils .literal}.
`weight`{.docutils .literal} is on the range of `0.0`{.docutils
.literal} to `1.0`{.docutils .literal}, representing the amount of
interpolation.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **limit_length**(length:
:ref:\`float\<class_float\>\` = 1.0) \|const\|
:ref:\`🔗\<class_Vector2_method_limit_length\>\`

Returns the vector with a maximum length by limiting its length to
`length`{.docutils .literal}. If the vector is non-finite, the result is
undefined.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **max**(with:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_max\>\`

Returns the component-wise maximum of this and `with`{.docutils
.literal}, equivalent to
`Vector2(maxf(x, with.x), maxf(y, with.y))`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_axis_index**() \|const\|
:ref:\`🔗\<class_Vector2_method_max_axis_index\>\`

Returns the axis of the vector\'s highest value. See `AXIS_*`{.docutils
.literal} constants. If all components are equal, this method returns
:ref:\`AXIS_X\<class_Vector2_constant_AXIS_X\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **maxf**(with:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_maxf\>\`

Returns the component-wise maximum of this and `with`{.docutils
.literal}, equivalent to
`Vector2(maxf(x, with), maxf(y, with))`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **min**(with:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_min\>\`

Returns the component-wise minimum of this and `with`{.docutils
.literal}, equivalent to
`Vector2(minf(x, with.x), minf(y, with.y))`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **min_axis_index**() \|const\|
:ref:\`🔗\<class_Vector2_method_min_axis_index\>\`

Returns the axis of the vector\'s lowest value. See `AXIS_*`{.docutils
.literal} constants. If all components are equal, this method returns
:ref:\`AXIS_Y\<class_Vector2_constant_AXIS_Y\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **minf**(with:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_minf\>\`

Returns the component-wise minimum of this and `with`{.docutils
.literal}, equivalent to
`Vector2(minf(x, with), minf(y, with))`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **move_toward**(to:
:ref:\`Vector2\<class_Vector2\>\`, delta: :ref:\`float\<class_float\>\`)
\|const\| :ref:\`🔗\<class_Vector2_method_move_toward\>\`

Returns a new vector moved toward `to`{.docutils .literal} by the fixed
`delta`{.docutils .literal} amount. Will not go past the final value.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **normalized**() \|const\|
:ref:\`🔗\<class_Vector2_method_normalized\>\`

Returns the result of scaling the vector to unit length. Equivalent to
`v / v.length()`{.docutils .literal}. Returns `(0, 0)`{.docutils
.literal} if `v.length() == 0`{.docutils .literal}. See also
:ref:\`is_normalized()\<class_Vector2_method_is_normalized\>\`.

**Note:** This function may return incorrect values if the input vector
length is near zero.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **orthogonal**() \|const\|
:ref:\`🔗\<class_Vector2_method_orthogonal\>\`

Returns a perpendicular vector rotated 90 degrees counter-clockwise
compared to the original, with the same length.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **posmod**(mod:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_posmod\>\`

Returns a vector composed of the
:ref:\`@GlobalScope.fposmod()\<class_@GlobalScope_method_fposmod\>\` of
this vector\'s components and `mod`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **posmodv**(modv:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_posmodv\>\`

Returns a vector composed of the
:ref:\`@GlobalScope.fposmod()\<class_@GlobalScope_method_fposmod\>\` of
this vector\'s components and `modv`{.docutils .literal}\'s components.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **project**(b:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_project\>\`

Returns a new vector resulting from projecting this vector onto the
given vector `b`{.docutils .literal}. The resulting new vector is
parallel to `b`{.docutils .literal}. See also
:ref:\`slide()\<class_Vector2_method_slide\>\`.

**Note:** If the vector `b`{.docutils .literal} is a zero vector, the
components of the resulting new vector will be
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **reflect**(line:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_reflect\>\`

Returns the result of reflecting the vector from a line defined by the
given direction vector `line`{.docutils .literal}.

**Note:** :ref:\`reflect()\<class_Vector2_method_reflect\>\` differs
from what other engines and frameworks call `reflect()`{.docutils
.literal}. In other engines, `reflect()`{.docutils .literal} takes a
normal direction which is a direction perpendicular to the line. In
Godot, you specify the direction of the line directly. See also
:ref:\`bounce()\<class_Vector2_method_bounce\>\` which does what most
engines call `reflect()`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **rotated**(angle:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_rotated\>\`

Returns the result of rotating this vector by `angle`{.docutils
.literal} (in radians). See also
:ref:\`@GlobalScope.deg_to_rad()\<class_@GlobalScope_method_deg_to_rad\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **round**() \|const\|
:ref:\`🔗\<class_Vector2_method_round\>\`

Returns a new vector with all components rounded to the nearest integer,
with halfway cases rounded away from zero.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **sign**() \|const\|
:ref:\`🔗\<class_Vector2_method_sign\>\`

Returns a new vector with each component set to `1.0`{.docutils
.literal} if it\'s positive, [`-1.0`{.docutils .literal}](.pre) if it\'s
negative, and `0.0`{.docutils .literal} if it\'s zero. The result is
identical to calling
:ref:\`@GlobalScope.sign()\<class_@GlobalScope_method_sign\>\` on each
component.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **slerp**(to:
:ref:\`Vector2\<class_Vector2\>\`, weight:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_slerp\>\`

Returns the result of spherical linear interpolation between this vector
and `to`{.docutils .literal}, by amount `weight`{.docutils .literal}.
`weight`{.docutils .literal} is on the range of 0.0 to 1.0, representing
the amount of interpolation.

This method also handles interpolating the lengths if the input vectors
have different lengths. For the special case of one or both input
vectors having zero length, this method behaves like
:ref:\`lerp()\<class_Vector2_method_lerp\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **slide**(n:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_slide\>\`

Returns a new vector resulting from sliding this vector along a line
with normal `n`{.docutils .literal}. The resulting new vector is
perpendicular to `n`{.docutils .literal}, and is equivalent to this
vector minus its projection on `n`{.docutils .literal}. See also
:ref:\`project()\<class_Vector2_method_project\>\`.

**Note:** The vector `n`{.docutils .literal} must be normalized. See
also :ref:\`normalized()\<class_Vector2_method_normalized\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **snapped**(step:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_snapped\>\`

Returns a new vector with each component snapped to the nearest multiple
of the corresponding component in `step`{.docutils .literal}. This can
also be used to round the components to an arbitrary number of decimals.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **snappedf**(step:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector2_method_snappedf\>\`

Returns a new vector with each component snapped to the nearest multiple
of `step`{.docutils .literal}. This can also be used to round the
components to an arbitrary number of decimals.
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Vector2_operator_neq_Vector2\>\`

Returns `true`{.docutils .literal} if the vectors are not equal.

**Note:** Due to floating-point precision errors, consider using
:ref:\`is_equal_approx()\<class_Vector2_method_is_equal_approx\>\`
instead, which is more reliable.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **operator \***(right:
:ref:\`Transform2D\<class_Transform2D\>\`)
:ref:\`🔗\<class_Vector2_operator_mul_Transform2D\>\`

Inversely transforms (multiplies) the **Vector2** by the given
:ref:\`Transform2D\<class_Transform2D\>\` transformation matrix, under
the assumption that the transformation basis is orthonormal (i.e.
rotation/reflection is fine, scaling/skew is not).

`vector * transform`{.docutils .literal} is equivalent to
`transform.inverse() * vector`{.docutils .literal}. See
:ref:\`Transform2D.inverse()\<class_Transform2D_method_inverse\>\`.

For transforming by inverse of an affine transformation (e.g. with
scaling) `transform.affine_inverse() * vector`{.docutils .literal} can
be used instead. See
:ref:\`Transform2D.affine_inverse()\<class_Transform2D_method_affine_inverse\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **operator \***(right:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Vector2_operator_mul_Vector2\>\`

Multiplies each component of the **Vector2** by the components of the
given **Vector2**.

``` literal-block

print(Vector2(10, 20) * Vector2(3, 4)) # Prints (30.0, 80.0)
```

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **operator \***(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Vector2_operator_mul_float\>\`

Multiplies each component of the **Vector2** by the given
:ref:\`float\<class_float\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **operator \***(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_Vector2_operator_mul_int\>\`

Multiplies each component of the **Vector2** by the given
:ref:\`int\<class_int\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **operator +**(right:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Vector2_operator_sum_Vector2\>\`

Adds each component of the **Vector2** by the components of the given
**Vector2**.

``` literal-block

print(Vector2(10, 20) + Vector2(3, 4)) # Prints (13.0, 24.0)
```

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **operator -**(right:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Vector2_operator_dif_Vector2\>\`

Subtracts each component of the **Vector2** by the components of the
given **Vector2**.

``` literal-block

print(Vector2(10, 20) - Vector2(3, 4)) # Prints (7.0, 16.0)
```

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **operator /**(right:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Vector2_operator_div_Vector2\>\`

Divides each component of the **Vector2** by the components of the given
**Vector2**.

``` literal-block

print(Vector2(10, 20) / Vector2(2, 5)) # Prints (5.0, 4.0)
```

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **operator /**(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Vector2_operator_div_float\>\`

Divides each component of the **Vector2** by the given
:ref:\`float\<class_float\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **operator /**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_Vector2_operator_div_int\>\`

Divides each component of the **Vector2** by the given
:ref:\`int\<class_int\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \<**(right:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Vector2_operator_lt_Vector2\>\`

Compares two **Vector2** vectors by first checking if the X value of the
left vector is less than the X value of the `right`{.docutils .literal}
vector. If the X values are exactly equal, then it repeats this check
with the Y values of the two vectors. This operator is useful for
sorting vectors.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \<=**(right:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Vector2_operator_lte_Vector2\>\`

Compares two **Vector2** vectors by first checking if the X value of the
left vector is less than or equal to the X value of the
`right`{.docutils .literal} vector. If the X values are exactly equal,
then it repeats this check with the Y values of the two vectors. This
operator is useful for sorting vectors.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Vector2_operator_eq_Vector2\>\`

Returns `true`{.docutils .literal} if the vectors are exactly equal.

**Note:** Due to floating-point precision errors, consider using
:ref:\`is_equal_approx()\<class_Vector2_method_is_equal_approx\>\`
instead, which is more reliable.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \>**(right:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Vector2_operator_gt_Vector2\>\`

Compares two **Vector2** vectors by first checking if the X value of the
left vector is greater than the X value of the `right`{.docutils
.literal} vector. If the X values are exactly equal, then it repeats
this check with the Y values of the two vectors. This operator is useful
for sorting vectors.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \>=**(right:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Vector2_operator_gte_Vector2\>\`

Compares two **Vector2** vectors by first checking if the X value of the
left vector is greater than or equal to the X value of the
`right`{.docutils .literal} vector. If the X values are exactly equal,
then it repeats this check with the Y values of the two vectors. This
operator is useful for sorting vectors.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **operator \[\]**(index:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_Vector2_operator_idx_int\>\`

Access vector components using their `index`{.docutils .literal}.
`v[0]`{.docutils .literal} is equivalent to `v.x`{.docutils .literal},
and `v[1]`{.docutils .literal} is equivalent to `v.y`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **operator unary+**()
:ref:\`🔗\<class_Vector2_operator_unplus\>\`

Returns the same value as if the `+`{.docutils .literal} was not there.
Unary `+`{.docutils .literal} does nothing, but sometimes it can make
your code more readable.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **operator unary-**()
:ref:\`🔗\<class_Vector2_operator_unminus\>\`

Returns the negative value of the **Vector2**. This is the same as
writing [`Vector2(-v.x,`{.docutils .literal}](.pre)` `{.docutils
.literal}[`-v.y)`{.docutils .literal}](.pre). This operation flips the
direction of the vector while keeping the same magnitude. With floats,
the number zero can be either positive or negative.
:::
:::::::::::::::
::::::::::::::::
