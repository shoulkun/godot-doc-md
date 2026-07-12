github_url
:   hide

# PhysicsTestMotionResult3D {#class_PhysicsTestMotionResult3D}

**Inherits:** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Describes the motion and collision result from [PhysicsServer3D.body_test_motion()](#class_PhysicsServer3D_method_body_test_motion).

## Description

Describes the motion and collision result from [PhysicsServer3D.body_test_motion()](#class_PhysicsServer3D_method_body_test_motion).

## Methods

------------------------------------------------------------------------

## Method Descriptions

::: {#class_PhysicsTestMotionResult3D_method_get_collider}
:::

[Object](#class_Object) **get_collider**(collision_index: [int](#class_int) = 0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsTestMotionResult3D_method_get_collider)

Returns the colliding body\'s attached [Object](#class_Object) given a collision index (the deepest collision by default), if a collision occurred.

------------------------------------------------------------------------

::: {#class_PhysicsTestMotionResult3D_method_get_collider_id}
:::

[int](#class_int) **get_collider_id**(collision_index: [int](#class_int) = 0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsTestMotionResult3D_method_get_collider_id)

Returns the unique instance ID of the colliding body\'s attached [Object](#class_Object) given a collision index (the deepest collision by default), if a collision occurred. See [Object.get_instance_id()](#class_Object_method_get_instance_id).

------------------------------------------------------------------------

::: {#class_PhysicsTestMotionResult3D_method_get_collider_rid}
:::

[RID](#class_RID) **get_collider_rid**(collision_index: [int](#class_int) = 0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsTestMotionResult3D_method_get_collider_rid)

Returns the colliding body\'s [RID](#class_RID) used by the [PhysicsServer3D](#class_PhysicsServer3D) given a collision index (the deepest collision by default), if a collision occurred.

------------------------------------------------------------------------

::: {#class_PhysicsTestMotionResult3D_method_get_collider_shape}
:::

[int](#class_int) **get_collider_shape**(collision_index: [int](#class_int) = 0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsTestMotionResult3D_method_get_collider_shape)

Returns the colliding body\'s shape index given a collision index (the deepest collision by default), if a collision occurred. See [CollisionObject3D](#class_CollisionObject3D).

------------------------------------------------------------------------

::: {#class_PhysicsTestMotionResult3D_method_get_collider_velocity}
:::

[Vector3](#class_Vector3) **get_collider_velocity**(collision_index: [int](#class_int) = 0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsTestMotionResult3D_method_get_collider_velocity)

Returns the colliding body\'s velocity given a collision index (the deepest collision by default), if a collision occurred.

------------------------------------------------------------------------

::: {#class_PhysicsTestMotionResult3D_method_get_collision_count}
:::

[int](#class_int) **get_collision_count**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsTestMotionResult3D_method_get_collision_count)

Returns the number of detected collisions.

------------------------------------------------------------------------

::: {#class_PhysicsTestMotionResult3D_method_get_collision_depth}
:::

[float](#class_float) **get_collision_depth**(collision_index: [int](#class_int) = 0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsTestMotionResult3D_method_get_collision_depth)

Returns the length of overlap along the collision normal given a collision index (the deepest collision by default), if a collision occurred.

------------------------------------------------------------------------

::: {#class_PhysicsTestMotionResult3D_method_get_collision_local_shape}
:::

[int](#class_int) **get_collision_local_shape**(collision_index: [int](#class_int) = 0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsTestMotionResult3D_method_get_collision_local_shape)

Returns the moving object\'s colliding shape given a collision index (the deepest collision by default), if a collision occurred.

------------------------------------------------------------------------

::: {#class_PhysicsTestMotionResult3D_method_get_collision_normal}
:::

[Vector3](#class_Vector3) **get_collision_normal**(collision_index: [int](#class_int) = 0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsTestMotionResult3D_method_get_collision_normal)

Returns the colliding body\'s shape\'s normal at the point of collision given a collision index (the deepest collision by default), if a collision occurred.

------------------------------------------------------------------------

::: {#class_PhysicsTestMotionResult3D_method_get_collision_point}
:::

[Vector3](#class_Vector3) **get_collision_point**(collision_index: [int](#class_int) = 0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsTestMotionResult3D_method_get_collision_point)

Returns the point of collision in global coordinates given a collision index (the deepest collision by default), if a collision occurred.

------------------------------------------------------------------------

::: {#class_PhysicsTestMotionResult3D_method_get_collision_safe_fraction}
:::

[float](#class_float) **get_collision_safe_fraction**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsTestMotionResult3D_method_get_collision_safe_fraction)

Returns the maximum fraction of the motion that can occur without a collision, between `0` and `1`.

------------------------------------------------------------------------

::: {#class_PhysicsTestMotionResult3D_method_get_collision_unsafe_fraction}
:::

[float](#class_float) **get_collision_unsafe_fraction**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsTestMotionResult3D_method_get_collision_unsafe_fraction)

Returns the minimum fraction of the motion needed to collide, if a collision occurred, between `0` and `1`.

------------------------------------------------------------------------

::: {#class_PhysicsTestMotionResult3D_method_get_remainder}
:::

[Vector3](#class_Vector3) **get_remainder**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsTestMotionResult3D_method_get_remainder)

Returns the moving object\'s remaining movement vector.

------------------------------------------------------------------------

::: {#class_PhysicsTestMotionResult3D_method_get_travel}
:::

[Vector3](#class_Vector3) **get_travel**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsTestMotionResult3D_method_get_travel)

Returns the moving object\'s travel before collision.
