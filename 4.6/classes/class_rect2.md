::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::::: {#rect2 .section}
[]{#class-rect2}

# Rect2

A 2D axis-aligned bounding box using floating-point coordinates.

:::: {#description .classref-introduction-group .section}
## Description

The **Rect2** built-in :ref:\`Variant\<class_Variant\>\` type represents
an axis-aligned rectangle in a 2D space. It is defined by its
:ref:\`position\<class_Rect2_property_position\>\` and
:ref:\`size\<class_Rect2_property_size\>\`, which are
:ref:\`Vector2\<class_Vector2\>\`. It is frequently used for fast
overlap tests (see
:ref:\`intersects()\<class_Rect2_method_intersects\>\`). Although
**Rect2** itself is axis-aligned, it can be combined with
:ref:\`Transform2D\<class_Transform2D\>\` to represent a rotated or
skewed rectangle.

For integer coordinates, use :ref:\`Rect2i\<class_Rect2i\>\`. The 3D
equivalent to **Rect2** is :ref:\`AABB\<class_AABB\>\`.

**Note:** Negative values for :ref:\`size\<class_Rect2_property_size\>\`
are not supported. With negative size, most **Rect2** methods do not
work correctly. Use :ref:\`abs()\<class_Rect2_method_abs\>\` to get an
equivalent **Rect2** with a non-negative size.

**Note:** In a boolean context, a **Rect2** evaluates to
`false`{.docutils .literal} if both
:ref:\`position\<class_Rect2_property_position\>\` and
:ref:\`size\<class_Rect2_property_size\>\` are zero (equal to
:ref:\`Vector2.ZERO\<class_Vector2_constant_ZERO\>\`). Otherwise, it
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

  ----------------------------------- ---------------------------------------------------- -------------------------------------
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`end\<class_Rect2_property_end\>\`             `Vector2(0, 0)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`position\<class_Rect2_property_position\>\`   `Vector2(0, 0)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`size\<class_Rect2_property_size\>\`           `Vector2(0, 0)`{.docutils .literal}
  ----------------------------------- ---------------------------------------------------- -------------------------------------
:::

::: {#constructors .classref-reftable-group .section}
## Constructors

  ------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Rect2\<class_Rect2\>\`   :ref:\`Rect2\<class_Rect2_constructor_Rect2\>\`()
  :ref:\`Rect2\<class_Rect2\>\`   :ref:\`Rect2\<class_Rect2_constructor_Rect2\>\`(from: :ref:\`Rect2\<class_Rect2\>\`)
  :ref:\`Rect2\<class_Rect2\>\`   :ref:\`Rect2\<class_Rect2_constructor_Rect2\>\`(from: :ref:\`Rect2i\<class_Rect2i\>\`)
  :ref:\`Rect2\<class_Rect2\>\`   :ref:\`Rect2\<class_Rect2_constructor_Rect2\>\`(position: :ref:\`Vector2\<class_Vector2\>\`, size: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`Rect2\<class_Rect2\>\`   :ref:\`Rect2\<class_Rect2_constructor_Rect2\>\`(x: :ref:\`float\<class_float\>\`, y: :ref:\`float\<class_float\>\`, width: :ref:\`float\<class_float\>\`, height: :ref:\`float\<class_float\>\`)
  ------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Rect2\<class_Rect2\>\`       :ref:\`abs\<class_Rect2_method_abs\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`encloses\<class_Rect2_method_encloses\>\`(b: :ref:\`Rect2\<class_Rect2\>\`) \|const\|
  :ref:\`Rect2\<class_Rect2\>\`       :ref:\`expand\<class_Rect2_method_expand\>\`(to: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`get_area\<class_Rect2_method_get_area\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_center\<class_Rect2_method_get_center\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_support\<class_Rect2_method_get_support\>\`(direction: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Rect2\<class_Rect2\>\`       :ref:\`grow\<class_Rect2_method_grow\>\`(amount: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Rect2\<class_Rect2\>\`       :ref:\`grow_individual\<class_Rect2_method_grow_individual\>\`(left: :ref:\`float\<class_float\>\`, top: :ref:\`float\<class_float\>\`, right: :ref:\`float\<class_float\>\`, bottom: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Rect2\<class_Rect2\>\`       :ref:\`grow_side\<class_Rect2_method_grow_side\>\`(side: :ref:\`int\<class_int\>\`, amount: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`has_area\<class_Rect2_method_has_area\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`has_point\<class_Rect2_method_has_point\>\`(point: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Rect2\<class_Rect2\>\`       :ref:\`intersection\<class_Rect2_method_intersection\>\`(b: :ref:\`Rect2\<class_Rect2\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`intersects\<class_Rect2_method_intersects\>\`(b: :ref:\`Rect2\<class_Rect2\>\`, include_borders: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_equal_approx\<class_Rect2_method_is_equal_approx\>\`(rect: :ref:\`Rect2\<class_Rect2\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_finite\<class_Rect2_method_is_finite\>\`() \|const\|
  :ref:\`Rect2\<class_Rect2\>\`       :ref:\`merge\<class_Rect2_method_merge\>\`(b: :ref:\`Rect2\<class_Rect2\>\`) \|const\|
  ----------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  ------------------------------- ----------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`     :ref:\`operator !=\<class_Rect2_operator_neq_Rect2\>\`(right: :ref:\`Rect2\<class_Rect2\>\`)
  :ref:\`Rect2\<class_Rect2\>\`   :ref:\`operator \*\<class_Rect2_operator_mul_Transform2D\>\`(right: :ref:\`Transform2D\<class_Transform2D\>\`)
  :ref:\`bool\<class_bool\>\`     :ref:\`operator ==\<class_Rect2_operator_eq_Rect2\>\`(right: :ref:\`Rect2\<class_Rect2\>\`)
  ------------------------------- ----------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector2\<class_Vector2\>\` **end** = `Vector2(0, 0)`{.docutils
.literal} :ref:\`🔗\<class_Rect2_property_end\>\`

The ending point. This is usually the bottom-right corner of the
rectangle, and is equivalent to `position + size`{.docutils .literal}.
Setting this point affects the
:ref:\`size\<class_Rect2_property_size\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **position** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Rect2_property_position\>\`

The origin point. This is usually the top-left corner of the rectangle.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **size** = `Vector2(0, 0)`{.docutils
.literal} :ref:\`🔗\<class_Rect2_property_size\>\`

The rectangle\'s width and height, starting from
:ref:\`position\<class_Rect2_property_position\>\`. Setting this value
also affects the :ref:\`end\<class_Rect2_property_end\>\` point.

**Note:** It\'s recommended setting the width and height to non-negative
values, as most methods in Godot assume that the
:ref:\`position\<class_Rect2_property_position\>\` is the top-left
corner, and the :ref:\`end\<class_Rect2_property_end\>\` is the
bottom-right corner. To get an equivalent rectangle with non-negative
size, use :ref:\`abs()\<class_Rect2_method_abs\>\`.
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`Rect2\<class_Rect2\>\` **Rect2**()
:ref:\`🔗\<class_Rect2_constructor_Rect2\>\`

Constructs a **Rect2** with its
:ref:\`position\<class_Rect2_property_position\>\` and
:ref:\`size\<class_Rect2_property_size\>\` set to
:ref:\`Vector2.ZERO\<class_Vector2_constant_ZERO\>\`.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **Rect2**(from:
:ref:\`Rect2\<class_Rect2\>\`)

Constructs a **Rect2** as a copy of the given **Rect2**.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **Rect2**(from:
:ref:\`Rect2i\<class_Rect2i\>\`)

Constructs a **Rect2** from a :ref:\`Rect2i\<class_Rect2i\>\`.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **Rect2**(position:
:ref:\`Vector2\<class_Vector2\>\`, size:
:ref:\`Vector2\<class_Vector2\>\`)

Constructs a **Rect2** by `position`{.docutils .literal} and
`size`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **Rect2**(x:
:ref:\`float\<class_float\>\`, y: :ref:\`float\<class_float\>\`, width:
:ref:\`float\<class_float\>\`, height: :ref:\`float\<class_float\>\`)

Constructs a **Rect2** by setting its
:ref:\`position\<class_Rect2_property_position\>\` to (`x`{.docutils
.literal}, `y`{.docutils .literal}), and its
:ref:\`size\<class_Rect2_property_size\>\` to (`width`{.docutils
.literal}, `height`{.docutils .literal}).
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Rect2\<class_Rect2\>\` **abs**() \|const\|
:ref:\`🔗\<class_Rect2_method_abs\>\`

Returns a **Rect2** equivalent to this rectangle, with its width and
height modified to be non-negative values, and with its
:ref:\`position\<class_Rect2_property_position\>\` being the top-left
corner of the rectangle.

**Note:** It\'s recommended to use this method when
:ref:\`size\<class_Rect2_property_size\>\` is negative, as most other
methods in Godot assume that the
:ref:\`position\<class_Rect2_property_position\>\` is the top-left
corner, and the :ref:\`end\<class_Rect2_property_end\>\` is the
bottom-right corner.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **encloses**(b:
:ref:\`Rect2\<class_Rect2\>\`) \|const\|
:ref:\`🔗\<class_Rect2_method_encloses\>\`

Returns `true`{.docutils .literal} if this rectangle *completely*
encloses the `b`{.docutils .literal} rectangle.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **expand**(to:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Rect2_method_expand\>\`

Returns a copy of this rectangle expanded to align the edges with the
given `to`{.docutils .literal} point, if necessary.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_area**() \|const\|
:ref:\`🔗\<class_Rect2_method_get_area\>\`

Returns the rectangle\'s area. This is equivalent to
`size.x * size.y`{.docutils .literal}. See also
:ref:\`has_area()\<class_Rect2_method_has_area\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_center**() \|const\|
:ref:\`🔗\<class_Rect2_method_get_center\>\`

Returns the center point of the rectangle. This is the same as
`position + (size / 2.0)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_support**(direction:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Rect2_method_get_support\>\`

Returns the vertex\'s position of this rect that\'s the farthest in the
given direction. This point is commonly known as the support point in
collision detection algorithms.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **grow**(amount:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Rect2_method_grow\>\`

Returns a copy of this rectangle extended on all sides by the given
`amount`{.docutils .literal}. A negative `amount`{.docutils .literal}
shrinks the rectangle instead. See also
:ref:\`grow_individual()\<class_Rect2_method_grow_individual\>\` and
:ref:\`grow_side()\<class_Rect2_method_grow_side\>\`.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **grow_individual**(left:
:ref:\`float\<class_float\>\`, top: :ref:\`float\<class_float\>\`,
right: :ref:\`float\<class_float\>\`, bottom:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Rect2_method_grow_individual\>\`

Returns a copy of this rectangle with its `left`{.docutils .literal},
`top`{.docutils .literal}, `right`{.docutils .literal}, and
`bottom`{.docutils .literal} sides extended by the given amounts.
Negative values shrink the sides, instead. See also
:ref:\`grow()\<class_Rect2_method_grow\>\` and
:ref:\`grow_side()\<class_Rect2_method_grow_side\>\`.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **grow_side**(side:
:ref:\`int\<class_int\>\`, amount: :ref:\`float\<class_float\>\`)
\|const\| :ref:\`🔗\<class_Rect2_method_grow_side\>\`

Returns a copy of this rectangle with its `side`{.docutils .literal}
extended by the given `amount`{.docutils .literal} (see
:ref:\`Side\<enum_@GlobalScope_Side\>\` constants). A negative
`amount`{.docutils .literal} shrinks the rectangle, instead. See also
:ref:\`grow()\<class_Rect2_method_grow\>\` and
:ref:\`grow_individual()\<class_Rect2_method_grow_individual\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_area**() \|const\|
:ref:\`🔗\<class_Rect2_method_has_area\>\`

Returns `true`{.docutils .literal} if this rectangle has positive width
and height. See also :ref:\`get_area()\<class_Rect2_method_get_area\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_point**(point:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Rect2_method_has_point\>\`

Returns `true`{.docutils .literal} if the rectangle contains the given
`point`{.docutils .literal}. By convention, points on the right and
bottom edges are **not** included.

**Note:** This method is not reliable for **Rect2** with a *negative*
:ref:\`size\<class_Rect2_property_size\>\`. Use
:ref:\`abs()\<class_Rect2_method_abs\>\` first to get a valid rectangle.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **intersection**(b:
:ref:\`Rect2\<class_Rect2\>\`) \|const\|
:ref:\`🔗\<class_Rect2_method_intersection\>\`

Returns the intersection between this rectangle and `b`{.docutils
.literal}. If the rectangles do not intersect, returns an empty
**Rect2**.

**Note:** If you only need to know whether two rectangles are
overlapping, use :ref:\`intersects()\<class_Rect2_method_intersects\>\`,
instead.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **intersects**(b:
:ref:\`Rect2\<class_Rect2\>\`, include_borders:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Rect2_method_intersects\>\`

Returns `true`{.docutils .literal} if this rectangle overlaps with the
`b`{.docutils .literal} rectangle. The edges of both rectangles are
excluded, unless `include_borders`{.docutils .literal} is
`true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_equal_approx**(rect:
:ref:\`Rect2\<class_Rect2\>\`) \|const\|
:ref:\`🔗\<class_Rect2_method_is_equal_approx\>\`

Returns `true`{.docutils .literal} if this rectangle and
`rect`{.docutils .literal} are approximately equal, by calling
:ref:\`Vector2.is_equal_approx()\<class_Vector2_method_is_equal_approx\>\`
on the :ref:\`position\<class_Rect2_property_position\>\` and the
:ref:\`size\<class_Rect2_property_size\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_finite**() \|const\|
:ref:\`🔗\<class_Rect2_method_is_finite\>\`

Returns `true`{.docutils .literal} if this rectangle\'s values are
finite, by calling
:ref:\`Vector2.is_finite()\<class_Vector2_method_is_finite\>\` on the
:ref:\`position\<class_Rect2_property_position\>\` and the
:ref:\`size\<class_Rect2_property_size\>\`.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **merge**(b:
:ref:\`Rect2\<class_Rect2\>\`) \|const\|
:ref:\`🔗\<class_Rect2_method_merge\>\`

Returns a **Rect2** that encloses both this rectangle and `b`{.docutils
.literal} around the edges. See also
:ref:\`encloses()\<class_Rect2_method_encloses\>\`.
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`Rect2\<class_Rect2\>\`)
:ref:\`🔗\<class_Rect2_operator_neq_Rect2\>\`

Returns `true`{.docutils .literal} if the
:ref:\`position\<class_Rect2_property_position\>\` or
:ref:\`size\<class_Rect2_property_size\>\` of both rectangles are not
equal.

**Note:** Due to floating-point precision errors, consider using
:ref:\`is_equal_approx()\<class_Rect2_method_is_equal_approx\>\`
instead, which is more reliable.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **operator \***(right:
:ref:\`Transform2D\<class_Transform2D\>\`)
:ref:\`🔗\<class_Rect2_operator_mul_Transform2D\>\`

Inversely transforms (multiplies) the **Rect2** by the given
:ref:\`Transform2D\<class_Transform2D\>\` transformation matrix, under
the assumption that the transformation basis is orthonormal (i.e.
rotation/reflection is fine, scaling/skew is not).

`rect * transform`{.docutils .literal} is equivalent to
`transform.inverse() * rect`{.docutils .literal}. See
:ref:\`Transform2D.inverse()\<class_Transform2D_method_inverse\>\`.

For transforming by inverse of an affine transformation (e.g. with
scaling) `transform.affine_inverse() * rect`{.docutils .literal} can be
used instead. See
:ref:\`Transform2D.affine_inverse()\<class_Transform2D_method_affine_inverse\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`Rect2\<class_Rect2\>\`)
:ref:\`🔗\<class_Rect2_operator_eq_Rect2\>\`

Returns `true`{.docutils .literal} if both
:ref:\`position\<class_Rect2_property_position\>\` and
:ref:\`size\<class_Rect2_property_size\>\` of the rectangles are exactly
equal, respectively.

**Note:** Due to floating-point precision errors, consider using
:ref:\`is_equal_approx()\<class_Rect2_method_is_equal_approx\>\`
instead, which is more reliable.
:::
::::::::::::::
:::::::::::::::
