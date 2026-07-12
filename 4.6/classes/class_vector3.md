:::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::::::: {#vector3 .section}
[]{#class-vector3}

# Vector3

A 3D vector using floating-point coordinates.

::: {#description .classref-introduction-group .section}
## Description

A 3-element structure that can be used to represent 3D coordinates or
any other triplet of numeric values.

It uses floating-point coordinates. By default, these floating-point
values use 32-bit precision, unlike :ref:\`float\<class_float\>\` which
is always 64-bit. If double precision is needed, compile the engine with
the option `precision=double`{.docutils .literal}.

See :ref:\`Vector3i\<class_Vector3i\>\` for its integer counterpart.

**Note:** In a boolean context, a Vector3 will evaluate to
`false`{.docutils .literal} if it\'s equal to
`Vector3(0, 0, 0)`{.docutils .literal}. Otherwise, a Vector3 will always
evaluate to `true`{.docutils .literal}.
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
- [All 3D
  Demos](https://github.com/godotengine/godot-demo-projects/tree/master/3d){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ---------------------------------------- ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`x\<class_Vector3_property_x\>\`   `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`y\<class_Vector3_property_y\>\`   `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`z\<class_Vector3_property_z\>\`   `0.0`{.docutils .literal}
  ------------------------------- ---------------------------------------- ---------------------------
:::

::: {#constructors .classref-reftable-group .section}
## Constructors

  ----------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`Vector3\<class_Vector3_constructor_Vector3\>\`()
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`Vector3\<class_Vector3_constructor_Vector3\>\`(from: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`Vector3\<class_Vector3_constructor_Vector3\>\`(from: :ref:\`Vector3i\<class_Vector3i\>\`)
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`Vector3\<class_Vector3_constructor_Vector3\>\`(x: :ref:\`float\<class_float\>\`, y: :ref:\`float\<class_float\>\`, z: :ref:\`float\<class_float\>\`)
  ----------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`abs\<class_Vector3_method_abs\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`angle_to\<class_Vector3_method_angle_to\>\`(to: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`bezier_derivative\<class_Vector3_method_bezier_derivative\>\`(control_1: :ref:\`Vector3\<class_Vector3\>\`, control_2: :ref:\`Vector3\<class_Vector3\>\`, end: :ref:\`Vector3\<class_Vector3\>\`, t: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`bezier_interpolate\<class_Vector3_method_bezier_interpolate\>\`(control_1: :ref:\`Vector3\<class_Vector3\>\`, control_2: :ref:\`Vector3\<class_Vector3\>\`, end: :ref:\`Vector3\<class_Vector3\>\`, t: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`bounce\<class_Vector3_method_bounce\>\`(n: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`ceil\<class_Vector3_method_ceil\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`clamp\<class_Vector3_method_clamp\>\`(min: :ref:\`Vector3\<class_Vector3\>\`, max: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`clampf\<class_Vector3_method_clampf\>\`(min: :ref:\`float\<class_float\>\`, max: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`cross\<class_Vector3_method_cross\>\`(with: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`cubic_interpolate\<class_Vector3_method_cubic_interpolate\>\`(b: :ref:\`Vector3\<class_Vector3\>\`, pre_a: :ref:\`Vector3\<class_Vector3\>\`, post_b: :ref:\`Vector3\<class_Vector3\>\`, weight: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`cubic_interpolate_in_time\<class_Vector3_method_cubic_interpolate_in_time\>\`(b: :ref:\`Vector3\<class_Vector3\>\`, pre_a: :ref:\`Vector3\<class_Vector3\>\`, post_b: :ref:\`Vector3\<class_Vector3\>\`, weight: :ref:\`float\<class_float\>\`, b_t: :ref:\`float\<class_float\>\`, pre_a_t: :ref:\`float\<class_float\>\`, post_b_t: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`direction_to\<class_Vector3_method_direction_to\>\`(to: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`distance_squared_to\<class_Vector3_method_distance_squared_to\>\`(to: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`distance_to\<class_Vector3_method_distance_to\>\`(to: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`dot\<class_Vector3_method_dot\>\`(with: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`floor\<class_Vector3_method_floor\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`inverse\<class_Vector3_method_inverse\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_equal_approx\<class_Vector3_method_is_equal_approx\>\`(to: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_finite\<class_Vector3_method_is_finite\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_normalized\<class_Vector3_method_is_normalized\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_zero_approx\<class_Vector3_method_is_zero_approx\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`length\<class_Vector3_method_length\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`length_squared\<class_Vector3_method_length_squared\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`lerp\<class_Vector3_method_lerp\>\`(to: :ref:\`Vector3\<class_Vector3\>\`, weight: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`limit_length\<class_Vector3_method_limit_length\>\`(length: :ref:\`float\<class_float\>\` = 1.0) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`max\<class_Vector3_method_max\>\`(with: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`max_axis_index\<class_Vector3_method_max_axis_index\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`maxf\<class_Vector3_method_maxf\>\`(with: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`min\<class_Vector3_method_min\>\`(with: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`min_axis_index\<class_Vector3_method_min_axis_index\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`minf\<class_Vector3_method_minf\>\`(with: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`move_toward\<class_Vector3_method_move_toward\>\`(to: :ref:\`Vector3\<class_Vector3\>\`, delta: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`normalized\<class_Vector3_method_normalized\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`octahedron_decode\<class_Vector3_method_octahedron_decode\>\`(uv: :ref:\`Vector2\<class_Vector2\>\`) \|static\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`octahedron_encode\<class_Vector3_method_octahedron_encode\>\`() \|const\|
  :ref:\`Basis\<class_Basis\>\`       :ref:\`outer\<class_Vector3_method_outer\>\`(with: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`posmod\<class_Vector3_method_posmod\>\`(mod: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`posmodv\<class_Vector3_method_posmodv\>\`(modv: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`project\<class_Vector3_method_project\>\`(b: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`reflect\<class_Vector3_method_reflect\>\`(n: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`rotated\<class_Vector3_method_rotated\>\`(axis: :ref:\`Vector3\<class_Vector3\>\`, angle: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`round\<class_Vector3_method_round\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`sign\<class_Vector3_method_sign\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`signed_angle_to\<class_Vector3_method_signed_angle_to\>\`(to: :ref:\`Vector3\<class_Vector3\>\`, axis: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`slerp\<class_Vector3_method_slerp\>\`(to: :ref:\`Vector3\<class_Vector3\>\`, weight: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`slide\<class_Vector3_method_slide\>\`(n: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`snapped\<class_Vector3_method_snapped\>\`(step: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`snappedf\<class_Vector3_method_snappedf\>\`(step: :ref:\`float\<class_float\>\`) \|const\|
  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  ----------------------------------- ------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`         :ref:\`operator !=\<class_Vector3_operator_neq_Vector3\>\`(right: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`operator \*\<class_Vector3_operator_mul_Basis\>\`(right: :ref:\`Basis\<class_Basis\>\`)
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`operator \*\<class_Vector3_operator_mul_Quaternion\>\`(right: :ref:\`Quaternion\<class_Quaternion\>\`)
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`operator \*\<class_Vector3_operator_mul_Transform3D\>\`(right: :ref:\`Transform3D\<class_Transform3D\>\`)
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`operator \*\<class_Vector3_operator_mul_Vector3\>\`(right: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`operator \*\<class_Vector3_operator_mul_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`operator \*\<class_Vector3_operator_mul_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`operator +\<class_Vector3_operator_sum_Vector3\>\`(right: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`operator -\<class_Vector3_operator_dif_Vector3\>\`(right: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`operator /\<class_Vector3_operator_div_Vector3\>\`(right: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`operator /\<class_Vector3_operator_div_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`operator /\<class_Vector3_operator_div_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`         :ref:\`operator \\\<\<class_Vector3_operator_lt_Vector3\>\`(right: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`bool\<class_bool\>\`         :ref:\`operator \\\<=\<class_Vector3_operator_lte_Vector3\>\`(right: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`bool\<class_bool\>\`         :ref:\`operator ==\<class_Vector3_operator_eq_Vector3\>\`(right: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`bool\<class_bool\>\`         :ref:\`operator \>\<class_Vector3_operator_gt_Vector3\>\`(right: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`bool\<class_bool\>\`         :ref:\`operator \>=\<class_Vector3_operator_gte_Vector3\>\`(right: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`float\<class_float\>\`       :ref:\`operator \[\]\<class_Vector3_operator_idx_int\>\`(index: :ref:\`int\<class_int\>\`)
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`operator unary+\<class_Vector3_operator_unplus\>\`()
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`operator unary-\<class_Vector3_operator_unminus\>\`()
  ----------------------------------- ------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Axis**: :ref:\`🔗\<enum_Vector3_Axis\>\`

:ref:\`Axis\<enum_Vector3_Axis\>\` **AXIS_X** = `0`{.docutils .literal}

Enumerated value for the X axis. Returned by
:ref:\`max_axis_index()\<class_Vector3_method_max_axis_index\>\` and
:ref:\`min_axis_index()\<class_Vector3_method_min_axis_index\>\`.

:ref:\`Axis\<enum_Vector3_Axis\>\` **AXIS_Y** = `1`{.docutils .literal}

Enumerated value for the Y axis. Returned by
:ref:\`max_axis_index()\<class_Vector3_method_max_axis_index\>\` and
:ref:\`min_axis_index()\<class_Vector3_method_min_axis_index\>\`.

:ref:\`Axis\<enum_Vector3_Axis\>\` **AXIS_Z** = `2`{.docutils .literal}

Enumerated value for the Z axis. Returned by
:ref:\`max_axis_index()\<class_Vector3_method_max_axis_index\>\` and
:ref:\`min_axis_index()\<class_Vector3_method_min_axis_index\>\`.
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**ZERO** = `Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Vector3_constant_ZERO\>\`

Zero vector, a vector with all components set to `0`{.docutils
.literal}.

**ONE** = `Vector3(1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Vector3_constant_ONE\>\`

One vector, a vector with all components set to `1`{.docutils .literal}.

**INF** = `Vector3(inf, inf, inf)`{.docutils .literal}
:ref:\`🔗\<class_Vector3_constant_INF\>\`

Infinity vector, a vector with all components set to
:ref:\`@GDScript.INF\<class_@GDScript_constant_INF\>\`.

**LEFT** = [`Vector3(-1,`{.docutils .literal}](.pre)` 0, 0)`{.docutils
.literal} :ref:\`🔗\<class_Vector3_constant_LEFT\>\`

Left unit vector. Represents the local direction of left, and the global
direction of west.

**RIGHT** = `Vector3(1, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Vector3_constant_RIGHT\>\`

Right unit vector. Represents the local direction of right, and the
global direction of east.

**UP** = `Vector3(0, 1, 0)`{.docutils .literal}
:ref:\`🔗\<class_Vector3_constant_UP\>\`

Up unit vector.

**DOWN** = `Vector3(0, `{.docutils .literal}[`-1,`{.docutils
.literal}](.pre)` 0)`{.docutils .literal}
:ref:\`🔗\<class_Vector3_constant_DOWN\>\`

Down unit vector.

**FORWARD** = `Vector3(0, 0, `{.docutils .literal}[`-1)`{.docutils
.literal}](.pre) :ref:\`🔗\<class_Vector3_constant_FORWARD\>\`

Forward unit vector. Represents the local direction of forward, and the
global direction of north. Keep in mind that the forward direction for
lights, cameras, etc is different from 3D assets like characters, which
face towards the camera by convention. Use
:ref:\`MODEL_FRONT\<class_Vector3_constant_MODEL_FRONT\>\` and similar
constants when working in 3D asset space.

**BACK** = `Vector3(0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_Vector3_constant_BACK\>\`

Back unit vector. Represents the local direction of back, and the global
direction of south.

**MODEL_LEFT** = `Vector3(1, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Vector3_constant_MODEL_LEFT\>\`

Unit vector pointing towards the left side of imported 3D assets.

**MODEL_RIGHT** = [`Vector3(-1,`{.docutils
.literal}](.pre)` 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Vector3_constant_MODEL_RIGHT\>\`

Unit vector pointing towards the right side of imported 3D assets.

**MODEL_TOP** = `Vector3(0, 1, 0)`{.docutils .literal}
:ref:\`🔗\<class_Vector3_constant_MODEL_TOP\>\`

Unit vector pointing towards the top side (up) of imported 3D assets.

**MODEL_BOTTOM** = `Vector3(0, `{.docutils .literal}[`-1,`{.docutils
.literal}](.pre)` 0)`{.docutils .literal}
:ref:\`🔗\<class_Vector3_constant_MODEL_BOTTOM\>\`

Unit vector pointing towards the bottom side (down) of imported 3D
assets.

**MODEL_FRONT** = `Vector3(0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_Vector3_constant_MODEL_FRONT\>\`

Unit vector pointing towards the front side (facing forward) of imported
3D assets.

**MODEL_REAR** = `Vector3(0, 0, `{.docutils .literal}[`-1)`{.docutils
.literal}](.pre) :ref:\`🔗\<class_Vector3_constant_MODEL_REAR\>\`

Unit vector pointing towards the rear side (back) of imported 3D assets.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **x** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_Vector3_property_x\>\`

The vector\'s X component. Also accessible by using the index position
`[0]`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **y** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_Vector3_property_y\>\`

The vector\'s Y component. Also accessible by using the index position
`[1]`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **z** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_Vector3_property_z\>\`

The vector\'s Z component. Also accessible by using the index position
`[2]`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`Vector3\<class_Vector3\>\` **Vector3**()
:ref:\`🔗\<class_Vector3_constructor_Vector3\>\`

Constructs a default-initialized **Vector3** with all components set to
`0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **Vector3**(from:
:ref:\`Vector3\<class_Vector3\>\`)

Constructs a **Vector3** as a copy of the given **Vector3**.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **Vector3**(from:
:ref:\`Vector3i\<class_Vector3i\>\`)

Constructs a new **Vector3** from :ref:\`Vector3i\<class_Vector3i\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **Vector3**(x:
:ref:\`float\<class_float\>\`, y: :ref:\`float\<class_float\>\`, z:
:ref:\`float\<class_float\>\`)

Returns a **Vector3** with the given components.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Vector3\<class_Vector3\>\` **abs**() \|const\|
:ref:\`🔗\<class_Vector3_method_abs\>\`

Returns a new vector with all components in absolute values (i.e.
positive).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angle_to**(to:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_angle_to\>\`

Returns the unsigned minimum angle to the given vector, in radians.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **bezier_derivative**(control_1:
:ref:\`Vector3\<class_Vector3\>\`, control_2:
:ref:\`Vector3\<class_Vector3\>\`, end:
:ref:\`Vector3\<class_Vector3\>\`, t: :ref:\`float\<class_float\>\`)
\|const\| :ref:\`🔗\<class_Vector3_method_bezier_derivative\>\`

Returns the derivative at the given `t`{.docutils .literal} on the
[Bézier
curve](https://en.wikipedia.org/wiki/B%C3%A9zier_curve){.reference
.external} defined by this vector and the given `control_1`{.docutils
.literal}, `control_2`{.docutils .literal}, and `end`{.docutils
.literal} points.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **bezier_interpolate**(control_1:
:ref:\`Vector3\<class_Vector3\>\`, control_2:
:ref:\`Vector3\<class_Vector3\>\`, end:
:ref:\`Vector3\<class_Vector3\>\`, t: :ref:\`float\<class_float\>\`)
\|const\| :ref:\`🔗\<class_Vector3_method_bezier_interpolate\>\`

Returns the point at the given `t`{.docutils .literal} on the [Bézier
curve](https://en.wikipedia.org/wiki/B%C3%A9zier_curve){.reference
.external} defined by this vector and the given `control_1`{.docutils
.literal}, `control_2`{.docutils .literal}, and `end`{.docutils
.literal} points.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **bounce**(n:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_bounce\>\`

Returns the vector \"bounced off\" from a plane defined by the given
normal `n`{.docutils .literal}.

**Note:** :ref:\`bounce()\<class_Vector3_method_bounce\>\` performs the
operation that most engines and frameworks call `reflect()`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **ceil**() \|const\|
:ref:\`🔗\<class_Vector3_method_ceil\>\`

Returns a new vector with all components rounded up (towards positive
infinity).

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **clamp**(min:
:ref:\`Vector3\<class_Vector3\>\`, max:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_clamp\>\`

Returns a new vector with all components clamped between the components
of `min`{.docutils .literal} and `max`{.docutils .literal}, by running
:ref:\`@GlobalScope.clamp()\<class_@GlobalScope_method_clamp\>\` on
each component.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **clampf**(min:
:ref:\`float\<class_float\>\`, max: :ref:\`float\<class_float\>\`)
\|const\| :ref:\`🔗\<class_Vector3_method_clampf\>\`

Returns a new vector with all components clamped between `min`{.docutils
.literal} and `max`{.docutils .literal}, by running
:ref:\`@GlobalScope.clamp()\<class_@GlobalScope_method_clamp\>\` on
each component.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **cross**(with:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_cross\>\`

Returns the cross product of this vector and `with`{.docutils .literal}.

This returns a vector perpendicular to both this and `with`{.docutils
.literal}, which would be the normal vector of the plane defined by the
two vectors. As there are two such vectors, in opposite directions, this
method returns the vector defined by a right-handed coordinate system.
If the two vectors are parallel this returns an empty vector, making it
useful for testing if two vectors are parallel.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **cubic_interpolate**(b:
:ref:\`Vector3\<class_Vector3\>\`, pre_a:
:ref:\`Vector3\<class_Vector3\>\`, post_b:
:ref:\`Vector3\<class_Vector3\>\`, weight:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_cubic_interpolate\>\`

Performs a cubic interpolation between this vector and `b`{.docutils
.literal} using `pre_a`{.docutils .literal} and `post_b`{.docutils
.literal} as handles, and returns the result at position
`weight`{.docutils .literal}. `weight`{.docutils .literal} is on the
range of 0.0 to 1.0, representing the amount of interpolation.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **cubic_interpolate_in_time**(b:
:ref:\`Vector3\<class_Vector3\>\`, pre_a:
:ref:\`Vector3\<class_Vector3\>\`, post_b:
:ref:\`Vector3\<class_Vector3\>\`, weight:
:ref:\`float\<class_float\>\`, b_t: :ref:\`float\<class_float\>\`,
pre_a_t: :ref:\`float\<class_float\>\`, post_b_t:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_cubic_interpolate_in_time\>\`

Performs a cubic interpolation between this vector and `b`{.docutils
.literal} using `pre_a`{.docutils .literal} and `post_b`{.docutils
.literal} as handles, and returns the result at position
`weight`{.docutils .literal}. `weight`{.docutils .literal} is on the
range of 0.0 to 1.0, representing the amount of interpolation.

It can perform smoother interpolation than
:ref:\`cubic_interpolate()\<class_Vector3_method_cubic_interpolate\>\`
by the time values.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **direction_to**(to:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_direction_to\>\`

Returns the normalized vector pointing from this vector to
`to`{.docutils .literal}. This is equivalent to using `(b - `{.docutils
.literal}[`a).normalized()`{.docutils .literal}](.pre).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **distance_squared_to**(to:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_distance_squared_to\>\`

Returns the squared distance between this vector and `to`{.docutils
.literal}.

This method runs faster than
:ref:\`distance_to()\<class_Vector3_method_distance_to\>\`, so prefer it
if you need to compare vectors or need the squared distance for some
formula.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **distance_to**(to:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_distance_to\>\`

Returns the distance between this vector and `to`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **dot**(with:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_dot\>\`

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

:ref:\`Vector3\<class_Vector3\>\` **floor**() \|const\|
:ref:\`🔗\<class_Vector3_method_floor\>\`

Returns a new vector with all components rounded down (towards negative
infinity).

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **inverse**() \|const\|
:ref:\`🔗\<class_Vector3_method_inverse\>\`

Returns the inverse of the vector. This is the same as
`Vector3(1.0 / v.x, 1.0 / v.y, 1.0 / v.z)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_equal_approx**(to:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_is_equal_approx\>\`

Returns `true`{.docutils .literal} if this vector and `to`{.docutils
.literal} are approximately equal, by running
:ref:\`@GlobalScope.is_equal_approx()\<class_@GlobalScope_method_is_equal_approx\>\`
on each component.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_finite**() \|const\|
:ref:\`🔗\<class_Vector3_method_is_finite\>\`

Returns `true`{.docutils .literal} if this vector is finite, by calling
:ref:\`@GlobalScope.is_finite()\<class_@GlobalScope_method_is_finite\>\`
on each component.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_normalized**() \|const\|
:ref:\`🔗\<class_Vector3_method_is_normalized\>\`

Returns `true`{.docutils .literal} if the vector is normalized, i.e. its
length is approximately equal to 1.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_zero_approx**() \|const\|
:ref:\`🔗\<class_Vector3_method_is_zero_approx\>\`

Returns `true`{.docutils .literal} if this vector\'s values are
approximately zero, by running
:ref:\`@GlobalScope.is_zero_approx()\<class_@GlobalScope_method_is_zero_approx\>\`
on each component.

This method is faster than using
:ref:\`is_equal_approx()\<class_Vector3_method_is_equal_approx\>\` with
one value as a zero vector.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **length**() \|const\|
:ref:\`🔗\<class_Vector3_method_length\>\`

Returns the length (magnitude) of this vector.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **length_squared**() \|const\|
:ref:\`🔗\<class_Vector3_method_length_squared\>\`

Returns the squared length (squared magnitude) of this vector.

This method runs faster than
:ref:\`length()\<class_Vector3_method_length\>\`, so prefer it if you
need to compare vectors or need the squared distance for some formula.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **lerp**(to:
:ref:\`Vector3\<class_Vector3\>\`, weight:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_lerp\>\`

Returns the result of the linear interpolation between this vector and
`to`{.docutils .literal} by amount `weight`{.docutils .literal}.
`weight`{.docutils .literal} is on the range of `0.0`{.docutils
.literal} to `1.0`{.docutils .literal}, representing the amount of
interpolation.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **limit_length**(length:
:ref:\`float\<class_float\>\` = 1.0) \|const\|
:ref:\`🔗\<class_Vector3_method_limit_length\>\`

Returns the vector with a maximum length by limiting its length to
`length`{.docutils .literal}. If the vector is non-finite, the result is
undefined.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **max**(with:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_max\>\`

Returns the component-wise maximum of this and `with`{.docutils
.literal}, equivalent to
`Vector3(maxf(x, with.x), maxf(y, with.y), maxf(z, with.z))`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_axis_index**() \|const\|
:ref:\`🔗\<class_Vector3_method_max_axis_index\>\`

Returns the axis of the vector\'s highest value. See `AXIS_*`{.docutils
.literal} constants. If all components are equal, this method returns
:ref:\`AXIS_X\<class_Vector3_constant_AXIS_X\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **maxf**(with:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_maxf\>\`

Returns the component-wise maximum of this and `with`{.docutils
.literal}, equivalent to
`Vector3(maxf(x, with), maxf(y, with), maxf(z, with))`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **min**(with:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_min\>\`

Returns the component-wise minimum of this and `with`{.docutils
.literal}, equivalent to
`Vector3(minf(x, with.x), minf(y, with.y), minf(z, with.z))`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **min_axis_index**() \|const\|
:ref:\`🔗\<class_Vector3_method_min_axis_index\>\`

Returns the axis of the vector\'s lowest value. See `AXIS_*`{.docutils
.literal} constants. If all components are equal, this method returns
:ref:\`AXIS_Z\<class_Vector3_constant_AXIS_Z\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **minf**(with:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_minf\>\`

Returns the component-wise minimum of this and `with`{.docutils
.literal}, equivalent to
`Vector3(minf(x, with), minf(y, with), minf(z, with))`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **move_toward**(to:
:ref:\`Vector3\<class_Vector3\>\`, delta: :ref:\`float\<class_float\>\`)
\|const\| :ref:\`🔗\<class_Vector3_method_move_toward\>\`

Returns a new vector moved toward `to`{.docutils .literal} by the fixed
`delta`{.docutils .literal} amount. Will not go past the final value.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **normalized**() \|const\|
:ref:\`🔗\<class_Vector3_method_normalized\>\`

Returns the result of scaling the vector to unit length. Equivalent to
`v / v.length()`{.docutils .literal}. Returns `(0, 0, 0)`{.docutils
.literal} if `v.length() == 0`{.docutils .literal}. See also
:ref:\`is_normalized()\<class_Vector3_method_is_normalized\>\`.

**Note:** This function may return incorrect values if the input vector
length is near zero.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **octahedron_decode**(uv:
:ref:\`Vector2\<class_Vector2\>\`) \|static\|
:ref:\`🔗\<class_Vector3_method_octahedron_decode\>\`

Returns the **Vector3** from an octahedral-compressed form created using
:ref:\`octahedron_encode()\<class_Vector3_method_octahedron_encode\>\`
(stored as a :ref:\`Vector2\<class_Vector2\>\`).

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **octahedron_encode**() \|const\|
:ref:\`🔗\<class_Vector3_method_octahedron_encode\>\`

Returns the octahedral-encoded (oct32) form of this **Vector3** as a
:ref:\`Vector2\<class_Vector2\>\`. Since a
:ref:\`Vector2\<class_Vector2\>\` occupies 1/3 less memory compared to
**Vector3**, this form of compression can be used to pass greater
amounts of :ref:\`normalized()\<class_Vector3_method_normalized\>\`
**Vector3**s without increasing storage or memory requirements. See also
:ref:\`octahedron_decode()\<class_Vector3_method_octahedron_decode\>\`.

**Note:**
:ref:\`octahedron_encode()\<class_Vector3_method_octahedron_encode\>\`
can only be used for
:ref:\`normalized()\<class_Vector3_method_normalized\>\` vectors.
:ref:\`octahedron_encode()\<class_Vector3_method_octahedron_encode\>\`
does *not* check whether this **Vector3** is normalized, and will return
a value that does not decompress to the original value if the
**Vector3** is not normalized.

**Note:** Octahedral compression is *lossy*, although visual differences
are rarely perceptible in real world scenarios.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **outer**(with:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_outer\>\`

Returns the outer product with `with`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **posmod**(mod:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_posmod\>\`

Returns a vector composed of the
:ref:\`@GlobalScope.fposmod()\<class_@GlobalScope_method_fposmod\>\` of
this vector\'s components and `mod`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **posmodv**(modv:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_posmodv\>\`

Returns a vector composed of the
:ref:\`@GlobalScope.fposmod()\<class_@GlobalScope_method_fposmod\>\` of
this vector\'s components and `modv`{.docutils .literal}\'s components.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **project**(b:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_project\>\`

Returns a new vector resulting from projecting this vector onto the
given vector `b`{.docutils .literal}. The resulting new vector is
parallel to `b`{.docutils .literal}. See also
:ref:\`slide()\<class_Vector3_method_slide\>\`.

**Note:** If the vector `b`{.docutils .literal} is a zero vector, the
components of the resulting new vector will be
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **reflect**(n:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_reflect\>\`

Returns the result of reflecting the vector through a plane defined by
the given normal vector `n`{.docutils .literal}.

**Note:** :ref:\`reflect()\<class_Vector3_method_reflect\>\` differs
from what other engines and frameworks call `reflect()`{.docutils
.literal}. In other engines, `reflect()`{.docutils .literal} returns the
result of the vector reflected by the given plane. The reflection thus
passes through the given normal. While in Godot the reflection passes
through the plane and can be thought of as bouncing off the normal. See
also :ref:\`bounce()\<class_Vector3_method_bounce\>\` which does what
most engines call `reflect()`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **rotated**(axis:
:ref:\`Vector3\<class_Vector3\>\`, angle: :ref:\`float\<class_float\>\`)
\|const\| :ref:\`🔗\<class_Vector3_method_rotated\>\`

Returns the result of rotating this vector around a given axis by
`angle`{.docutils .literal} (in radians). The axis must be a normalized
vector. See also
:ref:\`@GlobalScope.deg_to_rad()\<class_@GlobalScope_method_deg_to_rad\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **round**() \|const\|
:ref:\`🔗\<class_Vector3_method_round\>\`

Returns a new vector with all components rounded to the nearest integer,
with halfway cases rounded away from zero.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **sign**() \|const\|
:ref:\`🔗\<class_Vector3_method_sign\>\`

Returns a new vector with each component set to `1.0`{.docutils
.literal} if it\'s positive, [`-1.0`{.docutils .literal}](.pre) if it\'s
negative, and `0.0`{.docutils .literal} if it\'s zero. The result is
identical to calling
:ref:\`@GlobalScope.sign()\<class_@GlobalScope_method_sign\>\` on each
component.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **signed_angle_to**(to:
:ref:\`Vector3\<class_Vector3\>\`, axis:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_signed_angle_to\>\`

Returns the signed angle to the given vector, in radians. The sign of
the angle is positive in a counter-clockwise direction and negative in a
clockwise direction when viewed from the side specified by the
`axis`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **slerp**(to:
:ref:\`Vector3\<class_Vector3\>\`, weight:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_slerp\>\`

Returns the result of spherical linear interpolation between this vector
and `to`{.docutils .literal}, by amount `weight`{.docutils .literal}.
`weight`{.docutils .literal} is on the range of 0.0 to 1.0, representing
the amount of interpolation.

This method also handles interpolating the lengths if the input vectors
have different lengths. For the special case of one or both input
vectors having zero length, this method behaves like
:ref:\`lerp()\<class_Vector3_method_lerp\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **slide**(n:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_slide\>\`

Returns a new vector resulting from sliding this vector along a plane
with normal `n`{.docutils .literal}. The resulting new vector is
perpendicular to `n`{.docutils .literal}, and is equivalent to this
vector minus its projection on `n`{.docutils .literal}. See also
:ref:\`project()\<class_Vector3_method_project\>\`.

**Note:** The vector `n`{.docutils .literal} must be normalized. See
also :ref:\`normalized()\<class_Vector3_method_normalized\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **snapped**(step:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_snapped\>\`

Returns a new vector with each component snapped to the nearest multiple
of the corresponding component in `step`{.docutils .literal}. This can
also be used to round the components to an arbitrary number of decimals.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **snappedf**(step:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Vector3_method_snappedf\>\`

Returns a new vector with each component snapped to the nearest multiple
of `step`{.docutils .literal}. This can also be used to round the
components to an arbitrary number of decimals.
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Vector3_operator_neq_Vector3\>\`

Returns `true`{.docutils .literal} if the vectors are not equal.

**Note:** Due to floating-point precision errors, consider using
:ref:\`is_equal_approx()\<class_Vector3_method_is_equal_approx\>\`
instead, which is more reliable.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **operator \***(right:
:ref:\`Basis\<class_Basis\>\`)
:ref:\`🔗\<class_Vector3_operator_mul_Basis\>\`

Inversely transforms (multiplies) the **Vector3** by the given
:ref:\`Basis\<class_Basis\>\` matrix, under the assumption that the
basis is orthonormal (i.e. rotation/reflection is fine, scaling/skew is
not).

`vector * basis`{.docutils .literal} is equivalent to
`basis.transposed() * vector`{.docutils .literal}. See
:ref:\`Basis.transposed()\<class_Basis_method_transposed\>\`.

For transforming by inverse of a non-orthonormal basis (e.g. with
scaling) `basis.inverse() * vector`{.docutils .literal} can be used
instead. See :ref:\`Basis.inverse()\<class_Basis_method_inverse\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **operator \***(right:
:ref:\`Quaternion\<class_Quaternion\>\`)
:ref:\`🔗\<class_Vector3_operator_mul_Quaternion\>\`

Inversely transforms (multiplies) the **Vector3** by the given
:ref:\`Quaternion\<class_Quaternion\>\`.

`vector * quaternion`{.docutils .literal} is equivalent to
`quaternion.inverse() * vector`{.docutils .literal}. See
:ref:\`Quaternion.inverse()\<class_Quaternion_method_inverse\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **operator \***(right:
:ref:\`Transform3D\<class_Transform3D\>\`)
:ref:\`🔗\<class_Vector3_operator_mul_Transform3D\>\`

Inversely transforms (multiplies) the **Vector3** by the given
:ref:\`Transform3D\<class_Transform3D\>\` transformation matrix, under
the assumption that the transformation basis is orthonormal (i.e.
rotation/reflection is fine, scaling/skew is not).

`vector * transform`{.docutils .literal} is equivalent to
`transform.inverse() * vector`{.docutils .literal}. See
:ref:\`Transform3D.inverse()\<class_Transform3D_method_inverse\>\`.

For transforming by inverse of an affine transformation (e.g. with
scaling) `transform.affine_inverse() * vector`{.docutils .literal} can
be used instead. See
:ref:\`Transform3D.affine_inverse()\<class_Transform3D_method_affine_inverse\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **operator \***(right:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Vector3_operator_mul_Vector3\>\`

Multiplies each component of the **Vector3** by the components of the
given **Vector3**.

``` literal-block

print(Vector3(10, 20, 30) * Vector3(3, 4, 5)) # Prints (30.0, 80.0, 150.0)
```

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **operator \***(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Vector3_operator_mul_float\>\`

Multiplies each component of the **Vector3** by the given
:ref:\`float\<class_float\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **operator \***(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_Vector3_operator_mul_int\>\`

Multiplies each component of the **Vector3** by the given
:ref:\`int\<class_int\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **operator +**(right:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Vector3_operator_sum_Vector3\>\`

Adds each component of the **Vector3** by the components of the given
**Vector3**.

``` literal-block

print(Vector3(10, 20, 30) + Vector3(3, 4, 5)) # Prints (13.0, 24.0, 35.0)
```

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **operator -**(right:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Vector3_operator_dif_Vector3\>\`

Subtracts each component of the **Vector3** by the components of the
given **Vector3**.

``` literal-block

print(Vector3(10, 20, 30) - Vector3(3, 4, 5)) # Prints (7.0, 16.0, 25.0)
```

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **operator /**(right:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Vector3_operator_div_Vector3\>\`

Divides each component of the **Vector3** by the components of the given
**Vector3**.

``` literal-block

print(Vector3(10, 20, 30) / Vector3(2, 5, 3)) # Prints (5.0, 4.0, 10.0)
```

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **operator /**(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Vector3_operator_div_float\>\`

Divides each component of the **Vector3** by the given
:ref:\`float\<class_float\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **operator /**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_Vector3_operator_div_int\>\`

Divides each component of the **Vector3** by the given
:ref:\`int\<class_int\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \<**(right:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Vector3_operator_lt_Vector3\>\`

Compares two **Vector3** vectors by first checking if the X value of the
left vector is less than the X value of the `right`{.docutils .literal}
vector. If the X values are exactly equal, then it repeats this check
with the Y values of the two vectors, and then with the Z values. This
operator is useful for sorting vectors.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \<=**(right:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Vector3_operator_lte_Vector3\>\`

Compares two **Vector3** vectors by first checking if the X value of the
left vector is less than or equal to the X value of the
`right`{.docutils .literal} vector. If the X values are exactly equal,
then it repeats this check with the Y values of the two vectors, and
then with the Z values. This operator is useful for sorting vectors.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Vector3_operator_eq_Vector3\>\`

Returns `true`{.docutils .literal} if the vectors are exactly equal.

**Note:** Due to floating-point precision errors, consider using
:ref:\`is_equal_approx()\<class_Vector3_method_is_equal_approx\>\`
instead, which is more reliable.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \>**(right:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Vector3_operator_gt_Vector3\>\`

Compares two **Vector3** vectors by first checking if the X value of the
left vector is greater than the X value of the `right`{.docutils
.literal} vector. If the X values are exactly equal, then it repeats
this check with the Y values of the two vectors, and then with the Z
values. This operator is useful for sorting vectors.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator \>=**(right:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Vector3_operator_gte_Vector3\>\`

Compares two **Vector3** vectors by first checking if the X value of the
left vector is greater than or equal to the X value of the
`right`{.docutils .literal} vector. If the X values are exactly equal,
then it repeats this check with the Y values of the two vectors, and
then with the Z values. This operator is useful for sorting vectors.

**Note:** Vectors with
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` elements don\'t
behave the same as other vectors. Therefore, the results from this
operator may not be accurate if NaNs are included.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **operator \[\]**(index:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_Vector3_operator_idx_int\>\`

Access vector components using their `index`{.docutils .literal}.
`v[0]`{.docutils .literal} is equivalent to `v.x`{.docutils .literal},
`v[1]`{.docutils .literal} is equivalent to `v.y`{.docutils .literal},
and `v[2]`{.docutils .literal} is equivalent to `v.z`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **operator unary+**()
:ref:\`🔗\<class_Vector3_operator_unplus\>\`

Returns the same value as if the `+`{.docutils .literal} was not there.
Unary `+`{.docutils .literal} does nothing, but sometimes it can make
your code more readable.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **operator unary-**()
:ref:\`🔗\<class_Vector3_operator_unminus\>\`

Returns the negative value of the **Vector3**. This is the same as
writing [`Vector3(-v.x,`{.docutils .literal}](.pre)` `{.docutils
.literal}[`-v.y,`{.docutils .literal}](.pre)` `{.docutils
.literal}[`-v.z)`{.docutils .literal}](.pre). This operation flips the
direction of the vector while keeping the same magnitude. With floats,
the number zero can be either positive or negative.
:::
:::::::::::::::
::::::::::::::::
