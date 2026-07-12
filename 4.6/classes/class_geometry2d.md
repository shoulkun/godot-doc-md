:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#geometry2d .section}
[]{#class-geometry2d}

# Geometry2D

**Inherits:** :ref:\`Object\<class_Object\>\`

Provides methods for some common 2D geometric operations.

::: {#description .classref-introduction-group .section}
## Description

Provides a set of helper functions to create geometric shapes, compute
intersections between shapes, and process various other geometric
operations in 2D.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------------------------------ -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]                       :ref:\`bresenham_line\<class_Geometry2D_method_bresenham_line\>\`(from: :ref:\`Vector2i\<class_Vector2i\>\`, to: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]   :ref:\`clip_polygons\<class_Geometry2D_method_clip_polygons\>\`(polygon_a: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, polygon_b: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]   :ref:\`clip_polyline_with_polygon\<class_Geometry2D_method_clip_polyline_with_polygon\>\`(polyline: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, polygon: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`                                    :ref:\`convex_hull\<class_Geometry2D_method_convex_hull\>\`(points: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]   :ref:\`decompose_polygon_in_convex\<class_Geometry2D_method_decompose_polygon_in_convex\>\`(polygon: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]   :ref:\`exclude_polygons\<class_Geometry2D_method_exclude_polygons\>\`(polygon_a: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, polygon_b: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`Vector2\<class_Vector2\>\`                                                          :ref:\`get_closest_point_to_segment\<class_Geometry2D_method_get_closest_point_to_segment\>\`(point: :ref:\`Vector2\<class_Vector2\>\`, s1: :ref:\`Vector2\<class_Vector2\>\`, s2: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`Vector2\<class_Vector2\>\`                                                          :ref:\`get_closest_point_to_segment_uncapped\<class_Geometry2D_method_get_closest_point_to_segment_uncapped\>\`(point: :ref:\`Vector2\<class_Vector2\>\`, s1: :ref:\`Vector2\<class_Vector2\>\`, s2: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`                                    :ref:\`get_closest_points_between_segments\<class_Geometry2D_method_get_closest_points_between_segments\>\`(p1: :ref:\`Vector2\<class_Vector2\>\`, q1: :ref:\`Vector2\<class_Vector2\>\`, p2: :ref:\`Vector2\<class_Vector2\>\`, q2: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]   :ref:\`intersect_polygons\<class_Geometry2D_method_intersect_polygons\>\`(polygon_a: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, polygon_b: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]   :ref:\`intersect_polyline_with_polygon\<class_Geometry2D_method_intersect_polyline_with_polygon\>\`(polyline: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, polygon: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`bool\<class_bool\>\`                                                                :ref:\`is_point_in_circle\<class_Geometry2D_method_is_point_in_circle\>\`(point: :ref:\`Vector2\<class_Vector2\>\`, circle_position: :ref:\`Vector2\<class_Vector2\>\`, circle_radius: :ref:\`float\<class_float\>\`)
  :ref:\`bool\<class_bool\>\`                                                                :ref:\`is_point_in_polygon\<class_Geometry2D_method_is_point_in_polygon\>\`(point: :ref:\`Vector2\<class_Vector2\>\`, polygon: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`bool\<class_bool\>\`                                                                :ref:\`is_polygon_clockwise\<class_Geometry2D_method_is_polygon_clockwise\>\`(polygon: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`Variant\<class_Variant\>\`                                                          :ref:\`line_intersects_line\<class_Geometry2D_method_line_intersects_line\>\`(from_a: :ref:\`Vector2\<class_Vector2\>\`, dir_a: :ref:\`Vector2\<class_Vector2\>\`, from_b: :ref:\`Vector2\<class_Vector2\>\`, dir_b: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`Dictionary\<class_Dictionary\>\`                                                    :ref:\`make_atlas\<class_Geometry2D_method_make_atlas\>\`(sizes: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]   :ref:\`merge_polygons\<class_Geometry2D_method_merge_polygons\>\`(polygon_a: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, polygon_b: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]   :ref:\`offset_polygon\<class_Geometry2D_method_offset_polygon\>\`(polygon: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, delta: :ref:\`float\<class_float\>\`, join_type: :ref:\`PolyJoinType\<enum_Geometry2D_PolyJoinType\>\` = 0)
  :ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]   :ref:\`offset_polyline\<class_Geometry2D_method_offset_polyline\>\`(polyline: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, delta: :ref:\`float\<class_float\>\`, join_type: :ref:\`PolyJoinType\<enum_Geometry2D_PolyJoinType\>\` = 0, end_type: :ref:\`PolyEndType\<enum_Geometry2D_PolyEndType\>\` = 3)
  :ref:\`bool\<class_bool\>\`                                                                :ref:\`point_is_inside_triangle\<class_Geometry2D_method_point_is_inside_triangle\>\`(point: :ref:\`Vector2\<class_Vector2\>\`, a: :ref:\`Vector2\<class_Vector2\>\`, b: :ref:\`Vector2\<class_Vector2\>\`, c: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                                              :ref:\`segment_intersects_circle\<class_Geometry2D_method_segment_intersects_circle\>\`(segment_from: :ref:\`Vector2\<class_Vector2\>\`, segment_to: :ref:\`Vector2\<class_Vector2\>\`, circle_position: :ref:\`Vector2\<class_Vector2\>\`, circle_radius: :ref:\`float\<class_float\>\`)
  :ref:\`Variant\<class_Variant\>\`                                                          :ref:\`segment_intersects_segment\<class_Geometry2D_method_segment_intersects_segment\>\`(from_a: :ref:\`Vector2\<class_Vector2\>\`, to_a: :ref:\`Vector2\<class_Vector2\>\`, from_b: :ref:\`Vector2\<class_Vector2\>\`, to_b: :ref:\`Vector2\<class_Vector2\>\`)
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                                        :ref:\`triangulate_delaunay\<class_Geometry2D_method_triangulate_delaunay\>\`(points: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                                        :ref:\`triangulate_polygon\<class_Geometry2D_method_triangulate_polygon\>\`(polygon: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  ------------------------------------------------------------------------------------------ -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **PolyBooleanOperation**:
:ref:\`🔗\<enum_Geometry2D_PolyBooleanOperation\>\`

:ref:\`PolyBooleanOperation\<enum_Geometry2D_PolyBooleanOperation\>\`
**OPERATION_UNION** = `0`{.docutils .literal}

Create regions where either subject or clip polygons (or both) are
filled.

:ref:\`PolyBooleanOperation\<enum_Geometry2D_PolyBooleanOperation\>\`
**OPERATION_DIFFERENCE** = `1`{.docutils .literal}

Create regions where subject polygons are filled except where clip
polygons are filled.

:ref:\`PolyBooleanOperation\<enum_Geometry2D_PolyBooleanOperation\>\`
**OPERATION_INTERSECTION** = `2`{.docutils .literal}

Create regions where both subject and clip polygons are filled.

:ref:\`PolyBooleanOperation\<enum_Geometry2D_PolyBooleanOperation\>\`
**OPERATION_XOR** = `3`{.docutils .literal}

Create regions where either subject or clip polygons are filled but not
where both are filled.

------------------------------------------------------------------------

enum **PolyJoinType**: :ref:\`🔗\<enum_Geometry2D_PolyJoinType\>\`

:ref:\`PolyJoinType\<enum_Geometry2D_PolyJoinType\>\` **JOIN_SQUARE** =
`0`{.docutils .literal}

Squaring is applied uniformally at all convex edge joins at
`1 * delta`{.docutils .literal}.

:ref:\`PolyJoinType\<enum_Geometry2D_PolyJoinType\>\` **JOIN_ROUND** =
`1`{.docutils .literal}

While flattened paths can never perfectly trace an arc, they are
approximated by a series of arc chords.

:ref:\`PolyJoinType\<enum_Geometry2D_PolyJoinType\>\` **JOIN_MITER** =
`2`{.docutils .literal}

There\'s a necessary limit to mitered joins since offsetting edges that
join at very acute angles will produce excessively long and narrow
\"spikes\". For any given edge join, when miter offsetting would exceed
that maximum distance, \"square\" joining is applied.

------------------------------------------------------------------------

enum **PolyEndType**: :ref:\`🔗\<enum_Geometry2D_PolyEndType\>\`

:ref:\`PolyEndType\<enum_Geometry2D_PolyEndType\>\` **END_POLYGON** =
`0`{.docutils .literal}

Endpoints are joined using the
:ref:\`PolyJoinType\<enum_Geometry2D_PolyJoinType\>\` value and the path
filled as a polygon.

:ref:\`PolyEndType\<enum_Geometry2D_PolyEndType\>\` **END_JOINED** =
`1`{.docutils .literal}

Endpoints are joined using the
:ref:\`PolyJoinType\<enum_Geometry2D_PolyJoinType\>\` value and the path
filled as a polyline.

:ref:\`PolyEndType\<enum_Geometry2D_PolyEndType\>\` **END_BUTT** =
`2`{.docutils .literal}

Endpoints are squared off with no extension.

:ref:\`PolyEndType\<enum_Geometry2D_PolyEndType\>\` **END_SQUARE** =
`3`{.docutils .literal}

Endpoints are squared off and extended by `delta`{.docutils .literal}
units.

:ref:\`PolyEndType\<enum_Geometry2D_PolyEndType\>\` **END_ROUND** =
`4`{.docutils .literal}

Endpoints are rounded off and extended by `delta`{.docutils .literal}
units.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]
**bresenham_line**(from: :ref:\`Vector2i\<class_Vector2i\>\`, to:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_Geometry2D_method_bresenham_line\>\`

Returns the [Bresenham
line](https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm){.reference
.external} between the `from`{.docutils .literal} and `to`{.docutils
.literal} points. A Bresenham line is a series of pixels that draws a
line and is always 1-pixel thick on every row and column of the drawing
(never more, never less).

Example code to draw a line between two
:ref:\`Marker2D\<class_Marker2D\>\` nodes using a series of
:ref:\`CanvasItem.draw_rect()\<class_CanvasItem_method_draw_rect\>\`
calls:

``` literal-block

func _draw():
    for pixel in Geometry2D.bresenham_line($MarkerA.position, $MarkerB.position):
        draw_rect(Rect2(pixel, Vector2.ONE), Color.WHITE)
```

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]
**clip_polygons**(polygon_a:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, polygon_b:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_Geometry2D_method_clip_polygons\>\`

Clips `polygon_a`{.docutils .literal} against `polygon_b`{.docutils
.literal} and returns an array of clipped polygons. This performs
:ref:\`OPERATION_DIFFERENCE\<class_Geometry2D_constant_OPERATION_DIFFERENCE\>\`
between polygons. Returns an empty array if `polygon_b`{.docutils
.literal} completely overlaps `polygon_a`{.docutils .literal}.

If `polygon_b`{.docutils .literal} is enclosed by `polygon_a`{.docutils
.literal}, returns an outer polygon (boundary) and inner polygon (hole)
which could be distinguished by calling
:ref:\`is_polygon_clockwise()\<class_Geometry2D_method_is_polygon_clockwise\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]
**clip_polyline_with_polygon**(polyline:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, polygon:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_Geometry2D_method_clip_polyline_with_polygon\>\`

Clips `polyline`{.docutils .literal} against `polygon`{.docutils
.literal} and returns an array of clipped polylines. This performs
:ref:\`OPERATION_DIFFERENCE\<class_Geometry2D_constant_OPERATION_DIFFERENCE\>\`
between the polyline and the polygon. This operation can be thought of
as cutting a line with a closed shape.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**convex_hull**(points:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_Geometry2D_method_convex_hull\>\`

Given an array of :ref:\`Vector2\<class_Vector2\>\`s, returns the convex
hull as a list of points in counterclockwise order. The last point is
the same as the first one.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]
**decompose_polygon_in_convex**(polygon:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_Geometry2D_method_decompose_polygon_in_convex\>\`

Decomposes the `polygon`{.docutils .literal} into multiple convex hulls
and returns an array of
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]
**exclude_polygons**(polygon_a:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, polygon_b:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_Geometry2D_method_exclude_polygons\>\`

Mutually excludes common area defined by intersection of
`polygon_a`{.docutils .literal} and `polygon_b`{.docutils .literal} (see
:ref:\`intersect_polygons()\<class_Geometry2D_method_intersect_polygons\>\`)
and returns an array of excluded polygons. This performs
:ref:\`OPERATION_XOR\<class_Geometry2D_constant_OPERATION_XOR\>\`
between polygons. In other words, returns all but common area between
polygons.

The operation may result in an outer polygon (boundary) and inner
polygon (hole) produced which could be distinguished by calling
:ref:\`is_polygon_clockwise()\<class_Geometry2D_method_is_polygon_clockwise\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**get_closest_point_to_segment**(point:
:ref:\`Vector2\<class_Vector2\>\`, s1:
:ref:\`Vector2\<class_Vector2\>\`, s2:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Geometry2D_method_get_closest_point_to_segment\>\`

Returns the 2D point on the 2D segment (`s1`{.docutils .literal},
`s2`{.docutils .literal}) that is closest to `point`{.docutils
.literal}. The returned point will always be inside the specified
segment.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**get_closest_point_to_segment_uncapped**(point:
:ref:\`Vector2\<class_Vector2\>\`, s1:
:ref:\`Vector2\<class_Vector2\>\`, s2:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Geometry2D_method_get_closest_point_to_segment_uncapped\>\`

Returns the 2D point on the 2D line defined by (`s1`{.docutils
.literal}, `s2`{.docutils .literal}) that is closest to
`point`{.docutils .literal}. The returned point can be inside the
segment (`s1`{.docutils .literal}, `s2`{.docutils .literal}) or outside
of it, i.e. somewhere on the line extending from the segment.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**get_closest_points_between_segments**(p1:
:ref:\`Vector2\<class_Vector2\>\`, q1:
:ref:\`Vector2\<class_Vector2\>\`, p2:
:ref:\`Vector2\<class_Vector2\>\`, q2:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Geometry2D_method_get_closest_points_between_segments\>\`

Given the two 2D segments (`p1`{.docutils .literal}, `q1`{.docutils
.literal}) and (`p2`{.docutils .literal}, `q2`{.docutils .literal}),
finds those two points on the two segments that are closest to each
other. Returns a :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
that contains this point on (`p1`{.docutils .literal}, `q1`{.docutils
.literal}) as well the accompanying point on (`p2`{.docutils .literal},
`q2`{.docutils .literal}).

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]
**intersect_polygons**(polygon_a:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, polygon_b:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_Geometry2D_method_intersect_polygons\>\`

Intersects `polygon_a`{.docutils .literal} with `polygon_b`{.docutils
.literal} and returns an array of intersected polygons. This performs
:ref:\`OPERATION_INTERSECTION\<class_Geometry2D_constant_OPERATION_INTERSECTION\>\`
between polygons. In other words, returns common area shared by
polygons. Returns an empty array if no intersection occurs.

The operation may result in an outer polygon (boundary) and inner
polygon (hole) produced which could be distinguished by calling
:ref:\`is_polygon_clockwise()\<class_Geometry2D_method_is_polygon_clockwise\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]
**intersect_polyline_with_polygon**(polyline:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, polygon:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_Geometry2D_method_intersect_polyline_with_polygon\>\`

Intersects `polyline`{.docutils .literal} with `polygon`{.docutils
.literal} and returns an array of intersected polylines. This performs
:ref:\`OPERATION_INTERSECTION\<class_Geometry2D_constant_OPERATION_INTERSECTION\>\`
between the polyline and the polygon. This operation can be thought of
as chopping a line with a closed shape.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_point_in_circle**(point:
:ref:\`Vector2\<class_Vector2\>\`, circle_position:
:ref:\`Vector2\<class_Vector2\>\`, circle_radius:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Geometry2D_method_is_point_in_circle\>\`

Returns `true`{.docutils .literal} if `point`{.docutils .literal} is
inside the circle or if it\'s located exactly *on* the circle\'s
boundary, otherwise returns `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_point_in_polygon**(point:
:ref:\`Vector2\<class_Vector2\>\`, polygon:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_Geometry2D_method_is_point_in_polygon\>\`

Returns `true`{.docutils .literal} if `point`{.docutils .literal} is
inside `polygon`{.docutils .literal} or if it\'s located exactly *on*
polygon\'s boundary, otherwise returns `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_polygon_clockwise**(polygon:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_Geometry2D_method_is_polygon_clockwise\>\`

Returns `true`{.docutils .literal} if `polygon`{.docutils .literal}\'s
vertices are ordered in clockwise order, otherwise returns
`false`{.docutils .literal}.

**Note:** Assumes a Cartesian coordinate system where `+x`{.docutils
.literal} is right and `+y`{.docutils .literal} is up. If using screen
coordinates (`+y`{.docutils .literal} is down), the result will need to
be flipped (i.e. a `true`{.docutils .literal} result will indicate
counter-clockwise).

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **line_intersects_line**(from_a:
:ref:\`Vector2\<class_Vector2\>\`, dir_a:
:ref:\`Vector2\<class_Vector2\>\`, from_b:
:ref:\`Vector2\<class_Vector2\>\`, dir_b:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Geometry2D_method_line_intersects_line\>\`

Returns the point of intersection between the two lines
(`from_a`{.docutils .literal}, `dir_a`{.docutils .literal}) and
(`from_b`{.docutils .literal}, `dir_b`{.docutils .literal}). Returns a
:ref:\`Vector2\<class_Vector2\>\`, or `null`{.docutils .literal} if the
lines are parallel.

`from`{.docutils .literal} and `dir`{.docutils .literal} are *not*
endpoints of a line segment or ray but the slope (`dir`{.docutils
.literal}) and a known point (`from`{.docutils .literal}) on that line.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **make_atlas**(sizes:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_Geometry2D_method_make_atlas\>\`

Given an array of :ref:\`Vector2\<class_Vector2\>\`s representing tiles,
builds an atlas. The returned dictionary has two keys:
`points`{.docutils .literal} is a
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` that specifies
the positions of each tile, `size`{.docutils .literal} contains the
overall size of the whole atlas as :ref:\`Vector2i\<class_Vector2i\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]
**merge_polygons**(polygon_a:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, polygon_b:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_Geometry2D_method_merge_polygons\>\`

Merges (combines) `polygon_a`{.docutils .literal} and
`polygon_b`{.docutils .literal} and returns an array of merged polygons.
This performs
:ref:\`OPERATION_UNION\<class_Geometry2D_constant_OPERATION_UNION\>\`
between polygons.

The operation may result in an outer polygon (boundary) and multiple
inner polygons (holes) produced which could be distinguished by calling
:ref:\`is_polygon_clockwise()\<class_Geometry2D_method_is_polygon_clockwise\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]
**offset_polygon**(polygon:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, delta:
:ref:\`float\<class_float\>\`, join_type:
:ref:\`PolyJoinType\<enum_Geometry2D_PolyJoinType\>\` = 0)
:ref:\`🔗\<class_Geometry2D_method_offset_polygon\>\`

Inflates or deflates `polygon`{.docutils .literal} by `delta`{.docutils
.literal} units (pixels). If `delta`{.docutils .literal} is positive,
makes the polygon grow outward. If `delta`{.docutils .literal} is
negative, shrinks the polygon inward. Returns an array of polygons
because inflating/deflating may result in multiple discrete polygons.
Returns an empty array if `delta`{.docutils .literal} is negative and
the absolute value of it approximately exceeds the minimum bounding
rectangle dimensions of the polygon.

Each polygon\'s vertices will be rounded as determined by
`join_type`{.docutils .literal}.

The operation may result in an outer polygon (boundary) and inner
polygon (hole) produced which could be distinguished by calling
:ref:\`is_polygon_clockwise()\<class_Geometry2D_method_is_polygon_clockwise\>\`.

**Note:** To translate the polygon\'s vertices specifically, multiply
them to a :ref:\`Transform2D\<class_Transform2D\>\`:

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`\]
**offset_polyline**(polyline:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, delta:
:ref:\`float\<class_float\>\`, join_type:
:ref:\`PolyJoinType\<enum_Geometry2D_PolyJoinType\>\` = 0, end_type:
:ref:\`PolyEndType\<enum_Geometry2D_PolyEndType\>\` = 3)
:ref:\`🔗\<class_Geometry2D_method_offset_polyline\>\`

Inflates or deflates `polyline`{.docutils .literal} by `delta`{.docutils
.literal} units (pixels), producing polygons. If `delta`{.docutils
.literal} is positive, makes the polyline grow outward. Returns an array
of polygons because inflating/deflating may result in multiple discrete
polygons. If `delta`{.docutils .literal} is negative, returns an empty
array.

Each polygon\'s vertices will be rounded as determined by
`join_type`{.docutils .literal}.

Each polygon\'s endpoints will be rounded as determined by
`end_type`{.docutils .literal}.

The operation may result in an outer polygon (boundary) and inner
polygon (hole) produced which could be distinguished by calling
:ref:\`is_polygon_clockwise()\<class_Geometry2D_method_is_polygon_clockwise\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **point_is_inside_triangle**(point:
:ref:\`Vector2\<class_Vector2\>\`, a: :ref:\`Vector2\<class_Vector2\>\`,
b: :ref:\`Vector2\<class_Vector2\>\`, c:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Geometry2D_method_point_is_inside_triangle\>\`

Returns if `point`{.docutils .literal} is inside the triangle specified
by `a`{.docutils .literal}, `b`{.docutils .literal} and `c`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\`
**segment_intersects_circle**(segment_from:
:ref:\`Vector2\<class_Vector2\>\`, segment_to:
:ref:\`Vector2\<class_Vector2\>\`, circle_position:
:ref:\`Vector2\<class_Vector2\>\`, circle_radius:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Geometry2D_method_segment_intersects_circle\>\`

Given the 2D segment (`segment_from`{.docutils .literal},
`segment_to`{.docutils .literal}), returns the position on the segment
(as a number between 0 and 1) at which the segment hits the circle that
is located at position `circle_position`{.docutils .literal} and has
radius `circle_radius`{.docutils .literal}. If the segment does not
intersect the circle, -1 is returned (this is also the case if the line
extending the segment would intersect the circle, but the segment does
not).

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **segment_intersects_segment**(from_a:
:ref:\`Vector2\<class_Vector2\>\`, to_a:
:ref:\`Vector2\<class_Vector2\>\`, from_b:
:ref:\`Vector2\<class_Vector2\>\`, to_b:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_Geometry2D_method_segment_intersects_segment\>\`

Checks if the two segments (`from_a`{.docutils .literal},
`to_a`{.docutils .literal}) and (`from_b`{.docutils .literal},
`to_b`{.docutils .literal}) intersect. If yes, return the point of
intersection as :ref:\`Vector2\<class_Vector2\>\`. If no intersection
takes place, returns `null`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**triangulate_delaunay**(points:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_Geometry2D_method_triangulate_delaunay\>\`

Triangulates the area specified by discrete set of `points`{.docutils
.literal} such that no point is inside the circumcircle of any resulting
triangle. Returns a :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
where each triangle consists of three consecutive point indices into
`points`{.docutils .literal} (i.e. the returned array will have
`n * 3`{.docutils .literal} elements, with `n`{.docutils .literal} being
the number of found triangles). If the triangulation did not succeed, an
empty :ref:\`PackedInt32Array\<class_PackedInt32Array\>\` is returned.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**triangulate_polygon**(polygon:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_Geometry2D_method_triangulate_polygon\>\`

Triangulates the polygon specified by the points in `polygon`{.docutils
.literal}. Returns a :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
where each triangle consists of three consecutive point indices into
`polygon`{.docutils .literal} (i.e. the returned array will have
`n * 3`{.docutils .literal} elements, with `n`{.docutils .literal} being
the number of found triangles). Output triangles will always be counter
clockwise, and the contour will be flipped if it\'s clockwise. If the
triangulation did not succeed, an empty
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` is returned.
:::
:::::::
::::::::
