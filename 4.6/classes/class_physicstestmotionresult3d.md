::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#physicstestmotionresult3d .section}
[]{#class-physicstestmotionresult3d}

# PhysicsTestMotionResult3D

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Describes the motion and collision result from
:ref:\`PhysicsServer3D.body_test_motion()\<class_PhysicsServer3D_method_body_test_motion\>\`.

::: {#description .classref-introduction-group .section}
## Description

Describes the motion and collision result from
:ref:\`PhysicsServer3D.body_test_motion()\<class_PhysicsServer3D_method_body_test_motion\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Object\<class_Object\>\`     :ref:\`get_collider\<class_PhysicsTestMotionResult3D_method_get_collider\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_collider_id\<class_PhysicsTestMotionResult3D_method_get_collider_id\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`RID\<class_RID\>\`           :ref:\`get_collider_rid\<class_PhysicsTestMotionResult3D_method_get_collider_rid\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_collider_shape\<class_PhysicsTestMotionResult3D_method_get_collider_shape\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_collider_velocity\<class_PhysicsTestMotionResult3D_method_get_collider_velocity\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_collision_count\<class_PhysicsTestMotionResult3D_method_get_collision_count\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`get_collision_depth\<class_PhysicsTestMotionResult3D_method_get_collision_depth\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_collision_local_shape\<class_PhysicsTestMotionResult3D_method_get_collision_local_shape\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_collision_normal\<class_PhysicsTestMotionResult3D_method_get_collision_normal\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_collision_point\<class_PhysicsTestMotionResult3D_method_get_collision_point\>\`(collision_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`get_collision_safe_fraction\<class_PhysicsTestMotionResult3D_method_get_collision_safe_fraction\>\`() \|const\|
  :ref:\`float\<class_float\>\`       :ref:\`get_collision_unsafe_fraction\<class_PhysicsTestMotionResult3D_method_get_collision_unsafe_fraction\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_remainder\<class_PhysicsTestMotionResult3D_method_get_remainder\>\`() \|const\|
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`get_travel\<class_PhysicsTestMotionResult3D_method_get_travel\>\`() \|const\|
  ----------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Object\<class_Object\>\` **get_collider**(collision_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult3D_method_get_collider\>\`

Returns the colliding body\'s attached :ref:\`Object\<class_Object\>\`
given a collision index (the deepest collision by default), if a
collision occurred.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collider_id**(collision_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult3D_method_get_collider_id\>\`

Returns the unique instance ID of the colliding body\'s attached
:ref:\`Object\<class_Object\>\` given a collision index (the deepest
collision by default), if a collision occurred. See
:ref:\`Object.get_instance_id()\<class_Object_method_get_instance_id\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_collider_rid**(collision_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult3D_method_get_collider_rid\>\`

Returns the colliding body\'s :ref:\`RID\<class_RID\>\` used by the
:ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\` given a collision
index (the deepest collision by default), if a collision occurred.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collider_shape**(collision_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult3D_method_get_collider_shape\>\`

Returns the colliding body\'s shape index given a collision index (the
deepest collision by default), if a collision occurred. See
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\`
**get_collider_velocity**(collision_index: :ref:\`int\<class_int\>\` =
0) \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult3D_method_get_collider_velocity\>\`

Returns the colliding body\'s velocity given a collision index (the
deepest collision by default), if a collision occurred.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collision_count**() \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult3D_method_get_collision_count\>\`

Returns the number of detected collisions.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_collision_depth**(collision_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult3D_method_get_collision_depth\>\`

Returns the length of overlap along the collision normal given a
collision index (the deepest collision by default), if a collision
occurred.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_collision_local_shape**(collision_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult3D_method_get_collision_local_shape\>\`

Returns the moving object\'s colliding shape given a collision index
(the deepest collision by default), if a collision occurred.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\`
**get_collision_normal**(collision_index: :ref:\`int\<class_int\>\` = 0)
\|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult3D_method_get_collision_normal\>\`

Returns the colliding body\'s shape\'s normal at the point of collision
given a collision index (the deepest collision by default), if a
collision occurred.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\`
**get_collision_point**(collision_index: :ref:\`int\<class_int\>\` = 0)
\|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult3D_method_get_collision_point\>\`

Returns the point of collision in global coordinates given a collision
index (the deepest collision by default), if a collision occurred.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_collision_safe_fraction**()
\|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult3D_method_get_collision_safe_fraction\>\`

Returns the maximum fraction of the motion that can occur without a
collision, between `0`{.docutils .literal} and `1`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_collision_unsafe_fraction**()
\|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult3D_method_get_collision_unsafe_fraction\>\`

Returns the minimum fraction of the motion needed to collide, if a
collision occurred, between `0`{.docutils .literal} and `1`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_remainder**() \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult3D_method_get_remainder\>\`

Returns the moving object\'s remaining movement vector.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_travel**() \|const\|
:ref:\`🔗\<class_PhysicsTestMotionResult3D_method_get_travel\>\`

Returns the moving object\'s travel before collision.
:::
::::::
:::::::
