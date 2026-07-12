::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#geometry3d .section}
[]{#class-geometry3d}

# Geometry3D

**Inherits:** :ref:\`Object\<class_Object\>\`

Provides methods for some common 3D geometric operations.

::: {#description .classref-introduction-group .section}
## Description

Provides a set of helper functions to create geometric shapes, compute
intersections between shapes, and process various other geometric
operations in 3D.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Array\<class_Array\>\`\[:ref:\`Plane\<class_Plane\>\`\]   :ref:\`build_box_planes\<class_Geometry3D_method_build_box_planes\>\`(extents: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`Plane\<class_Plane\>\`\]   :ref:\`build_capsule_planes\<class_Geometry3D_method_build_capsule_planes\>\`(radius: :ref:\`float\<class_float\>\`, height: :ref:\`float\<class_float\>\`, sides: :ref:\`int\<class_int\>\`, lats: :ref:\`int\<class_int\>\`, axis: :ref:\`Axis\<enum_Vector3_Axis\>\` = 2)
  :ref:\`Array\<class_Array\>\`\[:ref:\`Plane\<class_Plane\>\`\]   :ref:\`build_cylinder_planes\<class_Geometry3D_method_build_cylinder_planes\>\`(radius: :ref:\`float\<class_float\>\`, height: :ref:\`float\<class_float\>\`, sides: :ref:\`int\<class_int\>\`, axis: :ref:\`Axis\<enum_Vector3_Axis\>\` = 2)
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`          :ref:\`clip_polygon\<class_Geometry3D_method_clip_polygon\>\`(points: :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`, plane: :ref:\`Plane\<class_Plane\>\`)
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`          :ref:\`compute_convex_mesh_points\<class_Geometry3D_method_compute_convex_mesh_points\>\`(planes: :ref:\`Array\<class_Array\>\`\[:ref:\`Plane\<class_Plane\>\`\])
  :ref:\`Vector3\<class_Vector3\>\`                                :ref:\`get_closest_point_to_segment\<class_Geometry3D_method_get_closest_point_to_segment\>\`(point: :ref:\`Vector3\<class_Vector3\>\`, s1: :ref:\`Vector3\<class_Vector3\>\`, s2: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`Vector3\<class_Vector3\>\`                                :ref:\`get_closest_point_to_segment_uncapped\<class_Geometry3D_method_get_closest_point_to_segment_uncapped\>\`(point: :ref:\`Vector3\<class_Vector3\>\`, s1: :ref:\`Vector3\<class_Vector3\>\`, s2: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`          :ref:\`get_closest_points_between_segments\<class_Geometry3D_method_get_closest_points_between_segments\>\`(p1: :ref:\`Vector3\<class_Vector3\>\`, p2: :ref:\`Vector3\<class_Vector3\>\`, q1: :ref:\`Vector3\<class_Vector3\>\`, q2: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`Vector3\<class_Vector3\>\`                                :ref:\`get_triangle_barycentric_coords\<class_Geometry3D_method_get_triangle_barycentric_coords\>\`(point: :ref:\`Vector3\<class_Vector3\>\`, a: :ref:\`Vector3\<class_Vector3\>\`, b: :ref:\`Vector3\<class_Vector3\>\`, c: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`Variant\<class_Variant\>\`                                :ref:\`ray_intersects_triangle\<class_Geometry3D_method_ray_intersects_triangle\>\`(from: :ref:\`Vector3\<class_Vector3\>\`, dir: :ref:\`Vector3\<class_Vector3\>\`, a: :ref:\`Vector3\<class_Vector3\>\`, b: :ref:\`Vector3\<class_Vector3\>\`, c: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`          :ref:\`segment_intersects_convex\<class_Geometry3D_method_segment_intersects_convex\>\`(from: :ref:\`Vector3\<class_Vector3\>\`, to: :ref:\`Vector3\<class_Vector3\>\`, planes: :ref:\`Array\<class_Array\>\`\[:ref:\`Plane\<class_Plane\>\`\])
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`          :ref:\`segment_intersects_cylinder\<class_Geometry3D_method_segment_intersects_cylinder\>\`(from: :ref:\`Vector3\<class_Vector3\>\`, to: :ref:\`Vector3\<class_Vector3\>\`, height: :ref:\`float\<class_float\>\`, radius: :ref:\`float\<class_float\>\`)
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`          :ref:\`segment_intersects_sphere\<class_Geometry3D_method_segment_intersects_sphere\>\`(from: :ref:\`Vector3\<class_Vector3\>\`, to: :ref:\`Vector3\<class_Vector3\>\`, sphere_position: :ref:\`Vector3\<class_Vector3\>\`, sphere_radius: :ref:\`float\<class_float\>\`)
  :ref:\`Variant\<class_Variant\>\`                                :ref:\`segment_intersects_triangle\<class_Geometry3D_method_segment_intersects_triangle\>\`(from: :ref:\`Vector3\<class_Vector3\>\`, to: :ref:\`Vector3\<class_Vector3\>\`, a: :ref:\`Vector3\<class_Vector3\>\`, b: :ref:\`Vector3\<class_Vector3\>\`, c: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`              :ref:\`tetrahedralize_delaunay\<class_Geometry3D_method_tetrahedralize_delaunay\>\`(points: :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`)
  ---------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Array\<class_Array\>\`\[:ref:\`Plane\<class_Plane\>\`\]
**build_box_planes**(extents: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Geometry3D_method_build_box_planes\>\`

Returns an array with 6 :ref:\`Plane\<class_Plane\>\`s that describe the
sides of a box centered at the origin. The box size is defined by
`extents`{.docutils .literal}, which represents one (positive) corner of
the box (i.e. half its actual size).

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Plane\<class_Plane\>\`\]
**build_capsule_planes**(radius: :ref:\`float\<class_float\>\`, height:
:ref:\`float\<class_float\>\`, sides: :ref:\`int\<class_int\>\`, lats:
:ref:\`int\<class_int\>\`, axis: :ref:\`Axis\<enum_Vector3_Axis\>\` = 2)
:ref:\`🔗\<class_Geometry3D_method_build_capsule_planes\>\`

Returns an array of :ref:\`Plane\<class_Plane\>\`s closely bounding a
faceted capsule centered at the origin with radius `radius`{.docutils
.literal} and height `height`{.docutils .literal}. The parameter
`sides`{.docutils .literal} defines how many planes will be generated
for the side part of the capsule, whereas `lats`{.docutils .literal}
gives the number of latitudinal steps at the bottom and top of the
capsule. The parameter `axis`{.docutils .literal} describes the axis
along which the capsule is oriented (0 for X, 1 for Y, 2 for Z).

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Plane\<class_Plane\>\`\]
**build_cylinder_planes**(radius: :ref:\`float\<class_float\>\`, height:
:ref:\`float\<class_float\>\`, sides: :ref:\`int\<class_int\>\`, axis:
:ref:\`Axis\<enum_Vector3_Axis\>\` = 2)
:ref:\`🔗\<class_Geometry3D_method_build_cylinder_planes\>\`

Returns an array of :ref:\`Plane\<class_Plane\>\`s closely bounding a
faceted cylinder centered at the origin with radius `radius`{.docutils
.literal} and height `height`{.docutils .literal}. The parameter
`sides`{.docutils .literal} defines how many planes will be generated
for the round part of the cylinder. The parameter `axis`{.docutils
.literal} describes the axis along which the cylinder is oriented (0 for
X, 1 for Y, 2 for Z).

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**clip_polygon**(points:
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`, plane:
:ref:\`Plane\<class_Plane\>\`)
:ref:\`🔗\<class_Geometry3D_method_clip_polygon\>\`

Clips the polygon defined by the points in `points`{.docutils .literal}
against the `plane`{.docutils .literal} and returns the points of the
clipped polygon.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**compute_convex_mesh_points**(planes:
:ref:\`Array\<class_Array\>\`\[:ref:\`Plane\<class_Plane\>\`\])
:ref:\`🔗\<class_Geometry3D_method_compute_convex_mesh_points\>\`

Calculates and returns all the vertex points of a convex shape defined
by an array of `planes`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\`
**get_closest_point_to_segment**(point:
:ref:\`Vector3\<class_Vector3\>\`, s1:
:ref:\`Vector3\<class_Vector3\>\`, s2:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Geometry3D_method_get_closest_point_to_segment\>\`

Returns the 3D point on the 3D segment (`s1`{.docutils .literal},
`s2`{.docutils .literal}) that is closest to `point`{.docutils
.literal}. The returned point will always be inside the specified
segment.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\`
**get_closest_point_to_segment_uncapped**(point:
:ref:\`Vector3\<class_Vector3\>\`, s1:
:ref:\`Vector3\<class_Vector3\>\`, s2:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Geometry3D_method_get_closest_point_to_segment_uncapped\>\`

Returns the 3D point on the 3D line defined by (`s1`{.docutils
.literal}, `s2`{.docutils .literal}) that is closest to
`point`{.docutils .literal}. The returned point can be inside the
segment (`s1`{.docutils .literal}, `s2`{.docutils .literal}) or outside
of it, i.e. somewhere on the line extending from the segment.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**get_closest_points_between_segments**(p1:
:ref:\`Vector3\<class_Vector3\>\`, p2:
:ref:\`Vector3\<class_Vector3\>\`, q1:
:ref:\`Vector3\<class_Vector3\>\`, q2:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Geometry3D_method_get_closest_points_between_segments\>\`

Given the two 3D segments (`p1`{.docutils .literal}, `p2`{.docutils
.literal}) and (`q1`{.docutils .literal}, `q2`{.docutils .literal}),
finds those two points on the two segments that are closest to each
other. Returns a :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
that contains this point on (`p1`{.docutils .literal}, `p2`{.docutils
.literal}) as well the accompanying point on (`q1`{.docutils .literal},
`q2`{.docutils .literal}).

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\`
**get_triangle_barycentric_coords**(point:
:ref:\`Vector3\<class_Vector3\>\`, a: :ref:\`Vector3\<class_Vector3\>\`,
b: :ref:\`Vector3\<class_Vector3\>\`, c:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Geometry3D_method_get_triangle_barycentric_coords\>\`

Returns a :ref:\`Vector3\<class_Vector3\>\` containing weights based on
how close a 3D position (`point`{.docutils .literal}) is to a
triangle\'s different vertices (`a`{.docutils .literal}, `b`{.docutils
.literal} and `c`{.docutils .literal}). This is useful for interpolating
between the data of different vertices in a triangle. One example use
case is using this to smoothly rotate over a mesh instead of relying
solely on face normals.

[Here is a more detailed explanation of barycentric
coordinates.](https://en.wikipedia.org/wiki/Barycentric_coordinate_system){.reference
.external}

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **ray_intersects_triangle**(from:
:ref:\`Vector3\<class_Vector3\>\`, dir:
:ref:\`Vector3\<class_Vector3\>\`, a: :ref:\`Vector3\<class_Vector3\>\`,
b: :ref:\`Vector3\<class_Vector3\>\`, c:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Geometry3D_method_ray_intersects_triangle\>\`

Tests if the 3D ray starting at `from`{.docutils .literal} with the
direction of `dir`{.docutils .literal} intersects the triangle specified
by `a`{.docutils .literal}, `b`{.docutils .literal} and `c`{.docutils
.literal}. If yes, returns the point of intersection as
:ref:\`Vector3\<class_Vector3\>\`. If no intersection takes place,
returns `null`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**segment_intersects_convex**(from: :ref:\`Vector3\<class_Vector3\>\`,
to: :ref:\`Vector3\<class_Vector3\>\`, planes:
:ref:\`Array\<class_Array\>\`\[:ref:\`Plane\<class_Plane\>\`\])
:ref:\`🔗\<class_Geometry3D_method_segment_intersects_convex\>\`

Given a convex hull defined though the :ref:\`Plane\<class_Plane\>\`s in
the array `planes`{.docutils .literal}, tests if the segment
(`from`{.docutils .literal}, `to`{.docutils .literal}) intersects with
that hull. If an intersection is found, returns a
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\` containing the
point the intersection and the hull\'s normal. Otherwise, returns an
empty array.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**segment_intersects_cylinder**(from: :ref:\`Vector3\<class_Vector3\>\`,
to: :ref:\`Vector3\<class_Vector3\>\`, height:
:ref:\`float\<class_float\>\`, radius: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Geometry3D_method_segment_intersects_cylinder\>\`

Checks if the segment (`from`{.docutils .literal}, `to`{.docutils
.literal}) intersects the cylinder with height `height`{.docutils
.literal} that is centered at the origin and has radius
`radius`{.docutils .literal}. If no, returns an empty
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`. If an
intersection takes place, the returned array contains the point of
intersection and the cylinder\'s normal at the point of intersection.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**segment_intersects_sphere**(from: :ref:\`Vector3\<class_Vector3\>\`,
to: :ref:\`Vector3\<class_Vector3\>\`, sphere_position:
:ref:\`Vector3\<class_Vector3\>\`, sphere_radius:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Geometry3D_method_segment_intersects_sphere\>\`

Checks if the segment (`from`{.docutils .literal}, `to`{.docutils
.literal}) intersects the sphere that is located at
`sphere_position`{.docutils .literal} and has radius
`sphere_radius`{.docutils .literal}. If no, returns an empty
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`. If yes, returns
a :ref:\`PackedVector3Array\<class_PackedVector3Array\>\` containing the
point of intersection and the sphere\'s normal at the point of
intersection.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **segment_intersects_triangle**(from:
:ref:\`Vector3\<class_Vector3\>\`, to:
:ref:\`Vector3\<class_Vector3\>\`, a: :ref:\`Vector3\<class_Vector3\>\`,
b: :ref:\`Vector3\<class_Vector3\>\`, c:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Geometry3D_method_segment_intersects_triangle\>\`

Tests if the segment (`from`{.docutils .literal}, `to`{.docutils
.literal}) intersects the triangle `a`{.docutils .literal},
`b`{.docutils .literal}, `c`{.docutils .literal}. If yes, returns the
point of intersection as :ref:\`Vector3\<class_Vector3\>\`. If no
intersection takes place, returns `null`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**tetrahedralize_delaunay**(points:
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`)
:ref:\`🔗\<class_Geometry3D_method_tetrahedralize_delaunay\>\`

Tetrahedralizes the volume specified by a discrete set of
`points`{.docutils .literal} in 3D space, ensuring that no point lies
within the circumsphere of any resulting tetrahedron. The method returns
a :ref:\`PackedInt32Array\<class_PackedInt32Array\>\` where each
tetrahedron consists of four consecutive point indices into the
`points`{.docutils .literal} array (resulting in an array with
`n * 4`{.docutils .literal} elements, where `n`{.docutils .literal} is
the number of tetrahedra found). If the tetrahedralization is
unsuccessful, an empty
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` is returned.
:::
::::::
:::::::
