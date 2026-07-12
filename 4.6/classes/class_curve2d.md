::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#curve2d .section}
[]{#class-curve2d}

# Curve2D

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Describes a Bézier curve in 2D space.

::: {#description .classref-introduction-group .section}
## Description

This class describes a Bézier curve in 2D space. It is mainly used to
give a shape to a :ref:\`Path2D\<class_Path2D\>\`, but can be manually
sampled for other purposes.

It keeps a cache of precalculated points along the curve, to speed up
further calculations.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ---------------------------------------------------------------- ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`bake_interval\<class_Curve2D_property_bake_interval\>\`   `5.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`point_count\<class_Curve2D_property_point_count\>\`       `0`{.docutils .literal}
  ------------------------------- ---------------------------------------------------------------- ---------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                  :ref:\`add_point\<class_Curve2D_method_add_point\>\`(position: :ref:\`Vector2\<class_Vector2\>\`, in: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0), out: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0), index: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                  :ref:\`clear_points\<class_Curve2D_method_clear_points\>\`()
  :ref:\`float\<class_float\>\`                             :ref:\`get_baked_length\<class_Curve2D_method_get_baked_length\>\`() \|const\|
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`get_baked_points\<class_Curve2D_method_get_baked_points\>\`() \|const\|
  :ref:\`float\<class_float\>\`                             :ref:\`get_closest_offset\<class_Curve2D_method_get_closest_offset\>\`(to_point: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                         :ref:\`get_closest_point\<class_Curve2D_method_get_closest_point\>\`(to_point: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                         :ref:\`get_point_in\<class_Curve2D_method_get_point_in\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                         :ref:\`get_point_out\<class_Curve2D_method_get_point_out\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                         :ref:\`get_point_position\<class_Curve2D_method_get_point_position\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                  :ref:\`remove_point\<class_Curve2D_method_remove_point\>\`(idx: :ref:\`int\<class_int\>\`)
  :ref:\`Vector2\<class_Vector2\>\`                         :ref:\`sample\<class_Curve2D_method_sample\>\`(idx: :ref:\`int\<class_int\>\`, t: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                         :ref:\`sample_baked\<class_Curve2D_method_sample_baked\>\`(offset: :ref:\`float\<class_float\>\` = 0.0, cubic: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`Transform2D\<class_Transform2D\>\`                 :ref:\`sample_baked_with_rotation\<class_Curve2D_method_sample_baked_with_rotation\>\`(offset: :ref:\`float\<class_float\>\` = 0.0, cubic: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                         :ref:\`samplef\<class_Curve2D_method_samplef\>\`(fofs: :ref:\`float\<class_float\>\`) \|const\|
  \|void\|                                                  :ref:\`set_point_in\<class_Curve2D_method_set_point_in\>\`(idx: :ref:\`int\<class_int\>\`, position: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                  :ref:\`set_point_out\<class_Curve2D_method_set_point_out\>\`(idx: :ref:\`int\<class_int\>\`, position: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                  :ref:\`set_point_position\<class_Curve2D_method_set_point_position\>\`(idx: :ref:\`int\<class_int\>\`, position: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`tessellate\<class_Curve2D_method_tessellate\>\`(max_stages: :ref:\`int\<class_int\>\` = 5, tolerance_degrees: :ref:\`float\<class_float\>\` = 4) \|const\|
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`tessellate_even_length\<class_Curve2D_method_tessellate_even_length\>\`(max_stages: :ref:\`int\<class_int\>\` = 5, tolerance_length: :ref:\`float\<class_float\>\` = 20.0) \|const\|
  --------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **bake_interval** = `5.0`{.docutils
.literal} :ref:\`🔗\<class_Curve2D_property_bake_interval\>\`

- \|void\| **set_bake_interval**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_bake_interval**()

The distance in pixels between two adjacent cached points. Changing it
forces the cache to be recomputed the next time the
:ref:\`get_baked_points()\<class_Curve2D_method_get_baked_points\>\` or
:ref:\`get_baked_length()\<class_Curve2D_method_get_baked_length\>\`
function is called. The smaller the distance, the more points in the
cache and the more memory it will consume, so use with care.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **point_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_Curve2D_property_point_count\>\`

- \|void\| **set_point_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_point_count**()

The number of points describing the curve.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_point**(position: :ref:\`Vector2\<class_Vector2\>\`, in:
:ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0), out:
:ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0), index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_Curve2D_method_add_point\>\`

Adds a point with the specified `position`{.docutils .literal} relative
to the curve\'s own position, with control points `in`{.docutils
.literal} and `out`{.docutils .literal}. Appends the new point at the
end of the point list.

If `index`{.docutils .literal} is given, the new point is inserted
before the existing point identified by index `index`{.docutils
.literal}. Every existing point starting from `index`{.docutils
.literal} is shifted further down the list of points. The index must be
greater than or equal to `0`{.docutils .literal} and must not exceed the
number of existing points in the line. See
:ref:\`point_count\<class_Curve2D_property_point_count\>\`.

------------------------------------------------------------------------

\|void\| **clear_points**()
:ref:\`🔗\<class_Curve2D_method_clear_points\>\`

Removes all points from the curve.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_baked_length**() \|const\|
:ref:\`🔗\<class_Curve2D_method_get_baked_length\>\`

Returns the total length of the curve, based on the cached points. Given
enough density (see
:ref:\`bake_interval\<class_Curve2D_property_bake_interval\>\`), it
should be approximate enough.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**get_baked_points**() \|const\|
:ref:\`🔗\<class_Curve2D_method_get_baked_points\>\`

Returns the cache of points as a
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_closest_offset**(to_point:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Curve2D_method_get_closest_offset\>\`

Returns the closest offset to `to_point`{.docutils .literal}. This
offset is meant to be used in
:ref:\`sample_baked()\<class_Curve2D_method_sample_baked\>\`.

`to_point`{.docutils .literal} must be in this curve\'s local space.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_closest_point**(to_point:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Curve2D_method_get_closest_point\>\`

Returns the closest point on baked segments (in curve\'s local space) to
`to_point`{.docutils .literal}.

`to_point`{.docutils .literal} must be in this curve\'s local space.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_point_in**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Curve2D_method_get_point_in\>\`

Returns the position of the control point leading to the vertex
`idx`{.docutils .literal}. The returned position is relative to the
vertex `idx`{.docutils .literal}. If the index is out of bounds, the
function sends an error to the console, and returns `(0, 0)`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_point_out**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Curve2D_method_get_point_out\>\`

Returns the position of the control point leading out of the vertex
`idx`{.docutils .literal}. The returned position is relative to the
vertex `idx`{.docutils .literal}. If the index is out of bounds, the
function sends an error to the console, and returns `(0, 0)`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_point_position**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Curve2D_method_get_point_position\>\`

Returns the position of the vertex `idx`{.docutils .literal}. If the
index is out of bounds, the function sends an error to the console, and
returns `(0, 0)`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **remove_point**(idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Curve2D_method_remove_point\>\`

Deletes the point `idx`{.docutils .literal} from the curve. Sends an
error to the console if `idx`{.docutils .literal} is out of bounds.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **sample**(idx:
:ref:\`int\<class_int\>\`, t: :ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Curve2D_method_sample\>\`

Returns the position between the vertex `idx`{.docutils .literal} and
the vertex `idx + 1`{.docutils .literal}, where `t`{.docutils .literal}
controls if the point is the first vertex (`t = 0.0`{.docutils
.literal}), the last vertex (`t = 1.0`{.docutils .literal}), or in
between. Values of `t`{.docutils .literal} outside the range
(`0.0 <= t <= 1.0`{.docutils .literal}) give strange, but predictable
results.

If `idx`{.docutils .literal} is out of bounds it is truncated to the
first or last vertex, and `t`{.docutils .literal} is ignored. If the
curve has no points, the function sends an error to the console, and
returns `(0, 0)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **sample_baked**(offset:
:ref:\`float\<class_float\>\` = 0.0, cubic: :ref:\`bool\<class_bool\>\`
= false) \|const\| :ref:\`🔗\<class_Curve2D_method_sample_baked\>\`

Returns a point within the curve at position `offset`{.docutils
.literal}, where `offset`{.docutils .literal} is measured as a pixel
distance along the curve.

To do that, it finds the two cached points where the `offset`{.docutils
.literal} lies between, then interpolates the values. This interpolation
is cubic if `cubic`{.docutils .literal} is set to `true`{.docutils
.literal}, or linear if set to `false`{.docutils .literal}.

Cubic interpolation tends to follow the curves better, but linear is
faster (and often, precise enough).

------------------------------------------------------------------------

:ref:\`Transform2D\<class_Transform2D\>\`
**sample_baked_with_rotation**(offset: :ref:\`float\<class_float\>\` =
0.0, cubic: :ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Curve2D_method_sample_baked_with_rotation\>\`

Similar to :ref:\`sample_baked()\<class_Curve2D_method_sample_baked\>\`,
but returns :ref:\`Transform2D\<class_Transform2D\>\` that includes a
rotation along the curve, with
:ref:\`Transform2D.origin\<class_Transform2D_property_origin\>\` as the
point position and the
:ref:\`Transform2D.x\<class_Transform2D_property_x\>\` vector pointing
in the direction of the path at that point. Returns an empty transform
if the length of the curve is `0`{.docutils .literal}.

``` literal-block

var baked = curve.sample_baked_with_rotation(offset)
# The returned Transform2D can be set directly.
transform = baked
# You can also read the origin and rotation separately from the returned Transform2D.
position = baked.get_origin()
rotation = baked.get_rotation()
```

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **samplef**(fofs:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Curve2D_method_samplef\>\`

Returns the position at the vertex `fofs`{.docutils .literal}. It calls
:ref:\`sample()\<class_Curve2D_method_sample\>\` using the integer part
of `fofs`{.docutils .literal} as `idx`{.docutils .literal}, and its
fractional part as `t`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_point_in**(idx: :ref:\`int\<class_int\>\`, position:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Curve2D_method_set_point_in\>\`

Sets the position of the control point leading to the vertex
`idx`{.docutils .literal}. If the index is out of bounds, the function
sends an error to the console. The position is relative to the vertex.

------------------------------------------------------------------------

\|void\| **set_point_out**(idx: :ref:\`int\<class_int\>\`, position:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Curve2D_method_set_point_out\>\`

Sets the position of the control point leading out of the vertex
`idx`{.docutils .literal}. If the index is out of bounds, the function
sends an error to the console. The position is relative to the vertex.

------------------------------------------------------------------------

\|void\| **set_point_position**(idx: :ref:\`int\<class_int\>\`,
position: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Curve2D_method_set_point_position\>\`

Sets the position for the vertex `idx`{.docutils .literal}. If the index
is out of bounds, the function sends an error to the console.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**tessellate**(max_stages: :ref:\`int\<class_int\>\` = 5,
tolerance_degrees: :ref:\`float\<class_float\>\` = 4) \|const\|
:ref:\`🔗\<class_Curve2D_method_tessellate\>\`

Returns a list of points along the curve, with a curvature controlled
point density. That is, the curvier parts will have more points than the
straighter parts.

This approximation makes straight segments between each point, then
subdivides those segments until the resulting shape is similar enough.

`max_stages`{.docutils .literal} controls how many subdivisions a curve
segment may face before it is considered approximate enough. Each
subdivision splits the segment in half, so the default 5 stages may mean
up to 32 subdivisions per curve segment. Increase with care!

`tolerance_degrees`{.docutils .literal} controls how many degrees the
midpoint of a segment may deviate from the real curve, before the
segment has to be subdivided.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**tessellate_even_length**(max_stages: :ref:\`int\<class_int\>\` = 5,
tolerance_length: :ref:\`float\<class_float\>\` = 20.0) \|const\|
:ref:\`🔗\<class_Curve2D_method_tessellate_even_length\>\`

Returns a list of points along the curve, with almost uniform density.
`max_stages`{.docutils .literal} controls how many subdivisions a curve
segment may face before it is considered approximate enough. Each
subdivision splits the segment in half, so the default 5 stages may mean
up to 32 subdivisions per curve segment. Increase with care!

`tolerance_length`{.docutils .literal} controls the maximal distance
between two neighboring points, before the segment has to be subdivided.
:::
::::::::
:::::::::
