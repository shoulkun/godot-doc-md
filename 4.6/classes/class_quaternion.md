:::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::::::: {#quaternion .section}
[]{#class-quaternion}

# Quaternion

A unit quaternion used for representing 3D rotations.

:::: {#description .classref-introduction-group .section}
## Description

The **Quaternion** built-in :ref:\`Variant\<class_Variant\>\` type is a
4D data structure that represents rotation in the form of a [Hamilton
convention
quaternion](https://en.wikipedia.org/wiki/Quaternions_and_spatial_rotation){.reference
.external}. Compared to the :ref:\`Basis\<class_Basis\>\` type which can
store both rotation and scale, quaternions can *only* store rotation.

A **Quaternion** is composed by 4 floating-point components:
:ref:\`w\<class_Quaternion_property_w\>\`,
:ref:\`x\<class_Quaternion_property_x\>\`,
:ref:\`y\<class_Quaternion_property_y\>\`, and
:ref:\`z\<class_Quaternion_property_z\>\`. These components are very
compact in memory, and because of this some operations are more
efficient and less likely to cause floating-point errors. Methods such
as :ref:\`get_angle()\<class_Quaternion_method_get_angle\>\`,
:ref:\`get_axis()\<class_Quaternion_method_get_axis\>\`, and
:ref:\`slerp()\<class_Quaternion_method_slerp\>\` are faster than their
:ref:\`Basis\<class_Basis\>\` counterparts.

For a great introduction to quaternions, see [this video by
3Blue1Brown](https://www.youtube.com/watch?v=d4EgbgTm0Bg){.reference
.external}. You do not need to know the math behind quaternions, as
Godot provides several helper methods that handle it for you. These
include :ref:\`slerp()\<class_Quaternion_method_slerp\>\` and
:ref:\`spherical_cubic_interpolate()\<class_Quaternion_method_spherical_cubic_interpolate\>\`,
as well as the `*`{.docutils .literal} operator.

**Note:** Quaternions must be normalized before being used for rotation
(see :ref:\`normalized()\<class_Quaternion_method_normalized\>\`).

**Note:** Similarly to :ref:\`Vector2\<class_Vector2\>\` and
:ref:\`Vector3\<class_Vector3\>\`, the components of a quaternion use
32-bit precision by default, unlike :ref:\`float\<class_float\>\` which
is always 64-bit. If double precision is needed, compile the engine with
the option `precision=double`{.docutils .literal}.

::: {.admonition .note}
Note

There are notable differences when using this API with C#. See
:ref:\`doc_c_sharp_differences\` for more information.
:::
::::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [3Blue1Brown\'s video on
  Quaternions](https://www.youtube.com/watch?v=d4EgbgTm0Bg){.reference
  .external}
- [Online Quaternion
  Visualization](https://quaternions.online/){.reference .external}
- [Using 3D
  transforms](../tutorials/3d/using_transforms.html#interpolating-with-quaternions){.reference
  .external}
- [Third Person Shooter (TPS)
  Demo](https://godotengine.org/asset-library/asset/2710){.reference
  .external}
- [Advanced Quaternion
  Visualization](https://iwatake2222.github.io/rotation_master/rotation_master.html){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------- ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`w\<class_Quaternion_property_w\>\`   `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`x\<class_Quaternion_property_x\>\`   `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`y\<class_Quaternion_property_y\>\`   `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`z\<class_Quaternion_property_z\>\`   `0.0`{.docutils .literal}
  ------------------------------- ------------------------------------------- ---------------------------
:::

::: {#constructors .classref-reftable-group .section}
## Constructors

  ----------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`Quaternion\<class_Quaternion_constructor_Quaternion\>\`()
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`Quaternion\<class_Quaternion_constructor_Quaternion\>\`(from: :ref:\`Quaternion\<class_Quaternion\>\`)
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`Quaternion\<class_Quaternion_constructor_Quaternion\>\`(arc_from: :ref:\`Vector3\<class_Vector3\>\`, arc_to: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`Quaternion\<class_Quaternion_constructor_Quaternion\>\`(axis: :ref:\`Vector3\<class_Vector3\>\`, angle: :ref:\`float\<class_float\>\`)
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`Quaternion\<class_Quaternion_constructor_Quaternion\>\`(from: :ref:\`Basis\<class_Basis\>\`)
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`Quaternion\<class_Quaternion_constructor_Quaternion\>\`(x: :ref:\`float\<class_float\>\`, y: :ref:\`float\<class_float\>\`, z: :ref:\`float\<class_float\>\`, w: :ref:\`float\<class_float\>\`)
  ----------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`             :ref:\`angle_to\<class_Quaternion_method_angle_to\>\`(to: :ref:\`Quaternion\<class_Quaternion\>\`) \|const\|
  :ref:\`float\<class_float\>\`             :ref:\`dot\<class_Quaternion_method_dot\>\`(with: :ref:\`Quaternion\<class_Quaternion\>\`) \|const\|
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`exp\<class_Quaternion_method_exp\>\`() \|const\|
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`from_euler\<class_Quaternion_method_from_euler\>\`(euler: :ref:\`Vector3\<class_Vector3\>\`) \|static\|
  :ref:\`float\<class_float\>\`             :ref:\`get_angle\<class_Quaternion_method_get_angle\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`         :ref:\`get_axis\<class_Quaternion_method_get_axis\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`         :ref:\`get_euler\<class_Quaternion_method_get_euler\>\`(order: :ref:\`int\<class_int\>\` = 2) \|const\|
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`inverse\<class_Quaternion_method_inverse\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_equal_approx\<class_Quaternion_method_is_equal_approx\>\`(to: :ref:\`Quaternion\<class_Quaternion\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_finite\<class_Quaternion_method_is_finite\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_normalized\<class_Quaternion_method_is_normalized\>\`() \|const\|
  :ref:\`float\<class_float\>\`             :ref:\`length\<class_Quaternion_method_length\>\`() \|const\|
  :ref:\`float\<class_float\>\`             :ref:\`length_squared\<class_Quaternion_method_length_squared\>\`() \|const\|
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`log\<class_Quaternion_method_log\>\`() \|const\|
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`normalized\<class_Quaternion_method_normalized\>\`() \|const\|
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`slerp\<class_Quaternion_method_slerp\>\`(to: :ref:\`Quaternion\<class_Quaternion\>\`, weight: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`slerpni\<class_Quaternion_method_slerpni\>\`(to: :ref:\`Quaternion\<class_Quaternion\>\`, weight: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`spherical_cubic_interpolate\<class_Quaternion_method_spherical_cubic_interpolate\>\`(b: :ref:\`Quaternion\<class_Quaternion\>\`, pre_a: :ref:\`Quaternion\<class_Quaternion\>\`, post_b: :ref:\`Quaternion\<class_Quaternion\>\`, weight: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`spherical_cubic_interpolate_in_time\<class_Quaternion_method_spherical_cubic_interpolate_in_time\>\`(b: :ref:\`Quaternion\<class_Quaternion\>\`, pre_a: :ref:\`Quaternion\<class_Quaternion\>\`, post_b: :ref:\`Quaternion\<class_Quaternion\>\`, weight: :ref:\`float\<class_float\>\`, b_t: :ref:\`float\<class_float\>\`, pre_a_t: :ref:\`float\<class_float\>\`, post_b_t: :ref:\`float\<class_float\>\`) \|const\|
  ----------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  ----------------------------------------- ------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`               :ref:\`operator !=\<class_Quaternion_operator_neq_Quaternion\>\`(right: :ref:\`Quaternion\<class_Quaternion\>\`)
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`operator \*\<class_Quaternion_operator_mul_Quaternion\>\`(right: :ref:\`Quaternion\<class_Quaternion\>\`)
  :ref:\`Vector3\<class_Vector3\>\`         :ref:\`operator \*\<class_Quaternion_operator_mul_Vector3\>\`(right: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`operator \*\<class_Quaternion_operator_mul_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`operator \*\<class_Quaternion_operator_mul_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`operator +\<class_Quaternion_operator_sum_Quaternion\>\`(right: :ref:\`Quaternion\<class_Quaternion\>\`)
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`operator -\<class_Quaternion_operator_dif_Quaternion\>\`(right: :ref:\`Quaternion\<class_Quaternion\>\`)
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`operator /\<class_Quaternion_operator_div_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`operator /\<class_Quaternion_operator_div_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`               :ref:\`operator ==\<class_Quaternion_operator_eq_Quaternion\>\`(right: :ref:\`Quaternion\<class_Quaternion\>\`)
  :ref:\`float\<class_float\>\`             :ref:\`operator \[\]\<class_Quaternion_operator_idx_int\>\`(index: :ref:\`int\<class_int\>\`)
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`operator unary+\<class_Quaternion_operator_unplus\>\`()
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`operator unary-\<class_Quaternion_operator_unminus\>\`()
  ----------------------------------------- ------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**IDENTITY** = `Quaternion(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_Quaternion_constant_IDENTITY\>\`

The identity quaternion, representing no rotation. This has the same
rotation as :ref:\`Basis.IDENTITY\<class_Basis_constant_IDENTITY\>\`.

If a :ref:\`Vector3\<class_Vector3\>\` is rotated (multiplied) by this
quaternion, it does not change.

**Note:** In GDScript, this constant is equivalent to creating a
:ref:\`Quaternion\<class_Quaternion_constructor_Quaternion\>\` without
any arguments. It can be used to make your code clearer, and for
consistency with C#.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **w** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_Quaternion_property_w\>\`

W component of the quaternion. This is the \"real\" part.

**Note:** Quaternion components should usually not be manipulated
directly.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **x** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_Quaternion_property_x\>\`

X component of the quaternion. This is the value along the \"imaginary\"
`i`{.docutils .literal} axis.

**Note:** Quaternion components should usually not be manipulated
directly.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **y** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_Quaternion_property_y\>\`

Y component of the quaternion. This is the value along the \"imaginary\"
`j`{.docutils .literal} axis.

**Note:** Quaternion components should usually not be manipulated
directly.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **z** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_Quaternion_property_z\>\`

Z component of the quaternion. This is the value along the \"imaginary\"
`k`{.docutils .literal} axis.

**Note:** Quaternion components should usually not be manipulated
directly.
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`Quaternion\<class_Quaternion\>\` **Quaternion**()
:ref:\`🔗\<class_Quaternion_constructor_Quaternion\>\`

Constructs a **Quaternion** identical to
:ref:\`IDENTITY\<class_Quaternion_constant_IDENTITY\>\`.

**Note:** In C#, this constructs a **Quaternion** with all of its
components set to `0.0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **Quaternion**(from:
:ref:\`Quaternion\<class_Quaternion\>\`)

Constructs a **Quaternion** as a copy of the given **Quaternion**.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **Quaternion**(arc_from:
:ref:\`Vector3\<class_Vector3\>\`, arc_to:
:ref:\`Vector3\<class_Vector3\>\`)

Constructs a **Quaternion** representing the shortest arc between
`arc_from`{.docutils .literal} and `arc_to`{.docutils .literal}. These
can be imagined as two points intersecting a sphere\'s surface, with a
radius of `1.0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **Quaternion**(axis:
:ref:\`Vector3\<class_Vector3\>\`, angle: :ref:\`float\<class_float\>\`)

Constructs a **Quaternion** representing rotation around the
`axis`{.docutils .literal} by the given `angle`{.docutils .literal}, in
radians. The axis must be a normalized vector.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **Quaternion**(from:
:ref:\`Basis\<class_Basis\>\`)

Constructs a **Quaternion** from the given rotation
:ref:\`Basis\<class_Basis\>\`.

This constructor is faster than
:ref:\`Basis.get_rotation_quaternion()\<class_Basis_method_get_rotation_quaternion\>\`,
but the given basis must be *orthonormalized* (see
:ref:\`Basis.orthonormalized()\<class_Basis_method_orthonormalized\>\`).
Otherwise, the constructor fails and returns
:ref:\`IDENTITY\<class_Quaternion_constant_IDENTITY\>\`.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **Quaternion**(x:
:ref:\`float\<class_float\>\`, y: :ref:\`float\<class_float\>\`, z:
:ref:\`float\<class_float\>\`, w: :ref:\`float\<class_float\>\`)

Constructs a **Quaternion** defined by the given values.

**Note:** Only normalized quaternions represent rotation; if these
values are not normalized, the new **Quaternion** will not be a valid
rotation.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **angle_to**(to:
:ref:\`Quaternion\<class_Quaternion\>\`) \|const\|
:ref:\`🔗\<class_Quaternion_method_angle_to\>\`

Returns the angle between this quaternion and `to`{.docutils .literal}.
This is the magnitude of the angle you would need to rotate by to get
from one to the other.

**Note:** The magnitude of the floating-point error for this method is
abnormally high, so methods such as `is_zero_approx`{.docutils .literal}
will not work reliably.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **dot**(with:
:ref:\`Quaternion\<class_Quaternion\>\`) \|const\|
:ref:\`🔗\<class_Quaternion_method_dot\>\`

Returns the dot product between this quaternion and `with`{.docutils
.literal}.

This is equivalent to
`(quat.x * with.x) + (quat.y * with.y) + (quat.z * with.z) + (quat.w * with.w)`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **exp**() \|const\|
:ref:\`🔗\<class_Quaternion_method_exp\>\`

Returns the exponential of this quaternion. The rotation axis of the
result is the normalized rotation axis of this quaternion, the angle of
the result is the length of the vector part of this quaternion.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **from_euler**(euler:
:ref:\`Vector3\<class_Vector3\>\`) \|static\|
:ref:\`🔗\<class_Quaternion_method_from_euler\>\`

Constructs a new **Quaternion** from the given
:ref:\`Vector3\<class_Vector3\>\` of [Euler
angles](https://en.wikipedia.org/wiki/Euler_angles){.reference
.external}, in radians. This method always uses the YXZ convention
(:ref:\`@GlobalScope.EULER_ORDER_YXZ\<class_@GlobalScope_constant_EULER_ORDER_YXZ\>\`).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_angle**() \|const\|
:ref:\`🔗\<class_Quaternion_method_get_angle\>\`

Returns the angle of the rotation represented by this quaternion.

**Note:** The quaternion must be normalized.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_axis**() \|const\|
:ref:\`🔗\<class_Quaternion_method_get_axis\>\`

Returns the rotation axis of the rotation represented by this
quaternion.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_euler**(order:
:ref:\`int\<class_int\>\` = 2) \|const\|
:ref:\`🔗\<class_Quaternion_method_get_euler\>\`

Returns this quaternion\'s rotation as a
:ref:\`Vector3\<class_Vector3\>\` of [Euler
angles](https://en.wikipedia.org/wiki/Euler_angles){.reference
.external}, in radians.

The order of each consecutive rotation can be changed with
`order`{.docutils .literal} (see
:ref:\`EulerOrder\<enum_@GlobalScope_EulerOrder\>\` constants). By
default, the YXZ convention is used
(:ref:\`@GlobalScope.EULER_ORDER_YXZ\<class_@GlobalScope_constant_EULER_ORDER_YXZ\>\`):
Z (roll) is calculated first, then X (pitch), and lastly Y (yaw). When
using the opposite method
:ref:\`from_euler()\<class_Quaternion_method_from_euler\>\`, this order
is reversed.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **inverse**() \|const\|
:ref:\`🔗\<class_Quaternion_method_inverse\>\`

Returns the inverse version of this quaternion, inverting the sign of
every component except :ref:\`w\<class_Quaternion_property_w\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_equal_approx**(to:
:ref:\`Quaternion\<class_Quaternion\>\`) \|const\|
:ref:\`🔗\<class_Quaternion_method_is_equal_approx\>\`

Returns `true`{.docutils .literal} if this quaternion and `to`{.docutils
.literal} are approximately equal, by calling
:ref:\`@GlobalScope.is_equal_approx()\<class_@GlobalScope_method_is_equal_approx\>\`
on each component.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_finite**() \|const\|
:ref:\`🔗\<class_Quaternion_method_is_finite\>\`

Returns `true`{.docutils .literal} if this quaternion is finite, by
calling
:ref:\`@GlobalScope.is_finite()\<class_@GlobalScope_method_is_finite\>\`
on each component.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_normalized**() \|const\|
:ref:\`🔗\<class_Quaternion_method_is_normalized\>\`

Returns `true`{.docutils .literal} if this quaternion is normalized. See
also :ref:\`normalized()\<class_Quaternion_method_normalized\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **length**() \|const\|
:ref:\`🔗\<class_Quaternion_method_length\>\`

Returns this quaternion\'s length, also called magnitude.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **length_squared**() \|const\|
:ref:\`🔗\<class_Quaternion_method_length_squared\>\`

Returns this quaternion\'s length, squared.

**Note:** This method is faster than
:ref:\`length()\<class_Quaternion_method_length\>\`, so prefer it if you
only need to compare quaternion lengths.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **log**() \|const\|
:ref:\`🔗\<class_Quaternion_method_log\>\`

Returns the logarithm of this quaternion. Multiplies this quaternion\'s
rotation axis by its rotation angle, and stores the result in the
returned quaternion\'s vector part
(:ref:\`x\<class_Quaternion_property_x\>\`,
:ref:\`y\<class_Quaternion_property_y\>\`, and
:ref:\`z\<class_Quaternion_property_z\>\`). The returned quaternion\'s
real part (:ref:\`w\<class_Quaternion_property_w\>\`) is always
`0.0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **normalized**() \|const\|
:ref:\`🔗\<class_Quaternion_method_normalized\>\`

Returns a copy of this quaternion, normalized so that its length is
`1.0`{.docutils .literal}. See also
:ref:\`is_normalized()\<class_Quaternion_method_is_normalized\>\`.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **slerp**(to:
:ref:\`Quaternion\<class_Quaternion\>\`, weight:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Quaternion_method_slerp\>\`

Performs a spherical-linear interpolation with the `to`{.docutils
.literal} quaternion, given a `weight`{.docutils .literal} and returns
the result. Both this quaternion and `to`{.docutils .literal} must be
normalized.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **slerpni**(to:
:ref:\`Quaternion\<class_Quaternion\>\`, weight:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Quaternion_method_slerpni\>\`

Performs a spherical-linear interpolation with the `to`{.docutils
.literal} quaternion, given a `weight`{.docutils .literal} and returns
the result. Unlike :ref:\`slerp()\<class_Quaternion_method_slerp\>\`,
this method does not check if the rotation path is smaller than 90
degrees. Both this quaternion and `to`{.docutils .literal} must be
normalized.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\`
**spherical_cubic_interpolate**(b:
:ref:\`Quaternion\<class_Quaternion\>\`, pre_a:
:ref:\`Quaternion\<class_Quaternion\>\`, post_b:
:ref:\`Quaternion\<class_Quaternion\>\`, weight:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Quaternion_method_spherical_cubic_interpolate\>\`

Performs a spherical cubic interpolation between quaternions
`pre_a`{.docutils .literal}, this vector, `b`{.docutils .literal}, and
`post_b`{.docutils .literal}, by the given amount `weight`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\`
**spherical_cubic_interpolate_in_time**(b:
:ref:\`Quaternion\<class_Quaternion\>\`, pre_a:
:ref:\`Quaternion\<class_Quaternion\>\`, post_b:
:ref:\`Quaternion\<class_Quaternion\>\`, weight:
:ref:\`float\<class_float\>\`, b_t: :ref:\`float\<class_float\>\`,
pre_a_t: :ref:\`float\<class_float\>\`, post_b_t:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Quaternion_method_spherical_cubic_interpolate_in_time\>\`

Performs a spherical cubic interpolation between quaternions
`pre_a`{.docutils .literal}, this vector, `b`{.docutils .literal}, and
`post_b`{.docutils .literal}, by the given amount `weight`{.docutils
.literal}.

It can perform smoother interpolation than
:ref:\`spherical_cubic_interpolate()\<class_Quaternion_method_spherical_cubic_interpolate\>\`
by the time values.
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`Quaternion\<class_Quaternion\>\`)
:ref:\`🔗\<class_Quaternion_operator_neq_Quaternion\>\`

Returns `true`{.docutils .literal} if the components of both quaternions
are not exactly equal.

**Note:** Due to floating-point precision errors, consider using
:ref:\`is_equal_approx()\<class_Quaternion_method_is_equal_approx\>\`
instead, which is more reliable.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **operator \***(right:
:ref:\`Quaternion\<class_Quaternion\>\`)
:ref:\`🔗\<class_Quaternion_operator_mul_Quaternion\>\`

Composes (multiplies) two quaternions. This rotates the
`right`{.docutils .literal} quaternion (the child) by this quaternion
(the parent).

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **operator \***(right:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Quaternion_operator_mul_Vector3\>\`

Rotates (multiplies) the `right`{.docutils .literal} vector by this
quaternion, returning a :ref:\`Vector3\<class_Vector3\>\`.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **operator \***(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Quaternion_operator_mul_float\>\`

Multiplies each component of the **Quaternion** by the right
:ref:\`float\<class_float\>\` value.

This operation is not meaningful on its own, but it can be used as a
part of a larger expression.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **operator \***(right:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Quaternion_operator_mul_int\>\`

Multiplies each component of the **Quaternion** by the right
:ref:\`int\<class_int\>\` value.

This operation is not meaningful on its own, but it can be used as a
part of a larger expression.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **operator +**(right:
:ref:\`Quaternion\<class_Quaternion\>\`)
:ref:\`🔗\<class_Quaternion_operator_sum_Quaternion\>\`

Adds each component of the left **Quaternion** to the right
**Quaternion**.

This operation is not meaningful on its own, but it can be used as a
part of a larger expression, such as approximating an intermediate
rotation between two nearby rotations.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **operator -**(right:
:ref:\`Quaternion\<class_Quaternion\>\`)
:ref:\`🔗\<class_Quaternion_operator_dif_Quaternion\>\`

Subtracts each component of the left **Quaternion** by the right
**Quaternion**.

This operation is not meaningful on its own, but it can be used as a
part of a larger expression.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **operator /**(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Quaternion_operator_div_float\>\`

Divides each component of the **Quaternion** by the right
:ref:\`float\<class_float\>\` value.

This operation is not meaningful on its own, but it can be used as a
part of a larger expression.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **operator /**(right:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Quaternion_operator_div_int\>\`

Divides each component of the **Quaternion** by the right
:ref:\`int\<class_int\>\` value.

This operation is not meaningful on its own, but it can be used as a
part of a larger expression.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`Quaternion\<class_Quaternion\>\`)
:ref:\`🔗\<class_Quaternion_operator_eq_Quaternion\>\`

Returns `true`{.docutils .literal} if the components of both quaternions
are exactly equal.

**Note:** Due to floating-point precision errors, consider using
:ref:\`is_equal_approx()\<class_Quaternion_method_is_equal_approx\>\`
instead, which is more reliable.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **operator \[\]**(index:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Quaternion_operator_idx_int\>\`

Accesses each component of this quaternion by their index.

Index `0`{.docutils .literal} is the same as
:ref:\`x\<class_Quaternion_property_x\>\`, index `1`{.docutils .literal}
is the same as :ref:\`y\<class_Quaternion_property_y\>\`, index
`2`{.docutils .literal} is the same as
:ref:\`z\<class_Quaternion_property_z\>\`, and index `3`{.docutils
.literal} is the same as :ref:\`w\<class_Quaternion_property_w\>\`.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **operator unary+**()
:ref:\`🔗\<class_Quaternion_operator_unplus\>\`

Returns the same value as if the `+`{.docutils .literal} was not there.
Unary `+`{.docutils .literal} does nothing, but sometimes it can make
your code more readable.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **operator unary-**()
:ref:\`🔗\<class_Quaternion_operator_unminus\>\`

Returns the negative value of the **Quaternion**. This is the same as
multiplying all components by [`-1`{.docutils .literal}](.pre). This
operation results in a quaternion that represents the same rotation.
:::
:::::::::::::::
::::::::::::::::
