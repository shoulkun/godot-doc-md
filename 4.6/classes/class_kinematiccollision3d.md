::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#kinematiccollision3d .section}
[]{#class-kinematiccollision3d}

# KinematicCollision3D

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Holds collision data from the movement of a
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\`.

::: {#description .classref-introduction-group .section}
## Description

Holds collision data from the movement of a
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\`, usually from
:ref:\`PhysicsBody3D.move_and_collide()\<class_PhysicsBody3D_method_move_and_collide\>\`.
When a :ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` is moved, it stops
if it detects a collision with another body. If a collision is detected,
a **KinematicCollision3D** object is returned.

The collision data includes the colliding object, the remaining motion,
and the collision position. This data can be used to determine a custom
response to the collision.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`       :ref:\`get_angle\<class_KinematicCollision3D_method_get_angle\>\`(collision_index: :ref:\`int\<class_int\>\` = 0, up_direction: :ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 1, 0)) \|const\|
  :ref:\`Object\<class_Object\>\`     :ref:\`get_collider\<class_KinematicCollision3D_method_get_collider\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_collider_id\<class_KinematicCollision3D_method_get_collider_id\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`RID\<class_RID\>\`           :ref:\`get_collider_rid\<class_KinematicCollision3D_method_get_collider_rid\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Object\<class_Object\>\`     :ref:\`get_collider_shape\<class_KinematicCollision3D_method_get_collider_shape\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_collider_shape_index\<class_KinematicCollision3D_method_get_collider_shape_index\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_collider_velocity\<class_KinematicCollision3D_method_get_collider_velocity\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_collision_count\<class_KinematicCollision3D_method_get_collision_count\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`get_depth\<class_KinematicCollision3D_method_get_depth\>\`() \|const\|
  :ref:\`Object\<class_Object\>\`     :ref:\`get_local_shape\<class_KinematicCollision3D_method_get_local_shape\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_normal\<class_KinematicCollision3D_method_get_normal\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_position\<class_KinematicCollision3D_method_get_position\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_remainder\<class_KinematicCollision3D_method_get_remainder\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_travel\<class_KinematicCollision3D_method_get_travel\>\`() \|const\|
  ----------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **get_angle**(collision_index:
:ref:\`int\<class_int\>\` = 0, up_direction:
:ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 1, 0)) \|const\|
:ref:\`🔗\<class_KinematicCollision3D_method_get_angle\>\`

Returns the collision angle according to `up_direction`{.docutils
.literal}, which is :ref:\`Vector3.UP\<class_Vector3_constant_UP\>\` by
default. This value is always positive.

------------------------------------------------------------------------

:ref:\`Object\<class_Object\>\` **get_collider**(collision_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_KinematicCollision3D_method_get_collider\>\`

Returns the colliding body\'s attached :ref:\`Object\<class_Object\>\`
given a collision index (the deepest collision by default).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collider_id**(collision_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_KinematicCollision3D_method_get_collider_id\>\`

Returns the unique instance ID of the colliding body\'s attached
:ref:\`Object\<class_Object\>\` given a collision index (the deepest
collision by default). See
:ref:\`Object.get_instance_id()\<class_Object_method_get_instance_id\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_collider_rid**(collision_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_KinematicCollision3D_method_get_collider_rid\>\`

Returns the colliding body\'s :ref:\`RID\<class_RID\>\` used by the
:ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\` given a collision
index (the deepest collision by default).

------------------------------------------------------------------------

:ref:\`Object\<class_Object\>\` **get_collider_shape**(collision_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_KinematicCollision3D_method_get_collider_shape\>\`

Returns the colliding body\'s shape given a collision index (the deepest
collision by default).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collider_shape_index**(collision_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_KinematicCollision3D_method_get_collider_shape_index\>\`

Returns the colliding body\'s shape index given a collision index (the
deepest collision by default). See
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\`
**get_collider_velocity**(collision_index: :ref:\`int\<class_int\>\` =
0) \|const\|
:ref:\`🔗\<class_KinematicCollision3D_method_get_collider_velocity\>\`

Returns the colliding body\'s velocity given a collision index (the
deepest collision by default).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collision_count**() \|const\|
:ref:\`🔗\<class_KinematicCollision3D_method_get_collision_count\>\`

Returns the number of detected collisions.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_depth**() \|const\|
:ref:\`🔗\<class_KinematicCollision3D_method_get_depth\>\`

Returns the colliding body\'s length of overlap along the collision
normal.

------------------------------------------------------------------------

:ref:\`Object\<class_Object\>\` **get_local_shape**(collision_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_KinematicCollision3D_method_get_local_shape\>\`

Returns the moving object\'s colliding shape given a collision index
(the deepest collision by default).

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_normal**(collision_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_KinematicCollision3D_method_get_normal\>\`

Returns the colliding body\'s shape\'s normal at the point of collision
given a collision index (the deepest collision by default).

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_position**(collision_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_KinematicCollision3D_method_get_position\>\`

Returns the point of collision in global coordinates given a collision
index (the deepest collision by default).

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_remainder**() \|const\|
:ref:\`🔗\<class_KinematicCollision3D_method_get_remainder\>\`

Returns the moving object\'s remaining movement vector.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_travel**() \|const\|
:ref:\`🔗\<class_KinematicCollision3D_method_get_travel\>\`

Returns the moving object\'s travel before collision.
:::
::::::
:::::::
