:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#rigidbody3d .section}
[]{#class-rigidbody3d}

# RigidBody3D

**Inherits:** :ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` **\<**
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`VehicleBody3D\<class_VehicleBody3D\>\`

A 3D physics body that is moved by a physics simulation.

::: {#description .classref-introduction-group .section}
## Description

**RigidBody3D** implements full 3D physics. It cannot be controlled
directly, instead, you must apply forces to it (gravity, impulses,
etc.), and the physics simulation will calculate the resulting movement,
rotation, react to collisions, and affect other physics bodies in its
path.

The body\'s behavior can be adjusted via
:ref:\`lock_rotation\<class_RigidBody3D_property_lock_rotation\>\`,
:ref:\`freeze\<class_RigidBody3D_property_freeze\>\`, and
:ref:\`freeze_mode\<class_RigidBody3D_property_freeze_mode\>\`. By
changing various properties of the object, such as
:ref:\`mass\<class_RigidBody3D_property_mass\>\`, you can control how
the physics simulation acts on it.

A rigid body will always maintain its shape and size, even when forces
are applied to it. It is useful for objects that can be interacted with
in an environment, such as a tree that can be knocked over or a stack of
crates that can be pushed around.

If you need to directly affect the body, prefer
:ref:\`_integrate_forces()\<class_RigidBody3D_private_method__integrate_forces\>\`
as it allows you to directly access the physics state.

If you need to override the default physics behavior, you can write a
custom force integration function. See
:ref:\`custom_integrator\<class_RigidBody3D_property_custom_integrator\>\`.

**Note:** Changing the 3D transform or
:ref:\`linear_velocity\<class_RigidBody3D_property_linear_velocity\>\`
of a **RigidBody3D** very often may lead to some unpredictable
behaviors. This also happens when a **RigidBody3D** is the descendant of
a constantly moving node, like another **RigidBody3D**, as that will
cause its global transform to be set whenever its ancestor moves.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Physics introduction
  \<../tutorials/physics/physics_introduction\>\`
- :doc:\`Troubleshooting physics issues
  \<../tutorials/physics/troubleshooting_physics_issues\>\`
- [3D Truck Town
  Demo](https://godotengine.org/asset-library/asset/2752){.reference
  .external}
- [3D Physics Tests
  Demo](https://godotengine.org/asset-library/asset/2747){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------- -------------------------------------------------------------------------------------------- ----------------------------------------
  :ref:\`float\<class_float\>\`                                    :ref:\`angular_damp\<class_RigidBody3D_property_angular_damp\>\`                             `0.0`{.docutils .literal}
  :ref:\`DampMode\<enum_RigidBody3D_DampMode\>\`                   :ref:\`angular_damp_mode\<class_RigidBody3D_property_angular_damp_mode\>\`                   `0`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                                :ref:\`angular_velocity\<class_RigidBody3D_property_angular_velocity\>\`                     `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`can_sleep\<class_RigidBody3D_property_can_sleep\>\`                                   `true`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                                :ref:\`center_of_mass\<class_RigidBody3D_property_center_of_mass\>\`                         `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`CenterOfMassMode\<enum_RigidBody3D_CenterOfMassMode\>\`   :ref:\`center_of_mass_mode\<class_RigidBody3D_property_center_of_mass_mode\>\`               `0`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                                :ref:\`constant_force\<class_RigidBody3D_property_constant_force\>\`                         `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                                :ref:\`constant_torque\<class_RigidBody3D_property_constant_torque\>\`                       `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`contact_monitor\<class_RigidBody3D_property_contact_monitor\>\`                       `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`continuous_cd\<class_RigidBody3D_property_continuous_cd\>\`                           `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`custom_integrator\<class_RigidBody3D_property_custom_integrator\>\`                   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`freeze\<class_RigidBody3D_property_freeze\>\`                                         `false`{.docutils .literal}
  :ref:\`FreezeMode\<enum_RigidBody3D_FreezeMode\>\`               :ref:\`freeze_mode\<class_RigidBody3D_property_freeze_mode\>\`                               `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                    :ref:\`gravity_scale\<class_RigidBody3D_property_gravity_scale\>\`                           `1.0`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                                :ref:\`inertia\<class_RigidBody3D_property_inertia\>\`                                       `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                    :ref:\`linear_damp\<class_RigidBody3D_property_linear_damp\>\`                               `0.0`{.docutils .literal}
  :ref:\`DampMode\<enum_RigidBody3D_DampMode\>\`                   :ref:\`linear_damp_mode\<class_RigidBody3D_property_linear_damp_mode\>\`                     `0`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                                :ref:\`linear_velocity\<class_RigidBody3D_property_linear_velocity\>\`                       `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                      :ref:\`lock_rotation\<class_RigidBody3D_property_lock_rotation\>\`                           `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                    :ref:\`mass\<class_RigidBody3D_property_mass\>\`                                             `1.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                        :ref:\`max_contacts_reported\<class_RigidBody3D_property_max_contacts_reported\>\`           `0`{.docutils .literal}
  :ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\`                :ref:\`physics_material_override\<class_RigidBody3D_property_physics_material_override\>\`    
  :ref:\`bool\<class_bool\>\`                                      :ref:\`sleeping\<class_RigidBody3D_property_sleeping\>\`                                     `false`{.docutils .literal}
  ---------------------------------------------------------------- -------------------------------------------------------------------------------------------- ----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------ --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                           :ref:\`_integrate_forces\<class_RigidBody3D_private_method__integrate_forces\>\`(state: :ref:\`PhysicsDirectBodyState3D\<class_PhysicsDirectBodyState3D\>\`) \|virtual\|
  \|void\|                                                           :ref:\`add_constant_central_force\<class_RigidBody3D_method_add_constant_central_force\>\`(force: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                           :ref:\`add_constant_force\<class_RigidBody3D_method_add_constant_force\>\`(force: :ref:\`Vector3\<class_Vector3\>\`, position: :ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0))
  \|void\|                                                           :ref:\`add_constant_torque\<class_RigidBody3D_method_add_constant_torque\>\`(torque: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                           :ref:\`apply_central_force\<class_RigidBody3D_method_apply_central_force\>\`(force: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                           :ref:\`apply_central_impulse\<class_RigidBody3D_method_apply_central_impulse\>\`(impulse: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                           :ref:\`apply_force\<class_RigidBody3D_method_apply_force\>\`(force: :ref:\`Vector3\<class_Vector3\>\`, position: :ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0))
  \|void\|                                                           :ref:\`apply_impulse\<class_RigidBody3D_method_apply_impulse\>\`(impulse: :ref:\`Vector3\<class_Vector3\>\`, position: :ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0))
  \|void\|                                                           :ref:\`apply_torque\<class_RigidBody3D_method_apply_torque\>\`(torque: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                           :ref:\`apply_torque_impulse\<class_RigidBody3D_method_apply_torque_impulse\>\`(impulse: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`Node3D\<class_Node3D\>\`\]   :ref:\`get_colliding_bodies\<class_RigidBody3D_method_get_colliding_bodies\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                          :ref:\`get_contact_count\<class_RigidBody3D_method_get_contact_count\>\`() \|const\|
  :ref:\`Basis\<class_Basis\>\`                                      :ref:\`get_inverse_inertia_tensor\<class_RigidBody3D_method_get_inverse_inertia_tensor\>\`() \|const\|
  \|void\|                                                           :ref:\`set_axis_velocity\<class_RigidBody3D_method_set_axis_velocity\>\`(axis_velocity: :ref:\`Vector3\<class_Vector3\>\`)
  ------------------------------------------------------------------ --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**body_entered**(body: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_RigidBody3D_signal_body_entered\>\`

Emitted when a collision with another
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` or
:ref:\`GridMap\<class_GridMap\>\` occurs. Requires
:ref:\`contact_monitor\<class_RigidBody3D_property_contact_monitor\>\`
to be set to `true`{.docutils .literal} and
:ref:\`max_contacts_reported\<class_RigidBody3D_property_max_contacts_reported\>\`
to be set high enough to detect all the collisions.
:ref:\`GridMap\<class_GridMap\>\`s are detected if the
:ref:\`MeshLibrary\<class_MeshLibrary\>\` has Collision
:ref:\`Shape3D\<class_Shape3D\>\`s.

`body`{.docutils .literal} the :ref:\`Node\<class_Node\>\`, if it exists
in the tree, of the other :ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\`
or :ref:\`GridMap\<class_GridMap\>\`.

------------------------------------------------------------------------

**body_exited**(body: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_RigidBody3D_signal_body_exited\>\`

Emitted when the collision with another
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` or
:ref:\`GridMap\<class_GridMap\>\` ends. Requires
:ref:\`contact_monitor\<class_RigidBody3D_property_contact_monitor\>\`
to be set to `true`{.docutils .literal} and
:ref:\`max_contacts_reported\<class_RigidBody3D_property_max_contacts_reported\>\`
to be set high enough to detect all the collisions.
:ref:\`GridMap\<class_GridMap\>\`s are detected if the
:ref:\`MeshLibrary\<class_MeshLibrary\>\` has Collision
:ref:\`Shape3D\<class_Shape3D\>\`s.

`body`{.docutils .literal} the :ref:\`Node\<class_Node\>\`, if it exists
in the tree, of the other :ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\`
or :ref:\`GridMap\<class_GridMap\>\`.

------------------------------------------------------------------------

**body_shape_entered**(body_rid: :ref:\`RID\<class_RID\>\`, body:
:ref:\`Node\<class_Node\>\`, body_shape_index:
:ref:\`int\<class_int\>\`, local_shape_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RigidBody3D_signal_body_shape_entered\>\`

Emitted when one of this RigidBody3D\'s
:ref:\`Shape3D\<class_Shape3D\>\`s collides with another
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` or
:ref:\`GridMap\<class_GridMap\>\`\'s :ref:\`Shape3D\<class_Shape3D\>\`s.
Requires
:ref:\`contact_monitor\<class_RigidBody3D_property_contact_monitor\>\`
to be set to `true`{.docutils .literal} and
:ref:\`max_contacts_reported\<class_RigidBody3D_property_max_contacts_reported\>\`
to be set high enough to detect all the collisions.
:ref:\`GridMap\<class_GridMap\>\`s are detected if the
:ref:\`MeshLibrary\<class_MeshLibrary\>\` has Collision
:ref:\`Shape3D\<class_Shape3D\>\`s.

`body_rid`{.docutils .literal} the :ref:\`RID\<class_RID\>\` of the
other :ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` or
:ref:\`MeshLibrary\<class_MeshLibrary\>\`\'s
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\` used by the
:ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\`.

`body`{.docutils .literal} the :ref:\`Node\<class_Node\>\`, if it exists
in the tree, of the other :ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\`
or :ref:\`GridMap\<class_GridMap\>\`.

`body_shape_index`{.docutils .literal} the index of the
:ref:\`Shape3D\<class_Shape3D\>\` of the other
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` or
:ref:\`GridMap\<class_GridMap\>\` used by the
:ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\`. Get the
:ref:\`CollisionShape3D\<class_CollisionShape3D\>\` node with
`body.shape_owner_get_owner(body.shape_find_owner(body_shape_index))`{.docutils
.literal}.

`local_shape_index`{.docutils .literal} the index of the
:ref:\`Shape3D\<class_Shape3D\>\` of this RigidBody3D used by the
:ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\`. Get the
:ref:\`CollisionShape3D\<class_CollisionShape3D\>\` node with
`self.shape_owner_get_owner(self.shape_find_owner(local_shape_index))`{.docutils
.literal}.

------------------------------------------------------------------------

**body_shape_exited**(body_rid: :ref:\`RID\<class_RID\>\`, body:
:ref:\`Node\<class_Node\>\`, body_shape_index:
:ref:\`int\<class_int\>\`, local_shape_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_RigidBody3D_signal_body_shape_exited\>\`

Emitted when the collision between one of this RigidBody3D\'s
:ref:\`Shape3D\<class_Shape3D\>\`s and another
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` or
:ref:\`GridMap\<class_GridMap\>\`\'s :ref:\`Shape3D\<class_Shape3D\>\`s
ends. Requires
:ref:\`contact_monitor\<class_RigidBody3D_property_contact_monitor\>\`
to be set to `true`{.docutils .literal} and
:ref:\`max_contacts_reported\<class_RigidBody3D_property_max_contacts_reported\>\`
to be set high enough to detect all the collisions.
:ref:\`GridMap\<class_GridMap\>\`s are detected if the
:ref:\`MeshLibrary\<class_MeshLibrary\>\` has Collision
:ref:\`Shape3D\<class_Shape3D\>\`s.

`body_rid`{.docutils .literal} the :ref:\`RID\<class_RID\>\` of the
other :ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` or
:ref:\`MeshLibrary\<class_MeshLibrary\>\`\'s
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\` used by the
:ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\`.
:ref:\`GridMap\<class_GridMap\>\`s are detected if the Meshes have
:ref:\`Shape3D\<class_Shape3D\>\`s.

`body`{.docutils .literal} the :ref:\`Node\<class_Node\>\`, if it exists
in the tree, of the other :ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\`
or :ref:\`GridMap\<class_GridMap\>\`.

`body_shape_index`{.docutils .literal} the index of the
:ref:\`Shape3D\<class_Shape3D\>\` of the other
:ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` or
:ref:\`GridMap\<class_GridMap\>\` used by the
:ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\`. Get the
:ref:\`CollisionShape3D\<class_CollisionShape3D\>\` node with
`body.shape_owner_get_owner(body.shape_find_owner(body_shape_index))`{.docutils
.literal}.

`local_shape_index`{.docutils .literal} the index of the
:ref:\`Shape3D\<class_Shape3D\>\` of this RigidBody3D used by the
:ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\`. Get the
:ref:\`CollisionShape3D\<class_CollisionShape3D\>\` node with
`self.shape_owner_get_owner(self.shape_find_owner(local_shape_index))`{.docutils
.literal}.

------------------------------------------------------------------------

**sleeping_state_changed**()
:ref:\`🔗\<class_RigidBody3D_signal_sleeping_state_changed\>\`

Emitted when the physics engine changes the body\'s sleeping state.

**Note:** Changing the value
:ref:\`sleeping\<class_RigidBody3D_property_sleeping\>\` will not
trigger this signal. It is only emitted if the sleeping state is changed
by the physics engine or
[`emit_signal("sleeping_state_changed")`{.docutils .literal}](.pre) is
used.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **FreezeMode**: :ref:\`🔗\<enum_RigidBody3D_FreezeMode\>\`

:ref:\`FreezeMode\<enum_RigidBody3D_FreezeMode\>\`
**FREEZE_MODE_STATIC** = `0`{.docutils .literal}

Static body freeze mode (default). The body is not affected by gravity
and forces. It can be only moved by user code and doesn\'t collide with
other bodies along its path.

:ref:\`FreezeMode\<enum_RigidBody3D_FreezeMode\>\`
**FREEZE_MODE_KINEMATIC** = `1`{.docutils .literal}

Kinematic body freeze mode. Similar to
:ref:\`FREEZE_MODE_STATIC\<class_RigidBody3D_constant_FREEZE_MODE_STATIC\>\`,
but collides with other bodies along its path when moved. Useful for a
frozen body that needs to be animated.

------------------------------------------------------------------------

enum **CenterOfMassMode**:
:ref:\`🔗\<enum_RigidBody3D_CenterOfMassMode\>\`

:ref:\`CenterOfMassMode\<enum_RigidBody3D_CenterOfMassMode\>\`
**CENTER_OF_MASS_MODE_AUTO** = `0`{.docutils .literal}

In this mode, the body\'s center of mass is calculated automatically
based on its shapes. This assumes that the shapes\' origins are also
their center of mass.

:ref:\`CenterOfMassMode\<enum_RigidBody3D_CenterOfMassMode\>\`
**CENTER_OF_MASS_MODE_CUSTOM** = `1`{.docutils .literal}

In this mode, the body\'s center of mass is set through
:ref:\`center_of_mass\<class_RigidBody3D_property_center_of_mass\>\`.
Defaults to the body\'s origin position.

------------------------------------------------------------------------

enum **DampMode**: :ref:\`🔗\<enum_RigidBody3D_DampMode\>\`

:ref:\`DampMode\<enum_RigidBody3D_DampMode\>\` **DAMP_MODE_COMBINE** =
`0`{.docutils .literal}

In this mode, the body\'s damping value is added to any value set in
areas or the default value.

:ref:\`DampMode\<enum_RigidBody3D_DampMode\>\` **DAMP_MODE_REPLACE** =
`1`{.docutils .literal}

In this mode, the body\'s damping value replaces any value set in areas
or the default value.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **angular_damp** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_RigidBody3D_property_angular_damp\>\`

- \|void\| **set_angular_damp**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_angular_damp**()

Damps the body\'s rotation. By default, the body will use the
:ref:\`ProjectSettings.physics/3d/default_angular_damp\<class_ProjectSettings_property_physics/3d/default_angular_damp\>\`
project setting or any value override set by an
:ref:\`Area3D\<class_Area3D\>\` the body is in. Depending on
:ref:\`angular_damp_mode\<class_RigidBody3D_property_angular_damp_mode\>\`,
you can set
:ref:\`angular_damp\<class_RigidBody3D_property_angular_damp\>\` to be
added to or to replace the body\'s damping value.

See
:ref:\`ProjectSettings.physics/3d/default_angular_damp\<class_ProjectSettings_property_physics/3d/default_angular_damp\>\`
for more details about damping.

------------------------------------------------------------------------

:ref:\`DampMode\<enum_RigidBody3D_DampMode\>\` **angular_damp_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_RigidBody3D_property_angular_damp_mode\>\`

- \|void\| **set_angular_damp_mode**(value:
  :ref:\`DampMode\<enum_RigidBody3D_DampMode\>\`)
- :ref:\`DampMode\<enum_RigidBody3D_DampMode\>\`
  **get_angular_damp_mode**()

Defines how
:ref:\`angular_damp\<class_RigidBody3D_property_angular_damp\>\` is
applied.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **angular_velocity** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_RigidBody3D_property_angular_velocity\>\`

- \|void\| **set_angular_velocity**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_angular_velocity**()

The RigidBody3D\'s rotational velocity in *radians* per second.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **can_sleep** = `true`{.docutils .literal}
:ref:\`🔗\<class_RigidBody3D_property_can_sleep\>\`

- \|void\| **set_can_sleep**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_able_to_sleep**()

If `true`{.docutils .literal}, the body can enter sleep mode when there
is no movement. See
:ref:\`sleeping\<class_RigidBody3D_property_sleeping\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **center_of_mass** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_RigidBody3D_property_center_of_mass\>\`

- \|void\| **set_center_of_mass**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_center_of_mass**()

The body\'s custom center of mass, relative to the body\'s origin
position, when
:ref:\`center_of_mass_mode\<class_RigidBody3D_property_center_of_mass_mode\>\`
is set to
:ref:\`CENTER_OF_MASS_MODE_CUSTOM\<class_RigidBody3D_constant_CENTER_OF_MASS_MODE_CUSTOM\>\`.
This is the balanced point of the body, where applied forces only cause
linear acceleration. Applying forces outside of the center of mass
causes angular acceleration.

When
:ref:\`center_of_mass_mode\<class_RigidBody3D_property_center_of_mass_mode\>\`
is set to
:ref:\`CENTER_OF_MASS_MODE_AUTO\<class_RigidBody3D_constant_CENTER_OF_MASS_MODE_AUTO\>\`
(default value), the center of mass is automatically determined, but
this does not update the value of
:ref:\`center_of_mass\<class_RigidBody3D_property_center_of_mass\>\`.

------------------------------------------------------------------------

:ref:\`CenterOfMassMode\<enum_RigidBody3D_CenterOfMassMode\>\`
**center_of_mass_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_RigidBody3D_property_center_of_mass_mode\>\`

- \|void\| **set_center_of_mass_mode**(value:
  :ref:\`CenterOfMassMode\<enum_RigidBody3D_CenterOfMassMode\>\`)
- :ref:\`CenterOfMassMode\<enum_RigidBody3D_CenterOfMassMode\>\`
  **get_center_of_mass_mode**()

Defines the way the body\'s center of mass is set.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **constant_force** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_RigidBody3D_property_constant_force\>\`

- \|void\| **set_constant_force**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_constant_force**()

The body\'s total constant positional forces applied during each physics
update.

See
:ref:\`add_constant_force()\<class_RigidBody3D_method_add_constant_force\>\`
and
:ref:\`add_constant_central_force()\<class_RigidBody3D_method_add_constant_central_force\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **constant_torque** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_RigidBody3D_property_constant_torque\>\`

- \|void\| **set_constant_torque**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_constant_torque**()

The body\'s total constant rotational forces applied during each physics
update.

See
:ref:\`add_constant_torque()\<class_RigidBody3D_method_add_constant_torque\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **contact_monitor** = `false`{.docutils
.literal} :ref:\`🔗\<class_RigidBody3D_property_contact_monitor\>\`

- \|void\| **set_contact_monitor**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_contact_monitor_enabled**()

If `true`{.docutils .literal}, the RigidBody3D will emit signals when it
collides with another body.

**Note:** By default the maximum contacts reported is set to 0, meaning
nothing will be recorded, see
:ref:\`max_contacts_reported\<class_RigidBody3D_property_max_contacts_reported\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **continuous_cd** = `false`{.docutils
.literal} :ref:\`🔗\<class_RigidBody3D_property_continuous_cd\>\`

- \|void\| **set_use_continuous_collision_detection**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\`
  **is_using_continuous_collision_detection**()

If `true`{.docutils .literal}, continuous collision detection is used.

Continuous collision detection tries to predict where a moving body will
collide, instead of moving it and correcting its movement if it
collided. Continuous collision detection is more precise, and misses
fewer impacts by small, fast-moving objects. Not using continuous
collision detection is faster to compute, but can miss small,
fast-moving objects.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **custom_integrator** = `false`{.docutils
.literal} :ref:\`🔗\<class_RigidBody3D_property_custom_integrator\>\`

- \|void\| **set_use_custom_integrator**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_using_custom_integrator**()

If `true`{.docutils .literal}, the standard force integration (like
gravity or damping) will be disabled for this body. Other than collision
response, the body will only move as determined by the
:ref:\`_integrate_forces()\<class_RigidBody3D_private_method__integrate_forces\>\`
method, if that virtual method is overridden.

Setting this property will call the method
:ref:\`PhysicsServer3D.body_set_omit_force_integration()\<class_PhysicsServer3D_method_body_set_omit_force_integration\>\`
internally.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **freeze** = `false`{.docutils .literal}
:ref:\`🔗\<class_RigidBody3D_property_freeze\>\`

- \|void\| **set_freeze_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_freeze_enabled**()

If `true`{.docutils .literal}, the body is frozen. Gravity and forces
are not applied anymore.

See :ref:\`freeze_mode\<class_RigidBody3D_property_freeze_mode\>\` to
set the body\'s behavior when frozen.

**Note:** For a body that is always frozen, use
:ref:\`StaticBody3D\<class_StaticBody3D\>\` or
:ref:\`AnimatableBody3D\<class_AnimatableBody3D\>\` instead.

------------------------------------------------------------------------

:ref:\`FreezeMode\<enum_RigidBody3D_FreezeMode\>\` **freeze_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_RigidBody3D_property_freeze_mode\>\`

- \|void\| **set_freeze_mode**(value:
  :ref:\`FreezeMode\<enum_RigidBody3D_FreezeMode\>\`)
- :ref:\`FreezeMode\<enum_RigidBody3D_FreezeMode\>\`
  **get_freeze_mode**()

The body\'s freeze mode. Determines the body\'s behavior when
:ref:\`freeze\<class_RigidBody3D_property_freeze\>\` is `true`{.docutils
.literal}.

**Note:** For a body that is always frozen, use
:ref:\`StaticBody3D\<class_StaticBody3D\>\` or
:ref:\`AnimatableBody3D\<class_AnimatableBody3D\>\` instead.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **gravity_scale** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_RigidBody3D_property_gravity_scale\>\`

- \|void\| **set_gravity_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_gravity_scale**()

This is multiplied by
:ref:\`ProjectSettings.physics/3d/default_gravity\<class_ProjectSettings_property_physics/3d/default_gravity\>\`
to produce this body\'s gravity. For example, a value of `1.0`{.docutils
.literal} will apply normal gravity, `2.0`{.docutils .literal} will
apply double the gravity, and `0.5`{.docutils .literal} will apply half
the gravity to this body.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **inertia** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_RigidBody3D_property_inertia\>\`

- \|void\| **set_inertia**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_inertia**()

The body\'s moment of inertia. This is like mass, but for rotation: it
determines how much torque it takes to rotate the body on each axis. The
moment of inertia is usually computed automatically from the mass and
the shapes, but this property allows you to set a custom value.

If set to :ref:\`Vector3.ZERO\<class_Vector3_constant_ZERO\>\`, inertia
is automatically computed (default value).

**Note:** This value does not change when inertia is automatically
computed. Use :ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\` to get
the computed inertia.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_damp** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_RigidBody3D_property_linear_damp\>\`

- \|void\| **set_linear_damp**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_linear_damp**()

Damps the body\'s movement. By default, the body will use the
:ref:\`ProjectSettings.physics/3d/default_linear_damp\<class_ProjectSettings_property_physics/3d/default_linear_damp\>\`
project setting or any value override set by an
:ref:\`Area3D\<class_Area3D\>\` the body is in. Depending on
:ref:\`linear_damp_mode\<class_RigidBody3D_property_linear_damp_mode\>\`,
you can set
:ref:\`linear_damp\<class_RigidBody3D_property_linear_damp\>\` to be
added to or to replace the body\'s damping value.

See
:ref:\`ProjectSettings.physics/3d/default_linear_damp\<class_ProjectSettings_property_physics/3d/default_linear_damp\>\`
for more details about damping.

------------------------------------------------------------------------

:ref:\`DampMode\<enum_RigidBody3D_DampMode\>\` **linear_damp_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_RigidBody3D_property_linear_damp_mode\>\`

- \|void\| **set_linear_damp_mode**(value:
  :ref:\`DampMode\<enum_RigidBody3D_DampMode\>\`)
- :ref:\`DampMode\<enum_RigidBody3D_DampMode\>\`
  **get_linear_damp_mode**()

Defines how
:ref:\`linear_damp\<class_RigidBody3D_property_linear_damp\>\` is
applied.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **linear_velocity** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_RigidBody3D_property_linear_velocity\>\`

- \|void\| **set_linear_velocity**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_linear_velocity**()

The body\'s linear velocity in units per second. Can be used
sporadically, but **don\'t set this every frame**, because physics may
run in another thread and runs at a different granularity. Use
:ref:\`_integrate_forces()\<class_RigidBody3D_private_method__integrate_forces\>\`
as your process loop for precise control of the body state.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **lock_rotation** = `false`{.docutils
.literal} :ref:\`🔗\<class_RigidBody3D_property_lock_rotation\>\`

- \|void\| **set_lock_rotation_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_lock_rotation_enabled**()

If `true`{.docutils .literal}, the body cannot rotate. Gravity and
forces only apply linear movement.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **mass** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_RigidBody3D_property_mass\>\`

- \|void\| **set_mass**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_mass**()

The body\'s mass.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_contacts_reported** = `0`{.docutils
.literal}
:ref:\`🔗\<class_RigidBody3D_property_max_contacts_reported\>\`

- \|void\| **set_max_contacts_reported**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max_contacts_reported**()

The maximum number of contacts that will be recorded. Requires a value
greater than 0 and
:ref:\`contact_monitor\<class_RigidBody3D_property_contact_monitor\>\`
to be set to `true`{.docutils .literal} to start to register contacts.
Use
:ref:\`get_contact_count()\<class_RigidBody3D_method_get_contact_count\>\`
to retrieve the count or
:ref:\`get_colliding_bodies()\<class_RigidBody3D_method_get_colliding_bodies\>\`
to retrieve bodies that have been collided with.

**Note:** The number of contacts is different from the number of
collisions. Collisions between parallel edges will result in two
contacts (one at each end), and collisions between parallel faces will
result in four contacts (one at each corner).

------------------------------------------------------------------------

:ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\`
**physics_material_override**
:ref:\`🔗\<class_RigidBody3D_property_physics_material_override\>\`

- \|void\| **set_physics_material_override**(value:
  :ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\`)
- :ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\`
  **get_physics_material_override**()

The physics material override for the body.

If a material is assigned to this property, it will be used instead of
any other physics material, such as an inherited one.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **sleeping** = `false`{.docutils .literal}
:ref:\`🔗\<class_RigidBody3D_property_sleeping\>\`

- \|void\| **set_sleeping**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_sleeping**()

If `true`{.docutils .literal}, the body will not move and will not
calculate forces until woken up by another body through, for example, a
collision, or by using the
:ref:\`apply_impulse()\<class_RigidBody3D_method_apply_impulse\>\` or
:ref:\`apply_force()\<class_RigidBody3D_method_apply_force\>\` methods.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_integrate_forces**(state:
:ref:\`PhysicsDirectBodyState3D\<class_PhysicsDirectBodyState3D\>\`)
\|virtual\|
:ref:\`🔗\<class_RigidBody3D_private_method__integrate_forces\>\`

Called during physics processing, allowing you to read and safely modify
the simulation state for the object. By default, it is called before the
standard force integration, but the
:ref:\`custom_integrator\<class_RigidBody3D_property_custom_integrator\>\`
property allows you to disable the standard force integration and do
fully custom force integration for a body.

------------------------------------------------------------------------

\|void\| **add_constant_central_force**(force:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_RigidBody3D_method_add_constant_central_force\>\`

Adds a constant directional force without affecting rotation that keeps
being applied over time until cleared with
`constant_force = Vector3(0, 0, 0)`{.docutils .literal}.

This is equivalent to using
:ref:\`add_constant_force()\<class_RigidBody3D_method_add_constant_force\>\`
at the body\'s center of mass.

------------------------------------------------------------------------

\|void\| **add_constant_force**(force:
:ref:\`Vector3\<class_Vector3\>\`, position:
:ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0))
:ref:\`🔗\<class_RigidBody3D_method_add_constant_force\>\`

Adds a constant positioned force to the body that keeps being applied
over time until cleared with
`constant_force = Vector3(0, 0, 0)`{.docutils .literal}.

`position`{.docutils .literal} is the offset from the body origin in
global coordinates.

------------------------------------------------------------------------

\|void\| **add_constant_torque**(torque:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_RigidBody3D_method_add_constant_torque\>\`

Adds a constant rotational force without affecting position that keeps
being applied over time until cleared with
`constant_torque = Vector3(0, 0, 0)`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **apply_central_force**(force:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_RigidBody3D_method_apply_central_force\>\`

Applies a directional force without affecting rotation. A force is time
dependent and meant to be applied every physics update.

This is equivalent to using
:ref:\`apply_force()\<class_RigidBody3D_method_apply_force\>\` at the
body\'s center of mass.

------------------------------------------------------------------------

\|void\| **apply_central_impulse**(impulse:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_RigidBody3D_method_apply_central_impulse\>\`

Applies a directional impulse without affecting rotation.

An impulse is time-independent! Applying an impulse every frame would
result in a framerate-dependent force. For this reason, it should only
be used when simulating one-time impacts (use the \"_force\" functions
otherwise).

This is equivalent to using
:ref:\`apply_impulse()\<class_RigidBody3D_method_apply_impulse\>\` at
the body\'s center of mass.

------------------------------------------------------------------------

\|void\| **apply_force**(force: :ref:\`Vector3\<class_Vector3\>\`,
position: :ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0))
:ref:\`🔗\<class_RigidBody3D_method_apply_force\>\`

Applies a positioned force to the body. A force is time dependent and
meant to be applied every physics update.

`position`{.docutils .literal} is the offset from the body origin in
global coordinates.

------------------------------------------------------------------------

\|void\| **apply_impulse**(impulse: :ref:\`Vector3\<class_Vector3\>\`,
position: :ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0))
:ref:\`🔗\<class_RigidBody3D_method_apply_impulse\>\`

Applies a positioned impulse to the body.

An impulse is time-independent! Applying an impulse every frame would
result in a framerate-dependent force. For this reason, it should only
be used when simulating one-time impacts (use the \"_force\" functions
otherwise).

`position`{.docutils .literal} is the offset from the body origin in
global coordinates.

------------------------------------------------------------------------

\|void\| **apply_torque**(torque: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_RigidBody3D_method_apply_torque\>\`

Applies a rotational force without affecting position. A force is time
dependent and meant to be applied every physics update.

**Note:** :ref:\`inertia\<class_RigidBody3D_property_inertia\>\` is
required for this to work. To have
:ref:\`inertia\<class_RigidBody3D_property_inertia\>\`, an active
:ref:\`CollisionShape3D\<class_CollisionShape3D\>\` must be a child of
the node, or you can manually set
:ref:\`inertia\<class_RigidBody3D_property_inertia\>\`.

------------------------------------------------------------------------

\|void\| **apply_torque_impulse**(impulse:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_RigidBody3D_method_apply_torque_impulse\>\`

Applies a rotational impulse to the body without affecting the position.

An impulse is time-independent! Applying an impulse every frame would
result in a framerate-dependent force. For this reason, it should only
be used when simulating one-time impacts (use the \"_force\" functions
otherwise).

**Note:** :ref:\`inertia\<class_RigidBody3D_property_inertia\>\` is
required for this to work. To have
:ref:\`inertia\<class_RigidBody3D_property_inertia\>\`, an active
:ref:\`CollisionShape3D\<class_CollisionShape3D\>\` must be a child of
the node, or you can manually set
:ref:\`inertia\<class_RigidBody3D_property_inertia\>\`.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Node3D\<class_Node3D\>\`\]
**get_colliding_bodies**() \|const\|
:ref:\`🔗\<class_RigidBody3D_method_get_colliding_bodies\>\`

Returns a list of the bodies colliding with this one. Requires
:ref:\`contact_monitor\<class_RigidBody3D_property_contact_monitor\>\`
to be set to `true`{.docutils .literal} and
:ref:\`max_contacts_reported\<class_RigidBody3D_property_max_contacts_reported\>\`
to be set high enough to detect all the collisions.

**Note:** The result of this test is not immediate after moving objects.
For performance, list of collisions is updated once per frame and before
the physics step. Consider using signals instead.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_contact_count**() \|const\|
:ref:\`🔗\<class_RigidBody3D_method_get_contact_count\>\`

Returns the number of contacts this body has with other bodies. By
default, this returns 0 unless bodies are configured to monitor contacts
(see
:ref:\`contact_monitor\<class_RigidBody3D_property_contact_monitor\>\`).

**Note:** To retrieve the colliding bodies, use
:ref:\`get_colliding_bodies()\<class_RigidBody3D_method_get_colliding_bodies\>\`.

------------------------------------------------------------------------

:ref:\`Basis\<class_Basis\>\` **get_inverse_inertia_tensor**() \|const\|
:ref:\`🔗\<class_RigidBody3D_method_get_inverse_inertia_tensor\>\`

Returns the inverse inertia tensor basis. This is used to calculate the
angular acceleration resulting from a torque applied to the
**RigidBody3D**.

------------------------------------------------------------------------

\|void\| **set_axis_velocity**(axis_velocity:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_RigidBody3D_method_set_axis_velocity\>\`

Sets an axis velocity. The velocity in the given vector axis will be set
as the given vector length. This is useful for jumping behavior.
:::
:::::::::::
::::::::::::
