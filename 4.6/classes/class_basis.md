:::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::::::: {#basis .section}
[]{#class-basis}

# Basis

A 3×3 matrix for representing 3D rotation and scale.

:::: {#description .classref-introduction-group .section}
## Description

The **Basis** built-in :ref:\`Variant\<class_Variant\>\` type is a 3×3
[matrix](https://en.wikipedia.org/wiki/Matrix_(mathematics)){.reference
.external} used to represent 3D rotation, scale, and shear. It is
frequently used within a :ref:\`Transform3D\<class_Transform3D\>\`.

A **Basis** is composed by 3 axis vectors, each representing a column of
the matrix: :ref:\`x\<class_Basis_property_x\>\`,
:ref:\`y\<class_Basis_property_y\>\`, and
:ref:\`z\<class_Basis_property_z\>\`. The length of each axis
(:ref:\`Vector3.length()\<class_Vector3_method_length\>\`) influences
the basis\'s scale, while the direction of all axes influence the
rotation. Usually, these axes are perpendicular to one another. However,
when you rotate any axis individually, the basis becomes sheared.
Applying a sheared basis to a 3D model will make the model appear
distorted.

A **Basis** is:

- **Orthogonal** if its axes are perpendicular to each other.
- **Normalized** if the length of every axis is `1.0`{.docutils
  .literal}.
- **Uniform** if all axes share the same length (see
  :ref:\`get_scale()\<class_Basis_method_get_scale\>\`).
- **Orthonormal** if it is both orthogonal and normalized, which allows
  it to only represent rotations (see
  :ref:\`orthonormalized()\<class_Basis_method_orthonormalized\>\`).
- **Conformal** if it is both orthogonal and uniform, which ensures it
  is not distorted.

For a general introduction, see the :doc:\`Matrices and transforms
\<../tutorials/math/matrices_and_transforms\>\` tutorial.

**Note:** Godot uses a [right-handed coordinate
system](https://en.wikipedia.org/wiki/Right-hand_rule){.reference
.external}, which is a common standard. For directions, the convention
for built-in types like :ref:\`Camera3D\<class_Camera3D\>\` is for -Z to
point forward (+X is right, +Y is up, and +Z is back). Other objects may
use different direction conventions. For more information, see the [3D
asset direction
conventions](../tutorials/assets_pipeline/importing_3d_scenes/model_export_considerations.html#d-asset-direction-conventions){.reference
.external} tutorial.

**Note:** The basis matrices are exposed as
[column-major](https://www.mindcontrol.org/~hplus/graphics/matrix-layout.html){.reference
.external} order, which is the same as OpenGL. However, they are stored
internally in row-major order, which is the same as DirectX.

::: {.admonition .note}
Note

There are notable differences when using this API with C#. See
:ref:\`doc_c_sharp_differences\` for more information.
:::
::::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Math documentation index \<../tutorials/math/index\>\`
- :doc:\`Matrices and transforms
  \<../tutorials/math/matrices_and_transforms\>\`
- :doc:\`Using 3D transforms \<../tutorials/3d/using_transforms\>\`
- [Matrix Transform
  Demo](https://godotengine.org/asset-library/asset/2787){.reference
  .external}
- [3D Platformer
  Demo](https://godotengine.org/asset-library/asset/2748){.reference
  .external}
- [3D Voxel
  Demo](https://godotengine.org/asset-library/asset/2755){.reference
  .external}
- [2.5D Game
  Demo](https://godotengine.org/asset-library/asset/2783){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- -------------------------------------- ----------------------------------------
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`x\<class_Basis_property_x\>\`   `Vector3(1, 0, 0)`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`y\<class_Basis_property_y\>\`   `Vector3(0, 1, 0)`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`z\<class_Basis_property_z\>\`   `Vector3(0, 0, 1)`{.docutils .literal}
  ----------------------------------- -------------------------------------- ----------------------------------------
:::

::: {#constructors .classref-reftable-group .section}
## Constructors

  ------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Basis\<class_Basis\>\`   :ref:\`Basis\<class_Basis_constructor_Basis\>\`()
  :ref:\`Basis\<class_Basis\>\`   :ref:\`Basis\<class_Basis_constructor_Basis\>\`(from: :ref:\`Basis\<class_Basis\>\`)
  :ref:\`Basis\<class_Basis\>\`   :ref:\`Basis\<class_Basis_constructor_Basis\>\`(axis: :ref:\`Vector3\<class_Vector3\>\`, angle: :ref:\`float\<class_float\>\`)
  :ref:\`Basis\<class_Basis\>\`   :ref:\`Basis\<class_Basis_constructor_Basis\>\`(from: :ref:\`Quaternion\<class_Quaternion\>\`)
  :ref:\`Basis\<class_Basis\>\`   :ref:\`Basis\<class_Basis_constructor_Basis\>\`(x_axis: :ref:\`Vector3\<class_Vector3\>\`, y_axis: :ref:\`Vector3\<class_Vector3\>\`, z_axis: :ref:\`Vector3\<class_Vector3\>\`)
  ------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`             :ref:\`determinant\<class_Basis_method_determinant\>\`() \|const\|
  :ref:\`Basis\<class_Basis\>\`             :ref:\`from_euler\<class_Basis_method_from_euler\>\`(euler: :ref:\`Vector3\<class_Vector3\>\`, order: :ref:\`int\<class_int\>\` = 2) \|static\|
  :ref:\`Basis\<class_Basis\>\`             :ref:\`from_scale\<class_Basis_method_from_scale\>\`(scale: :ref:\`Vector3\<class_Vector3\>\`) \|static\|
  :ref:\`Vector3\<class_Vector3\>\`         :ref:\`get_euler\<class_Basis_method_get_euler\>\`(order: :ref:\`int\<class_int\>\` = 2) \|const\|
  :ref:\`Quaternion\<class_Quaternion\>\`   :ref:\`get_rotation_quaternion\<class_Basis_method_get_rotation_quaternion\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`         :ref:\`get_scale\<class_Basis_method_get_scale\>\`() \|const\|
  :ref:\`Basis\<class_Basis\>\`             :ref:\`inverse\<class_Basis_method_inverse\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_conformal\<class_Basis_method_is_conformal\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_equal_approx\<class_Basis_method_is_equal_approx\>\`(b: :ref:\`Basis\<class_Basis\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_finite\<class_Basis_method_is_finite\>\`() \|const\|
  :ref:\`Basis\<class_Basis\>\`             :ref:\`looking_at\<class_Basis_method_looking_at\>\`(target: :ref:\`Vector3\<class_Vector3\>\`, up: :ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 1, 0), use_model_front: :ref:\`bool\<class_bool\>\` = false) \|static\|
  :ref:\`Basis\<class_Basis\>\`             :ref:\`orthonormalized\<class_Basis_method_orthonormalized\>\`() \|const\|
  :ref:\`Basis\<class_Basis\>\`             :ref:\`rotated\<class_Basis_method_rotated\>\`(axis: :ref:\`Vector3\<class_Vector3\>\`, angle: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Basis\<class_Basis\>\`             :ref:\`scaled\<class_Basis_method_scaled\>\`(scale: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Basis\<class_Basis\>\`             :ref:\`scaled_local\<class_Basis_method_scaled_local\>\`(scale: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Basis\<class_Basis\>\`             :ref:\`slerp\<class_Basis_method_slerp\>\`(to: :ref:\`Basis\<class_Basis\>\`, weight: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`float\<class_float\>\`             :ref:\`tdotx\<class_Basis_method_tdotx\>\`(with: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`float\<class_float\>\`             :ref:\`tdoty\<class_Basis_method_tdoty\>\`(with: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`float\<class_float\>\`             :ref:\`tdotz\<class_Basis_method_tdotz\>\`(with: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Basis\<class_Basis\>\`             :ref:\`transposed\<class_Basis_method_transposed\>\`() \|const\|
  ----------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  ----------------------------------- ----------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`         :ref:\`operator !=\<class_Basis_operator_neq_Basis\>\`(right: :ref:\`Basis\<class_Basis\>\`)
  :ref:\`Basis\<class_Basis\>\`       :ref:\`operator \*\<class_Basis_operator_mul_Basis\>\`(right: :ref:\`Basis\<class_Basis\>\`)
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`operator \*\<class_Basis_operator_mul_Vector3\>\`(right: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`Basis\<class_Basis\>\`       :ref:\`operator \*\<class_Basis_operator_mul_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`Basis\<class_Basis\>\`       :ref:\`operator \*\<class_Basis_operator_mul_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`Basis\<class_Basis\>\`       :ref:\`operator /\<class_Basis_operator_div_float\>\`(right: :ref:\`float\<class_float\>\`)
  :ref:\`Basis\<class_Basis\>\`       :ref:\`operator /\<class_Basis_operator_div_int\>\`(right: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`         :ref:\`operator ==\<class_Basis_operator_eq_Basis\>\`(right: :ref:\`Basis\<class_Basis\>\`)
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`operator \[\]\<class_Basis_operator_idx_int\>\`(index: :ref:\`int\<class_int\>\`)
  ----------------------------------- ----------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**IDENTITY** = `Basis(1, 0, 0, 0, 1, 0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_Basis_constant_IDENTITY\>\`

The identity **Basis**. This is an orthonormal basis with no rotation,
no shear, and a scale of
:ref:\`Vector3.ONE\<class_Vector3_constant_ONE\>\`. This also means
that:

- The :ref:\`x\<class_Basis_property_x\>\` points right
  (:ref:\`Vector3.RIGHT\<class_Vector3_constant_RIGHT\>\`);
- The :ref:\`y\<class_Basis_property_y\>\` points up
  (:ref:\`Vector3.UP\<class_Vector3_constant_UP\>\`);
- The :ref:\`z\<class_Basis_property_z\>\` points back
  (:ref:\`Vector3.BACK\<class_Vector3_constant_BACK\>\`).

``` literal-block

var basis = Basis.IDENTITY
print("| X | Y | Z")
print("| %.f | %.f | %.f" % [basis.x.x, basis.y.x, basis.z.x])
print("| %.f | %.f | %.f" % [basis.x.y, basis.y.y, basis.z.y])
print("| %.f | %.f | %.f" % [basis.x.z, basis.y.z, basis.z.z])
# Prints:
# | X | Y | Z
# | 1 | 0 | 0
# | 0 | 1 | 0
# | 0 | 0 | 1
```

If a :ref:\`Vector3\<class_Vector3\>\` or another **Basis** is
transformed (multiplied) by this constant, no transformation occurs.

**Note:** In GDScript, this constant is equivalent to creating a
:ref:\`Basis\<class_Basis_constructor_Basis\>\` without any arguments.
It can be used to make your code clearer, and for consistency with C#.

**FLIP_X** = [`Basis(-1,`{.docutils
.literal}](.pre)` 0, 0, 0, 1, 0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_Basis_constant_FLIP_X\>\`

When any basis is multiplied by
:ref:\`FLIP_X\<class_Basis_constant_FLIP_X\>\`, it negates all
components of the :ref:\`x\<class_Basis_property_x\>\` axis (the X
column).

When :ref:\`FLIP_X\<class_Basis_constant_FLIP_X\>\` is multiplied by any
basis, it negates the :ref:\`Vector3.x\<class_Vector3_property_x\>\`
component of all axes (the X row).

**FLIP_Y** = `Basis(1, 0, 0, 0, `{.docutils .literal}[`-1,`{.docutils
.literal}](.pre)` 0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_Basis_constant_FLIP_Y\>\`

When any basis is multiplied by
:ref:\`FLIP_Y\<class_Basis_constant_FLIP_Y\>\`, it negates all
components of the :ref:\`y\<class_Basis_property_y\>\` axis (the Y
column).

When :ref:\`FLIP_Y\<class_Basis_constant_FLIP_Y\>\` is multiplied by any
basis, it negates the :ref:\`Vector3.y\<class_Vector3_property_y\>\`
component of all axes (the Y row).

**FLIP_Z** = `Basis(1, 0, 0, 0, 1, 0, 0, 0, `{.docutils
.literal}[`-1)`{.docutils .literal}](.pre)
:ref:\`🔗\<class_Basis_constant_FLIP_Z\>\`

When any basis is multiplied by
:ref:\`FLIP_Z\<class_Basis_constant_FLIP_Z\>\`, it negates all
components of the :ref:\`z\<class_Basis_property_z\>\` axis (the Z
column).

When :ref:\`FLIP_Z\<class_Basis_constant_FLIP_Z\>\` is multiplied by any
basis, it negates the :ref:\`Vector3.z\<class_Vector3_property_z\>\`
component of all axes (the Z row).
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector3\<class_Vector3\>\` **x** = `Vector3(1, 0, 0)`{.docutils
.literal} :ref:\`🔗\<class_Basis_property_x\>\`

The basis\'s X axis, and the column `0`{.docutils .literal} of the
matrix.

On the identity basis, this vector points right
(:ref:\`Vector3.RIGHT\<class_Vector3_constant_RIGHT\>\`).

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **y** = `Vector3(0, 1, 0)`{.docutils
.literal} :ref:\`🔗\<class_Basis_property_y\>\`

The basis\'s Y axis, and the column `1`{.docutils .literal} of the
matrix.

On the identity basis, this vector points up
(:ref:\`Vector3.UP\<class_Vector3_constant_UP\>\`).

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **z** = `Vector3(0, 0, 1)`{.docutils
.literal} :ref:\`🔗\<class_Basis_property_z\>\`

The basis\'s Z axis, and the column `2`{.docutils .literal} of the
matrix.

On the identity basis, this vector points back
(:ref:\`Vector3.BACK\<class_Vector3_constant_BACK\>\`).
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`Basis\<class_Basis\>\` **Basis**()
:ref:\`🔗\<class_Basis_constructor_Basis\>\`

Constructs a **Basis** identical to
:ref:\`IDENTITY\<class_Basis_constant_IDENTITY\>\`.

**Note:** In C#, this constructs a **Basis** with all of its components
set to :ref:\`Vector3.ZERO\<class_Vector3_constant_ZERO\>\`.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **Basis**(from:
:ref:\`Basis\<class_Basis\>\`)

Constructs a **Basis** as a copy of the given **Basis**.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **Basis**(axis:
:ref:\`Vector3\<class_Vector3\>\`, angle: :ref:\`float\<class_float\>\`)

Constructs a **Basis** that only represents rotation, rotated around the
`axis`{.docutils .literal} by the given `angle`{.docutils .literal}, in
radians. The axis must be a normalized vector.

**Note:** This is the same as using
:ref:\`rotated()\<class_Basis_method_rotated\>\` on the
:ref:\`IDENTITY\<class_Basis_constant_IDENTITY\>\` basis. With more than
one angle consider using
:ref:\`from_euler()\<class_Basis_method_from_euler\>\`, instead.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **Basis**(from:
:ref:\`Quaternion\<class_Quaternion\>\`)

Constructs a **Basis** that only represents rotation from the given
:ref:\`Quaternion\<class_Quaternion\>\`.

**Note:** Quaternions *only* store rotation, not scale. Because of this,
conversions from **Basis** to :ref:\`Quaternion\<class_Quaternion\>\`
cannot always be reversed.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **Basis**(x_axis:
:ref:\`Vector3\<class_Vector3\>\`, y_axis:
:ref:\`Vector3\<class_Vector3\>\`, z_axis:
:ref:\`Vector3\<class_Vector3\>\`)

Constructs a **Basis** from 3 axis vectors. These are the columns of the
basis matrix.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **determinant**() \|const\|
:ref:\`🔗\<class_Basis_method_determinant\>\`

Returns the
[determinant](https://en.wikipedia.org/wiki/Determinant){.reference
.external} of this basis\'s matrix. For advanced math, this number can
be used to determine a few attributes:

- If the determinant is exactly `0.0`{.docutils .literal}, the basis is
  not invertible (see :ref:\`inverse()\<class_Basis_method_inverse\>\`).
- If the determinant is a negative number, the basis represents a
  negative scale.

**Note:** If the basis\'s scale is the same for every axis, its
determinant is always that scale by the power of 3.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **from_euler**(euler:
:ref:\`Vector3\<class_Vector3\>\`, order: :ref:\`int\<class_int\>\` = 2)
\|static\| :ref:\`🔗\<class_Basis_method_from_euler\>\`

Constructs a new **Basis** that only represents rotation from the given
:ref:\`Vector3\<class_Vector3\>\` of [Euler
angles](https://en.wikipedia.org/wiki/Euler_angles){.reference
.external}, in radians.

- The :ref:\`Vector3.x\<class_Vector3_property_x\>\` should contain the
  angle around the :ref:\`x\<class_Basis_property_x\>\` axis (pitch);
- The :ref:\`Vector3.y\<class_Vector3_property_y\>\` should contain the
  angle around the :ref:\`y\<class_Basis_property_y\>\` axis (yaw);
- The :ref:\`Vector3.z\<class_Vector3_property_z\>\` should contain the
  angle around the :ref:\`z\<class_Basis_property_z\>\` axis (roll).

The order of each consecutive rotation can be changed with
`order`{.docutils .literal} (see
:ref:\`EulerOrder\<enum_@GlobalScope_EulerOrder\>\` constants). By
default, the YXZ convention is used
(:ref:\`@GlobalScope.EULER_ORDER_YXZ\<class_@GlobalScope_constant_EULER_ORDER_YXZ\>\`):
the basis rotates first around the Y axis (yaw), then X (pitch), and
lastly Z (roll). When using the opposite method
:ref:\`get_euler()\<class_Basis_method_get_euler\>\`, this order is
reversed.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **from_scale**(scale:
:ref:\`Vector3\<class_Vector3\>\`) \|static\|
:ref:\`🔗\<class_Basis_method_from_scale\>\`

Constructs a new **Basis** that only represents scale, with no rotation
or shear, from the given `scale`{.docutils .literal} vector.

**Note:** In linear algebra, the matrix of this basis is also known as a
[diagonal
matrix](https://en.wikipedia.org/wiki/Diagonal_matrix){.reference
.external}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_euler**(order:
:ref:\`int\<class_int\>\` = 2) \|const\|
:ref:\`🔗\<class_Basis_method_get_euler\>\`

Returns this basis\'s rotation as a :ref:\`Vector3\<class_Vector3\>\` of
[Euler angles](https://en.wikipedia.org/wiki/Euler_angles){.reference
.external}, in radians. For the returned value:

- The :ref:\`Vector3.x\<class_Vector3_property_x\>\` contains the angle
  around the :ref:\`x\<class_Basis_property_x\>\` axis (pitch);
- The :ref:\`Vector3.y\<class_Vector3_property_y\>\` contains the angle
  around the :ref:\`y\<class_Basis_property_y\>\` axis (yaw);
- The :ref:\`Vector3.z\<class_Vector3_property_z\>\` contains the angle
  around the :ref:\`z\<class_Basis_property_z\>\` axis (roll).

The order of each consecutive rotation can be changed with
`order`{.docutils .literal} (see
:ref:\`EulerOrder\<enum_@GlobalScope_EulerOrder\>\` constants). By
default, the YXZ convention is used
(:ref:\`@GlobalScope.EULER_ORDER_YXZ\<class_@GlobalScope_constant_EULER_ORDER_YXZ\>\`):
Z (roll) is calculated first, then X (pitch), and lastly Y (yaw). When
using the opposite method
:ref:\`from_euler()\<class_Basis_method_from_euler\>\`, this order is
reversed.

**Note:** For this method to return correctly, the basis needs to be
*orthonormal* (see
:ref:\`orthonormalized()\<class_Basis_method_orthonormalized\>\`).

**Note:** Euler angles are much more intuitive but are not suitable for
3D math. Because of this, consider using the
:ref:\`get_rotation_quaternion()\<class_Basis_method_get_rotation_quaternion\>\`
method instead, which returns a :ref:\`Quaternion\<class_Quaternion\>\`.

**Note:** In the Inspector dock, a basis\'s rotation is often displayed
in Euler angles (in degrees), as is the case with the
:ref:\`Node3D.rotation\<class_Node3D_property_rotation\>\` property.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\` **get_rotation_quaternion**()
\|const\| :ref:\`🔗\<class_Basis_method_get_rotation_quaternion\>\`

Returns this basis\'s rotation as a
:ref:\`Quaternion\<class_Quaternion\>\`.

**Note:** Quaternions are much more suitable for 3D math but are less
intuitive. For user interfaces, consider using the
:ref:\`get_euler()\<class_Basis_method_get_euler\>\` method, which
returns Euler angles.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_scale**() \|const\|
:ref:\`🔗\<class_Basis_method_get_scale\>\`

Returns the length of each axis of this basis, as a
:ref:\`Vector3\<class_Vector3\>\`. If the basis is not sheared, this
value is the scaling factor. It is not affected by rotation.

**Note:** If the value returned by
:ref:\`determinant()\<class_Basis_method_determinant\>\` is negative,
the scale is also negative.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **inverse**() \|const\|
:ref:\`🔗\<class_Basis_method_inverse\>\`

Returns the [inverse of this basis\'s
matrix](https://en.wikipedia.org/wiki/Invertible_matrix){.reference
.external}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_conformal**() \|const\|
:ref:\`🔗\<class_Basis_method_is_conformal\>\`

Returns `true`{.docutils .literal} if this basis is conformal. A
conformal basis is both *orthogonal* (the axes are perpendicular to each
other) and *uniform* (the axes share the same length). This method can
be especially useful during physics calculations.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_equal_approx**(b:
:ref:\`Basis\<class_Basis\>\`) \|const\|
:ref:\`🔗\<class_Basis_method_is_equal_approx\>\`

Returns `true`{.docutils .literal} if this basis and `b`{.docutils
.literal} are approximately equal, by calling
:ref:\`@GlobalScope.is_equal_approx()\<class_@GlobalScope_method_is_equal_approx\>\`
on all vector components.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_finite**() \|const\|
:ref:\`🔗\<class_Basis_method_is_finite\>\`

Returns `true`{.docutils .literal} if this basis is finite, by calling
:ref:\`@GlobalScope.is_finite()\<class_@GlobalScope_method_is_finite\>\`
on all vector components.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **looking_at**(target:
:ref:\`Vector3\<class_Vector3\>\`, up: :ref:\`Vector3\<class_Vector3\>\`
= Vector3(0, 1, 0), use_model_front: :ref:\`bool\<class_bool\>\` =
false) \|static\| :ref:\`🔗\<class_Basis_method_looking_at\>\`

Creates a new **Basis** with a rotation such that the forward axis (-Z)
points towards the `target`{.docutils .literal} position.

By default, the -Z axis (camera forward) is treated as forward (implies
+X is right). If `use_model_front`{.docutils .literal} is
`true`{.docutils .literal}, the +Z axis (asset front) is treated as
forward (implies +X is left) and points toward the `target`{.docutils
.literal} position.

The up axis (+Y) points as close to the `up`{.docutils .literal} vector
as possible while staying perpendicular to the forward axis. The
returned basis is orthonormalized (see
:ref:\`orthonormalized()\<class_Basis_method_orthonormalized\>\`).

The `target`{.docutils .literal} and the `up`{.docutils .literal} cannot
be :ref:\`Vector3.ZERO\<class_Vector3_constant_ZERO\>\`, and shouldn\'t
be colinear to avoid unintended rotation around local Z axis.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **orthonormalized**() \|const\|
:ref:\`🔗\<class_Basis_method_orthonormalized\>\`

Returns the orthonormalized version of this basis. An orthonormal basis
is both *orthogonal* (the axes are perpendicular to each other) and
*normalized* (the axes have a length of `1.0`{.docutils .literal}),
which also means it can only represent a rotation.

It is often useful to call this method to avoid rounding errors on a
rotating basis:

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **rotated**(axis:
:ref:\`Vector3\<class_Vector3\>\`, angle: :ref:\`float\<class_float\>\`)
\|const\| :ref:\`🔗\<class_Basis_method_rotated\>\`

Returns a copy of this basis rotated around the given `axis`{.docutils
.literal} by the given `angle`{.docutils .literal} (in radians).

The `axis`{.docutils .literal} must be a normalized vector (see
:ref:\`Vector3.normalized()\<class_Vector3_method_normalized\>\`). If
`angle`{.docutils .literal} is positive, the basis is rotated
counter-clockwise around the axis.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **scaled**(scale:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Basis_method_scaled\>\`

Returns this basis with each axis\'s components scaled by the given
`scale`{.docutils .literal}\'s components.

The basis matrix\'s rows are multiplied by `scale`{.docutils
.literal}\'s components. This operation is a global scale (relative to
the parent).

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **scaled_local**(scale:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Basis_method_scaled_local\>\`

Returns this basis with each axis scaled by the corresponding component
in the given `scale`{.docutils .literal}.

The basis matrix\'s columns are multiplied by `scale`{.docutils
.literal}\'s components. This operation is a local scale (relative to
self).

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **slerp**(to:
:ref:\`Basis\<class_Basis\>\`, weight: :ref:\`float\<class_float\>\`)
\|const\| :ref:\`🔗\<class_Basis_method_slerp\>\`

Performs a spherical-linear interpolation with the `to`{.docutils
.literal} basis, given a `weight`{.docutils .literal}. Both this basis
and `to`{.docutils .literal} should represent a rotation.

**Example:** Smoothly rotate a :ref:\`Node3D\<class_Node3D\>\` to the
target basis over time, with a :ref:\`Tween\<class_Tween\>\`:

``` literal-block

var start_basis = Basis.IDENTITY
var target_basis = Basis.IDENTITY.rotated(Vector3.UP, TAU / 2)

func _ready():
    create_tween().tween_method(interpolate, 0.0, 1.0, 5.0).set_trans(Tween.TRANS_EXPO)

func interpolate(weight):
    basis = start_basis.slerp(target_basis, weight)
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **tdotx**(with:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Basis_method_tdotx\>\`

Returns the transposed dot product between `with`{.docutils .literal}
and the :ref:\`x\<class_Basis_property_x\>\` axis (see
:ref:\`transposed()\<class_Basis_method_transposed\>\`).

This is equivalent to `basis.x.dot(vector)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **tdoty**(with:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Basis_method_tdoty\>\`

Returns the transposed dot product between `with`{.docutils .literal}
and the :ref:\`y\<class_Basis_property_y\>\` axis (see
:ref:\`transposed()\<class_Basis_method_transposed\>\`).

This is equivalent to `basis.y.dot(vector)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **tdotz**(with:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Basis_method_tdotz\>\`

Returns the transposed dot product between `with`{.docutils .literal}
and the :ref:\`z\<class_Basis_property_z\>\` axis (see
:ref:\`transposed()\<class_Basis_method_transposed\>\`).

This is equivalent to `basis.z.dot(vector)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **transposed**() \|const\|
:ref:\`🔗\<class_Basis_method_transposed\>\`

Returns the transposed version of this basis. This turns the basis
matrix\'s columns into rows, and its rows into columns.
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`Basis\<class_Basis\>\`)
:ref:\`🔗\<class_Basis_operator_neq_Basis\>\`

Returns `true`{.docutils .literal} if the components of both **Basis**
matrices are not equal.

**Note:** Due to floating-point precision errors, consider using
:ref:\`is_equal_approx()\<class_Basis_method_is_equal_approx\>\`
instead, which is more reliable.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **operator \***(right:
:ref:\`Basis\<class_Basis\>\`)
:ref:\`🔗\<class_Basis_operator_mul_Basis\>\`

Transforms (multiplies) the `right`{.docutils .literal} basis by this
basis.

This is the operation performed between parent and child
:ref:\`Node3D\<class_Node3D\>\`s.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **operator \***(right:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Basis_operator_mul_Vector3\>\`

Transforms (multiplies) the `right`{.docutils .literal} vector by this
basis, returning a :ref:\`Vector3\<class_Vector3\>\`.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **operator \***(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Basis_operator_mul_float\>\`

Multiplies all components of the **Basis** by the given
:ref:\`float\<class_float\>\`. This affects the basis\'s scale
uniformly, resizing all 3 axes by the `right`{.docutils .literal} value.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **operator \***(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_Basis_operator_mul_int\>\`

Multiplies all components of the **Basis** by the given
:ref:\`int\<class_int\>\`. This affects the basis\'s scale uniformly,
resizing all 3 axes by the `right`{.docutils .literal} value.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **operator /**(right:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Basis_operator_div_float\>\`

Divides all components of the **Basis** by the given
:ref:\`float\<class_float\>\`. This affects the basis\'s scale
uniformly, resizing all 3 axes by the `right`{.docutils .literal} value.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **operator /**(right:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_Basis_operator_div_int\>\`

Divides all components of the **Basis** by the given
:ref:\`int\<class_int\>\`. This affects the basis\'s scale uniformly,
resizing all 3 axes by the `right`{.docutils .literal} value.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`Basis\<class_Basis\>\`)
:ref:\`🔗\<class_Basis_operator_eq_Basis\>\`

Returns `true`{.docutils .literal} if the components of both **Basis**
matrices are exactly equal.

**Note:** Due to floating-point precision errors, consider using
:ref:\`is_equal_approx()\<class_Basis_method_is_equal_approx\>\`
instead, which is more reliable.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **operator \[\]**(index:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_Basis_operator_idx_int\>\`

Accesses each axis (column) of this basis by their index. Index
`0`{.docutils .literal} is the same as
:ref:\`x\<class_Basis_property_x\>\`, index `1`{.docutils .literal} is
the same as :ref:\`y\<class_Basis_property_y\>\`, and index
`2`{.docutils .literal} is the same as
:ref:\`z\<class_Basis_property_z\>\`.

**Note:** In C++, this operator accesses the rows of the basis matrix,
*not* the columns. For the same behavior as scripting languages, use the
`set_column`{.docutils .literal} and `get_column`{.docutils .literal}
methods.
:::
:::::::::::::::
::::::::::::::::
