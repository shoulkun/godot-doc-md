::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::::: {#rect2i .section}
[]{#class-rect2i}

# Rect2i

A 2D axis-aligned bounding box using integer coordinates.

:::: {#description .classref-introduction-group .section}
## Description

The **Rect2i** built-in :ref:\`Variant\<class_Variant\>\` type
represents an axis-aligned rectangle in a 2D space, using integer
coordinates. It is defined by its
:ref:\`position\<class_Rect2i_property_position\>\` and
:ref:\`size\<class_Rect2i_property_size\>\`, which are
:ref:\`Vector2i\<class_Vector2i\>\`. Because it does not rotate, it is
frequently used for fast overlap tests (see
:ref:\`intersects()\<class_Rect2i_method_intersects\>\`).

For floating-point coordinates, see :ref:\`Rect2\<class_Rect2\>\`.

**Note:** Negative values for
:ref:\`size\<class_Rect2i_property_size\>\` are not supported. With
negative size, most **Rect2i** methods do not work correctly. Use
:ref:\`abs()\<class_Rect2i_method_abs\>\` to get an equivalent
**Rect2i** with a non-negative size.

**Note:** In a boolean context, a **Rect2i** evaluates to
`false`{.docutils .literal} if both
:ref:\`position\<class_Rect2i_property_position\>\` and
:ref:\`size\<class_Rect2i_property_size\>\` are zero (equal to
:ref:\`Vector2i.ZERO\<class_Vector2i_constant_ZERO\>\`). Otherwise, it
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
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- ----------------------------------------------------- --------------------------------------
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`end\<class_Rect2i_property_end\>\`             `Vector2i(0, 0)`{.docutils .literal}
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`position\<class_Rect2i_property_position\>\`   `Vector2i(0, 0)`{.docutils .literal}
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`size\<class_Rect2i_property_size\>\`           `Vector2i(0, 0)`{.docutils .literal}
  ------------------------------------- ----------------------------------------------------- --------------------------------------
:::

::: {#constructors .classref-reftable-group .section}
## Constructors

  --------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Rect2i\<class_Rect2i\>\`   :ref:\`Rect2i\<class_Rect2i_constructor_Rect2i\>\`()
  :ref:\`Rect2i\<class_Rect2i\>\`   :ref:\`Rect2i\<class_Rect2i_constructor_Rect2i\>\`(from: :ref:\`Rect2i\<class_Rect2i\>\`)
  :ref:\`Rect2i\<class_Rect2i\>\`   :ref:\`Rect2i\<class_Rect2i_constructor_Rect2i\>\`(from: :ref:\`Rect2\<class_Rect2\>\`)
  :ref:\`Rect2i\<class_Rect2i\>\`   :ref:\`Rect2i\<class_Rect2i_constructor_Rect2i\>\`(position: :ref:\`Vector2i\<class_Vector2i\>\`, size: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`Rect2i\<class_Rect2i\>\`   :ref:\`Rect2i\<class_Rect2i_constructor_Rect2i\>\`(x: :ref:\`int\<class_int\>\`, y: :ref:\`int\<class_int\>\`, width: :ref:\`int\<class_int\>\`, height: :ref:\`int\<class_int\>\`)
  --------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Rect2i\<class_Rect2i\>\`       :ref:\`abs\<class_Rect2i_method_abs\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`           :ref:\`encloses\<class_Rect2i_method_encloses\>\`(b: :ref:\`Rect2i\<class_Rect2i\>\`) \|const\|
  :ref:\`Rect2i\<class_Rect2i\>\`       :ref:\`expand\<class_Rect2i_method_expand\>\`(to: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`get_area\<class_Rect2i_method_get_area\>\`() \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`   :ref:\`get_center\<class_Rect2i_method_get_center\>\`() \|const\|
  :ref:\`Rect2i\<class_Rect2i\>\`       :ref:\`grow\<class_Rect2i_method_grow\>\`(amount: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Rect2i\<class_Rect2i\>\`       :ref:\`grow_individual\<class_Rect2i_method_grow_individual\>\`(left: :ref:\`int\<class_int\>\`, top: :ref:\`int\<class_int\>\`, right: :ref:\`int\<class_int\>\`, bottom: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Rect2i\<class_Rect2i\>\`       :ref:\`grow_side\<class_Rect2i_method_grow_side\>\`(side: :ref:\`int\<class_int\>\`, amount: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`           :ref:\`has_area\<class_Rect2i_method_has_area\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`           :ref:\`has_point\<class_Rect2i_method_has_point\>\`(point: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`Rect2i\<class_Rect2i\>\`       :ref:\`intersection\<class_Rect2i_method_intersection\>\`(b: :ref:\`Rect2i\<class_Rect2i\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`           :ref:\`intersects\<class_Rect2i_method_intersects\>\`(b: :ref:\`Rect2i\<class_Rect2i\>\`) \|const\|
  :ref:\`Rect2i\<class_Rect2i\>\`       :ref:\`merge\<class_Rect2i_method_merge\>\`(b: :ref:\`Rect2i\<class_Rect2i\>\`) \|const\|
  ------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#operators .classref-reftable-group .section}
## Operators

  ----------------------------- --------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`operator !=\<class_Rect2i_operator_neq_Rect2i\>\`(right: :ref:\`Rect2i\<class_Rect2i\>\`)
  :ref:\`bool\<class_bool\>\`   :ref:\`operator ==\<class_Rect2i_operator_eq_Rect2i\>\`(right: :ref:\`Rect2i\<class_Rect2i\>\`)
  ----------------------------- --------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector2i\<class_Vector2i\>\` **end** = `Vector2i(0, 0)`{.docutils
.literal} :ref:\`🔗\<class_Rect2i_property_end\>\`

The ending point. This is usually the bottom-right corner of the
rectangle, and is equivalent to `position + size`{.docutils .literal}.
Setting this point affects the
:ref:\`size\<class_Rect2i_property_size\>\`.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **position** =
`Vector2i(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Rect2i_property_position\>\`

The origin point. This is usually the top-left corner of the rectangle.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **size** =
`Vector2i(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Rect2i_property_size\>\`

The rectangle\'s width and height, starting from
:ref:\`position\<class_Rect2i_property_position\>\`. Setting this value
also affects the :ref:\`end\<class_Rect2i_property_end\>\` point.

**Note:** It\'s recommended setting the width and height to non-negative
values, as most methods in Godot assume that the
:ref:\`position\<class_Rect2i_property_position\>\` is the top-left
corner, and the :ref:\`end\<class_Rect2i_property_end\>\` is the
bottom-right corner. To get an equivalent rectangle with non-negative
size, use :ref:\`abs()\<class_Rect2i_method_abs\>\`.
:::

------------------------------------------------------------------------

::: {#constructor-descriptions .classref-descriptions-group .section}
## Constructor Descriptions

:ref:\`Rect2i\<class_Rect2i\>\` **Rect2i**()
:ref:\`🔗\<class_Rect2i_constructor_Rect2i\>\`

Constructs a **Rect2i** with its
:ref:\`position\<class_Rect2i_property_position\>\` and
:ref:\`size\<class_Rect2i_property_size\>\` set to
:ref:\`Vector2i.ZERO\<class_Vector2i_constant_ZERO\>\`.

------------------------------------------------------------------------

:ref:\`Rect2i\<class_Rect2i\>\` **Rect2i**(from:
:ref:\`Rect2i\<class_Rect2i\>\`)

Constructs a **Rect2i** as a copy of the given **Rect2i**.

------------------------------------------------------------------------

:ref:\`Rect2i\<class_Rect2i\>\` **Rect2i**(from:
:ref:\`Rect2\<class_Rect2\>\`)

Constructs a **Rect2i** from a :ref:\`Rect2\<class_Rect2\>\`. The
floating-point coordinates are truncated.

------------------------------------------------------------------------

:ref:\`Rect2i\<class_Rect2i\>\` **Rect2i**(position:
:ref:\`Vector2i\<class_Vector2i\>\`, size:
:ref:\`Vector2i\<class_Vector2i\>\`)

Constructs a **Rect2i** by `position`{.docutils .literal} and
`size`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Rect2i\<class_Rect2i\>\` **Rect2i**(x: :ref:\`int\<class_int\>\`,
y: :ref:\`int\<class_int\>\`, width: :ref:\`int\<class_int\>\`, height:
:ref:\`int\<class_int\>\`)

Constructs a **Rect2i** by setting its
:ref:\`position\<class_Rect2i_property_position\>\` to (`x`{.docutils
.literal}, `y`{.docutils .literal}), and its
:ref:\`size\<class_Rect2i_property_size\>\` to (`width`{.docutils
.literal}, `height`{.docutils .literal}).
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Rect2i\<class_Rect2i\>\` **abs**() \|const\|
:ref:\`🔗\<class_Rect2i_method_abs\>\`

Returns a **Rect2i** equivalent to this rectangle, with its width and
height modified to be non-negative values, and with its
:ref:\`position\<class_Rect2i_property_position\>\` being the top-left
corner of the rectangle.

**Note:** It\'s recommended to use this method when
:ref:\`size\<class_Rect2i_property_size\>\` is negative, as most other
methods in Godot assume that the
:ref:\`position\<class_Rect2i_property_position\>\` is the top-left
corner, and the :ref:\`end\<class_Rect2i_property_end\>\` is the
bottom-right corner.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **encloses**(b:
:ref:\`Rect2i\<class_Rect2i\>\`) \|const\|
:ref:\`🔗\<class_Rect2i_method_encloses\>\`

Returns `true`{.docutils .literal} if this **Rect2i** completely
encloses another one.

------------------------------------------------------------------------

:ref:\`Rect2i\<class_Rect2i\>\` **expand**(to:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_Rect2i_method_expand\>\`

Returns a copy of this rectangle expanded to align the edges with the
given `to`{.docutils .literal} point, if necessary.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_area**() \|const\|
:ref:\`🔗\<class_Rect2i_method_get_area\>\`

Returns the rectangle\'s area. This is equivalent to
`size.x * size.y`{.docutils .literal}. See also
:ref:\`has_area()\<class_Rect2i_method_has_area\>\`.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **get_center**() \|const\|
:ref:\`🔗\<class_Rect2i_method_get_center\>\`

Returns the center point of the rectangle. This is the same as
`position + (size / 2)`{.docutils .literal}.

**Note:** If the :ref:\`size\<class_Rect2i_property_size\>\` is odd, the
result will be rounded towards
:ref:\`position\<class_Rect2i_property_position\>\`.

------------------------------------------------------------------------

:ref:\`Rect2i\<class_Rect2i\>\` **grow**(amount:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Rect2i_method_grow\>\`

Returns a copy of this rectangle extended on all sides by the given
`amount`{.docutils .literal}. A negative `amount`{.docutils .literal}
shrinks the rectangle instead. See also
:ref:\`grow_individual()\<class_Rect2i_method_grow_individual\>\` and
:ref:\`grow_side()\<class_Rect2i_method_grow_side\>\`.

------------------------------------------------------------------------

:ref:\`Rect2i\<class_Rect2i\>\` **grow_individual**(left:
:ref:\`int\<class_int\>\`, top: :ref:\`int\<class_int\>\`, right:
:ref:\`int\<class_int\>\`, bottom: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Rect2i_method_grow_individual\>\`

Returns a copy of this rectangle with its `left`{.docutils .literal},
`top`{.docutils .literal}, `right`{.docutils .literal}, and
`bottom`{.docutils .literal} sides extended by the given amounts.
Negative values shrink the sides, instead. See also
:ref:\`grow()\<class_Rect2i_method_grow\>\` and
:ref:\`grow_side()\<class_Rect2i_method_grow_side\>\`.

------------------------------------------------------------------------

:ref:\`Rect2i\<class_Rect2i\>\` **grow_side**(side:
:ref:\`int\<class_int\>\`, amount: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Rect2i_method_grow_side\>\`

Returns a copy of this rectangle with its `side`{.docutils .literal}
extended by the given `amount`{.docutils .literal} (see
:ref:\`Side\<enum_@GlobalScope_Side\>\` constants). A negative
`amount`{.docutils .literal} shrinks the rectangle, instead. See also
:ref:\`grow()\<class_Rect2i_method_grow\>\` and
:ref:\`grow_individual()\<class_Rect2i_method_grow_individual\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_area**() \|const\|
:ref:\`🔗\<class_Rect2i_method_has_area\>\`

Returns `true`{.docutils .literal} if this rectangle has positive width
and height. See also
:ref:\`get_area()\<class_Rect2i_method_get_area\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_point**(point:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_Rect2i_method_has_point\>\`

Returns `true`{.docutils .literal} if the rectangle contains the given
`point`{.docutils .literal}. By convention, points on the right and
bottom edges are **not** included.

**Note:** This method is not reliable for **Rect2i** with a *negative*
:ref:\`size\<class_Rect2i_property_size\>\`. Use
:ref:\`abs()\<class_Rect2i_method_abs\>\` first to get a valid
rectangle.

------------------------------------------------------------------------

:ref:\`Rect2i\<class_Rect2i\>\` **intersection**(b:
:ref:\`Rect2i\<class_Rect2i\>\`) \|const\|
:ref:\`🔗\<class_Rect2i_method_intersection\>\`

Returns the intersection between this rectangle and `b`{.docutils
.literal}. If the rectangles do not intersect, returns an empty
**Rect2i**.

**Note:** If you only need to know whether two rectangles are
overlapping, use
:ref:\`intersects()\<class_Rect2i_method_intersects\>\`, instead.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **intersects**(b:
:ref:\`Rect2i\<class_Rect2i\>\`) \|const\|
:ref:\`🔗\<class_Rect2i_method_intersects\>\`

Returns `true`{.docutils .literal} if this rectangle overlaps with the
`b`{.docutils .literal} rectangle. The edges of both rectangles are
excluded.

------------------------------------------------------------------------

:ref:\`Rect2i\<class_Rect2i\>\` **merge**(b:
:ref:\`Rect2i\<class_Rect2i\>\`) \|const\|
:ref:\`🔗\<class_Rect2i_method_merge\>\`

Returns a **Rect2i** that encloses both this rectangle and `b`{.docutils
.literal} around the edges. See also
:ref:\`encloses()\<class_Rect2i_method_encloses\>\`.
:::

------------------------------------------------------------------------

::: {#operator-descriptions .classref-descriptions-group .section}
## Operator Descriptions

:ref:\`bool\<class_bool\>\` **operator !=**(right:
:ref:\`Rect2i\<class_Rect2i\>\`)
:ref:\`🔗\<class_Rect2i_operator_neq_Rect2i\>\`

Returns `true`{.docutils .literal} if the
:ref:\`position\<class_Rect2i_property_position\>\` or
:ref:\`size\<class_Rect2i_property_size\>\` of both rectangles are not
equal.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **operator ==**(right:
:ref:\`Rect2i\<class_Rect2i\>\`)
:ref:\`🔗\<class_Rect2i_operator_eq_Rect2i\>\`

Returns `true`{.docutils .literal} if both
:ref:\`position\<class_Rect2i_property_position\>\` and
:ref:\`size\<class_Rect2i_property_size\>\` of the rectangles are equal,
respectively.
:::
::::::::::::::
:::::::::::::::
