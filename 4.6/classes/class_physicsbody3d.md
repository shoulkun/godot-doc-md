:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#physicsbody3d .section}
[]{#class-physicsbody3d}

# PhysicsBody3D

**Inherits:** :ref:\`CollisionObject3D\<class_CollisionObject3D\>\`
**\<** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`CharacterBody3D\<class_CharacterBody3D\>\`,
:ref:\`PhysicalBone3D\<class_PhysicalBone3D\>\`,
:ref:\`RigidBody3D\<class_RigidBody3D\>\`,
:ref:\`StaticBody3D\<class_StaticBody3D\>\`

Abstract base class for 3D game objects affected by physics.

::: {#description .classref-introduction-group .section}
## Description

**PhysicsBody3D** is an abstract base class for 3D game objects affected
by physics. All 3D physics bodies inherit from it.

**Warning:** With a non-uniform scale, this node will likely not behave
as expected. It is advised to keep its scale the same on all axes and
adjust its collision shape(s) instead.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Physics introduction
  \<../tutorials/physics/physics_introduction\>\`
- :doc:\`Troubleshooting physics issues
  \<../tutorials/physics/troubleshooting_physics_issues\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ---------------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`axis_lock_angular_x\<class_PhysicsBody3D_property_axis_lock_angular_x\>\`   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   :ref:\`axis_lock_angular_y\<class_PhysicsBody3D_property_axis_lock_angular_y\>\`   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   :ref:\`axis_lock_angular_z\<class_PhysicsBody3D_property_axis_lock_angular_z\>\`   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   :ref:\`axis_lock_linear_x\<class_PhysicsBody3D_property_axis_lock_linear_x\>\`     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   :ref:\`axis_lock_linear_y\<class_PhysicsBody3D_property_axis_lock_linear_y\>\`     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   :ref:\`axis_lock_linear_z\<class_PhysicsBody3D_property_axis_lock_linear_z\>\`     `false`{.docutils .literal}
  ----------------------------- ---------------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                         :ref:\`add_collision_exception_with\<class_PhysicsBody3D_method_add_collision_exception_with\>\`(body: :ref:\`Node\<class_Node\>\`)
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`get_axis_lock\<class_PhysicsBody3D_method_get_axis_lock\>\`(axis: :ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\`\]   :ref:\`get_collision_exceptions\<class_PhysicsBody3D_method_get_collision_exceptions\>\`()
  :ref:\`Vector3\<class_Vector3\>\`                                                :ref:\`get_gravity\<class_PhysicsBody3D_method_get_gravity\>\`() \|const\|
  :ref:\`KinematicCollision3D\<class_KinematicCollision3D\>\`                      :ref:\`move_and_collide\<class_PhysicsBody3D_method_move_and_collide\>\`(motion: :ref:\`Vector3\<class_Vector3\>\`, test_only: :ref:\`bool\<class_bool\>\` = false, safe_margin: :ref:\`float\<class_float\>\` = 0.001, recovery_as_collision: :ref:\`bool\<class_bool\>\` = false, max_collisions: :ref:\`int\<class_int\>\` = 1)
  \|void\|                                                                         :ref:\`remove_collision_exception_with\<class_PhysicsBody3D_method_remove_collision_exception_with\>\`(body: :ref:\`Node\<class_Node\>\`)
  \|void\|                                                                         :ref:\`set_axis_lock\<class_PhysicsBody3D_method_set_axis_lock\>\`(axis: :ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`, lock: :ref:\`bool\<class_bool\>\`)
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`test_move\<class_PhysicsBody3D_method_test_move\>\`(from: :ref:\`Transform3D\<class_Transform3D\>\`, motion: :ref:\`Vector3\<class_Vector3\>\`, collision: :ref:\`KinematicCollision3D\<class_KinematicCollision3D\>\` = null, safe_margin: :ref:\`float\<class_float\>\` = 0.001, recovery_as_collision: :ref:\`bool\<class_bool\>\` = false, max_collisions: :ref:\`int\<class_int\>\` = 1)
  -------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **axis_lock_angular_x** = `false`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsBody3D_property_axis_lock_angular_x\>\`

- \|void\| **set_axis_lock**(axis:
  :ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`, lock:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_axis_lock**(axis:
  :ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`) \|const\|

Lock the body\'s rotation in the X axis.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **axis_lock_angular_y** = `false`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsBody3D_property_axis_lock_angular_y\>\`

- \|void\| **set_axis_lock**(axis:
  :ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`, lock:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_axis_lock**(axis:
  :ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`) \|const\|

Lock the body\'s rotation in the Y axis.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **axis_lock_angular_z** = `false`{.docutils
.literal}
:ref:\`🔗\<class_PhysicsBody3D_property_axis_lock_angular_z\>\`

- \|void\| **set_axis_lock**(axis:
  :ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`, lock:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_axis_lock**(axis:
  :ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`) \|const\|

Lock the body\'s rotation in the Z axis.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **axis_lock_linear_x** = `false`{.docutils
.literal} :ref:\`🔗\<class_PhysicsBody3D_property_axis_lock_linear_x\>\`

- \|void\| **set_axis_lock**(axis:
  :ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`, lock:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_axis_lock**(axis:
  :ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`) \|const\|

Lock the body\'s linear movement in the X axis.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **axis_lock_linear_y** = `false`{.docutils
.literal} :ref:\`🔗\<class_PhysicsBody3D_property_axis_lock_linear_y\>\`

- \|void\| **set_axis_lock**(axis:
  :ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`, lock:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_axis_lock**(axis:
  :ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`) \|const\|

Lock the body\'s linear movement in the Y axis.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **axis_lock_linear_z** = `false`{.docutils
.literal} :ref:\`🔗\<class_PhysicsBody3D_property_axis_lock_linear_z\>\`

- \|void\| **set_axis_lock**(axis:
  :ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`, lock:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_axis_lock**(axis:
  :ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`) \|const\|

Lock the body\'s linear movement in the Z axis.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_collision_exception_with**(body:
:ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_PhysicsBody3D_method_add_collision_exception_with\>\`

Adds a body to the list of bodies that this body can\'t collide with.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_axis_lock**(axis:
:ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`) \|const\|
:ref:\`🔗\<class_PhysicsBody3D_method_get_axis_lock\>\`

Returns `true`{.docutils .literal} if the specified linear or rotational
`axis`{.docutils .literal} is locked.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\`\]
**get_collision_exceptions**()
:ref:\`🔗\<class_PhysicsBody3D_method_get_collision_exceptions\>\`

Returns an array of nodes that were added as collision exceptions for
this body.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **get_gravity**() \|const\|
:ref:\`🔗\<class_PhysicsBody3D_method_get_gravity\>\`

Returns the gravity vector computed from all sources that can affect the
body, including all gravity overrides from
:ref:\`Area3D\<class_Area3D\>\` nodes and the global world gravity.

------------------------------------------------------------------------

:ref:\`KinematicCollision3D\<class_KinematicCollision3D\>\`
**move_and_collide**(motion: :ref:\`Vector3\<class_Vector3\>\`,
test_only: :ref:\`bool\<class_bool\>\` = false, safe_margin:
:ref:\`float\<class_float\>\` = 0.001, recovery_as_collision:
:ref:\`bool\<class_bool\>\` = false, max_collisions:
:ref:\`int\<class_int\>\` = 1)
:ref:\`🔗\<class_PhysicsBody3D_method_move_and_collide\>\`

Moves the body along the vector `motion`{.docutils .literal}. In order
to be frame rate independent in
:ref:\`Node._physics_process()\<class_Node_private_method__physics_process\>\`
or :ref:\`Node._process()\<class_Node_private_method__process\>\`,
`motion`{.docutils .literal} should be computed using `delta`{.docutils
.literal}.

The body will stop if it collides. Returns a
:ref:\`KinematicCollision3D\<class_KinematicCollision3D\>\`, which
contains information about the collision when stopped, or when touching
another body along the motion.

If `test_only`{.docutils .literal} is `true`{.docutils .literal}, the
body does not move but the would-be collision information is given.

`safe_margin`{.docutils .literal} is the extra margin used for collision
recovery (see
:ref:\`CharacterBody3D.safe_margin\<class_CharacterBody3D_property_safe_margin\>\`
for more details).

If `recovery_as_collision`{.docutils .literal} is `true`{.docutils
.literal}, any depenetration from the recovery phase is also reported as
a collision; this is used e.g. by
:ref:\`CharacterBody3D\<class_CharacterBody3D\>\` for improving floor
detection during floor snapping.

`max_collisions`{.docutils .literal} allows to retrieve more than one
collision result.

------------------------------------------------------------------------

\|void\| **remove_collision_exception_with**(body:
:ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_PhysicsBody3D_method_remove_collision_exception_with\>\`

Removes a body from the list of bodies that this body can\'t collide
with.

------------------------------------------------------------------------

\|void\| **set_axis_lock**(axis:
:ref:\`BodyAxis\<enum_PhysicsServer3D_BodyAxis\>\`, lock:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PhysicsBody3D_method_set_axis_lock\>\`

Locks or unlocks the specified linear or rotational `axis`{.docutils
.literal} depending on the value of `lock`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **test_move**(from:
:ref:\`Transform3D\<class_Transform3D\>\`, motion:
:ref:\`Vector3\<class_Vector3\>\`, collision:
:ref:\`KinematicCollision3D\<class_KinematicCollision3D\>\` = null,
safe_margin: :ref:\`float\<class_float\>\` = 0.001,
recovery_as_collision: :ref:\`bool\<class_bool\>\` = false,
max_collisions: :ref:\`int\<class_int\>\` = 1)
:ref:\`🔗\<class_PhysicsBody3D_method_test_move\>\`

Checks for collisions without moving the body. In order to be frame rate
independent in
:ref:\`Node._physics_process()\<class_Node_private_method__physics_process\>\`
or :ref:\`Node._process()\<class_Node_private_method__process\>\`,
`motion`{.docutils .literal} should be computed using `delta`{.docutils
.literal}.

Virtually sets the node\'s position, scale and rotation to that of the
given :ref:\`Transform3D\<class_Transform3D\>\`, then tries to move the
body along the vector `motion`{.docutils .literal}. Returns
`true`{.docutils .literal} if a collision would stop the body from
moving along the whole path.

`collision`{.docutils .literal} is an optional object of type
:ref:\`KinematicCollision3D\<class_KinematicCollision3D\>\`, which
contains additional information about the collision when stopped, or
when touching another body along the motion.

`safe_margin`{.docutils .literal} is the extra margin used for collision
recovery (see
:ref:\`CharacterBody3D.safe_margin\<class_CharacterBody3D_property_safe_margin\>\`
for more details).

If `recovery_as_collision`{.docutils .literal} is `true`{.docutils
.literal}, any depenetration from the recovery phase is also reported as
a collision; this is useful for checking whether the body would *touch*
any other bodies.

`max_collisions`{.docutils .literal} allows to retrieve more than one
collision result.
:::
:::::::::
::::::::::
