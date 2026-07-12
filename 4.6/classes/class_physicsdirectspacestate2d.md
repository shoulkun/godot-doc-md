:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#physicsdirectspacestate2d .section}
[]{#class-physicsdirectspacestate2d}

# PhysicsDirectSpaceState2D

**Inherits:** :ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`PhysicsDirectSpaceState2DExtension\<class_PhysicsDirectSpaceState2DExtension\>\`

Provides direct access to a physics space in the
:ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\`.

::: {#description .classref-introduction-group .section}
## Description

Provides direct access to a physics space in the
:ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\`. It\'s used mainly to
do queries against objects and areas residing in a given space.

**Note:** This class is not meant to be instantiated directly. Use
:ref:\`World2D.direct_space_state\<class_World2D_property_direct_space_state\>\`
to get the world\'s physics 2D space state.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Physics introduction
  \<../tutorials/physics/physics_introduction\>\`
- :doc:\`Ray-casting \<../tutorials/physics/ray-casting\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`                    :ref:\`cast_motion\<class_PhysicsDirectSpaceState2D_method_cast_motion\>\`(parameters: :ref:\`PhysicsShapeQueryParameters2D\<class_PhysicsShapeQueryParameters2D\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`Vector2\<class_Vector2\>\`\]         :ref:\`collide_shape\<class_PhysicsDirectSpaceState2D_method_collide_shape\>\`(parameters: :ref:\`PhysicsShapeQueryParameters2D\<class_PhysicsShapeQueryParameters2D\>\`, max_results: :ref:\`int\<class_int\>\` = 32)
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`get_rest_info\<class_PhysicsDirectSpaceState2D_method_get_rest_info\>\`(parameters: :ref:\`PhysicsShapeQueryParameters2D\<class_PhysicsShapeQueryParameters2D\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`intersect_point\<class_PhysicsDirectSpaceState2D_method_intersect_point\>\`(parameters: :ref:\`PhysicsPointQueryParameters2D\<class_PhysicsPointQueryParameters2D\>\`, max_results: :ref:\`int\<class_int\>\` = 32)
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`intersect_ray\<class_PhysicsDirectSpaceState2D_method_intersect_ray\>\`(parameters: :ref:\`PhysicsRayQueryParameters2D\<class_PhysicsRayQueryParameters2D\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`intersect_shape\<class_PhysicsDirectSpaceState2D_method_intersect_shape\>\`(parameters: :ref:\`PhysicsShapeQueryParameters2D\<class_PhysicsShapeQueryParameters2D\>\`, max_results: :ref:\`int\<class_int\>\` = 32)
  -------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`
**cast_motion**(parameters:
:ref:\`PhysicsShapeQueryParameters2D\<class_PhysicsShapeQueryParameters2D\>\`)
:ref:\`🔗\<class_PhysicsDirectSpaceState2D_method_cast_motion\>\`

Checks how far a :ref:\`Shape2D\<class_Shape2D\>\` can move without
colliding. All the parameters for the query, including the shape and the
motion, are supplied through a
:ref:\`PhysicsShapeQueryParameters2D\<class_PhysicsShapeQueryParameters2D\>\`
object.

Returns an array with the safe and unsafe proportions (between 0 and 1)
of the motion. The safe proportion is the maximum fraction of the motion
that can be made without a collision. The unsafe proportion is the
minimum fraction of the distance that must be moved for a collision. If
no collision is detected a result of `[1.0, 1.0]`{.docutils .literal}
will be returned.

**Note:** Any :ref:\`Shape2D\<class_Shape2D\>\`s that the shape is
already colliding with e.g. inside of, will be ignored. Use
:ref:\`collide_shape()\<class_PhysicsDirectSpaceState2D_method_collide_shape\>\`
to determine the :ref:\`Shape2D\<class_Shape2D\>\`s that the shape is
already colliding with.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Vector2\<class_Vector2\>\`\]
**collide_shape**(parameters:
:ref:\`PhysicsShapeQueryParameters2D\<class_PhysicsShapeQueryParameters2D\>\`,
max_results: :ref:\`int\<class_int\>\` = 32)
:ref:\`🔗\<class_PhysicsDirectSpaceState2D_method_collide_shape\>\`

Checks the intersections of a shape, given through a
:ref:\`PhysicsShapeQueryParameters2D\<class_PhysicsShapeQueryParameters2D\>\`
object, against the space. The resulting array contains a list of points
where the shape intersects another. Like with
:ref:\`intersect_shape()\<class_PhysicsDirectSpaceState2D_method_intersect_shape\>\`,
the number of returned results can be limited to save processing time.

Returned points are a list of pairs of contact points. For each pair the
first one is in the shape passed in
:ref:\`PhysicsShapeQueryParameters2D\<class_PhysicsShapeQueryParameters2D\>\`
object, second one is in the collided shape from the physics space.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **get_rest_info**(parameters:
:ref:\`PhysicsShapeQueryParameters2D\<class_PhysicsShapeQueryParameters2D\>\`)
:ref:\`🔗\<class_PhysicsDirectSpaceState2D_method_get_rest_info\>\`

Checks the intersections of a shape, given through a
:ref:\`PhysicsShapeQueryParameters2D\<class_PhysicsShapeQueryParameters2D\>\`
object, against the space. If it collides with more than one shape, the
nearest one is selected. The returned object is a dictionary containing
the following fields:

`collider_id`{.docutils .literal}: The colliding object\'s ID.

`linear_velocity`{.docutils .literal}: The colliding object\'s velocity
:ref:\`Vector2\<class_Vector2\>\`. If the object is an
:ref:\`Area2D\<class_Area2D\>\`, the result is `(0, 0)`{.docutils
.literal}.

`normal`{.docutils .literal}: The collision normal of the query shape at
the intersection point, pointing away from the intersecting object.

`point`{.docutils .literal}: The intersection point.

`rid`{.docutils .literal}: The intersecting object\'s
:ref:\`RID\<class_RID\>\`.

`shape`{.docutils .literal}: The shape index of the colliding shape.

If the shape did not intersect anything, then an empty dictionary is
returned instead.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**intersect_point**(parameters:
:ref:\`PhysicsPointQueryParameters2D\<class_PhysicsPointQueryParameters2D\>\`,
max_results: :ref:\`int\<class_int\>\` = 32)
:ref:\`🔗\<class_PhysicsDirectSpaceState2D_method_intersect_point\>\`

Checks whether a point is inside any solid shape. Position and other
parameters are defined through
:ref:\`PhysicsPointQueryParameters2D\<class_PhysicsPointQueryParameters2D\>\`.
The shapes the point is inside of are returned in an array containing
dictionaries with the following fields:

`collider`{.docutils .literal}: The colliding object.

`collider_id`{.docutils .literal}: The colliding object\'s ID.

`rid`{.docutils .literal}: The intersecting object\'s
:ref:\`RID\<class_RID\>\`.

`shape`{.docutils .literal}: The shape index of the colliding shape.

The number of intersections can be limited with the
`max_results`{.docutils .literal} parameter, to reduce the processing
time.

**Note:** :ref:\`ConcavePolygonShape2D\<class_ConcavePolygonShape2D\>\`s
and :ref:\`CollisionPolygon2D\<class_CollisionPolygon2D\>\`s in
`Segments`{.docutils .literal} build mode are not solid shapes.
Therefore, they will not be detected.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **intersect_ray**(parameters:
:ref:\`PhysicsRayQueryParameters2D\<class_PhysicsRayQueryParameters2D\>\`)
:ref:\`🔗\<class_PhysicsDirectSpaceState2D_method_intersect_ray\>\`

Intersects a ray in a given space. Ray position and other parameters are
defined through
:ref:\`PhysicsRayQueryParameters2D\<class_PhysicsRayQueryParameters2D\>\`.
The returned object is a dictionary with the following fields:

`collider`{.docutils .literal}: The colliding object.

`collider_id`{.docutils .literal}: The colliding object\'s ID.

`normal`{.docutils .literal}: The object\'s surface normal at the
intersection point, or `Vector2(0, 0)`{.docutils .literal} if the ray
starts inside the shape and
:ref:\`PhysicsRayQueryParameters2D.hit_from_inside\<class_PhysicsRayQueryParameters2D_property_hit_from_inside\>\`
is `true`{.docutils .literal}.

`position`{.docutils .literal}: The intersection point.

`rid`{.docutils .literal}: The intersecting object\'s
:ref:\`RID\<class_RID\>\`.

`shape`{.docutils .literal}: The shape index of the colliding shape.

If the ray did not intersect anything, then an empty dictionary is
returned instead.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**intersect_shape**(parameters:
:ref:\`PhysicsShapeQueryParameters2D\<class_PhysicsShapeQueryParameters2D\>\`,
max_results: :ref:\`int\<class_int\>\` = 32)
:ref:\`🔗\<class_PhysicsDirectSpaceState2D_method_intersect_shape\>\`

Checks the intersections of a shape, given through a
:ref:\`PhysicsShapeQueryParameters2D\<class_PhysicsShapeQueryParameters2D\>\`
object, against the space. The intersected shapes are returned in an
array containing dictionaries with the following fields:

`collider`{.docutils .literal}: The colliding object.

`collider_id`{.docutils .literal}: The colliding object\'s ID.

`rid`{.docutils .literal}: The intersecting object\'s
:ref:\`RID\<class_RID\>\`.

`shape`{.docutils .literal}: The shape index of the colliding shape.

The number of intersections can be limited with the
`max_results`{.docutils .literal} parameter, to reduce the processing
time.
:::
:::::::
::::::::
