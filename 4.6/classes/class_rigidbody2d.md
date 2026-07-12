:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#rigidbody2d .section}
[]{#class-rigidbody2d}

# RigidBody2D

**Inherits:** :ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\` **\<**
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\` **\<**
:ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`PhysicalBone2D\<class_PhysicalBone2D\>\`

A 2D physics body that is moved by a physics simulation.

::: {#description .classref-introduction-group .section}
## Description

**RigidBody2D** implements full 2D physics. It cannot be controlled
directly, instead, you must apply forces to it (gravity, impulses,
etc.), and the physics simulation will calculate the resulting movement,
rotation, react to collisions, and affect other physics bodies in its
path.

The body\'s behavior can be adjusted via
:ref:\`lock_rotation\<class_RigidBody2D_property_lock_rotation\>\`,
:ref:\`freeze\<class_RigidBody2D_property_freeze\>\`, and
:ref:\`freeze_mode\<class_RigidBody2D_property_freeze_mode\>\`. By
changing various properties of the object, such as
:ref:\`mass\<class_RigidBody2D_property_mass\>\`, you can control how
the physics simulation acts on it.

A rigid body will always maintain its shape and size, even when forces
are applied to it. It is useful for objects that can be interacted with
in an environment, such as a tree that can be knocked over or a stack of
crates that can be pushed around.

If you need to directly affect the body, prefer
:ref:\`_integrate_forces()\<class_RigidBody2D_private_method__integrate_forces\>\`
as it allows you to directly access the physics state.

If you need to override the default physics behavior, you can write a
custom force integration function. See
:ref:\`custom_integrator\<class_RigidBody2D_property_custom_integrator\>\`.

**Note:** Changing the 2D transform or
:ref:\`linear_velocity\<class_RigidBody2D_property_linear_velocity\>\`
of a **RigidBody2D** very often may lead to some unpredictable
behaviors. This also happens when a **RigidBody2D** is the descendant of
a constantly moving node, like another **RigidBody2D**, as that will
cause its global transform to be set whenever its ancestor moves.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Physics introduction
  \<../tutorials/physics/physics_introduction\>\`
- :doc:\`Troubleshooting physics issues
  \<../tutorials/physics/troubleshooting_physics_issues\>\`
- [2D Physics Platformer
  Demo](https://godotengine.org/asset-library/asset/2725){.reference
  .external}
- [Instancing
  Demo](https://godotengine.org/asset-library/asset/2716){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------- -------------------------------------------------------------------------------------------- -------------------------------------
  :ref:\`float\<class_float\>\`                                    :ref:\`angular_damp\<class_RigidBody2D_property_angular_damp\>\`                             `0.0`{.docutils .literal}
  :ref:\`DampMode\<enum_RigidBody2D_DampMode\>\`                   :ref:\`angular_damp_mode\<class_RigidBody2D_property_angular_damp_mode\>\`                   `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                    :ref:\`angular_velocity\<class_RigidBody2D_property_angular_velocity\>\`                     `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`can_sleep\<class_RigidBody2D_property_can_sleep\>\`                                   `true`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                :ref:\`center_of_mass\<class_RigidBody2D_property_center_of_mass\>\`                         `Vector2(0, 0)`{.docutils .literal}
  :ref:\`CenterOfMassMode\<enum_RigidBody2D_CenterOfMassMode\>\`   :ref:\`center_of_mass_mode\<class_RigidBody2D_property_center_of_mass_mode\>\`               `0`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                :ref:\`constant_force\<class_RigidBody2D_property_constant_force\>\`                         `Vector2(0, 0)`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                    :ref:\`constant_torque\<class_RigidBody2D_property_constant_torque\>\`                       `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`contact_monitor\<class_RigidBody2D_property_contact_monitor\>\`                       `false`{.docutils .literal}
  :ref:\`CCDMode\<enum_RigidBody2D_CCDMode\>\`                     :ref:\`continuous_cd\<class_RigidBody2D_property_continuous_cd\>\`                           `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`custom_integrator\<class_RigidBody2D_property_custom_integrator\>\`                   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`freeze\<class_RigidBody2D_property_freeze\>\`                                         `false`{.docutils .literal}
  :ref:\`FreezeMode\<enum_RigidBody2D_FreezeMode\>\`               :ref:\`freeze_mode\<class_RigidBody2D_property_freeze_mode\>\`                               `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                    :ref:\`gravity_scale\<class_RigidBody2D_property_gravity_scale\>\`                           `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                    :ref:\`inertia\<class_RigidBody2D_property_inertia\>\`                                       `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                    :ref:\`linear_damp\<class_RigidBody2D_property_linear_damp\>\`                               `0.0`{.docutils .literal}
  :ref:\`DampMode\<enum_RigidBody2D_DampMode\>\`                   :ref:\`linear_damp_mode\<class_RigidBody2D_property_linear_damp_mode\>\`                     `0`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                :ref:\`linear_velocity\<class_RigidBody2D_property_linear_velocity\>\`                       `Vector2(0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`lock_rotation\<class_RigidBody2D_property_lock_rotation\>\`                           `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                    :ref:\`mass\<class_RigidBody2D_property_mass\>\`                                             `1.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                        :ref:\`max_contacts_reported\<class_RigidBody2D_property_max_contacts_reported\>\`           `0`{.docutils .literal}
  :ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\`                :ref:\`physics_material_override\<class_RigidBody2D_property_physics_material_override\>\`    
  :ref:\`bool\<class_bool\>\`                                      :ref:\`sleeping\<class_RigidBody2D_property_sleeping\>\`                                     `false`{.docutils .literal}
  ---------------------------------------------------------------- -------------------------------------------------------------------------------------------- -------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------ -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                           :ref:\`_integrate_forces\<class_RigidBody2D_private_method__integrate_forces\>\`(state: :ref:\`PhysicsDirectBodyState2D\<class_PhysicsDirectBodyState2D\>\`) \|virtual\|
  \|void\|                                                           :ref:\`add_constant_central_force\<class_RigidBody2D_method_add_constant_central_force\>\`(force: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                           :ref:\`add_constant_force\<class_RigidBody2D_method_add_constant_force\>\`(force: :ref:\`Vector2\<class_Vector2\>\`, position: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
  \|void\|                                                           :ref:\`add_constant_torque\<class_RigidBody2D_method_add_constant_torque\>\`(torque: :ref:\`float\<class_float\>\`)
  \|void\|                                                           :ref:\`apply_central_force\<class_RigidBody2D_method_apply_central_force\>\`(force: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                           :ref:\`apply_central_impulse\<class_RigidBody2D_method_apply_central_impulse\>\`(impulse: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
  \|void\|                                                           :ref:\`apply_force\<class_RigidBody2D_method_apply_force\>\`(force: :ref:\`Vector2\<class_Vector2\>\`, position: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
  \|void\|                                                           :ref:\`apply_impulse\<class_RigidBody2D_method_apply_impulse\>\`(impulse: :ref:\`Vector2\<class_Vector2\>\`, position: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
  \|void\|                                                           :ref:\`apply_torque\<class_RigidBody2D_method_apply_torque\>\`(torque: :ref:\`float\<class_float\>\`)
  \|void\|                                                           :ref:\`apply_torque_impulse\<class_RigidBody2D_method_apply_torque_impulse\>\`(torque: :ref:\`float\<class_float\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`Node2D\<class_Node2D\>\`\]   :ref:\`get_colliding_bodies\<class_RigidBody2D_method_get_colliding_bodies\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                          :ref:\`get_contact_count\<class_RigidBody2D_method_get_contact_count\>\`() \|const\|
  \|void\|                                                           :ref:\`set_axis_velocity\<class_RigidBody2D_method_set_axis_velocity\>\`(axis_velocity: :ref:\`Vector2\<class_Vector2\>\`)
  ------------------------------------------------------------------ -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**body_entered**(body: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_RigidBody2D_signal_body_entered\>\`

Emitted when a collision with another
:ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\` or
:ref:\`TileMap\<class_TileMap\>\` occurs. Requires
:ref:\`contact_monitor\<class_RigidBody2D_property_contact_monitor\>\`
to be set to `true`{.docutils .literal} and
:ref:\`max_contacts_reported\<class_RigidBody2D_property_max_contacts_reported\>\`
to be set high enough to detect all the collisions.
:ref:\`TileMap\<class_TileMap\>\`s are detected if the
:ref:\`TileSet\<class_TileSet\>\` has Collision
:ref:\`Shape2D\<class_Shape2D\>\`s.

`body`{.docutils .literal} the :ref:\`Node\<class_Node\>\`, if it exists
in the tree, of the other :ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\`
or :ref:\`TileMap\<class_TileMap\>\`.

------------------------------------------------------------------------

**body_exited**(body: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_RigidBody2D_signal_body_exited\>\`

Emitted when the collision with another
:ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\` or
:ref:\`TileMap\<class_TileMap\>\` ends. Requires
:ref:\`contact_monitor\<class_RigidBody2D_property_contact_monitor\>\`
to be set to `true`{.docutils .literal} and
:ref:\`max_contacts_reported\<class_RigidBody2D_property_max_contacts_reported\>\`
to be set high enough to detect all the collisions.
:ref:\`TileMap\<class_TileMap\>\`s are detected if the
:ref:\`TileSet\<class_TileSet\>\` has Collision
:ref:\`Shape2D\<class_Shape2D\>\`s.

`body`{.docutils .literal} the :ref:\`Node\<class_Node\>\`, if it exists
in the tree, of the other :ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\`
or :ref:\`TileMap\<class_TileMap\>\`.

------------------------------------------------------------------------

**body_shape_entered**(body_rid: :ref:\`RID\<class_RID\>\`, body:
:ref:\`Node\<class_Node\>\`, body_shape_index:
:ref:\`int\<class_int\>\`, local_shape_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RigidBody2D_signal_body_shape_entered\>\`

Emitted when one of this RigidBody2D\'s
:ref:\`Shape2D\<class_Shape2D\>\`s collides with another
:ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\` or
:ref:\`TileMap\<class_TileMap\>\`\'s :ref:\`Shape2D\<class_Shape2D\>\`s.
Requires
:ref:\`contact_monitor\<class_RigidBody2D_property_contact_monitor\>\`
to be set to `true`{.docutils .literal} and
:ref:\`max_contacts_reported\<class_RigidBody2D_property_max_contacts_reported\>\`
to be set high enough to detect all the collisions.
:ref:\`TileMap\<class_TileMap\>\`s are detected if the
:ref:\`TileSet\<class_TileSet\>\` has Collision
:ref:\`Shape2D\<class_Shape2D\>\`s.

`body_rid`{.docutils .literal} the :ref:\`RID\<class_RID\>\` of the
other :ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\` or
:ref:\`TileSet\<class_TileSet\>\`\'s
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\` used by the
:ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\`.

`body`{.docutils .literal} the :ref:\`Node\<class_Node\>\`, if it exists
in the tree, of the other :ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\`
or :ref:\`TileMap\<class_TileMap\>\`.

`body_shape_index`{.docutils .literal} the index of the
:ref:\`Shape2D\<class_Shape2D\>\` of the other
:ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\` or
:ref:\`TileMap\<class_TileMap\>\` used by the
:ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\`. Get the
:ref:\`CollisionShape2D\<class_CollisionShape2D\>\` node with
`body.shape_owner_get_owner(body.shape_find_owner(body_shape_index))`{.docutils
.literal}.

`local_shape_index`{.docutils .literal} the index of the
:ref:\`Shape2D\<class_Shape2D\>\` of this RigidBody2D used by the
:ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\`. Get the
:ref:\`CollisionShape2D\<class_CollisionShape2D\>\` node with
`self.shape_owner_get_owner(self.shape_find_owner(local_shape_index))`{.docutils
.literal}.

------------------------------------------------------------------------

**body_shape_exited**(body_rid: :ref:\`RID\<class_RID\>\`, body:
:ref:\`Node\<class_Node\>\`, body_shape_index:
:ref:\`int\<class_int\>\`, local_shape_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RigidBody2D_signal_body_shape_exited\>\`

Emitted when the collision between one of this RigidBody2D\'s
:ref:\`Shape2D\<class_Shape2D\>\`s and another
:ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\` or
:ref:\`TileMap\<class_TileMap\>\`\'s :ref:\`Shape2D\<class_Shape2D\>\`s
ends. Requires
:ref:\`contact_monitor\<class_RigidBody2D_property_contact_monitor\>\`
to be set to `true`{.docutils .literal} and
:ref:\`max_contacts_reported\<class_RigidBody2D_property_max_contacts_reported\>\`
to be set high enough to detect all the collisions.
:ref:\`TileMap\<class_TileMap\>\`s are detected if the
:ref:\`TileSet\<class_TileSet\>\` has Collision
:ref:\`Shape2D\<class_Shape2D\>\`s.

`body_rid`{.docutils .literal} the :ref:\`RID\<class_RID\>\` of the
other :ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\` or
:ref:\`TileSet\<class_TileSet\>\`\'s
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\` used by the
:ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\`.

`body`{.docutils .literal} the :ref:\`Node\<class_Node\>\`, if it exists
in the tree, of the other :ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\`
or :ref:\`TileMap\<class_TileMap\>\`.

`body_shape_index`{.docutils .literal} the index of the
:ref:\`Shape2D\<class_Shape2D\>\` of the other
:ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\` or
:ref:\`TileMap\<class_TileMap\>\` used by the
:ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\`. Get the
:ref:\`CollisionShape2D\<class_CollisionShape2D\>\` node with
`body.shape_owner_get_owner(body.shape_find_owner(body_shape_index))`{.docutils
.literal}.

`local_shape_index`{.docutils .literal} the index of the
:ref:\`Shape2D\<class_Shape2D\>\` of this RigidBody2D used by the
:ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\`. Get the
:ref:\`CollisionShape2D\<class_CollisionShape2D\>\` node with
`self.shape_owner_get_owner(self.shape_find_owner(local_shape_index))`{.docutils
.literal}.

------------------------------------------------------------------------

**sleeping_state_changed**()
:ref:\`🔗\<class_RigidBody2D_signal_sleeping_state_changed\>\`

Emitted when the physics engine changes the body\'s sleeping state.

**Note:** Changing the value
:ref:\`sleeping\<class_RigidBody2D_property_sleeping\>\` will not
trigger this signal. It is only emitted if the sleeping state is changed
by the physics engine or
[`emit_signal("sleeping_state_changed")`{.docutils .literal}](.pre) is
used.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **FreezeMode**: :ref:\`🔗\<enum_RigidBody2D_FreezeMode\>\`

:ref:\`FreezeMode\<enum_RigidBody2D_FreezeMode\>\`
**FREEZE_MODE_STATIC** = `0`{.docutils .literal}

Static body freeze mode (default). The body is not affected by gravity
and forces. It can be only moved by user code and doesn\'t collide with
other bodies along its path.

:ref:\`FreezeMode\<enum_RigidBody2D_FreezeMode\>\`
**FREEZE_MODE_KINEMATIC** = `1`{.docutils .literal}

Kinematic body freeze mode. Similar to
:ref:\`FREEZE_MODE_STATIC\<class_RigidBody2D_constant_FREEZE_MODE_STATIC\>\`,
but collides with other bodies along its path when moved. Useful for a
frozen body that needs to be animated.

------------------------------------------------------------------------

enum **CenterOfMassMode**:
:ref:\`🔗\<enum_RigidBody2D_CenterOfMassMode\>\`

:ref:\`CenterOfMassMode\<enum_RigidBody2D_CenterOfMassMode\>\`
**CENTER_OF_MASS_MODE_AUTO** = `0`{.docutils .literal}

In this mode, the body\'s center of mass is calculated automatically
based on its shapes. This assumes that the shapes\' origins are also
their center of mass.

:ref:\`CenterOfMassMode\<enum_RigidBody2D_CenterOfMassMode\>\`
**CENTER_OF_MASS_MODE_CUSTOM** = `1`{.docutils .literal}

In this mode, the body\'s center of mass is set through
:ref:\`center_of_mass\<class_RigidBody2D_property_center_of_mass\>\`.
Defaults to the body\'s origin position.

------------------------------------------------------------------------

enum **DampMode**: :ref:\`🔗\<enum_RigidBody2D_DampMode\>\`

:ref:\`DampMode\<enum_RigidBody2D_DampMode\>\` **DAMP_MODE_COMBINE** =
`0`{.docutils .literal}

In this mode, the body\'s damping value is added to any value set in
areas or the default value.

:ref:\`DampMode\<enum_RigidBody2D_DampMode\>\` **DAMP_MODE_REPLACE** =
`1`{.docutils .literal}

In this mode, the body\'s damping value replaces any value set in areas
or the default value.

------------------------------------------------------------------------

enum **CCDMode**: :ref:\`🔗\<enum_RigidBody2D_CCDMode\>\`

:ref:\`CCDMode\<enum_RigidBody2D_CCDMode\>\` **CCD_MODE_DISABLED** =
`0`{.docutils .literal}

Continuous collision detection disabled. This is the fastest way to
detect body collisions, but can miss small, fast-moving objects.

:ref:\`CCDMode\<enum_RigidBody2D_CCDMode\>\` **CCD_MODE_CAST_RAY** =
`1`{.docutils .literal}

Continuous collision detection enabled using raycasting. This is faster
than shapecasting but less precise.

:ref:\`CCDMode\<enum_RigidBody2D_CCDMode\>\` **CCD_MODE_CAST_SHAPE** =
`2`{.docutils .literal}

Continuous collision detection enabled using shapecasting. This is the
slowest CCD method and the most precise.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **angular_damp** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_RigidBody2D_property_angular_damp\>\`

- \|void\| **set_angular_damp**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_angular_damp**()

Damps the body\'s rotation. By default, the body will use the
:ref:\`ProjectSettings.physics/2d/default_angular_damp\<class_ProjectSettings_property_physics/2d/default_angular_damp\>\`
setting or any value override set by an :ref:\`Area2D\<class_Area2D\>\`
the body is in. Depending on
:ref:\`angular_damp_mode\<class_RigidBody2D_property_angular_damp_mode\>\`,
you can set
:ref:\`angular_damp\<class_RigidBody2D_property_angular_damp\>\` to be
added to or to replace the body\'s damping value.

See
:ref:\`ProjectSettings.physics/2d/default_angular_damp\<class_ProjectSettings_property_physics/2d/default_angular_damp\>\`
for more details about damping.

------------------------------------------------------------------------

:ref:\`DampMode\<enum_RigidBody2D_DampMode\>\` **angular_damp_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_RigidBody2D_property_angular_damp_mode\>\`

- \|void\| **set_angular_damp_mode**(value:
  :ref:\`DampMode\<enum_RigidBody2D_DampMode\>\`)
- :ref:\`DampMode\<enum_RigidBody2D_DampMode\>\`
  **get_angular_damp_mode**()

Defines how
:ref:\`angular_damp\<class_RigidBody2D_property_angular_damp\>\` is
applied.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_velocity** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_RigidBody2D_property_angular_velocity\>\`

- \|void\| **set_angular_velocity**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_angular_velocity**()

The body\'s rotational velocity in *radians* per second.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **can_sleep** = `true`{.docutils .literal}
:ref:\`🔗\<class_RigidBody2D_property_can_sleep\>\`

- \|void\| **set_can_sleep**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_able_to_sleep**()

If `true`{.docutils .literal}, the body can enter sleep mode when there
is no movement. See
:ref:\`sleeping\<class_RigidBody2D_property_sleeping\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **center_of_mass** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_RigidBody2D_property_center_of_mass\>\`

- \|void\| **set_center_of_mass**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_center_of_mass**()

The body\'s custom center of mass, relative to the body\'s origin
position, when
:ref:\`center_of_mass_mode\<class_RigidBody2D_property_center_of_mass_mode\>\`
is set to
:ref:\`CENTER_OF_MASS_MODE_CUSTOM\<class_RigidBody2D_constant_CENTER_OF_MASS_MODE_CUSTOM\>\`.
This is the balanced point of the body, where applied forces only cause
linear acceleration. Applying forces outside of the center of mass
causes angular acceleration.

When
:ref:\`center_of_mass_mode\<class_RigidBody2D_property_center_of_mass_mode\>\`
is set to
:ref:\`CENTER_OF_MASS_MODE_AUTO\<class_RigidBody2D_constant_CENTER_OF_MASS_MODE_AUTO\>\`
(default value), the center of mass is automatically determined, but
this does not update the value of
:ref:\`center_of_mass\<class_RigidBody2D_property_center_of_mass\>\`.

------------------------------------------------------------------------

:ref:\`CenterOfMassMode\<enum_RigidBody2D_CenterOfMassMode\>\`
**center_of_mass_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_RigidBody2D_property_center_of_mass_mode\>\`

- \|void\| **set_center_of_mass_mode**(value:
  :ref:\`CenterOfMassMode\<enum_RigidBody2D_CenterOfMassMode\>\`)
- :ref:\`CenterOfMassMode\<enum_RigidBody2D_CenterOfMassMode\>\`
  **get_center_of_mass_mode**()

Defines the way the body\'s center of mass is set.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **constant_force** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_RigidBody2D_property_constant_force\>\`

- \|void\| **set_constant_force**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_constant_force**()

The body\'s total constant positional forces applied during each physics
update.

See
:ref:\`add_constant_force()\<class_RigidBody2D_method_add_constant_force\>\`
and
:ref:\`add_constant_central_force()\<class_RigidBody2D_method_add_constant_central_force\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **constant_torque** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_RigidBody2D_property_constant_torque\>\`

- \|void\| **set_constant_torque**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_constant_torque**()

The body\'s total constant rotational forces applied during each physics
update.

See
:ref:\`add_constant_torque()\<class_RigidBody2D_method_add_constant_torque\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **contact_monitor** = `false`{.docutils
.literal} :ref:\`🔗\<class_RigidBody2D_property_contact_monitor\>\`

- \|void\| **set_contact_monitor**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_contact_monitor_enabled**()

If `true`{.docutils .literal}, the RigidBody2D will emit signals when it
collides with another body.

**Note:** By default the maximum contacts reported is set to 0, meaning
nothing will be recorded, see
:ref:\`max_contacts_reported\<class_RigidBody2D_property_max_contacts_reported\>\`.

------------------------------------------------------------------------

:ref:\`CCDMode\<enum_RigidBody2D_CCDMode\>\` **continuous_cd** =
`0`{.docutils .literal}
:ref:\`🔗\<class_RigidBody2D_property_continuous_cd\>\`

- \|void\| **set_continuous_collision_detection_mode**(value:
  :ref:\`CCDMode\<enum_RigidBody2D_CCDMode\>\`)
- :ref:\`CCDMode\<enum_RigidBody2D_CCDMode\>\`
  **get_continuous_collision_detection_mode**()

Continuous collision detection mode.

Continuous collision detection tries to predict where a moving body will
collide instead of moving it and correcting its movement after
collision. Continuous collision detection is slower, but more precise
and misses fewer collisions with small, fast-moving objects. Raycasting
and shapecasting methods are available.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **custom_integrator** = `false`{.docutils
.literal} :ref:\`🔗\<class_RigidBody2D_property_custom_integrator\>\`

- \|void\| **set_use_custom_integrator**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_using_custom_integrator**()

If `true`{.docutils .literal}, the standard force integration (like
gravity or damping) will be disabled for this body. Other than collision
response, the body will only move as determined by the
:ref:\`_integrate_forces()\<class_RigidBody2D_private_method__integrate_forces\>\`
method, if that virtual method is overridden.

Setting this property will call the method
:ref:\`PhysicsServer2D.body_set_omit_force_integration()\<class_PhysicsServer2D_method_body_set_omit_force_integration\>\`
internally.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **freeze** = `false`{.docutils .literal}
:ref:\`🔗\<class_RigidBody2D_property_freeze\>\`

- \|void\| **set_freeze_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_freeze_enabled**()

If `true`{.docutils .literal}, the body is frozen. Gravity and forces
are not applied anymore.

See :ref:\`freeze_mode\<class_RigidBody2D_property_freeze_mode\>\` to
set the body\'s behavior when frozen.

**Note:** For a body that is always frozen, use
:ref:\`StaticBody2D\<class_StaticBody2D\>\` or
:ref:\`AnimatableBody2D\<class_AnimatableBody2D\>\` instead.

------------------------------------------------------------------------

:ref:\`FreezeMode\<enum_RigidBody2D_FreezeMode\>\` **freeze_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_RigidBody2D_property_freeze_mode\>\`

- \|void\| **set_freeze_mode**(value:
  :ref:\`FreezeMode\<enum_RigidBody2D_FreezeMode\>\`)
- :ref:\`FreezeMode\<enum_RigidBody2D_FreezeMode\>\`
  **get_freeze_mode**()

The body\'s freeze mode. Determines the body\'s behavior when
:ref:\`freeze\<class_RigidBody2D_property_freeze\>\` is `true`{.docutils
.literal}.

**Note:** For a body that is always frozen, use
:ref:\`StaticBody2D\<class_StaticBody2D\>\` or
:ref:\`AnimatableBody2D\<class_AnimatableBody2D\>\` instead.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **gravity_scale** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_RigidBody2D_property_gravity_scale\>\`

- \|void\| **set_gravity_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_gravity_scale**()

Multiplies the gravity applied to the body. The body\'s gravity is
calculated from the
:ref:\`ProjectSettings.physics/2d/default_gravity\<class_ProjectSettings_property_physics/2d/default_gravity\>\`
project setting and/or any additional gravity vector applied by
:ref:\`Area2D\<class_Area2D\>\`s.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **inertia** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_RigidBody2D_property_inertia\>\`

- \|void\| **set_inertia**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_inertia**()

The body\'s moment of inertia. This is like mass, but for rotation: it
determines how much torque it takes to rotate the body. The moment of
inertia is usually computed automatically from the mass and the shapes,
but this property allows you to set a custom value.

If set to `0`{.docutils .literal}, inertia is automatically computed
(default value).

**Note:** This value does not change when inertia is automatically
computed. Use :ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\` to get
the computed inertia.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_damp** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_RigidBody2D_property_linear_damp\>\`

- \|void\| **set_linear_damp**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_linear_damp**()

Damps the body\'s movement. By default, the body will use the
:ref:\`ProjectSettings.physics/2d/default_linear_damp\<class_ProjectSettings_property_physics/2d/default_linear_damp\>\`
setting or any value override set by an :ref:\`Area2D\<class_Area2D\>\`
the body is in. Depending on
:ref:\`linear_damp_mode\<class_RigidBody2D_property_linear_damp_mode\>\`,
you can set
:ref:\`linear_damp\<class_RigidBody2D_property_linear_damp\>\` to be
added to or to replace the body\'s damping value.

See
:ref:\`ProjectSettings.physics/2d/default_linear_damp\<class_ProjectSettings_property_physics/2d/default_linear_damp\>\`
for more details about damping.

------------------------------------------------------------------------

:ref:\`DampMode\<enum_RigidBody2D_DampMode\>\` **linear_damp_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_RigidBody2D_property_linear_damp_mode\>\`

- \|void\| **set_linear_damp_mode**(value:
  :ref:\`DampMode\<enum_RigidBody2D_DampMode\>\`)
- :ref:\`DampMode\<enum_RigidBody2D_DampMode\>\`
  **get_linear_damp_mode**()

Defines how
:ref:\`linear_damp\<class_RigidBody2D_property_linear_damp\>\` is
applied.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **linear_velocity** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_RigidBody2D_property_linear_velocity\>\`

- \|void\| **set_linear_velocity**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_linear_velocity**()

The body\'s linear velocity in pixels per second. Can be used
sporadically, but **don\'t set this every frame**, because physics may
run in another thread and runs at a different granularity. Use
:ref:\`_integrate_forces()\<class_RigidBody2D_private_method__integrate_forces\>\`
as your process loop for precise control of the body state.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **lock_rotation** = `false`{.docutils
.literal} :ref:\`🔗\<class_RigidBody2D_property_lock_rotation\>\`

- \|void\| **set_lock_rotation_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_lock_rotation_enabled**()

If `true`{.docutils .literal}, the body cannot rotate. Gravity and
forces only apply linear movement.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **mass** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_RigidBody2D_property_mass\>\`

- \|void\| **set_mass**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_mass**()

The body\'s mass.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_contacts_reported** = `0`{.docutils
.literal}
:ref:\`🔗\<class_RigidBody2D_property_max_contacts_reported\>\`

- \|void\| **set_max_contacts_reported**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max_contacts_reported**()

The maximum number of contacts that will be recorded. Requires a value
greater than 0 and
:ref:\`contact_monitor\<class_RigidBody2D_property_contact_monitor\>\`
to be set to `true`{.docutils .literal} to start to register contacts.
Use
:ref:\`get_contact_count()\<class_RigidBody2D_method_get_contact_count\>\`
to retrieve the count or
:ref:\`get_colliding_bodies()\<class_RigidBody2D_method_get_colliding_bodies\>\`
to retrieve bodies that have been collided with.

**Note:** The number of contacts is different from the number of
collisions. Collisions between parallel edges will result in two
contacts (one at each end), and collisions between parallel faces will
result in four contacts (one at each corner).

------------------------------------------------------------------------

:ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\`
**physics_material_override**
:ref:\`🔗\<class_RigidBody2D_property_physics_material_override\>\`

- \|void\| **set_physics_material_override**(value:
  :ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\`)
- :ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\`
  **get_physics_material_override**()

The physics material override for the body.

If a material is assigned to this property, it will be used instead of
any other physics material, such as an inherited one.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **sleeping** = `false`{.docutils .literal}
:ref:\`🔗\<class_RigidBody2D_property_sleeping\>\`

- \|void\| **set_sleeping**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_sleeping**()

If `true`{.docutils .literal}, the body will not move and will not
calculate forces until woken up by another body through, for example, a
collision, or by using the
:ref:\`apply_impulse()\<class_RigidBody2D_method_apply_impulse\>\` or
:ref:\`apply_force()\<class_RigidBody2D_method_apply_force\>\` methods.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_integrate_forces**(state:
:ref:\`PhysicsDirectBodyState2D\<class_PhysicsDirectBodyState2D\>\`)
\|virtual\|
:ref:\`🔗\<class_RigidBody2D_private_method__integrate_forces\>\`

Called during physics processing, allowing you to read and safely modify
the simulation state for the object. By default, it is called before the
standard force integration, but the
:ref:\`custom_integrator\<class_RigidBody2D_property_custom_integrator\>\`
property allows you to disable the standard force integration and do
fully custom force integration for a body.

------------------------------------------------------------------------

\|void\| **add_constant_central_force**(force:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_RigidBody2D_method_add_constant_central_force\>\`

Adds a constant directional force without affecting rotation that keeps
being applied over time until cleared with
`constant_force = Vector2(0, 0)`{.docutils .literal}.

This is equivalent to using
:ref:\`add_constant_force()\<class_RigidBody2D_method_add_constant_force\>\`
at the body\'s center of mass.

------------------------------------------------------------------------

\|void\| **add_constant_force**(force:
:ref:\`Vector2\<class_Vector2\>\`, position:
:ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
:ref:\`🔗\<class_RigidBody2D_method_add_constant_force\>\`

Adds a constant positioned force to the body that keeps being applied
over time until cleared with `constant_force = Vector2(0, 0)`{.docutils
.literal}.

`position`{.docutils .literal} is the offset from the body origin in
global coordinates.

------------------------------------------------------------------------

\|void\| **add_constant_torque**(torque: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_RigidBody2D_method_add_constant_torque\>\`

Adds a constant rotational force without affecting position that keeps
being applied over time until cleared with
`constant_torque = 0`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **apply_central_force**(force:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_RigidBody2D_method_apply_central_force\>\`

Applies a directional force without affecting rotation. A force is time
dependent and meant to be applied every physics update.

This is equivalent to using
:ref:\`apply_force()\<class_RigidBody2D_method_apply_force\>\` at the
body\'s center of mass.

------------------------------------------------------------------------

\|void\| **apply_central_impulse**(impulse:
:ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
:ref:\`🔗\<class_RigidBody2D_method_apply_central_impulse\>\`

Applies a directional impulse without affecting rotation.

An impulse is time-independent! Applying an impulse every frame would
result in a framerate-dependent force. For this reason, it should only
be used when simulating one-time impacts (use the \"_force\" functions
otherwise).

This is equivalent to using
:ref:\`apply_impulse()\<class_RigidBody2D_method_apply_impulse\>\` at
the body\'s center of mass.

------------------------------------------------------------------------

\|void\| **apply_force**(force: :ref:\`Vector2\<class_Vector2\>\`,
position: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
:ref:\`🔗\<class_RigidBody2D_method_apply_force\>\`

Applies a positioned force to the body. A force is time dependent and
meant to be applied every physics update.

`position`{.docutils .literal} is the offset from the body origin in
global coordinates.

------------------------------------------------------------------------

\|void\| **apply_impulse**(impulse: :ref:\`Vector2\<class_Vector2\>\`,
position: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
:ref:\`🔗\<class_RigidBody2D_method_apply_impulse\>\`

Applies a positioned impulse to the body.

An impulse is time-independent! Applying an impulse every frame would
result in a framerate-dependent force. For this reason, it should only
be used when simulating one-time impacts (use the \"_force\" functions
otherwise).

`position`{.docutils .literal} is the offset from the body origin in
global coordinates.

------------------------------------------------------------------------

\|void\| **apply_torque**(torque: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_RigidBody2D_method_apply_torque\>\`

Applies a rotational force without affecting position. A force is time
dependent and meant to be applied every physics update.

**Note:** :ref:\`inertia\<class_RigidBody2D_property_inertia\>\` is
required for this to work. To have
:ref:\`inertia\<class_RigidBody2D_property_inertia\>\`, an active
:ref:\`CollisionShape2D\<class_CollisionShape2D\>\` must be a child of
the node, or you can manually set
:ref:\`inertia\<class_RigidBody2D_property_inertia\>\`.

------------------------------------------------------------------------

\|void\| **apply_torque_impulse**(torque: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_RigidBody2D_method_apply_torque_impulse\>\`

Applies a rotational impulse to the body without affecting the position.

An impulse is time-independent! Applying an impulse every frame would
result in a framerate-dependent force. For this reason, it should only
be used when simulating one-time impacts (use the \"_force\" functions
otherwise).

**Note:** :ref:\`inertia\<class_RigidBody2D_property_inertia\>\` is
required for this to work. To have
:ref:\`inertia\<class_RigidBody2D_property_inertia\>\`, an active
:ref:\`CollisionShape2D\<class_CollisionShape2D\>\` must be a child of
the node, or you can manually set
:ref:\`inertia\<class_RigidBody2D_property_inertia\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Node2D\<class_Node2D\>\`\]
**get_colliding_bodies**() \|const\|
:ref:\`🔗\<class_RigidBody2D_method_get_colliding_bodies\>\`

Returns a list of the bodies colliding with this one. Requires
:ref:\`contact_monitor\<class_RigidBody2D_property_contact_monitor\>\`
to be set to `true`{.docutils .literal} and
:ref:\`max_contacts_reported\<class_RigidBody2D_property_max_contacts_reported\>\`
to be set high enough to detect all the collisions.

**Note:** The result of this test is not immediate after moving objects.
For performance, list of collisions is updated once per frame and before
the physics step. Consider using signals instead.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_contact_count**() \|const\|
:ref:\`🔗\<class_RigidBody2D_method_get_contact_count\>\`

Returns the number of contacts this body has with other bodies. By
default, this returns 0 unless bodies are configured to monitor contacts
(see
:ref:\`contact_monitor\<class_RigidBody2D_property_contact_monitor\>\`).

**Note:** To retrieve the colliding bodies, use
:ref:\`get_colliding_bodies()\<class_RigidBody2D_method_get_colliding_bodies\>\`.

------------------------------------------------------------------------

\|void\| **set_axis_velocity**(axis_velocity:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_RigidBody2D_method_set_axis_velocity\>\`

Sets the body\'s velocity on the given axis. The velocity in the given
vector axis will be set as the given vector length. This is useful for
jumping behavior.
:::
:::::::::::
::::::::::::
