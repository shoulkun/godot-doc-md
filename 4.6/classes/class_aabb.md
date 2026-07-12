::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::::: {#aabb .section}
[]{#class-aabb}

# AABB

A 3D axis-aligned bounding box.

:::: {#description .classref-introduction-group .section}
## Description

The **AABB** built-in :ref:\`Variant\<class_Variant\>\` type represents
an axis-aligned bounding box in a 3D space. It is defined by its
:ref:\`position\<class_AABB_property_position\>\` and
:ref:\`size\<class_AABB_property_size\>\`, which are
:ref:\`Vector3\<class_Vector3\>\`. It is frequently used for fast
overlap tests (see
:ref:\`intersects()\<class_AABB_method_intersects\>\`). Although
**AABB** itself is axis-aligned, it can be combined with
:ref:\`Transform3D\<class_Transform3D\>\` to represent a rotated or
skewed bounding box.

It uses floating-point coordinates. The 2D counterpart to **AABB** is
:ref:\`Rect2\<class_Rect2\>\`. There is no version of **AABB** that uses
integer coordinates.

**Note:** Negative values for :ref:\`size\<class_AABB_property_size\>\`
are not supported. With negative size, most **AABB** methods do not work
correctly. Use :ref:\`abs()\<class_AABB_method_abs\>\` to get an
equivalent **AABB** with a non-negative size.

**Note:** In a boolean context, an **AABB** evaluates to
`false`{.docutils .literal} if both
:ref:\`position\<class_AABB_property_position\>\` and
:ref:\`size\<class_AABB_property_size\>\` are zero (equal to
:ref:\`Vector3.ZERO\<class_Vector3_constant_ZERO\>\`). Otherwise, it
always evaluates to `true`{.docutils .literal}.

::: {.admonition .note}
Note

There are notable differences when using this API with C#. See
:ref:\`doc_c_sharp_differences\` for more information.
:::
::::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Math documentation index \<../tutorials/math/index\>\`
- :doc:\`Vector math \<../tutorials/math/vector_math\>\`
- :doc:\`Advanced vector math \<../tutorials/math/vectors_advanced\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- --------------------------------------------------- ----------------------------------------
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`end\<class_AABB_property_end\>\`             `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`position\<class_AABB_property_position\>\`   `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`size\<class_AABB_property_size\>\`           `Vector3(0, 0, 0)`{.docutils .literal}
  ----------------------------------- --------------------------------------------------- ----------------------------------------
:::

::: {#constructors .classref-reftable-group .section}
## Constructors

  ----------------------------- ------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`AABB\<class_AABB\>\`   :ref:\`AABB\<class_AABB_constructor_AABB\>\`()
  :ref:\`AABB\<class_AABB\>\`   :ref:\`AABB\<class_AABB_constructor_AABB\>\`(from: :ref:\`AABB\<class_AABB\>\`)
  :ref:\`AABB\<class_AABB\>\`   :ref:\`AABB\<class_AABB_constructor_AABB\>\`(position: :ref:\`Vector3\<class_Vector3\>\`, size: :ref:\`Vector3\<class_Vector3\>\`)
  ----------------------------- ------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`AABB\<class_AABB\>\`         :ref:\`abs\<class_AABB_method_abs\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`encloses\<class_AABB_method_encloses\>\`(with: :ref:\`AABB\<class_AABB\>\`) \|const\|
  :ref:\`AABB\<class_AABB\>\`         :ref:\`expand\<class_AABB_method_expand\>\`(to_point: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_center\<class_AABB_method_get_center\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_endpoint\<class_AABB_method_get_endpoint\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_longest_axis\<class_AABB_method_get_longest_axis\>\`() \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_longest_axis_index\<class_AABB_method_get_longest_axis_index\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`get_longest_axis_size\<class_AABB_method_get_longest_axis_size\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_shortest_axis\<class_AABB_method_get_shortest_axis\>\`() \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_shortest_axis_index\<class_AABB_method_get_shortest_axis_index\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`get_shortest_axis_size\<class_AABB_method_get_shortest_axis_size\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_support\<class_AABB_method_get_support\>\`(direction: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`get_volume\<class_AABB_method_get_volume\>\`() \|const\|
  :ref:\`AABB\<class_AABB\>\`         :ref:\`grow\<class_AABB_method_grow\>\`(by: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`has_point\<class_AABB_method_has_point\>\`(point: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`has_surface\<class_AABB_method_has_surface\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`has_volume\<class_AABB_method_has_volume\>\`() \|const\|
  :ref:\`AABB\<class_AABB\>\`         :ref:\`intersection\<class_AABB_method_intersection\>\`(with: :ref:\`AABB\<class_AABB\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`intersects\<class_AABB_method_intersects\>\`(with: :ref:\`AABB\<class_AABB\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`intersects_plane\<class_AABB_method_intersects_plane\>\`(plane: :ref:\`Plane\<class_Plane\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`   :ref:\`intersects_ray\<class_AABB_method_intersects_ray\>\`(from: :ref:\`Vector3\<class_Vector3\>\`, dir: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`   :ref:\`intersects_segment\<class_AABB_method_intersects_segment\>\`(from: :ref:\`Vector3\<class_Vector3\>\`, to: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_equal_approx\<class_AABB_method_is_equal_approx\>\`(aabb: :ref:\`AABB\<class_AABB\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_finite\<class_AABB_method_is_finite\>\`() \|const\|
  :ref:\`AABB\<class_AABB\>\`         :ref:\`merge\<class_AABB_method_merge\>\`(with: :ref:\`AABB\<class_AABB\>\`) \|const\|
  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  ----------------------------- ---------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`operator !=\<class_AABB_operator_neq_AABB\>\`(right: :ref:\`AABB\<class_AABB\>\`)
  :ref:\`AABB\<class_AABB\>\`   :ref:\`operator \*\<class_AABB_operator_mul_Transform3D\>\`(right: :ref:\`Transform3D\<class_Transform3D\>\`)
  :ref:\`bool\<class_bool\>\`   :ref:\`operator ==\<class_AABB_operator_eq_AABB\>\`(right: :ref:\`AABB\<class_AABB\>\`)
  ----------------------------- ---------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector3\<class_Vector3\>\` **end** = `Vector3(0, 0, 0)`{.docutils
.literal} :ref:\`🔗\<class_AABB_property_end\>\`

The ending point. This is usually the corner on the top-right and back
of the bounding box, and is equivalent to `position + size`{.docutils
.literal}. Setting this point affects the
:ref:\`size\<class_AABB_property_size\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **position** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_AABB_property_position\>\`

The origin point. This is usually the corner on the bottom-left and
forward of the bounding box.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **size** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_AABB_property_size\>\`

The bounding box\'s width, height, and depth starting from
:ref:\`position\<class_AABB_property_position\>\`. Setting this value
also affects the :ref:\`end\<class_AABB_property_end\>\` point.

**Note:** It\'s recommended setting the width, height, and depth to
non-negative values. This is because most methods in Godot assume that
the :ref:\`position\<class_AABB_property_position\>\` is the
bottom-left-forward corner, and the
:ref:\`end\<class_AABB_property_end\>\` is the top-right-back corner. To
get an equivalent bounding box with non-negative size, use
:ref:\`abs()\<class_AABB_method_abs\>\`.
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`AABB\<class_AABB\>\` **AABB**()
:ref:\`🔗\<class_AABB_constructor_AABB\>\`

Constructs an **AABB** with its
:ref:\`position\<class_AABB_property_position\>\` and
:ref:\`size\<class_AABB_property_size\>\` set to
:ref:\`Vector3.ZERO\<class_Vector3_constant_ZERO\>\`.

------------------------------------------------------------------------

:ref:\`AABB\<class_AABB\>\` **AABB**(from: :ref:\`AABB\<class_AABB\>\`)

Constructs an **AABB** as a copy of the given **AABB**.

------------------------------------------------------------------------

:ref:\`AABB\<class_AABB\>\` **AABB**(position:
:ref:\`Vector3\<class_Vector3\>\`, size:
:ref:\`Vector3\<class_Vector3\>\`)

Constructs an **AABB** by `position`{.docutils .literal} and
`size`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`AABB\<class_AABB\>\` **abs**() \|const\|
:ref:\`🔗\<class_AABB_method_abs\>\`

Returns an **AABB** equivalent to this bounding box, with its width,
height, and depth modified to be non-negative values.

**Note:** It\'s recommended to use this method when
:ref:\`size\<class_AABB_property_size\>\` is negative, as most other
methods in Godot assume that the
:ref:\`size\<class_AABB_property_size\>\`\'s components are greater than
`0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **encloses**(with:
:ref:\`AABB\<class_AABB\>\`) \|const\|
:ref:\`🔗\<class_AABB_method_encloses\>\`

Returns `true`{.docutils .literal} if this bounding box *completely*
encloses the `with`{.docutils .literal} box. The edges of both boxes are
included.

------------------------------------------------------------------------

:ref:\`AABB\<class_AABB\>\` **expand**(to_point:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_AABB_method_expand\>\`

Returns a copy of this bounding box expanded to align the edges with the
given `to_point`{.docutils .literal}, if necessary.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_center**() \|const\|
:ref:\`🔗\<class_AABB_method_get_center\>\`

Returns the center point of the bounding box. This is the same as
`position + (size / 2.0)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_endpoint**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AABB_method_get_endpoint\>\`

Returns the position of one of the 8 vertices that compose this bounding
box. With an `idx`{.docutils .literal} of `0`{.docutils .literal} this
is the same as :ref:\`position\<class_AABB_property_position\>\`, and an
`idx`{.docutils .literal} of `7`{.docutils .literal} is the same as
:ref:\`end\<class_AABB_property_end\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_longest_axis**() \|const\|
:ref:\`🔗\<class_AABB_method_get_longest_axis\>\`

Returns the longest normalized axis of this bounding box\'s
:ref:\`size\<class_AABB_property_size\>\`, as a
:ref:\`Vector3\<class_Vector3\>\`
(:ref:\`Vector3.RIGHT\<class_Vector3_constant_RIGHT\>\`,
:ref:\`Vector3.UP\<class_Vector3_constant_UP\>\`, or
:ref:\`Vector3.BACK\<class_Vector3_constant_BACK\>\`).

See also
:ref:\`get_longest_axis_index()\<class_AABB_method_get_longest_axis_index\>\`
and
:ref:\`get_longest_axis_size()\<class_AABB_method_get_longest_axis_size\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_longest_axis_index**() \|const\|
:ref:\`🔗\<class_AABB_method_get_longest_axis_index\>\`

Returns the index to the longest axis of this bounding box\'s
:ref:\`size\<class_AABB_property_size\>\` (see
:ref:\`Vector3.AXIS_X\<class_Vector3_constant_AXIS_X\>\`,
:ref:\`Vector3.AXIS_Y\<class_Vector3_constant_AXIS_Y\>\`, and
:ref:\`Vector3.AXIS_Z\<class_Vector3_constant_AXIS_Z\>\`).

For an example, see
:ref:\`get_longest_axis()\<class_AABB_method_get_longest_axis\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_longest_axis_size**() \|const\|
:ref:\`🔗\<class_AABB_method_get_longest_axis_size\>\`

Returns the longest dimension of this bounding box\'s
:ref:\`size\<class_AABB_property_size\>\`.

For an example, see
:ref:\`get_longest_axis()\<class_AABB_method_get_longest_axis\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_shortest_axis**() \|const\|
:ref:\`🔗\<class_AABB_method_get_shortest_axis\>\`

Returns the shortest normalized axis of this bounding box\'s
:ref:\`size\<class_AABB_property_size\>\`, as a
:ref:\`Vector3\<class_Vector3\>\`
(:ref:\`Vector3.RIGHT\<class_Vector3_constant_RIGHT\>\`,
:ref:\`Vector3.UP\<class_Vector3_constant_UP\>\`, or
:ref:\`Vector3.BACK\<class_Vector3_constant_BACK\>\`).

See also
:ref:\`get_shortest_axis_index()\<class_AABB_method_get_shortest_axis_index\>\`
and
:ref:\`get_shortest_axis_size()\<class_AABB_method_get_shortest_axis_size\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_shortest_axis_index**() \|const\|
:ref:\`🔗\<class_AABB_method_get_shortest_axis_index\>\`

Returns the index to the shortest axis of this bounding box\'s
:ref:\`size\<class_AABB_property_size\>\` (see
:ref:\`Vector3.AXIS_X\<class_Vector3_constant_AXIS_X\>\`,
:ref:\`Vector3.AXIS_Y\<class_Vector3_constant_AXIS_Y\>\`, and
:ref:\`Vector3.AXIS_Z\<class_Vector3_constant_AXIS_Z\>\`).

For an example, see
:ref:\`get_shortest_axis()\<class_AABB_method_get_shortest_axis\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_shortest_axis_size**() \|const\|
:ref:\`🔗\<class_AABB_method_get_shortest_axis_size\>\`

Returns the shortest dimension of this bounding box\'s
:ref:\`size\<class_AABB_property_size\>\`.

For an example, see
:ref:\`get_shortest_axis()\<class_AABB_method_get_shortest_axis\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_support**(direction:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_AABB_method_get_support\>\`

Returns the vertex\'s position of this bounding box that\'s the farthest
in the given direction. This point is commonly known as the support
point in collision detection algorithms.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_volume**() \|const\|
:ref:\`🔗\<class_AABB_method_get_volume\>\`

Returns the bounding box\'s volume. This is equivalent to
`size.x * size.y * size.z`{.docutils .literal}. See also
:ref:\`has_volume()\<class_AABB_method_has_volume\>\`.

------------------------------------------------------------------------

:ref:\`AABB\<class_AABB\>\` **grow**(by: :ref:\`float\<class_float\>\`)
\|const\| :ref:\`🔗\<class_AABB_method_grow\>\`

Returns a copy of this bounding box extended on all sides by the given
amount `by`{.docutils .literal}. A negative amount shrinks the box
instead.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_point**(point:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_AABB_method_has_point\>\`

Returns `true`{.docutils .literal} if the bounding box contains the
given `point`{.docutils .literal}. By convention, points exactly on the
right, top, and front sides are **not** included.

**Note:** This method is not reliable for **AABB** with a *negative*
:ref:\`size\<class_AABB_property_size\>\`. Use
:ref:\`abs()\<class_AABB_method_abs\>\` first to get a valid bounding
box.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_surface**() \|const\|
:ref:\`🔗\<class_AABB_method_has_surface\>\`

Returns `true`{.docutils .literal} if this bounding box has a surface or
a length, that is, at least one component of
:ref:\`size\<class_AABB_property_size\>\` is greater than `0`{.docutils
.literal}. Otherwise, returns `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_volume**() \|const\|
:ref:\`🔗\<class_AABB_method_has_volume\>\`

Returns `true`{.docutils .literal} if this bounding box\'s width,
height, and depth are all positive. See also
:ref:\`get_volume()\<class_AABB_method_get_volume\>\`.

------------------------------------------------------------------------

:ref:\`AABB\<class_AABB\>\` **intersection**(with:
:ref:\`AABB\<class_AABB\>\`) \|const\|
:ref:\`🔗\<class_AABB_method_intersection\>\`

Returns the intersection between this bounding box and `with`{.docutils
.literal}. If the boxes do not intersect, returns an empty **AABB**. If
the boxes intersect at the edge, returns a flat **AABB** with no volume
(see :ref:\`has_surface()\<class_AABB_method_has_surface\>\` and
:ref:\`has_volume()\<class_AABB_method_has_volume\>\`).

**Note:** If you only need to know whether two bounding boxes are
intersecting, use :ref:\`intersects()\<class_AABB_method_intersects\>\`,
instead.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **intersects**(with:
:ref:\`AABB\<class_AABB\>\`) \|const\|
:ref:\`🔗\<class_AABB_method_intersects\>\`

Returns `true`{.docutils .literal} if this bounding box overlaps with
the box `with`{.docutils .literal}. The edges of both boxes are *always*
excluded.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **intersects_plane**(plane:
:ref:\`Plane\<class_Plane\>\`) \|const\|
:ref:\`🔗\<class_AABB_method_intersects_plane\>\`

Returns `true`{.docutils .literal} if this bounding box is on both sides
of the given `plane`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **intersects_ray**(from:
:ref:\`Vector3\<class_Vector3\>\`, dir:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_AABB_method_intersects_ray\>\`

Returns the first point where this bounding box and the given ray
intersect, as a :ref:\`Vector3\<class_Vector3\>\`. If no intersection
occurs, returns `null`{.docutils .literal}.

The ray begin at `from`{.docutils .literal}, faces `dir`{.docutils
.literal} and extends towards infinity.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **intersects_segment**(from:
:ref:\`Vector3\<class_Vector3\>\`, to:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_AABB_method_intersects_segment\>\`

Returns the first point where this bounding box and the given segment
intersect, as a :ref:\`Vector3\<class_Vector3\>\`. If no intersection
occurs, returns `null`{.docutils .literal}.

The segment begins at `from`{.docutils .literal} and ends at
`to`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_equal_approx**(aabb:
:ref:\`AABB\<class_AABB\>\`) \|const\|
:ref:\`🔗\<class_AABB_method_is_equal_approx\>\`

Returns `true`{.docutils .literal} if this bounding box and
`aabb`{.docutils .literal} are approximately equal, by calling
:ref:\`Vector3.is_equal_approx()\<class_Vector3_method_is_equal_approx\>\`
on the :ref:\`position\<class_AABB_property_position\>\` and the
:ref:\`size\<class_AABB_property_size\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_finite**() \|const\|
:ref:\`🔗\<class_AABB_method_is_finite\>\`

Returns `true`{.docutils .literal} if this bounding box\'s values are
finite, by calling
:ref:\`Vector3.is_finite()\<class_Vector3_method_is_finite\>\` on the
:ref:\`position\<class_AABB_property_position\>\` and the
:ref:\`size\<class_AABB_property_size\>\`.

------------------------------------------------------------------------

:ref:\`AABB\<class_AABB\>\` **merge**(with: :ref:\`AABB\<class_AABB\>\`)
\|const\| :ref:\`🔗\<class_AABB_method_merge\>\`

Returns an **AABB** that encloses both this bounding box and
`with`{.docutils .literal} around the edges. See also
:ref:\`encloses()\<class_AABB_method_encloses\>\`.
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`AABB\<class_AABB\>\`) :ref:\`🔗\<class_AABB_operator_neq_AABB\>\`

Returns `true`{.docutils .literal} if the
:ref:\`position\<class_AABB_property_position\>\` or
:ref:\`size\<class_AABB_property_size\>\` of both bounding boxes are not
equal.

**Note:** Due to floating-point precision errors, consider using
:ref:\`is_equal_approx()\<class_AABB_method_is_equal_approx\>\` instead,
which is more reliable.

------------------------------------------------------------------------

:ref:\`AABB\<class_AABB\>\` **operator \***(right:
:ref:\`Transform3D\<class_Transform3D\>\`)
:ref:\`🔗\<class_AABB_operator_mul_Transform3D\>\`

Inversely transforms (multiplies) the **AABB** by the given
:ref:\`Transform3D\<class_Transform3D\>\` transformation matrix, under
the assumption that the transformation basis is orthonormal (i.e.
rotation/reflection is fine, scaling/skew is not).

`aabb * transform`{.docutils .literal} is equivalent to
`transform.inverse() * aabb`{.docutils .literal}. See
:ref:\`Transform3D.inverse()\<class_Transform3D_method_inverse\>\`.

For transforming by inverse of an affine transformation (e.g. with
scaling) `transform.affine_inverse() * aabb`{.docutils .literal} can be
used instead. See
:ref:\`Transform3D.affine_inverse()\<class_Transform3D_method_affine_inverse\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`AABB\<class_AABB\>\`) :ref:\`🔗\<class_AABB_operator_eq_AABB\>\`

Returns `true`{.docutils .literal} if both
:ref:\`position\<class_AABB_property_position\>\` and
:ref:\`size\<class_AABB_property_size\>\` of the bounding boxes are
exactly equal, respectively.

**Note:** Due to floating-point precision errors, consider using
:ref:\`is_equal_approx()\<class_AABB_method_is_equal_approx\>\` instead,
which is more reliable.
:::
::::::::::::::
:::::::::::::::
