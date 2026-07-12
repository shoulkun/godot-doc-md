:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#raycast2d .section}
[]{#class-raycast2d}

# RayCast2D

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A ray in 2D space, used to find the first collision object it
intersects.

::: {#description .classref-introduction-group .section}
## Description

A raycast represents a ray from its origin to its
:ref:\`target_position\<class_RayCast2D_property_target_position\>\`
that finds the closest object along its path, if it intersects any.

**RayCast2D** can ignore some objects by adding them to an exception
list, by making its detection reporting ignore
:ref:\`Area2D\<class_Area2D\>\`s
(:ref:\`collide_with_areas\<class_RayCast2D_property_collide_with_areas\>\`)
or :ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\`s
(:ref:\`collide_with_bodies\<class_RayCast2D_property_collide_with_bodies\>\`),
or by configuring physics layers.

**RayCast2D** calculates intersection every physics frame, and it holds
the result until the next physics frame. For an immediate raycast, or if
you want to configure a **RayCast2D** multiple times within the same
physics frame, use
:ref:\`force_raycast_update()\<class_RayCast2D_method_force_raycast_update\>\`.

To sweep over a region of 2D space, you can approximate the region with
multiple **RayCast2D**s or use
:ref:\`ShapeCast2D\<class_ShapeCast2D\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Ray-casting \<../tutorials/physics/ray-casting\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ------------------------------------------------------------------------------ --------------------------------------
  :ref:\`bool\<class_bool\>\`         :ref:\`collide_with_areas\<class_RayCast2D_property_collide_with_areas\>\`     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`collide_with_bodies\<class_RayCast2D_property_collide_with_bodies\>\`   `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`collision_mask\<class_RayCast2D_property_collision_mask\>\`             `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`enabled\<class_RayCast2D_property_enabled\>\`                           `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`exclude_parent\<class_RayCast2D_property_exclude_parent\>\`             `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`hit_from_inside\<class_RayCast2D_property_hit_from_inside\>\`           `false`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`target_position\<class_RayCast2D_property_target_position\>\`           `Vector2(0, 50)`{.docutils .literal}
  ----------------------------------- ------------------------------------------------------------------------------ --------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                            :ref:\`add_exception\<class_RayCast2D_method_add_exception\>\`(node: :ref:\`CollisionObject2D\<class_CollisionObject2D\>\`)
  \|void\|                            :ref:\`add_exception_rid\<class_RayCast2D_method_add_exception_rid\>\`(rid: :ref:\`RID\<class_RID\>\`)
  \|void\|                            :ref:\`clear_exceptions\<class_RayCast2D_method_clear_exceptions\>\`()
  \|void\|                            :ref:\`force_raycast_update\<class_RayCast2D_method_force_raycast_update\>\`()
  :ref:\`Object\<class_Object\>\`     :ref:\`get_collider\<class_RayCast2D_method_get_collider\>\`() \|const\|
  :ref:\`RID\<class_RID\>\`           :ref:\`get_collider_rid\<class_RayCast2D_method_get_collider_rid\>\`() \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_collider_shape\<class_RayCast2D_method_get_collider_shape\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`get_collision_mask_value\<class_RayCast2D_method_get_collision_mask_value\>\`(layer_number: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_collision_normal\<class_RayCast2D_method_get_collision_normal\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_collision_point\<class_RayCast2D_method_get_collision_point\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_colliding\<class_RayCast2D_method_is_colliding\>\`() \|const\|
  \|void\|                            :ref:\`remove_exception\<class_RayCast2D_method_remove_exception\>\`(node: :ref:\`CollisionObject2D\<class_CollisionObject2D\>\`)
  \|void\|                            :ref:\`remove_exception_rid\<class_RayCast2D_method_remove_exception_rid\>\`(rid: :ref:\`RID\<class_RID\>\`)
  \|void\|                            :ref:\`set_collision_mask_value\<class_RayCast2D_method_set_collision_mask_value\>\`(layer_number: :ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
  ----------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **collide_with_areas** = `false`{.docutils
.literal} :ref:\`🔗\<class_RayCast2D_property_collide_with_areas\>\`

- \|void\| **set_collide_with_areas**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_collide_with_areas_enabled**()

If `true`{.docutils .literal}, collisions with
:ref:\`Area2D\<class_Area2D\>\`s will be reported.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **collide_with_bodies** = `true`{.docutils
.literal} :ref:\`🔗\<class_RayCast2D_property_collide_with_bodies\>\`

- \|void\| **set_collide_with_bodies**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_collide_with_bodies_enabled**()

If `true`{.docutils .literal}, collisions with
:ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\`s will be reported.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **collision_mask** = `1`{.docutils .literal}
:ref:\`🔗\<class_RayCast2D_property_collision_mask\>\`

- \|void\| **set_collision_mask**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_collision_mask**()

The ray\'s collision mask. Only objects in at least one collision layer
enabled in the mask will be detected. See [Collision layers and
masks](../tutorials/physics/physics_introduction.html#collision-layers-and-masks){.reference
.external} in the documentation for more information.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **enabled** = `true`{.docutils .literal}
:ref:\`🔗\<class_RayCast2D_property_enabled\>\`

- \|void\| **set_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_enabled**()

If `true`{.docutils .literal}, collisions will be reported.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **exclude_parent** = `true`{.docutils
.literal} :ref:\`🔗\<class_RayCast2D_property_exclude_parent\>\`

- \|void\| **set_exclude_parent_body**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_exclude_parent_body**()

If `true`{.docutils .literal}, this raycast will not report collisions
with its parent node. This property only has an effect if the parent
node is a :ref:\`CollisionObject2D\<class_CollisionObject2D\>\`. See
also :ref:\`Node.get_parent()\<class_Node_method_get_parent\>\` and
:ref:\`add_exception()\<class_RayCast2D_method_add_exception\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **hit_from_inside** = `false`{.docutils
.literal} :ref:\`🔗\<class_RayCast2D_property_hit_from_inside\>\`

- \|void\| **set_hit_from_inside**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_hit_from_inside_enabled**()

If `true`{.docutils .literal}, the ray will detect a hit when starting
inside shapes. In this case the collision normal will be
`Vector2(0, 0)`{.docutils .literal}. Does not affect concave polygon
shapes.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **target_position** =
`Vector2(0, 50)`{.docutils .literal}
:ref:\`🔗\<class_RayCast2D_property_target_position\>\`

- \|void\| **set_target_position**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_target_position**()

The ray\'s destination point, relative to this raycast\'s
:ref:\`Node2D.position\<class_Node2D_property_position\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_exception**(node:
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\`)
:ref:\`🔗\<class_RayCast2D_method_add_exception\>\`

Adds a collision exception so the ray does not report collisions with
the specified `node`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **add_exception_rid**(rid: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RayCast2D_method_add_exception_rid\>\`

Adds a collision exception so the ray does not report collisions with
the specified :ref:\`RID\<class_RID\>\`.

------------------------------------------------------------------------

\|void\| **clear_exceptions**()
:ref:\`🔗\<class_RayCast2D_method_clear_exceptions\>\`

Removes all collision exceptions for this ray.

------------------------------------------------------------------------

\|void\| **force_raycast_update**()
:ref:\`🔗\<class_RayCast2D_method_force_raycast_update\>\`

Updates the collision information for the ray immediately, without
waiting for the next `_physics_process`{.docutils .literal} call. Use
this method, for example, when the ray or its parent has changed state.

**Note:** :ref:\`enabled\<class_RayCast2D_property_enabled\>\` does not
need to be `true`{.docutils .literal} for this to work.

------------------------------------------------------------------------

:ref:\`Object\<class_Object\>\` **get_collider**() \|const\|
:ref:\`🔗\<class_RayCast2D_method_get_collider\>\`

Returns the first object that the ray intersects, or `null`{.docutils
.literal} if no object is intersecting the ray (i.e.
:ref:\`is_colliding()\<class_RayCast2D_method_is_colliding\>\` returns
`false`{.docutils .literal}).

**Note:** This object is not guaranteed to be a
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\`. For example, if
the ray intersects a :ref:\`TileMapLayer\<class_TileMapLayer\>\`, the
method will return a :ref:\`TileMapLayer\<class_TileMapLayer\>\`
instance.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_collider_rid**() \|const\|
:ref:\`🔗\<class_RayCast2D_method_get_collider_rid\>\`

Returns the :ref:\`RID\<class_RID\>\` of the first object that the ray
intersects, or an empty :ref:\`RID\<class_RID\>\` if no object is
intersecting the ray (i.e.
:ref:\`is_colliding()\<class_RayCast2D_method_is_colliding\>\` returns
`false`{.docutils .literal}).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collider_shape**() \|const\|
:ref:\`🔗\<class_RayCast2D_method_get_collider_shape\>\`

Returns the shape ID of the first object that the ray intersects, or
`0`{.docutils .literal} if no object is intersecting the ray (i.e.
:ref:\`is_colliding()\<class_RayCast2D_method_is_colliding\>\` returns
`false`{.docutils .literal}).

To get the intersected shape node, for a
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\` target, use:

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_collision_mask_value**(layer_number:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_RayCast2D_method_get_collision_mask_value\>\`

Returns whether or not the specified layer of the
:ref:\`collision_mask\<class_RayCast2D_property_collision_mask\>\` is
enabled, given a `layer_number`{.docutils .literal} between 1 and 32.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_collision_normal**() \|const\|
:ref:\`🔗\<class_RayCast2D_method_get_collision_normal\>\`

Returns the normal of the intersecting object\'s shape at the collision
point, or `Vector2(0, 0)`{.docutils .literal} if the ray starts inside
the shape and
:ref:\`hit_from_inside\<class_RayCast2D_property_hit_from_inside\>\` is
`true`{.docutils .literal}.

**Note:** Check that
:ref:\`is_colliding()\<class_RayCast2D_method_is_colliding\>\` returns
`true`{.docutils .literal} before calling this method to ensure the
returned normal is valid and up-to-date.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_collision_point**() \|const\|
:ref:\`🔗\<class_RayCast2D_method_get_collision_point\>\`

Returns the collision point at which the ray intersects the closest
object, in the global coordinate system. If
:ref:\`hit_from_inside\<class_RayCast2D_property_hit_from_inside\>\` is
`true`{.docutils .literal} and the ray starts inside of a collision
shape, this function will return the origin point of the ray.

**Note:** Check that
:ref:\`is_colliding()\<class_RayCast2D_method_is_colliding\>\` returns
`true`{.docutils .literal} before calling this method to ensure the
returned point is valid and up-to-date.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_colliding**() \|const\|
:ref:\`🔗\<class_RayCast2D_method_is_colliding\>\`

Returns whether any object is intersecting with the ray\'s vector
(considering the vector length).

------------------------------------------------------------------------

\|void\| **remove_exception**(node:
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\`)
:ref:\`🔗\<class_RayCast2D_method_remove_exception\>\`

Removes a collision exception so the ray can report collisions with the
specified `node`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **remove_exception_rid**(rid: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_RayCast2D_method_remove_exception_rid\>\`

Removes a collision exception so the ray can report collisions with the
specified :ref:\`RID\<class_RID\>\`.

------------------------------------------------------------------------

\|void\| **set_collision_mask_value**(layer_number:
:ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_RayCast2D_method_set_collision_mask_value\>\`

Based on `value`{.docutils .literal}, enables or disables the specified
layer in the
:ref:\`collision_mask\<class_RayCast2D_property_collision_mask\>\`,
given a `layer_number`{.docutils .literal} between 1 and 32.
:::
:::::::::
::::::::::
