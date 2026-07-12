::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#shapecast2d .section}
[]{#class-shapecast2d}

# ShapeCast2D

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A 2D shape that sweeps a region of space to detect
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\`s.

::: {#description .classref-introduction-group .section}
## Description

Shape casting allows to detect collision objects by sweeping its
:ref:\`shape\<class_ShapeCast2D_property_shape\>\` along the cast
direction determined by
:ref:\`target_position\<class_ShapeCast2D_property_target_position\>\`.
This is similar to :ref:\`RayCast2D\<class_RayCast2D\>\`, but it allows
for sweeping a region of space, rather than just a straight line.
**ShapeCast2D** can detect multiple collision objects. It is useful for
things like wide laser beams or snapping a simple shape to a floor.

Immediate collision overlaps can be done with the
:ref:\`target_position\<class_ShapeCast2D_property_target_position\>\`
set to `Vector2(0, 0)`{.docutils .literal} and by calling
:ref:\`force_shapecast_update()\<class_ShapeCast2D_method_force_shapecast_update\>\`
within the same physics frame. This helps to overcome some limitations
of :ref:\`Area2D\<class_Area2D\>\` when used as an instantaneous
detection area, as collision information isn\'t immediately available to
it.

**Note:** Shape casting is more computationally expensive than ray
casting.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- -------------------------------------------------------------------------------- --------------------------------------
  :ref:\`bool\<class_bool\>\`         :ref:\`collide_with_areas\<class_ShapeCast2D_property_collide_with_areas\>\`     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`collide_with_bodies\<class_ShapeCast2D_property_collide_with_bodies\>\`   `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`collision_mask\<class_ShapeCast2D_property_collision_mask\>\`             `1`{.docutils .literal}
  :ref:\`Array\<class_Array\>\`       :ref:\`collision_result\<class_ShapeCast2D_property_collision_result\>\`         `[]`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`enabled\<class_ShapeCast2D_property_enabled\>\`                           `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`         :ref:\`exclude_parent\<class_ShapeCast2D_property_exclude_parent\>\`             `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`       :ref:\`margin\<class_ShapeCast2D_property_margin\>\`                             `0.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`max_results\<class_ShapeCast2D_property_max_results\>\`                   `32`{.docutils .literal}
  :ref:\`Shape2D\<class_Shape2D\>\`   :ref:\`shape\<class_ShapeCast2D_property_shape\>\`                                
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`target_position\<class_ShapeCast2D_property_target_position\>\`           `Vector2(0, 50)`{.docutils .literal}
  ----------------------------------- -------------------------------------------------------------------------------- --------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                            :ref:\`add_exception\<class_ShapeCast2D_method_add_exception\>\`(node: :ref:\`CollisionObject2D\<class_CollisionObject2D\>\`)
  \|void\|                            :ref:\`add_exception_rid\<class_ShapeCast2D_method_add_exception_rid\>\`(rid: :ref:\`RID\<class_RID\>\`)
  \|void\|                            :ref:\`clear_exceptions\<class_ShapeCast2D_method_clear_exceptions\>\`()
  \|void\|                            :ref:\`force_shapecast_update\<class_ShapeCast2D_method_force_shapecast_update\>\`()
  :ref:\`float\<class_float\>\`       :ref:\`get_closest_collision_safe_fraction\<class_ShapeCast2D_method_get_closest_collision_safe_fraction\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`get_closest_collision_unsafe_fraction\<class_ShapeCast2D_method_get_closest_collision_unsafe_fraction\>\`() \|const\|
  :ref:\`Object\<class_Object\>\`     :ref:\`get_collider\<class_ShapeCast2D_method_get_collider\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`RID\<class_RID\>\`           :ref:\`get_collider_rid\<class_ShapeCast2D_method_get_collider_rid\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_collider_shape\<class_ShapeCast2D_method_get_collider_shape\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_collision_count\<class_ShapeCast2D_method_get_collision_count\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`get_collision_mask_value\<class_ShapeCast2D_method_get_collision_mask_value\>\`(layer_number: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_collision_normal\<class_ShapeCast2D_method_get_collision_normal\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_collision_point\<class_ShapeCast2D_method_get_collision_point\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`is_colliding\<class_ShapeCast2D_method_is_colliding\>\`() \|const\|
  \|void\|                            :ref:\`remove_exception\<class_ShapeCast2D_method_remove_exception\>\`(node: :ref:\`CollisionObject2D\<class_CollisionObject2D\>\`)
  \|void\|                            :ref:\`remove_exception_rid\<class_ShapeCast2D_method_remove_exception_rid\>\`(rid: :ref:\`RID\<class_RID\>\`)
  \|void\|                            :ref:\`set_collision_mask_value\<class_ShapeCast2D_method_set_collision_mask_value\>\`(layer_number: :ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **collide_with_areas** = `false`{.docutils
.literal} :ref:\`🔗\<class_ShapeCast2D_property_collide_with_areas\>\`

- \|void\| **set_collide_with_areas**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_collide_with_areas_enabled**()

If `true`{.docutils .literal}, collisions with
:ref:\`Area2D\<class_Area2D\>\`s will be reported.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **collide_with_bodies** = `true`{.docutils
.literal} :ref:\`🔗\<class_ShapeCast2D_property_collide_with_bodies\>\`

- \|void\| **set_collide_with_bodies**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_collide_with_bodies_enabled**()

If `true`{.docutils .literal}, collisions with
:ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\`s will be reported.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **collision_mask** = `1`{.docutils .literal}
:ref:\`🔗\<class_ShapeCast2D_property_collision_mask\>\`

- \|void\| **set_collision_mask**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_collision_mask**()

The shape\'s collision mask. Only objects in at least one collision
layer enabled in the mask will be detected. See [Collision layers and
masks](../tutorials/physics/physics_introduction.html#collision-layers-and-masks){.reference
.external} in the documentation for more information.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **collision_result** = `[]`{.docutils
.literal} :ref:\`🔗\<class_ShapeCast2D_property_collision_result\>\`

- :ref:\`Array\<class_Array\>\` **get_collision_result**()

Returns the complete collision information from the collision sweep. The
data returned is the same as in the
:ref:\`PhysicsDirectSpaceState2D.get_rest_info()\<class_PhysicsDirectSpaceState2D_method_get_rest_info\>\`
method.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **enabled** = `true`{.docutils .literal}
:ref:\`🔗\<class_ShapeCast2D_property_enabled\>\`

- \|void\| **set_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_enabled**()

If `true`{.docutils .literal}, collisions will be reported.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **exclude_parent** = `true`{.docutils
.literal} :ref:\`🔗\<class_ShapeCast2D_property_exclude_parent\>\`

- \|void\| **set_exclude_parent_body**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_exclude_parent_body**()

If `true`{.docutils .literal}, the parent node will be excluded from
collision detection.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **margin** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_ShapeCast2D_property_margin\>\`

- \|void\| **set_margin**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_margin**()

The collision margin for the shape. A larger margin helps detecting
collisions more consistently, at the cost of precision.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_results** = `32`{.docutils .literal}
:ref:\`🔗\<class_ShapeCast2D_property_max_results\>\`

- \|void\| **set_max_results**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max_results**()

The number of intersections can be limited with this parameter, to
reduce the processing time.

------------------------------------------------------------------------

:ref:\`Shape2D\<class_Shape2D\>\` **shape**
:ref:\`🔗\<class_ShapeCast2D_property_shape\>\`

- \|void\| **set_shape**(value: :ref:\`Shape2D\<class_Shape2D\>\`)
- :ref:\`Shape2D\<class_Shape2D\>\` **get_shape**()

The shape to be used for collision queries.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **target_position** =
`Vector2(0, 50)`{.docutils .literal}
:ref:\`🔗\<class_ShapeCast2D_property_target_position\>\`

- \|void\| **set_target_position**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_target_position**()

The shape\'s destination point, relative to this node\'s
:ref:\`Node2D.position\<class_Node2D_property_position\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_exception**(node:
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\`)
:ref:\`🔗\<class_ShapeCast2D_method_add_exception\>\`

Adds a collision exception so the shape does not report collisions with
the specified node.

------------------------------------------------------------------------

\|void\| **add_exception_rid**(rid: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_ShapeCast2D_method_add_exception_rid\>\`

Adds a collision exception so the shape does not report collisions with
the specified :ref:\`RID\<class_RID\>\`.

------------------------------------------------------------------------

\|void\| **clear_exceptions**()
:ref:\`🔗\<class_ShapeCast2D_method_clear_exceptions\>\`

Removes all collision exceptions for this shape.

------------------------------------------------------------------------

\|void\| **force_shapecast_update**()
:ref:\`🔗\<class_ShapeCast2D_method_force_shapecast_update\>\`

Updates the collision information for the shape immediately, without
waiting for the next `_physics_process`{.docutils .literal} call. Use
this method, for example, when the shape or its parent has changed
state.

**Note:** Setting :ref:\`enabled\<class_ShapeCast2D_property_enabled\>\`
to `true`{.docutils .literal} is not required for this to work.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_closest_collision_safe_fraction**()
\|const\|
:ref:\`🔗\<class_ShapeCast2D_method_get_closest_collision_safe_fraction\>\`

Returns the fraction from this cast\'s origin to its
:ref:\`target_position\<class_ShapeCast2D_property_target_position\>\`
of how far the shape can move without triggering a collision, as a value
between `0.0`{.docutils .literal} and `1.0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\`
**get_closest_collision_unsafe_fraction**() \|const\|
:ref:\`🔗\<class_ShapeCast2D_method_get_closest_collision_unsafe_fraction\>\`

Returns the fraction from this cast\'s origin to its
:ref:\`target_position\<class_ShapeCast2D_property_target_position\>\`
of how far the shape must move to trigger a collision, as a value
between `0.0`{.docutils .literal} and `1.0`{.docutils .literal}.

In ideal conditions this would be the same as
:ref:\`get_closest_collision_safe_fraction()\<class_ShapeCast2D_method_get_closest_collision_safe_fraction\>\`,
however shape casting is calculated in discrete steps, so the precise
point of collision can occur between two calculated positions.

------------------------------------------------------------------------

:ref:\`Object\<class_Object\>\` **get_collider**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ShapeCast2D_method_get_collider\>\`

Returns the collided :ref:\`Object\<class_Object\>\` of one of the
multiple collisions at `index`{.docutils .literal}, or `null`{.docutils
.literal} if no object is intersecting the shape (i.e.
:ref:\`is_colliding()\<class_ShapeCast2D_method_is_colliding\>\` returns
`false`{.docutils .literal}).

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_collider_rid**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ShapeCast2D_method_get_collider_rid\>\`

Returns the :ref:\`RID\<class_RID\>\` of the collided object of one of
the multiple collisions at `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collider_shape**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ShapeCast2D_method_get_collider_shape\>\`

Returns the shape ID of the colliding shape of one of the multiple
collisions at `index`{.docutils .literal}, or `0`{.docutils .literal} if
no object is intersecting the shape (i.e.
:ref:\`is_colliding()\<class_ShapeCast2D_method_is_colliding\>\` returns
`false`{.docutils .literal}).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collision_count**() \|const\|
:ref:\`🔗\<class_ShapeCast2D_method_get_collision_count\>\`

The number of collisions detected at the point of impact. Use this to
iterate over multiple collisions as provided by
:ref:\`get_collider()\<class_ShapeCast2D_method_get_collider\>\`,
:ref:\`get_collider_shape()\<class_ShapeCast2D_method_get_collider_shape\>\`,
:ref:\`get_collision_point()\<class_ShapeCast2D_method_get_collision_point\>\`,
and
:ref:\`get_collision_normal()\<class_ShapeCast2D_method_get_collision_normal\>\`
methods.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_collision_mask_value**(layer_number:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ShapeCast2D_method_get_collision_mask_value\>\`

Returns whether or not the specified layer of the
:ref:\`collision_mask\<class_ShapeCast2D_property_collision_mask\>\` is
enabled, given a `layer_number`{.docutils .literal} between 1 and 32.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_collision_normal**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ShapeCast2D_method_get_collision_normal\>\`

Returns the normal of one of the multiple collisions at
`index`{.docutils .literal} of the intersecting object.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_collision_point**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ShapeCast2D_method_get_collision_point\>\`

Returns the collision point of one of the multiple collisions at
`index`{.docutils .literal} where the shape intersects the colliding
object.

**Note:** This point is in the **global** coordinate system.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_colliding**() \|const\|
:ref:\`🔗\<class_ShapeCast2D_method_is_colliding\>\`

Returns whether any object is intersecting with the shape\'s vector
(considering the vector length).

------------------------------------------------------------------------

\|void\| **remove_exception**(node:
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\`)
:ref:\`🔗\<class_ShapeCast2D_method_remove_exception\>\`

Removes a collision exception so the shape does report collisions with
the specified node.

------------------------------------------------------------------------

\|void\| **remove_exception_rid**(rid: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_ShapeCast2D_method_remove_exception_rid\>\`

Removes a collision exception so the shape does report collisions with
the specified :ref:\`RID\<class_RID\>\`.

------------------------------------------------------------------------

\|void\| **set_collision_mask_value**(layer_number:
:ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_ShapeCast2D_method_set_collision_mask_value\>\`

Based on `value`{.docutils .literal}, enables or disables the specified
layer in the
:ref:\`collision_mask\<class_ShapeCast2D_property_collision_mask\>\`,
given a `layer_number`{.docutils .literal} between 1 and 32.
:::
::::::::
:::::::::
