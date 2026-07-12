::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#curve3d .section}
[]{#class-curve3d}

# Curve3D

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Describes a Bézier curve in 3D space.

::: {#description .classref-introduction-group .section}
## Description

This class describes a Bézier curve in 3D space. It is mainly used to
give a shape to a :ref:\`Path3D\<class_Path3D\>\`, but can be manually
sampled for other purposes.

It keeps a cache of precalculated points along the curve, to speed up
further calculations.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------------ -----------------------------
  :ref:\`float\<class_float\>\`   :ref:\`bake_interval\<class_Curve3D_property_bake_interval\>\`           `0.2`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`closed\<class_Curve3D_property_closed\>\`                         `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`point_count\<class_Curve3D_property_point_count\>\`               `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`up_vector_enabled\<class_Curve3D_property_up_vector_enabled\>\`   `true`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------------ -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                  :ref:\`add_point\<class_Curve3D_method_add_point\>\`(position: :ref:\`Vector3\<class_Vector3\>\`, in: :ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0), out: :ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0), index: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                  :ref:\`clear_points\<class_Curve3D_method_clear_points\>\`()
  :ref:\`float\<class_float\>\`                             :ref:\`get_baked_length\<class_Curve3D_method_get_baked_length\>\`() \|const\|
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`   :ref:\`get_baked_points\<class_Curve3D_method_get_baked_points\>\`() \|const\|
  :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`   :ref:\`get_baked_tilts\<class_Curve3D_method_get_baked_tilts\>\`() \|const\|
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`   :ref:\`get_baked_up_vectors\<class_Curve3D_method_get_baked_up_vectors\>\`() \|const\|
  :ref:\`float\<class_float\>\`                             :ref:\`get_closest_offset\<class_Curve3D_method_get_closest_offset\>\`(to_point: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                         :ref:\`get_closest_point\<class_Curve3D_method_get_closest_point\>\`(to_point: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                         :ref:\`get_point_in\<class_Curve3D_method_get_point_in\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                         :ref:\`get_point_out\<class_Curve3D_method_get_point_out\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                         :ref:\`get_point_position\<class_Curve3D_method_get_point_position\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                             :ref:\`get_point_tilt\<class_Curve3D_method_get_point_tilt\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                  :ref:\`remove_point\<class_Curve3D_method_remove_point\>\`(idx: :ref:\`int\<class_int\>\`)
  :ref:\`Vector3\<class_Vector3\>\`                         :ref:\`sample\<class_Curve3D_method_sample\>\`(idx: :ref:\`int\<class_int\>\`, t: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                         :ref:\`sample_baked\<class_Curve3D_method_sample_baked\>\`(offset: :ref:\`float\<class_float\>\` = 0.0, cubic: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                         :ref:\`sample_baked_up_vector\<class_Curve3D_method_sample_baked_up_vector\>\`(offset: :ref:\`float\<class_float\>\`, apply_tilt: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`Transform3D\<class_Transform3D\>\`                 :ref:\`sample_baked_with_rotation\<class_Curve3D_method_sample_baked_with_rotation\>\`(offset: :ref:\`float\<class_float\>\` = 0.0, cubic: :ref:\`bool\<class_bool\>\` = false, apply_tilt: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                         :ref:\`samplef\<class_Curve3D_method_samplef\>\`(fofs: :ref:\`float\<class_float\>\`) \|const\|
  \|void\|                                                  :ref:\`set_point_in\<class_Curve3D_method_set_point_in\>\`(idx: :ref:\`int\<class_int\>\`, position: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                  :ref:\`set_point_out\<class_Curve3D_method_set_point_out\>\`(idx: :ref:\`int\<class_int\>\`, position: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                  :ref:\`set_point_position\<class_Curve3D_method_set_point_position\>\`(idx: :ref:\`int\<class_int\>\`, position: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                  :ref:\`set_point_tilt\<class_Curve3D_method_set_point_tilt\>\`(idx: :ref:\`int\<class_int\>\`, tilt: :ref:\`float\<class_float\>\`)
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`   :ref:\`tessellate\<class_Curve3D_method_tessellate\>\`(max_stages: :ref:\`int\<class_int\>\` = 5, tolerance_degrees: :ref:\`float\<class_float\>\` = 4) \|const\|
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`   :ref:\`tessellate_even_length\<class_Curve3D_method_tessellate_even_length\>\`(max_stages: :ref:\`int\<class_int\>\` = 5, tolerance_length: :ref:\`float\<class_float\>\` = 0.2) \|const\|
  --------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **bake_interval** = `0.2`{.docutils
.literal} :ref:\`🔗\<class_Curve3D_property_bake_interval\>\`

- \|void\| **set_bake_interval**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_bake_interval**()

The distance in meters between two adjacent cached points. Changing it
forces the cache to be recomputed the next time the
:ref:\`get_baked_points()\<class_Curve3D_method_get_baked_points\>\` or
:ref:\`get_baked_length()\<class_Curve3D_method_get_baked_length\>\`
function is called. The smaller the distance, the more points in the
cache and the more memory it will consume, so use with care.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **closed** = `false`{.docutils .literal}
:ref:\`🔗\<class_Curve3D_property_closed\>\`

- \|void\| **set_closed**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_closed**()

If `true`{.docutils .literal}, and the curve has more than 2 control
points, the last point and the first one will be connected in a loop.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **point_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_Curve3D_property_point_count\>\`

- \|void\| **set_point_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_point_count**()

The number of points describing the curve.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **up_vector_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_Curve3D_property_up_vector_enabled\>\`

- \|void\| **set_up_vector_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_up_vector_enabled**()

If `true`{.docutils .literal}, the curve will bake up vectors used for
orientation. This is used when
:ref:\`PathFollow3D.rotation_mode\<class_PathFollow3D_property_rotation_mode\>\`
is set to
:ref:\`PathFollow3D.ROTATION_ORIENTED\<class_PathFollow3D_constant_ROTATION_ORIENTED\>\`.
Changing it forces the cache to be recomputed.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_point**(position: :ref:\`Vector3\<class_Vector3\>\`, in:
:ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0), out:
:ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0), index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_Curve3D_method_add_point\>\`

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
:ref:\`point_count\<class_Curve3D_property_point_count\>\`.

------------------------------------------------------------------------

\|void\| **clear_points**()
:ref:\`🔗\<class_Curve3D_method_clear_points\>\`

Removes all points from the curve.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_baked_length**() \|const\|
:ref:\`🔗\<class_Curve3D_method_get_baked_length\>\`

Returns the total length of the curve, based on the cached points. Given
enough density (see
:ref:\`bake_interval\<class_Curve3D_property_bake_interval\>\`), it
should be approximate enough.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**get_baked_points**() \|const\|
:ref:\`🔗\<class_Curve3D_method_get_baked_points\>\`

Returns the cache of points as a
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`.

------------------------------------------------------------------------

:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`
**get_baked_tilts**() \|const\|
:ref:\`🔗\<class_Curve3D_method_get_baked_tilts\>\`

Returns the cache of tilts as a
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**get_baked_up_vectors**() \|const\|
:ref:\`🔗\<class_Curve3D_method_get_baked_up_vectors\>\`

Returns the cache of up vectors as a
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`.

If
:ref:\`up_vector_enabled\<class_Curve3D_property_up_vector_enabled\>\`
is `false`{.docutils .literal}, the cache will be empty.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_closest_offset**(to_point:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Curve3D_method_get_closest_offset\>\`

Returns the closest offset to `to_point`{.docutils .literal}. This
offset is meant to be used in
:ref:\`sample_baked()\<class_Curve3D_method_sample_baked\>\` or
:ref:\`sample_baked_up_vector()\<class_Curve3D_method_sample_baked_up_vector\>\`.

`to_point`{.docutils .literal} must be in this curve\'s local space.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_closest_point**(to_point:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Curve3D_method_get_closest_point\>\`

Returns the closest point on baked segments (in curve\'s local space) to
`to_point`{.docutils .literal}.

`to_point`{.docutils .literal} must be in this curve\'s local space.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_point_in**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Curve3D_method_get_point_in\>\`

Returns the position of the control point leading to the vertex
`idx`{.docutils .literal}. The returned position is relative to the
vertex `idx`{.docutils .literal}. If the index is out of bounds, the
function sends an error to the console, and returns
`(0, 0, 0)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_point_out**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Curve3D_method_get_point_out\>\`

Returns the position of the control point leading out of the vertex
`idx`{.docutils .literal}. The returned position is relative to the
vertex `idx`{.docutils .literal}. If the index is out of bounds, the
function sends an error to the console, and returns
`(0, 0, 0)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_point_position**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Curve3D_method_get_point_position\>\`

Returns the position of the vertex `idx`{.docutils .literal}. If the
index is out of bounds, the function sends an error to the console, and
returns `(0, 0, 0)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_point_tilt**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Curve3D_method_get_point_tilt\>\`

Returns the tilt angle in radians for the point `idx`{.docutils
.literal}. If the index is out of bounds, the function sends an error to
the console, and returns `0`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **remove_point**(idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Curve3D_method_remove_point\>\`

Deletes the point `idx`{.docutils .literal} from the curve. Sends an
error to the console if `idx`{.docutils .literal} is out of bounds.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **sample**(idx:
:ref:\`int\<class_int\>\`, t: :ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Curve3D_method_sample\>\`

Returns the position between the vertex `idx`{.docutils .literal} and
the vertex `idx + 1`{.docutils .literal}, where `t`{.docutils .literal}
controls if the point is the first vertex (`t = 0.0`{.docutils
.literal}), the last vertex (`t = 1.0`{.docutils .literal}), or in
between. Values of `t`{.docutils .literal} outside the range
(`0.0 >= t <=1`{.docutils .literal}) give strange, but predictable
results.

If `idx`{.docutils .literal} is out of bounds it is truncated to the
first or last vertex, and `t`{.docutils .literal} is ignored. If the
curve has no points, the function sends an error to the console, and
returns `(0, 0, 0)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **sample_baked**(offset:
:ref:\`float\<class_float\>\` = 0.0, cubic: :ref:\`bool\<class_bool\>\`
= false) \|const\| :ref:\`🔗\<class_Curve3D_method_sample_baked\>\`

Returns a point within the curve at position `offset`{.docutils
.literal}, where `offset`{.docutils .literal} is measured as a distance
in 3D units along the curve. To do that, it finds the two cached points
where the `offset`{.docutils .literal} lies between, then interpolates
the values. This interpolation is cubic if `cubic`{.docutils .literal}
is set to `true`{.docutils .literal}, or linear if set to
`false`{.docutils .literal}.

Cubic interpolation tends to follow the curves better, but linear is
faster (and often, precise enough).

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **sample_baked_up_vector**(offset:
:ref:\`float\<class_float\>\`, apply_tilt: :ref:\`bool\<class_bool\>\` =
false) \|const\|
:ref:\`🔗\<class_Curve3D_method_sample_baked_up_vector\>\`

Returns an up vector within the curve at position `offset`{.docutils
.literal}, where `offset`{.docutils .literal} is measured as a distance
in 3D units along the curve. To do that, it finds the two cached up
vectors where the `offset`{.docutils .literal} lies between, then
interpolates the values. If `apply_tilt`{.docutils .literal} is
`true`{.docutils .literal}, an interpolated tilt is applied to the
interpolated up vector.

If the curve has no up vectors, the function sends an error to the
console, and returns `(0, 1, 0)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\`
**sample_baked_with_rotation**(offset: :ref:\`float\<class_float\>\` =
0.0, cubic: :ref:\`bool\<class_bool\>\` = false, apply_tilt:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Curve3D_method_sample_baked_with_rotation\>\`

Returns a :ref:\`Transform3D\<class_Transform3D\>\` with
`origin`{.docutils .literal} as point position, `basis.x`{.docutils
.literal} as sideway vector, `basis.y`{.docutils .literal} as up vector,
`basis.z`{.docutils .literal} as forward vector. When the curve length
is 0, there is no reasonable way to calculate the rotation, all vectors
aligned with global space axes. See also
:ref:\`sample_baked()\<class_Curve3D_method_sample_baked\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **samplef**(fofs:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Curve3D_method_samplef\>\`

Returns the position at the vertex `fofs`{.docutils .literal}. It calls
:ref:\`sample()\<class_Curve3D_method_sample\>\` using the integer part
of `fofs`{.docutils .literal} as `idx`{.docutils .literal}, and its
fractional part as `t`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_point_in**(idx: :ref:\`int\<class_int\>\`, position:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Curve3D_method_set_point_in\>\`

Sets the position of the control point leading to the vertex
`idx`{.docutils .literal}. If the index is out of bounds, the function
sends an error to the console. The position is relative to the vertex.

------------------------------------------------------------------------

\|void\| **set_point_out**(idx: :ref:\`int\<class_int\>\`, position:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Curve3D_method_set_point_out\>\`

Sets the position of the control point leading out of the vertex
`idx`{.docutils .literal}. If the index is out of bounds, the function
sends an error to the console. The position is relative to the vertex.

------------------------------------------------------------------------

\|void\| **set_point_position**(idx: :ref:\`int\<class_int\>\`,
position: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Curve3D_method_set_point_position\>\`

Sets the position for the vertex `idx`{.docutils .literal}. If the index
is out of bounds, the function sends an error to the console.

------------------------------------------------------------------------

\|void\| **set_point_tilt**(idx: :ref:\`int\<class_int\>\`, tilt:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Curve3D_method_set_point_tilt\>\`

Sets the tilt angle in radians for the point `idx`{.docutils .literal}.
If the index is out of bounds, the function sends an error to the
console.

The tilt controls the rotation along the look-at axis an object
traveling the path would have. In the case of a curve controlling a
:ref:\`PathFollow3D\<class_PathFollow3D\>\`, this tilt is an offset over
the natural tilt the :ref:\`PathFollow3D\<class_PathFollow3D\>\`
calculates.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**tessellate**(max_stages: :ref:\`int\<class_int\>\` = 5,
tolerance_degrees: :ref:\`float\<class_float\>\` = 4) \|const\|
:ref:\`🔗\<class_Curve3D_method_tessellate\>\`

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

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**tessellate_even_length**(max_stages: :ref:\`int\<class_int\>\` = 5,
tolerance_length: :ref:\`float\<class_float\>\` = 0.2) \|const\|
:ref:\`🔗\<class_Curve3D_method_tessellate_even_length\>\`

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
