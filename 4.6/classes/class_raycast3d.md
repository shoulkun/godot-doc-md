:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#raycast3d .section}
[]{#class-raycast3d}

# RayCast3D

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A ray in 3D space, used to find the first collision object it
intersects.

::: {#description .classref-introduction-group .section}
## Description

A raycast represents a ray from its origin to its
:ref:\`target_position\<class_RayCast3D_property_target_position\>\`
that finds the closest object along its path, if it intersects any.

**RayCast3D** can ignore some objects by adding them to an exception
list, by making its detection reporting ignore
:ref:\`Area3D\<class_Area3D\>\`s
(:ref:\`collide_with_areas\<class_RayCast3D_property_collide_with_areas\>\`)
or :ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\`s
(:ref:\`collide_with_bodies\<class_RayCast3D_property_collide_with_bodies\>\`),
or by configuring physics layers.

**RayCast3D** calculates intersection every physics frame, and it holds
the result until the next physics frame. For an immediate raycast, or if
you want to configure a **RayCast3D** multiple times within the same
physics frame, use
:ref:\`force_raycast_update()\<class_RayCast3D_method_force_raycast_update\>\`.

To sweep over a region of 3D space, you can approximate the region with
multiple **RayCast3D**s or use
:ref:\`ShapeCast3D\<class_ShapeCast3D\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Ray-casting \<../tutorials/physics/ray-casting\>\`
- [3D Voxel
  Demo](https://godotengine.org/asset-library/asset/2755){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ---------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`         :ref:\`collide_with_areas\<class_RayCast3D_property_collide_with_areas\>\`               `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`collide_with_bodies\<class_RayCast3D_property_collide_with_bodies\>\`             `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`collision_mask\<class_RayCast3D_property_collision_mask\>\`                       `1`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`       :ref:\`debug_shape_custom_color\<class_RayCast3D_property_debug_shape_custom_color\>\`   `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`debug_shape_thickness\<class_RayCast3D_property_debug_shape_thickness\>\`         `2`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`enabled\<class_RayCast3D_property_enabled\>\`                                     `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`exclude_parent\<class_RayCast3D_property_exclude_parent\>\`                       `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`hit_back_faces\<class_RayCast3D_property_hit_back_faces\>\`                       `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`hit_from_inside\<class_RayCast3D_property_hit_from_inside\>\`                     `false`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`target_position\<class_RayCast3D_property_target_position\>\`                     `Vector3(0, `{.docutils .literal}[`-1,`{.docutils .literal}](.pre)` 0)`{.docutils .literal}
  ----------------------------------- ---------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                            :ref:\`add_exception\<class_RayCast3D_method_add_exception\>\`(node: :ref:\`CollisionObject3D\<class_CollisionObject3D\>\`)
  \|void\|                            :ref:\`add_exception_rid\<class_RayCast3D_method_add_exception_rid\>\`(rid: :ref:\`RID\<class_RID\>\`)
  \|void\|                            :ref:\`clear_exceptions\<class_RayCast3D_method_clear_exceptions\>\`()
  \|void\|                            :ref:\`force_raycast_update\<class_RayCast3D_method_force_raycast_update\>\`()
  :ref:\`Object\<class_Object\>\`     :ref:\`get_collider\<class_RayCast3D_method_get_collider\>\`() \|const\|
  :ref:\`RID\<class_RID\>\`           :ref:\`get_collider_rid\<class_RayCast3D_method_get_collider_rid\>\`() \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_collider_shape\<class_RayCast3D_method_get_collider_shape\>\`() \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_collision_face_index\<class_RayCast3D_method_get_collision_face_index\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`get_collision_mask_value\<class_RayCast3D_method_get_collision_mask_value\>\`(layer_number: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_collision_normal\<class_RayCast3D_method_get_collision_normal\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_collision_point\<class_RayCast3D_method_get_collision_point\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_colliding\<class_RayCast3D_method_is_colliding\>\`() \|const\|
  \|void\|                            :ref:\`remove_exception\<class_RayCast3D_method_remove_exception\>\`(node: :ref:\`CollisionObject3D\<class_CollisionObject3D\>\`)
  \|void\|                            :ref:\`remove_exception_rid\<class_RayCast3D_method_remove_exception_rid\>\`(rid: :ref:\`RID\<class_RID\>\`)
  \|void\|                            :ref:\`set_collision_mask_value\<class_RayCast3D_method_set_collision_mask_value\>\`(layer_number: :ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
  ----------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **collide_with_areas** = `false`{.docutils
.literal} :ref:\`🔗\<class_RayCast3D_property_collide_with_areas\>\`

- \|void\| **set_collide_with_areas**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_collide_with_areas_enabled**()

If `true`{.docutils .literal}, collisions with
:ref:\`Area3D\<class_Area3D\>\`s will be reported.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **collide_with_bodies** = `true`{.docutils
.literal} :ref:\`🔗\<class_RayCast3D_property_collide_with_bodies\>\`

- \|void\| **set_collide_with_bodies**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_collide_with_bodies_enabled**()

If `true`{.docutils .literal}, collisions with
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\`s will be reported.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **collision_mask** = `1`{.docutils .literal}
:ref:\`🔗\<class_RayCast3D_property_collision_mask\>\`

- \|void\| **set_collision_mask**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_collision_mask**()

The ray\'s collision mask. Only objects in at least one collision layer
enabled in the mask will be detected. See [Collision layers and
masks](../tutorials/physics/physics_introduction.html#collision-layers-and-masks){.reference
.external} in the documentation for more information.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **debug_shape_custom_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_RayCast3D_property_debug_shape_custom_color\>\`

- \|void\| **set_debug_shape_custom_color**(value:
  :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_debug_shape_custom_color**()

The custom color to use to draw the shape in the editor and at run-time
if **Visible Collision Shapes** is enabled in the **Debug** menu. This
color will be highlighted at run-time if the **RayCast3D** is colliding
with something.

If set to `Color(0.0, 0.0, 0.0)`{.docutils .literal} (by default), the
color set in
:ref:\`ProjectSettings.debug/shapes/collision/shape_color\<class_ProjectSettings_property_debug/shapes/collision/shape_color\>\`
is used.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **debug_shape_thickness** = `2`{.docutils
.literal} :ref:\`🔗\<class_RayCast3D_property_debug_shape_thickness\>\`

- \|void\| **set_debug_shape_thickness**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_debug_shape_thickness**()

If set to `1`{.docutils .literal}, a line is used as the debug shape.
Otherwise, a truncated pyramid is drawn to represent the **RayCast3D**.
Requires **Visible Collision Shapes** to be enabled in the **Debug**
menu for the debug shape to be visible at run-time.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **enabled** = `true`{.docutils .literal}
:ref:\`🔗\<class_RayCast3D_property_enabled\>\`

- \|void\| **set_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_enabled**()

If `true`{.docutils .literal}, collisions will be reported.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **exclude_parent** = `true`{.docutils
.literal} :ref:\`🔗\<class_RayCast3D_property_exclude_parent\>\`

- \|void\| **set_exclude_parent_body**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_exclude_parent_body**()

If `true`{.docutils .literal}, this raycast will not report collisions
with its parent node. This property only has an effect if the parent
node is a :ref:\`CollisionObject3D\<class_CollisionObject3D\>\`. See
also :ref:\`Node.get_parent()\<class_Node_method_get_parent\>\` and
:ref:\`add_exception()\<class_RayCast3D_method_add_exception\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **hit_back_faces** = `true`{.docutils
.literal} :ref:\`🔗\<class_RayCast3D_property_hit_back_faces\>\`

- \|void\| **set_hit_back_faces**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_hit_back_faces_enabled**()

If `true`{.docutils .literal}, the ray will hit back faces with concave
polygon shapes with back face enabled or heightmap shapes.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **hit_from_inside** = `false`{.docutils
.literal} :ref:\`🔗\<class_RayCast3D_property_hit_from_inside\>\`

- \|void\| **set_hit_from_inside**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_hit_from_inside_enabled**()

If `true`{.docutils .literal}, the ray will detect a hit when starting
inside shapes. In this case the collision normal will be
`Vector3(0, 0, 0)`{.docutils .literal}. Does not affect shapes with no
volume like concave polygon or heightmap.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **target_position** =
`Vector3(0, `{.docutils .literal}[`-1,`{.docutils
.literal}](.pre)` 0)`{.docutils .literal}
:ref:\`🔗\<class_RayCast3D_property_target_position\>\`

- \|void\| **set_target_position**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_target_position**()

The ray\'s destination point, relative to this raycast\'s
:ref:\`Node3D.position\<class_Node3D_property_position\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_exception**(node:
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\`)
:ref:\`🔗\<class_RayCast3D_method_add_exception\>\`

Adds a collision exception so the ray does not report collisions with
the specified `node`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **add_exception_rid**(rid: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RayCast3D_method_add_exception_rid\>\`

Adds a collision exception so the ray does not report collisions with
the specified :ref:\`RID\<class_RID\>\`.

------------------------------------------------------------------------

\|void\| **clear_exceptions**()
:ref:\`🔗\<class_RayCast3D_method_clear_exceptions\>\`

Removes all collision exceptions for this ray.

------------------------------------------------------------------------

\|void\| **force_raycast_update**()
:ref:\`🔗\<class_RayCast3D_method_force_raycast_update\>\`

Updates the collision information for the ray immediately, without
waiting for the next `_physics_process`{.docutils .literal} call. Use
this method, for example, when the ray or its parent has changed state.

**Note:** :ref:\`enabled\<class_RayCast3D_property_enabled\>\` does not
need to be `true`{.docutils .literal} for this to work.

------------------------------------------------------------------------

:ref:\`Object\<class_Object\>\` **get_collider**() \|const\|
:ref:\`🔗\<class_RayCast3D_method_get_collider\>\`

Returns the first object that the ray intersects, or `null`{.docutils
.literal} if no object is intersecting the ray (i.e.
:ref:\`is_colliding()\<class_RayCast3D_method_is_colliding\>\` returns
`false`{.docutils .literal}).

**Note:** This object is not guaranteed to be a
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\`. For example, if
the ray intersects a :ref:\`CSGShape3D\<class_CSGShape3D\>\` or a
:ref:\`GridMap\<class_GridMap\>\`, the method will return a
:ref:\`CSGShape3D\<class_CSGShape3D\>\` or
:ref:\`GridMap\<class_GridMap\>\` instance.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_collider_rid**() \|const\|
:ref:\`🔗\<class_RayCast3D_method_get_collider_rid\>\`

Returns the :ref:\`RID\<class_RID\>\` of the first object that the ray
intersects, or an empty :ref:\`RID\<class_RID\>\` if no object is
intersecting the ray (i.e.
:ref:\`is_colliding()\<class_RayCast3D_method_is_colliding\>\` returns
`false`{.docutils .literal}).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collider_shape**() \|const\|
:ref:\`🔗\<class_RayCast3D_method_get_collider_shape\>\`

Returns the shape ID of the first object that the ray intersects, or
`0`{.docutils .literal} if no object is intersecting the ray (i.e.
:ref:\`is_colliding()\<class_RayCast3D_method_is_colliding\>\` returns
`false`{.docutils .literal}).

To get the intersected shape node, for a
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\` target, use:

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collision_face_index**() \|const\|
:ref:\`🔗\<class_RayCast3D_method_get_collision_face_index\>\`

Returns the collision object\'s face index at the collision point, or
[`-1`{.docutils .literal}](.pre) if the shape intersecting the ray is
not a :ref:\`ConcavePolygonShape3D\<class_ConcavePolygonShape3D\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_collision_mask_value**(layer_number:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_RayCast3D_method_get_collision_mask_value\>\`

Returns whether or not the specified layer of the
:ref:\`collision_mask\<class_RayCast3D_property_collision_mask\>\` is
enabled, given a `layer_number`{.docutils .literal} between 1 and 32.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_collision_normal**() \|const\|
:ref:\`🔗\<class_RayCast3D_method_get_collision_normal\>\`

Returns the normal of the intersecting object\'s shape at the collision
point, or `Vector3(0, 0, 0)`{.docutils .literal} if the ray starts
inside the shape and
:ref:\`hit_from_inside\<class_RayCast3D_property_hit_from_inside\>\` is
`true`{.docutils .literal}.

**Note:** Check that
:ref:\`is_colliding()\<class_RayCast3D_method_is_colliding\>\` returns
`true`{.docutils .literal} before calling this method to ensure the
returned normal is valid and up-to-date.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_collision_point**() \|const\|
:ref:\`🔗\<class_RayCast3D_method_get_collision_point\>\`

Returns the collision point at which the ray intersects the closest
object, in the global coordinate system. If
:ref:\`hit_from_inside\<class_RayCast3D_property_hit_from_inside\>\` is
`true`{.docutils .literal} and the ray starts inside of a collision
shape, this function will return the origin point of the ray.

**Note:** Check that
:ref:\`is_colliding()\<class_RayCast3D_method_is_colliding\>\` returns
`true`{.docutils .literal} before calling this method to ensure the
returned point is valid and up-to-date.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_colliding**() \|const\|
:ref:\`🔗\<class_RayCast3D_method_is_colliding\>\`

Returns whether any object is intersecting with the ray\'s vector
(considering the vector length).

------------------------------------------------------------------------

\|void\| **remove_exception**(node:
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\`)
:ref:\`🔗\<class_RayCast3D_method_remove_exception\>\`

Removes a collision exception so the ray can report collisions with the
specified `node`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **remove_exception_rid**(rid: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RayCast3D_method_remove_exception_rid\>\`

Removes a collision exception so the ray can report collisions with the
specified :ref:\`RID\<class_RID\>\`.

------------------------------------------------------------------------

\|void\| **set_collision_mask_value**(layer_number:
:ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_RayCast3D_method_set_collision_mask_value\>\`

Based on `value`{.docutils .literal}, enables or disables the specified
layer in the
:ref:\`collision_mask\<class_RayCast3D_property_collision_mask\>\`,
given a `layer_number`{.docutils .literal} between 1 and 32.
:::
:::::::::
::::::::::
