::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#physicstestmotionresult2d .section}
[]{#class-physicstestmotionresult2d}

# PhysicsTestMotionResult2D

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Describes the motion and collision result from
:ref:\`PhysicsServer2D.body_test_motion()\<class_PhysicsServer2D_method_body_test_motion\>\`.

::: {#description .classref-introduction-group .section}
## Description

Describes the motion and collision result from
:ref:\`PhysicsServer2D.body_test_motion()\<class_PhysicsServer2D_method_body_test_motion\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ----------------------------------------------------------------------------------------------------------------------------
  :ref:\`Object\<class_Object\>\`     :ref:\`get_collider\<class_PhysicsTestMotionResult2D_method_get_collider\>\`() \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_collider_id\<class_PhysicsTestMotionResult2D_method_get_collider_id\>\`() \|const\|
  :ref:\`RID\<class_RID\>\`           :ref:\`get_collider_rid\<class_PhysicsTestMotionResult2D_method_get_collider_rid\>\`() \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_collider_shape\<class_PhysicsTestMotionResult2D_method_get_collider_shape\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_collider_velocity\<class_PhysicsTestMotionResult2D_method_get_collider_velocity\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`get_collision_depth\<class_PhysicsTestMotionResult2D_method_get_collision_depth\>\`() \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_collision_local_shape\<class_PhysicsTestMotionResult2D_method_get_collision_local_shape\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_collision_normal\<class_PhysicsTestMotionResult2D_method_get_collision_normal\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_collision_point\<class_PhysicsTestMotionResult2D_method_get_collision_point\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`get_collision_safe_fraction\<class_PhysicsTestMotionResult2D_method_get_collision_safe_fraction\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`get_collision_unsafe_fraction\<class_PhysicsTestMotionResult2D_method_get_collision_unsafe_fraction\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_remainder\<class_PhysicsTestMotionResult2D_method_get_remainder\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_travel\<class_PhysicsTestMotionResult2D_method_get_travel\>\`() \|const\|
  ----------------------------------- ----------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Object\<class_Object\>\` **get_collider**() \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult2D_method_get_collider\>\`

Returns the colliding body\'s attached :ref:\`Object\<class_Object\>\`,
if a collision occurred.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collider_id**() \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult2D_method_get_collider_id\>\`

Returns the unique instance ID of the colliding body\'s attached
:ref:\`Object\<class_Object\>\`, if a collision occurred. See
:ref:\`Object.get_instance_id()\<class_Object_method_get_instance_id\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_collider_rid**() \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult2D_method_get_collider_rid\>\`

Returns the colliding body\'s :ref:\`RID\<class_RID\>\` used by the
:ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\`, if a collision
occurred.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collider_shape**() \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult2D_method_get_collider_shape\>\`

Returns the colliding body\'s shape index, if a collision occurred. See
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_collider_velocity**() \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult2D_method_get_collider_velocity\>\`

Returns the colliding body\'s velocity, if a collision occurred.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_collision_depth**() \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult2D_method_get_collision_depth\>\`

Returns the length of overlap along the collision normal, if a collision
occurred.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collision_local_shape**() \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult2D_method_get_collision_local_shape\>\`

Returns the moving object\'s colliding shape, if a collision occurred.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_collision_normal**() \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult2D_method_get_collision_normal\>\`

Returns the colliding body\'s shape\'s normal at the point of collision,
if a collision occurred.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_collision_point**() \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult2D_method_get_collision_point\>\`

Returns the point of collision in global coordinates, if a collision
occurred.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_collision_safe_fraction**()
\|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult2D_method_get_collision_safe_fraction\>\`

Returns the maximum fraction of the motion that can occur without a
collision, between `0`{.docutils .literal} and `1`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_collision_unsafe_fraction**()
\|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult2D_method_get_collision_unsafe_fraction\>\`

Returns the minimum fraction of the motion needed to collide, if a
collision occurred, between `0`{.docutils .literal} and `1`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_remainder**() \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult2D_method_get_remainder\>\`

Returns the moving object\'s remaining movement vector.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_travel**() \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult2D_method_get_travel\>\`

Returns the moving object\'s travel before collision.
:::
::::::
:::::::
