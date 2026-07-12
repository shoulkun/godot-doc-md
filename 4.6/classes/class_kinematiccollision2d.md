::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#kinematiccollision2d .section}
[]{#class-kinematiccollision2d}

# KinematicCollision2D

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Holds collision data from the movement of a
:ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\`.

::: {#description .classref-introduction-group .section}
## Description

Holds collision data from the movement of a
:ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\`, usually from
:ref:\`PhysicsBody2D.move_and_collide()\<class_PhysicsBody2D_method_move_and_collide\>\`.
When a :ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\` is moved, it stops
if it detects a collision with another body. If a collision is detected,
a **KinematicCollision2D** object is returned.

The collision data includes the colliding object, the remaining motion,
and the collision position. This data can be used to determine a custom
response to the collision.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`       :ref:\`get_angle\<class_KinematicCollision2D_method_get_angle\>\`(up_direction: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, -1)) \|const\|
  :ref:\`Object\<class_Object\>\`     :ref:\`get_collider\<class_KinematicCollision2D_method_get_collider\>\`() \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_collider_id\<class_KinematicCollision2D_method_get_collider_id\>\`() \|const\|
  :ref:\`RID\<class_RID\>\`           :ref:\`get_collider_rid\<class_KinematicCollision2D_method_get_collider_rid\>\`() \|const\|
  :ref:\`Object\<class_Object\>\`     :ref:\`get_collider_shape\<class_KinematicCollision2D_method_get_collider_shape\>\`() \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_collider_shape_index\<class_KinematicCollision2D_method_get_collider_shape_index\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_collider_velocity\<class_KinematicCollision2D_method_get_collider_velocity\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`get_depth\<class_KinematicCollision2D_method_get_depth\>\`() \|const\|
  :ref:\`Object\<class_Object\>\`     :ref:\`get_local_shape\<class_KinematicCollision2D_method_get_local_shape\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_normal\<class_KinematicCollision2D_method_get_normal\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_position\<class_KinematicCollision2D_method_get_position\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_remainder\<class_KinematicCollision2D_method_get_remainder\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_travel\<class_KinematicCollision2D_method_get_travel\>\`() \|const\|
  ----------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **get_angle**(up_direction:
:ref:\`Vector2\<class_Vector2\>\` = Vector2(0, -1)) \|const\|
:ref:\`🔗\<class_KinematicCollision2D_method_get_angle\>\`

Returns the collision angle according to `up_direction`{.docutils
.literal}, which is :ref:\`Vector2.UP\<class_Vector2_constant_UP\>\` by
default. This value is always positive.

------------------------------------------------------------------------

:ref:\`Object\<class_Object\>\` **get_collider**() \|const\|
:ref:\`🔗\<class_KinematicCollision2D_method_get_collider\>\`

Returns the colliding body\'s attached :ref:\`Object\<class_Object\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collider_id**() \|const\|
:ref:\`🔗\<class_KinematicCollision2D_method_get_collider_id\>\`

Returns the unique instance ID of the colliding body\'s attached
:ref:\`Object\<class_Object\>\`. See
:ref:\`Object.get_instance_id()\<class_Object_method_get_instance_id\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_collider_rid**() \|const\|
:ref:\`🔗\<class_KinematicCollision2D_method_get_collider_rid\>\`

Returns the colliding body\'s :ref:\`RID\<class_RID\>\` used by the
:ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\`.

------------------------------------------------------------------------

:ref:\`Object\<class_Object\>\` **get_collider_shape**() \|const\|
:ref:\`🔗\<class_KinematicCollision2D_method_get_collider_shape\>\`

Returns the colliding body\'s shape.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collider_shape_index**() \|const\|
:ref:\`🔗\<class_KinematicCollision2D_method_get_collider_shape_index\>\`

Returns the colliding body\'s shape index. See
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_collider_velocity**() \|const\|
:ref:\`🔗\<class_KinematicCollision2D_method_get_collider_velocity\>\`

Returns the colliding body\'s velocity.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_depth**() \|const\|
:ref:\`🔗\<class_KinematicCollision2D_method_get_depth\>\`

Returns the colliding body\'s length of overlap along the collision
normal.

------------------------------------------------------------------------

:ref:\`Object\<class_Object\>\` **get_local_shape**() \|const\|
:ref:\`🔗\<class_KinematicCollision2D_method_get_local_shape\>\`

Returns the moving object\'s colliding shape.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_normal**() \|const\|
:ref:\`🔗\<class_KinematicCollision2D_method_get_normal\>\`

Returns the colliding body\'s shape\'s normal at the point of collision.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_position**() \|const\|
:ref:\`🔗\<class_KinematicCollision2D_method_get_position\>\`

Returns the point of collision in global coordinates.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_remainder**() \|const\|
:ref:\`🔗\<class_KinematicCollision2D_method_get_remainder\>\`

Returns the moving object\'s remaining movement vector.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_travel**() \|const\|
:ref:\`🔗\<class_KinematicCollision2D_method_get_travel\>\`

Returns the moving object\'s travel before collision.
:::
::::::
:::::::
