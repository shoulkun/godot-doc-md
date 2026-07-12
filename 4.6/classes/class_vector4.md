::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::::: {#vector4 .section}
[]{#class-vector4}

# Vector4

A 4D vector using floating-point coordinates.

::: {#description .classref-introduction-group .section}
## Description

A 4-element structure that can be used to represent 4D coordinates or
any other quadruplet of numeric values.

It uses floating-point coordinates. By default, these floating-point
values use 32-bit precision, unlike :ref:\`float\<class_float\>\` which
is always 64-bit. If double precision is needed, compile the engine with
the option `precision=double`{.docutils .literal}.

See :ref:\`Vector4i\<class_Vector4i\>\` for its integer counterpart.

**Note:** In a boolean context, a Vector4 will evaluate to
`false`{.docutils .literal} if it\'s equal to
`Vector4(0, 0, 0, 0)`{.docutils .literal}. Otherwise, a Vector4 will
always evaluate to `true`{.docutils .literal}.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ---------------------------------------- ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`w\<class_Vector4_property_w\>\`   `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`x\<class_Vector4_property_x\>\`   `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`y\<class_Vector4_property_y\>\`   `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`z\<class_Vector4_property_z\>\`   `0.0`{.docutils .literal}
  ------------------------------- ---------------------------------------- ---------------------------
:::

::: {#constructors .classref-reftable-group .section}
## Constructors

  ----------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`Vector4\<class_Vector4_constructor_Vector4\>\`()
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`Vector4\<class_Vector4_constructor_Vector4\>\`(from: :ref:\`Vector4\<class_Vector4\>\`)
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`Vector4\<class_Vector4_constructor_Vector4\>\`(from: :ref:\`Vector4i\<class_Vector4i\>\`)
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`Vector4\<class_Vector4_constructor_Vector4\>\`(x: :ref:\`float\<class_float\>\`, y: :ref:\`float\<class_float\>\`, z: :ref:\`float\<class_float\>\`, w: :ref:\`float\<class_float\>\`)
  ----------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`abs\<class_Vector4_method_abs\>\`() \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`ceil\<class_Vector4_method_ceil\>\`() \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`clamp\<class_Vector4_method_clamp\>\`(min: :ref:\`Vector4\<class_Vector4\>\`, max: :ref:\`Vector4\<class_Vector4\>\`) \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`clampf\<class_Vector4_method_clampf\>\`(min: :ref:\`float\<class_float\>\`, max: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`cubic_interpolate\<class_Vector4_method_cubic_interpolate\>\`(b: :ref:\`Vector4\<class_Vector4\>\`, pre_a: :ref:\`Vector4\<class_Vector4\>\`, post_b: :ref:\`Vector4\<class_Vector4\>\`, weight: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`cubic_interpolate_in_time\<class_Vector4_method_cubic_interpolate_in_time\>\`(b: :ref:\`Vector4\<class_Vector4\>\`, pre_a: :ref:\`Vector4\<class_Vector4\>\`, post_b: :ref:\`Vector4\<class_Vector4\>\`, weight: :ref:\`float\<class_float\>\`, b_t: :ref:\`float\<class_float\>\`, pre_a_t: :ref:\`float\<class_float\>\`, post_b_t: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`direction_to\<class_Vector4_method_direction_to\>\`(to: :ref:\`Vector4\<class_Vector4\>\`) \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`distance_squared_to\<class_Vector4_method_distance_squared_to\>\`(to: :ref:\`Vector4\<class_Vector4\>\`) \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`distance_to\<class_Vector4_method_distance_to\>\`(to: :ref:\`Vector4\<class_Vector4\>\`) \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`dot\<class_Vector4_method_dot\>\`(with: :ref:\`Vector4\<class_Vector4\>\`) \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`floor\<class_Vector4_method_floor\>\`() \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`inverse\<class_Vector4_method_inverse\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_equal_approx\<class_Vector4_method_is_equal_approx\>\`(to: :ref:\`Vector4\<class_Vector4\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_finite\<class_Vector4_method_is_finite\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_normalized\<class_Vector4_method_is_normalized\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_zero_approx\<class_Vector4_method_is_zero_approx\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`length\<class_Vector4_method_length\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`length_squared\<class_Vector4_method_length_squared\>\`() \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`lerp\<class_Vector4_method_lerp\>\`(to: :ref:\`Vector4\<class_Vector4\>\`, weight: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`max\<class_Vector4_method_max\>\`(with: :ref:\`Vector4\<class_Vector4\>\`) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`max_axis_index\<class_Vector4_method_max_axis_index\>\`() \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`maxf\<class_Vector4_method_maxf\>\`(with: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`min\<class_Vector4_method_min\>\`(with: :ref:\`Vector4\<class_Vector4\>\`) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`min_axis_index\<class_Vector4_method_min_axis_index\>\`() \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`minf\<class_Vector4_method_minf\>\`(with: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`normalized\<class_Vector4_method_normalized\>\`() \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`posmod\<class_Vector4_method_posmod\>\`(mod: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`posmodv\<class_Vector4_method_posmodv\>\`(modv: :ref:\`Vector4\<class_Vector4\>\`) \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`round\<class_Vector4_method_round\>\`() \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`sign\<class_Vector4_method_sign\>\`() \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`snapped\<class_Vector4_method_snapped\>\`(step: :ref:\`Vector4\<class_Vector4\>\`) \|const\|
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`snappedf\<class_Vector4_method_snappedf\>\`(step: :ref:\`float\<class_float\>\`) \|const\|
  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  ----------------------------------- ---------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`         :ref:\`operator !=\<class_Vector4_operator_neq_Vector4\>\`(right: :ref:\`Vector4\<class_Vector4\>\`)
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`operator \*\<class_Vector4_operator_mul_Projection\>\`(right: :ref:\`Projection\<class_Projection\>\`)
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`operator \*\<class_Vector4_operator_mul_Vector4\>\`(right: :ref:\`Vector4\<class_Vector4\>\`)
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`operator \*\<class_Vector4_operator_mul_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`operator \*\<class_Vector4_operator_mul_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`operator +\<class_Vector4_operator_sum_Vector4\>\`(right: :ref:\`Vector4\<class_Vector4\>\`)
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`operator -\<class_Vector4_operator_dif_Vector4\>\`(right: :ref:\`Vector4\<class_Vector4\>\`)
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`operator /\<class_Vector4_operator_div_Vector4\>\`(right: :ref:\`Vector4\<class_Vector4\>\`)
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`operator /\<class_Vector4_operator_div_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`operator /\<class_Vector4_operator_div_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`         :ref:\`operator \\\<\<class_Vector4_operator_lt_Vector4\>\`(right: :ref:\`Vector4\<class_Vector4\>\`)
  :ref:\`bool\<class_bool\>\`         :ref:\`operator \\\<=\<class_Vector4_operator_lte_Vector4\>\`(right: :ref:\`Vector4\<class_Vector4\>\`)
  :ref:\`bool\<class_bool\>\`         :ref:\`operator ==\<class_Vector4_operator_eq_Vector4\>\`(right: :ref:\`Vector4\<class_Vector4\>\`)
  :ref:\`bool\<class_bool\>\`         :ref:\`operator \>\<class_Vector4_operator_gt_Vector4\>\`(right: :ref:\`Vector4\<class_Vector4\>\`)
  :ref:\`bool\<class_bool\>\`         :ref:\`operator \>=\<class_Vector4_operator_gte_Vector4\>\`(right: :ref:\`Vector4\<class_Vector4\>\`)
  :ref:\`float\<class_float\>\`       :ref:\`operator \[\]\<class_Vector4_operator_idx_int\>\`(index: :ref:\`int\<class_int\>\`)
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`operator unary+\<class_Vector4_operator_unplus\>\`()
  :ref:\`Vector4\<class_Vector4\>\`   :ref:\`operator unary-\<class_Vector4_operator_unminus\>\`()
  ----------------------------------- ---------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Axis**: :ref:\`🔗\<enum_Vector4_Axis\>\`

:ref:\`Axis\<enum_Vector4_Axis\>\` **AXIS_X** = `0`{.docutils .literal}

Enumerated value for the X axis. Returned by
:ref:\`max_axis_index()\<class_Vector4_method_max_axis_index\>\` and
:ref:\`min_axis_index()\<class_Vector4_method_min_axis_index\>\`.

:ref:\`Axis\<enum_Vector4_Axis\>\` **AXIS_Y** = `1`{.docutils .literal}

Enumerated value for the Y axis. Returned by
:ref:\`max_axis_index()\<class_Vector4_method_max_axis_index\>\` and
:ref:\`min_axis_index()\<class_Vector4_method_min_axis_index\>\`.

:ref:\`Axis\<enum_Vector4_Axis\>\` **AXIS_Z** = `2`{.docutils .literal}

Enumerated value for the Z axis. Returned by
:ref:\`max_axis_index()\<class_Vector4_method_max_axis_index\>\` and
:ref:\`min_axis_index()\<class_Vector4_method_min_axis_index\>\`.

:ref:\`Axis\<enum_Vector4_Axis\>\` **AXIS_W** = `3`{.docutils .literal}

Enumerated value for the W axis. Returned by
:ref:\`max_axis_index()\<class_Vector4_method_max_axis_index\>\` and
:ref:\`min_axis_index()\<class_Vector4_method_min_axis_index\>\`.
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**ZERO** = `Vector4(0, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Vector4_constant_ZERO\>\`

Zero vector, a vector with all components set to `0`{.docutils
.literal}.

**ONE** = `Vector4(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Vector4_constant_ONE\>\`

One vector, a vector with all components set to `1`{.docutils .literal}.

**INF** = `Vector4(inf, inf, inf, inf)`{.docutils .literal}
:ref:\`🔗\<class_Vector4_constant_INF\>\`

Infinity vector, a vector with all components set to
:ref:\`@GDScript.INF\<class_@GDScript_constant_INF\>\`.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **w** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_Vector4_property_w\>\`

The vector\'s W component. Also accessible by using the index position
`[3]`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **x** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_Vector4_property_x\>\`

The vector\'s X component. Also accessible by using the index position
`[0]`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **y** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_Vector4_property_y\>\`

The vector\'s Y component. Also accessible by using the index position
`[1]`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **z** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_Vector4_property_z\>\`

The vector\'s Z component. Also accessible by using the index position
`[2]`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`Vector4\<class_Vector4\>\` **Vector4**()
:ref:\`🔗\<class_Vector4_constructor_Vector4\>\`

Constructs a default-initialized **Vector4** with all components set to
`0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **Vector4**(from:
:ref:\`Vector4\<class_Vector4\>\`)

Constructs a **Vector4** as a copy of the given **Vector4**.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **Vector4**(from:
:ref:\`Vector4i\<class_Vector4i\>\`)

Constructs a new **Vector4** from the given
:ref:\`Vector4i\<class_Vector4i\>\`.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **Vector4**(x:
:ref:\`float\<class_float\>\`, y: :ref:\`float\<class_float\>\`, z:
:ref:\`float\<class_float\>\`, w: :ref:\`float\<class_float\>\`)

Returns a **Vector4** with the given components.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Vector4\<class_Vector4\>\` **abs**() \|const\|
:ref:\`🔗\<class_Vector4_method_abs\>\`

Returns a new vector with all components in absolute values (i.e.
positive).

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **ceil**() \|const\|
:ref:\`🔗\<class_Vector4_method_ceil\>\`

Returns a new vector with all components rounded up (towards positive
infinity).

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **clamp**(min:
:ref:\`Vector4\<class_Vector4\>\`, max:
:ref:\`Vector4\<class_Vector4\>\`) \|const\|
:ref:\`🔗\<class_Vector4_method_clamp\>\`

Returns a new vector with all components clamped between the components
of `min`{.docutils .literal} and `max`{.docutils .literal}, by running
:ref:\`@GlobalScope.clamp()\<class_@GlobalScope_method_clamp\>\` on
each component.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **clampf**(min:
:ref:\`float\<class_float\>\`, max: :ref:\`float\<class_float\>\`)
\|const\| :ref:\`🔗\<class_Vector4_method_clampf\>\`

Returns a new vector with all components clamped between `min`{.docutils
.literal} and `max`{.docutils .literal}, by running
:ref:\`@GlobalScope.clamp()\<class_@GlobalScope_method_clamp\>\` on
each component.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **cubic_interpolate**(b:
:ref:\`Vector4\<class_Vector4\>\`, pre_a:
:ref:\`Vector4\<class_Vector4\>\`, post_b:
:ref:\`Vector4\<class_Vector4\>\`, weight:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector4_method_cubic_interpolate\>\`

Performs a cubic interpolation between this vector and `b`{.docutils
.literal} using `pre_a`{.docutils .literal} and `post_b`{.docutils
.literal} as handles, and returns the result at position
`weight`{.docutils .literal}. `weight`{.docutils .literal} is on the
range of 0.0 to 1.0, representing the amount of interpolation.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **cubic_interpolate_in_time**(b:
:ref:\`Vector4\<class_Vector4\>\`, pre_a:
:ref:\`Vector4\<class_Vector4\>\`, post_b:
:ref:\`Vector4\<class_Vector4\>\`, weight:
:ref:\`float\<class_float\>\`, b_t: :ref:\`float\<class_float\>\`,
pre_a_t: :ref:\`float\<class_float\>\`, post_b_t:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector4_method_cubic_interpolate_in_time\>\`

Performs a cubic interpolation between this vector and `b`{.docutils
.literal} using `pre_a`{.docutils .literal} and `post_b`{.docutils
.literal} as handles, and returns the result at position
`weight`{.docutils .literal}. `weight`{.docutils .literal} is on the
range of 0.0 to 1.0, representing the amount of interpolation.

It can perform smoother interpolation than
:ref:\`cubic_interpolate()\<class_Vector4_method_cubic_interpolate\>\`
by the time values.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **direction_to**(to:
:ref:\`Vector4\<class_Vector4\>\`) \|const\|
:ref:\`🔗\<class_Vector4_method_direction_to\>\`

Returns the normalized vector pointing from this vector to
`to`{.docutils .literal}. This is equivalent to using `(b - `{.docutils
.literal}[`a).normalized()`{.docutils .literal}](.pre).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **distance_squared_to**(to:
:ref:\`Vector4\<class_Vector4\>\`) \|const\|
:ref:\`🔗\<class_Vector4_method_distance_squared_to\>\`

Returns the squared distance between this vector and `to`{.docutils
.literal}.

This method runs faster than
:ref:\`distance_to()\<class_Vector4_method_distance_to\>\`, so prefer it
if you need to compare vectors or need the squared distance for some
formula.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **distance_to**(to:
:ref:\`Vector4\<class_Vector4\>\`) \|const\|
:ref:\`🔗\<class_Vector4_method_distance_to\>\`

Returns the distance between this vector and `to`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **dot**(with:
:ref:\`Vector4\<class_Vector4\>\`) \|const\|
:ref:\`🔗\<class_Vector4_method_dot\>\`

Returns the dot product of this vector and `with`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **floor**() \|const\|
:ref:\`🔗\<class_Vector4_method_floor\>\`

Returns a new vector with all components rounded down (towards negative
infinity).

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **inverse**() \|const\|
:ref:\`🔗\<class_Vector4_method_inverse\>\`

Returns the inverse of the vector. This is the same as
`Vector4(1.0 / v.x, 1.0 / v.y, 1.0 / v.z, 1.0 / v.w)`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_equal_approx**(to:
:ref:\`Vector4\<class_Vector4\>\`) \|const\|
:ref:\`🔗\<class_Vector4_method_is_equal_approx\>\`

Returns `true`{.docutils .literal} if this vector and `to`{.docutils
.literal} are approximately equal, by running
:ref:\`@GlobalScope.is_equal_approx()\<class_@GlobalScope_method_is_equal_approx\>\`
on each component.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_finite**() \|const\|
:ref:\`🔗\<class_Vector4_method_is_finite\>\`

Returns `true`{.docutils .literal} if this vector is finite, by calling
:ref:\`@GlobalScope.is_finite()\<class_@GlobalScope_method_is_finite\>\`
on each component.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_normalized**() \|const\|
:ref:\`🔗\<class_Vector4_method_is_normalized\>\`

Returns `true`{.docutils .literal} if the vector is normalized, i.e. its
length is approximately equal to 1.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_zero_approx**() \|const\|
:ref:\`🔗\<class_Vector4_method_is_zero_approx\>\`

Returns `true`{.docutils .literal} if this vector\'s values are
approximately zero, by running
:ref:\`@GlobalScope.is_zero_approx()\<class_@GlobalScope_method_is_zero_approx\>\`
on each component.

This method is faster than using
:ref:\`is_equal_approx()\<class_Vector4_method_is_equal_approx\>\` with
one value as a zero vector.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **length**() \|const\|
:ref:\`🔗\<class_Vector4_method_length\>\`

Returns the length (magnitude) of this vector.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **length_squared**() \|const\|
:ref:\`🔗\<class_Vector4_method_length_squared\>\`

Returns the squared length (squared magnitude) of this vector.

This method runs faster than
:ref:\`length()\<class_Vector4_method_length\>\`, so prefer it if you
need to compare vectors or need the squared distance for some formula.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **lerp**(to:
:ref:\`Vector4\<class_Vector4\>\`, weight:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector4_method_lerp\>\`

Returns the result of the linear interpolation between this vector and
`to`{.docutils .literal} by amount `weight`{.docutils .literal}.
`weight`{.docutils .literal} is on the range of `0.0`{.docutils
.literal} to `1.0`{.docutils .literal}, representing the amount of
interpolation.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **max**(with:
:ref:\`Vector4\<class_Vector4\>\`) \|const\|
:ref:\`🔗\<class_Vector4_method_max\>\`

Returns the component-wise maximum of this and `with`{.docutils
.literal}, equivalent to
`Vector4(maxf(x, with.x), maxf(y, with.y), maxf(z, with.z), maxf(w, with.w))`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_axis_index**() \|const\|
:ref:\`🔗\<class_Vector4_method_max_axis_index\>\`

Returns the axis of the vector\'s highest value. See `AXIS_*`{.docutils
.literal} constants. If all components are equal, this method returns
:ref:\`AXIS_X\<class_Vector4_constant_AXIS_X\>\`.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **maxf**(with:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector4_method_maxf\>\`

Returns the component-wise maximum of this and `with`{.docutils
.literal}, equivalent to
`Vector4(maxf(x, with), maxf(y, with), maxf(z, with), maxf(w, with))`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **min**(with:
:ref:\`Vector4\<class_Vector4\>\`) \|const\|
:ref:\`🔗\<class_Vector4_method_min\>\`

Returns the component-wise minimum of this and `with`{.docutils
.literal}, equivalent to
`Vector4(minf(x, with.x), minf(y, with.y), minf(z, with.z), minf(w, with.w))`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **min_axis_index**() \|const\|
:ref:\`🔗\<class_Vector4_method_min_axis_index\>\`

Returns the axis of the vector\'s lowest value. See `AXIS_*`{.docutils
.literal} constants. If all components are equal, this method returns
:ref:\`AXIS_W\<class_Vector4_constant_AXIS_W\>\`.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **minf**(with:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector4_method_minf\>\`

Returns the component-wise minimum of this and `with`{.docutils
.literal}, equivalent to
`Vector4(minf(x, with), minf(y, with), minf(z, with), minf(w, with))`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **normalized**() \|const\|
:ref:\`🔗\<class_Vector4_method_normalized\>\`

Returns the result of scaling the vector to unit length. Equivalent to
`v / v.length()`{.docutils .literal}. Returns `(0, 0, 0, 0)`{.docutils
.literal} if `v.length() == 0`{.docutils .literal}. See also
:ref:\`is_normalized()\<class_Vector4_method_is_normalized\>\`.

**Note:** This function may return incorrect values if the input vector
length is near zero.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **posmod**(mod:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector4_method_posmod\>\`

Returns a vector composed of the
:ref:\`@GlobalScope.fposmod()\<class_@GlobalScope_method_fposmod\>\` of
this vector\'s components and `mod`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **posmodv**(modv:
:ref:\`Vector4\<class_Vector4\>\`) \|const\|
:ref:\`🔗\<class_Vector4_method_posmodv\>\`

Returns a vector composed of the
:ref:\`@GlobalScope.fposmod()\<class_@GlobalScope_method_fposmod\>\` of
this vector\'s components and `modv`{.docutils .literal}\'s components.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **round**() \|const\|
:ref:\`🔗\<class_Vector4_method_round\>\`

Returns a new vector with all components rounded to the nearest integer,
with halfway cases rounded away from zero.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **sign**() \|const\|
:ref:\`🔗\<class_Vector4_method_sign\>\`

Returns a new vector with each component set to `1.0`{.docutils
.literal} if it\'s positive, [`-1.0`{.docutils .literal}](.pre) if it\'s
negative, and `0.0`{.docutils .literal} if it\'s zero. The result is
identical to calling
:ref:\`@GlobalScope.sign()\<class_@GlobalScope_method_sign\>\` on each
component.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **snapped**(step:
:ref:\`Vector4\<class_Vector4\>\`) \|const\|
:ref:\`🔗\<class_Vector4_method_snapped\>\`

Returns a new vector with each component snapped to the nearest multiple
of the corresponding component in `step`{.docutils .literal}. This can
also be used to round the components to an arbitrary number of decimals.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **snappedf**(step:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector4_method_snappedf\>\`

Returns a new vector with each component snapped to the nearest multiple
of `step`{.docutils .literal}. This can also be used to round the
components to an arbitrary number of decimals.
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`Vector4\<class_Vector4\>\`)
:ref:\`🔗\<class_Vector4_operator_neq_Vector4\>\`

Returns `true`{.docutils .literal} if the vectors are not equal.

**Note:** Due to floating-point precision errors, consider using
:ref:\`is_equal_approx()\<class_Vector4_method_is_equal_approx\>\`
instead, which is more reliable.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **operator \***(right:
:ref:\`Projection\<class_Projection\>\`)
:ref:\`🔗\<class_Vector4_operator_mul_Projection\>\`

Transforms (multiplies) the **Vector4** by the transpose of the given
:ref:\`Projection\<class_Projection\>\` matrix.

For transforming by inverse of a projection
`projection.inverse() * vector`{.docutils .literal} can be used instead.
See :ref:\`Projection.inverse()\<class_Projection_method_inverse\>\`.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **operator \***(right:
:ref:\`Vector4\<class_Vector4\>\`)
:ref:\`🔗\<class_Vector4_operator_mul_Vector4\>\`

Multiplies each component of the **Vector4** by the components of the
given **Vector4**.

``` literal-block

print(Vector4(10, 20, 30, 40) * Vector4(3, 4, 5, 6)) # Prints (30.0, 80.0, 150.0, 240.0)
```

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **operator \***(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Vector4_operator_mul_float\>\`

Multiplies each component of the **Vector4** by the given
:ref:\`float\<class_float\>\`.

``` literal-block

print(Vector4(10, 20, 30, 40) * 2) # Prints (20.0, 40.0, 60.0, 80.0)
```

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **operator \***(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_Vector4_operator_mul_int\>\`

Multiplies each component of the **Vector4** by the given
:ref:\`int\<class_int\>\`.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **operator +**(right:
:ref:\`Vector4\<class_Vector4\>\`)
:ref:\`🔗\<class_Vector4_operator_sum_Vector4\>\`

Adds each component of the **Vector4** by the components of the given
**Vector4**.

``` literal-block

print(Vector4(10, 20, 30, 40) + Vector4(3, 4, 5, 6)) # Prints (13.0, 24.0, 35.0, 46.0)
```

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **operator -**(right:
:ref:\`Vector4\<class_Vector4\>\`)
:ref:\`🔗\<class_Vector4_operator_dif_Vector4\>\`

Subtracts each component of the **Vector4** by the components of the
given **Vector4**.

``` literal-block

print(Vector4(10, 20, 30, 40) - Vector4(3, 4, 5, 6)) # Prints (7.0, 16.0, 25.0, 34.0)
```

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **operator /**(right:
:ref:\`Vector4\<class_Vector4\>\`)
:ref:\`🔗\<class_Vector4_operator_div_Vector4\>\`

Divides each component of the **Vector4** by the components of the given
**Vector4**.

``` literal-block

print(Vector4(10, 20, 30, 40) / Vector4(2, 5, 3, 4)) # Prints (5.0, 4.0, 10.0, 10.0)
```

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **operator /**(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Vector4_operator_div_float\>\`

Divides each component of the **Vector4** by the given
:ref:\`float\<class_float\>\`.

``` literal-block

print(Vector4(10, 20, 30, 40) / 2) # Prints (5.0, 10.0, 15.0, 20.0)
```

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **operator /**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_Vector4_operator_div_int\>\`

Divides each component of the **Vector4** by the given
:ref:\`int\<class_int\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \<**(right:
:ref:\`Vector4\<class_Vector4\>\`)
:ref:\`🔗\<class_Vector4_operator_lt_Vector4\>\`

Compares two **Vector4** vectors by first checking if the X value of the
left vector is less than the X value of the `right`{.docutils .literal}
vector. If the X values are exactly equal, then it repeats this check
with the Y values of the two vectors, Z values of the two vectors, and
then with the W values. This operator is useful for sorting vectors.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \<=**(right:
:ref:\`Vector4\<class_Vector4\>\`)
:ref:\`🔗\<class_Vector4_operator_lte_Vector4\>\`

Compares two **Vector4** vectors by first checking if the X value of the
left vector is less than or equal to the X value of the
`right`{.docutils .literal} vector. If the X values are exactly equal,
then it repeats this check with the Y values of the two vectors, Z
values of the two vectors, and then with the W values. This operator is
useful for sorting vectors.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`Vector4\<class_Vector4\>\`)
:ref:\`🔗\<class_Vector4_operator_eq_Vector4\>\`

Returns `true`{.docutils .literal} if the vectors are exactly equal.

**Note:** Due to floating-point precision errors, consider using
:ref:\`is_equal_approx()\<class_Vector4_method_is_equal_approx\>\`
instead, which is more reliable.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \>**(right:
:ref:\`Vector4\<class_Vector4\>\`)
:ref:\`🔗\<class_Vector4_operator_gt_Vector4\>\`

Compares two **Vector4** vectors by first checking if the X value of the
left vector is greater than the X value of the `right`{.docutils
.literal} vector. If the X values are exactly equal, then it repeats
this check with the Y values of the two vectors, Z values of the two
vectors, and then with the W values. This operator is useful for sorting
vectors.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \>=**(right:
:ref:\`Vector4\<class_Vector4\>\`)
:ref:\`🔗\<class_Vector4_operator_gte_Vector4\>\`

Compares two **Vector4** vectors by first checking if the X value of the
left vector is greater than or equal to the X value of the
`right`{.docutils .literal} vector. If the X values are exactly equal,
then it repeats this check with the Y values of the two vectors, Z
values of the two vectors, and then with the W values. This operator is
useful for sorting vectors.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **operator \[\]**(index:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_Vector4_operator_idx_int\>\`

Access vector components using their `index`{.docutils .literal}.
`v[0]`{.docutils .literal} is equivalent to `v.x`{.docutils .literal},
`v[1]`{.docutils .literal} is equivalent to `v.y`{.docutils .literal},
`v[2]`{.docutils .literal} is equivalent to `v.z`{.docutils .literal},
and `v[3]`{.docutils .literal} is equivalent to `v.w`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **operator unary+**()
:ref:\`🔗\<class_Vector4_operator_unplus\>\`

Returns the same value as if the `+`{.docutils .literal} was not there.
Unary `+`{.docutils .literal} does nothing, but sometimes it can make
your code more readable.

------------------------------------------------------------------------

:ref:\`Vector4\<class_Vector4\>\` **operator unary-**()
:ref:\`🔗\<class_Vector4_operator_unminus\>\`

Returns the negative value of the **Vector4**. This is the same as
writing [`Vector4(-v.x,`{.docutils .literal}](.pre)` `{.docutils
.literal}[`-v.y,`{.docutils .literal}](.pre)` `{.docutils
.literal}[`-v.z,`{.docutils .literal}](.pre)` `{.docutils
.literal}[`-v.w)`{.docutils .literal}](.pre). This operation flips the
direction of the vector while keeping the same magnitude. With floats,
the number zero can be either positive or negative.
:::
::::::::::::::
:::::::::::::::
