:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#physicsdirectbodystate2d .section}
[]{#class-physicsdirectbodystate2d}

# PhysicsDirectBodyState2D

**Inherits:** :ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`PhysicsDirectBodyState2DExtension\<class_PhysicsDirectBodyState2DExtension\>\`

Provides direct access to a physics body in the
:ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\`.

::: {#description .classref-introduction-group .section}
## Description

Provides direct access to a physics body in the
:ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\`, allowing safe changes
to physics properties. This object is passed via the direct state
callback of :ref:\`RigidBody2D\<class_RigidBody2D\>\`, and is intended
for changing the direct state of that body. See
:ref:\`RigidBody2D._integrate_forces()\<class_RigidBody2D_private_method__integrate_forces\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Physics introduction
  \<../tutorials/physics/physics_introduction\>\`
- :doc:\`Ray-casting \<../tutorials/physics/ray-casting\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------- -----------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`               :ref:\`angular_velocity\<class_PhysicsDirectBodyState2D_property_angular_velocity\>\`
  :ref:\`Vector2\<class_Vector2\>\`           :ref:\`center_of_mass\<class_PhysicsDirectBodyState2D_property_center_of_mass\>\`
  :ref:\`Vector2\<class_Vector2\>\`           :ref:\`center_of_mass_local\<class_PhysicsDirectBodyState2D_property_center_of_mass_local\>\`
  :ref:\`int\<class_int\>\`                   :ref:\`collision_layer\<class_PhysicsDirectBodyState2D_property_collision_layer\>\`
  :ref:\`int\<class_int\>\`                   :ref:\`collision_mask\<class_PhysicsDirectBodyState2D_property_collision_mask\>\`
  :ref:\`float\<class_float\>\`               :ref:\`inverse_inertia\<class_PhysicsDirectBodyState2D_property_inverse_inertia\>\`
  :ref:\`float\<class_float\>\`               :ref:\`inverse_mass\<class_PhysicsDirectBodyState2D_property_inverse_mass\>\`
  :ref:\`Vector2\<class_Vector2\>\`           :ref:\`linear_velocity\<class_PhysicsDirectBodyState2D_property_linear_velocity\>\`
  :ref:\`bool\<class_bool\>\`                 :ref:\`sleeping\<class_PhysicsDirectBodyState2D_property_sleeping\>\`
  :ref:\`float\<class_float\>\`               :ref:\`step\<class_PhysicsDirectBodyState2D_property_step\>\`
  :ref:\`float\<class_float\>\`               :ref:\`total_angular_damp\<class_PhysicsDirectBodyState2D_property_total_angular_damp\>\`
  :ref:\`Vector2\<class_Vector2\>\`           :ref:\`total_gravity\<class_PhysicsDirectBodyState2D_property_total_gravity\>\`
  :ref:\`float\<class_float\>\`               :ref:\`total_linear_damp\<class_PhysicsDirectBodyState2D_property_total_linear_damp\>\`
  :ref:\`Transform2D\<class_Transform2D\>\`   :ref:\`transform\<class_PhysicsDirectBodyState2D_property_transform\>\`
  ------------------------------------------- -----------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                :ref:\`add_constant_central_force\<class_PhysicsDirectBodyState2D_method_add_constant_central_force\>\`(force: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
  \|void\|                                                                :ref:\`add_constant_force\<class_PhysicsDirectBodyState2D_method_add_constant_force\>\`(force: :ref:\`Vector2\<class_Vector2\>\`, position: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
  \|void\|                                                                :ref:\`add_constant_torque\<class_PhysicsDirectBodyState2D_method_add_constant_torque\>\`(torque: :ref:\`float\<class_float\>\`)
  \|void\|                                                                :ref:\`apply_central_force\<class_PhysicsDirectBodyState2D_method_apply_central_force\>\`(force: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
  \|void\|                                                                :ref:\`apply_central_impulse\<class_PhysicsDirectBodyState2D_method_apply_central_impulse\>\`(impulse: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                                :ref:\`apply_force\<class_PhysicsDirectBodyState2D_method_apply_force\>\`(force: :ref:\`Vector2\<class_Vector2\>\`, position: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
  \|void\|                                                                :ref:\`apply_impulse\<class_PhysicsDirectBodyState2D_method_apply_impulse\>\`(impulse: :ref:\`Vector2\<class_Vector2\>\`, position: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
  \|void\|                                                                :ref:\`apply_torque\<class_PhysicsDirectBodyState2D_method_apply_torque\>\`(torque: :ref:\`float\<class_float\>\`)
  \|void\|                                                                :ref:\`apply_torque_impulse\<class_PhysicsDirectBodyState2D_method_apply_torque_impulse\>\`(impulse: :ref:\`float\<class_float\>\`)
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`get_constant_force\<class_PhysicsDirectBodyState2D_method_get_constant_force\>\`() \|const\|
  :ref:\`float\<class_float\>\`                                           :ref:\`get_constant_torque\<class_PhysicsDirectBodyState2D_method_get_constant_torque\>\`() \|const\|
  :ref:\`RID\<class_RID\>\`                                               :ref:\`get_contact_collider\<class_PhysicsDirectBodyState2D_method_get_contact_collider\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`get_contact_collider_id\<class_PhysicsDirectBodyState2D_method_get_contact_collider_id\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Object\<class_Object\>\`                                         :ref:\`get_contact_collider_object\<class_PhysicsDirectBodyState2D_method_get_contact_collider_object\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`get_contact_collider_position\<class_PhysicsDirectBodyState2D_method_get_contact_collider_position\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`get_contact_collider_shape\<class_PhysicsDirectBodyState2D_method_get_contact_collider_shape\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`get_contact_collider_velocity_at_position\<class_PhysicsDirectBodyState2D_method_get_contact_collider_velocity_at_position\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`get_contact_count\<class_PhysicsDirectBodyState2D_method_get_contact_count\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`get_contact_impulse\<class_PhysicsDirectBodyState2D_method_get_contact_impulse\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`get_contact_local_normal\<class_PhysicsDirectBodyState2D_method_get_contact_local_normal\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`get_contact_local_position\<class_PhysicsDirectBodyState2D_method_get_contact_local_position\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`get_contact_local_shape\<class_PhysicsDirectBodyState2D_method_get_contact_local_shape\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`get_contact_local_velocity_at_position\<class_PhysicsDirectBodyState2D_method_get_contact_local_velocity_at_position\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PhysicsDirectSpaceState2D\<class_PhysicsDirectSpaceState2D\>\`   :ref:\`get_space_state\<class_PhysicsDirectBodyState2D_method_get_space_state\>\`()
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`get_velocity_at_local_position\<class_PhysicsDirectBodyState2D_method_get_velocity_at_local_position\>\`(local_position: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  \|void\|                                                                :ref:\`integrate_forces\<class_PhysicsDirectBodyState2D_method_integrate_forces\>\`()
  \|void\|                                                                :ref:\`set_constant_force\<class_PhysicsDirectBodyState2D_method_set_constant_force\>\`(force: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                                :ref:\`set_constant_torque\<class_PhysicsDirectBodyState2D_method_set_constant_torque\>\`(torque: :ref:\`float\<class_float\>\`)
  ----------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **angular_velocity**
:ref:\`🔗\<class_PhysicsDirectBodyState2D_property_angular_velocity\>\`

- \|void\| **set_angular_velocity**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_angular_velocity**()

The body\'s rotational velocity in *radians* per second.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **center_of_mass**
:ref:\`🔗\<class_PhysicsDirectBodyState2D_property_center_of_mass\>\`

- :ref:\`Vector2\<class_Vector2\>\` **get_center_of_mass**()

The body\'s center of mass position relative to the body\'s center in
the global coordinate system.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **center_of_mass_local**
:ref:\`🔗\<class_PhysicsDirectBodyState2D_property_center_of_mass_local\>\`

- :ref:\`Vector2\<class_Vector2\>\` **get_center_of_mass_local**()

The body\'s center of mass position in the body\'s local coordinate
system.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **collision_layer**
:ref:\`🔗\<class_PhysicsDirectBodyState2D_property_collision_layer\>\`

- \|void\| **set_collision_layer**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_collision_layer**()

The body\'s collision layer.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **collision_mask**
:ref:\`🔗\<class_PhysicsDirectBodyState2D_property_collision_mask\>\`

- \|void\| **set_collision_mask**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_collision_mask**()

The body\'s collision mask.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **inverse_inertia**
:ref:\`🔗\<class_PhysicsDirectBodyState2D_property_inverse_inertia\>\`

- :ref:\`float\<class_float\>\` **get_inverse_inertia**()

The inverse of the inertia of the body.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **inverse_mass**
:ref:\`🔗\<class_PhysicsDirectBodyState2D_property_inverse_mass\>\`

- :ref:\`float\<class_float\>\` **get_inverse_mass**()

The inverse of the mass of the body.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **linear_velocity**
:ref:\`🔗\<class_PhysicsDirectBodyState2D_property_linear_velocity\>\`

- \|void\| **set_linear_velocity**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_linear_velocity**()

The body\'s linear velocity in pixels per second.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **sleeping**
:ref:\`🔗\<class_PhysicsDirectBodyState2D_property_sleeping\>\`

- \|void\| **set_sleep_state**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_sleeping**()

If `true`{.docutils .literal}, this body is currently sleeping (not
active).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **step**
:ref:\`🔗\<class_PhysicsDirectBodyState2D_property_step\>\`

- :ref:\`float\<class_float\>\` **get_step**()

The timestep (delta) used for the simulation.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **total_angular_damp**
:ref:\`🔗\<class_PhysicsDirectBodyState2D_property_total_angular_damp\>\`

- :ref:\`float\<class_float\>\` **get_total_angular_damp**()

The rate at which the body stops rotating, if there are not any other
forces moving it.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **total_gravity**
:ref:\`🔗\<class_PhysicsDirectBodyState2D_property_total_gravity\>\`

- :ref:\`Vector2\<class_Vector2\>\` **get_total_gravity**()

The total gravity vector being currently applied to this body.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **total_linear_damp**
:ref:\`🔗\<class_PhysicsDirectBodyState2D_property_total_linear_damp\>\`

- :ref:\`float\<class_float\>\` **get_total_linear_damp**()

The rate at which the body stops moving, if there are not any other
forces moving it.

------------------------------------------------------------------------

:ref:\`Transform2D\<class_Transform2D\>\` **transform**
:ref:\`🔗\<class_PhysicsDirectBodyState2D_property_transform\>\`

- \|void\| **set_transform**(value:
  :ref:\`Transform2D\<class_Transform2D\>\`)
- :ref:\`Transform2D\<class_Transform2D\>\` **get_transform**()

The body\'s transformation matrix.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_constant_central_force**(force:
:ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_add_constant_central_force\>\`

Adds a constant directional force without affecting rotation that keeps
being applied over time until cleared with
`constant_force = Vector2(0, 0)`{.docutils .literal}.

This is equivalent to using
:ref:\`add_constant_force()\<class_PhysicsDirectBodyState2D_method_add_constant_force\>\`
at the body\'s center of mass.

------------------------------------------------------------------------

\|void\| **add_constant_force**(force:
:ref:\`Vector2\<class_Vector2\>\`, position:
:ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_add_constant_force\>\`

Adds a constant positioned force to the body that keeps being applied
over time until cleared with `constant_force = Vector2(0, 0)`{.docutils
.literal}.

`position`{.docutils .literal} is the offset from the body origin in
global coordinates.

------------------------------------------------------------------------

\|void\| **add_constant_torque**(torque: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_add_constant_torque\>\`

Adds a constant rotational force without affecting position that keeps
being applied over time until cleared with
`constant_torque = 0`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **apply_central_force**(force:
:ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_apply_central_force\>\`

Applies a directional force without affecting rotation. A force is time
dependent and meant to be applied every physics update.

This is equivalent to using
:ref:\`apply_force()\<class_PhysicsDirectBodyState2D_method_apply_force\>\`
at the body\'s center of mass.

------------------------------------------------------------------------

\|void\| **apply_central_impulse**(impulse:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_apply_central_impulse\>\`

Applies a directional impulse without affecting rotation.

An impulse is time-independent! Applying an impulse every frame would
result in a framerate-dependent force. For this reason, it should only
be used when simulating one-time impacts (use the \"_force\" functions
otherwise).

This is equivalent to using
:ref:\`apply_impulse()\<class_PhysicsDirectBodyState2D_method_apply_impulse\>\`
at the body\'s center of mass.

------------------------------------------------------------------------

\|void\| **apply_force**(force: :ref:\`Vector2\<class_Vector2\>\`,
position: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_apply_force\>\`

Applies a positioned force to the body. A force is time dependent and
meant to be applied every physics update.

`position`{.docutils .literal} is the offset from the body origin in
global coordinates.

------------------------------------------------------------------------

\|void\| **apply_impulse**(impulse: :ref:\`Vector2\<class_Vector2\>\`,
position: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_apply_impulse\>\`

Applies a positioned impulse to the body.

An impulse is time-independent! Applying an impulse every frame would
result in a framerate-dependent force. For this reason, it should only
be used when simulating one-time impacts (use the \"_force\" functions
otherwise).

`position`{.docutils .literal} is the offset from the body origin in
global coordinates.

------------------------------------------------------------------------

\|void\| **apply_torque**(torque: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_apply_torque\>\`

Applies a rotational force without affecting position. A force is time
dependent and meant to be applied every physics update.

**Note:**
:ref:\`inverse_inertia\<class_PhysicsDirectBodyState2D_property_inverse_inertia\>\`
is required for this to work. To have
:ref:\`inverse_inertia\<class_PhysicsDirectBodyState2D_property_inverse_inertia\>\`,
an active :ref:\`CollisionShape2D\<class_CollisionShape2D\>\` must be a
child of the node, or you can manually set
:ref:\`inverse_inertia\<class_PhysicsDirectBodyState2D_property_inverse_inertia\>\`.

------------------------------------------------------------------------

\|void\| **apply_torque_impulse**(impulse:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_apply_torque_impulse\>\`

Applies a rotational impulse to the body without affecting the position.

An impulse is time-independent! Applying an impulse every frame would
result in a framerate-dependent force. For this reason, it should only
be used when simulating one-time impacts (use the \"_force\" functions
otherwise).

**Note:**
:ref:\`inverse_inertia\<class_PhysicsDirectBodyState2D_property_inverse_inertia\>\`
is required for this to work. To have
:ref:\`inverse_inertia\<class_PhysicsDirectBodyState2D_property_inverse_inertia\>\`,
an active :ref:\`CollisionShape2D\<class_CollisionShape2D\>\` must be a
child of the node, or you can manually set
:ref:\`inverse_inertia\<class_PhysicsDirectBodyState2D_property_inverse_inertia\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_constant_force**() \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_get_constant_force\>\`

Returns the body\'s total constant positional forces applied during each
physics update.

See
:ref:\`add_constant_force()\<class_PhysicsDirectBodyState2D_method_add_constant_force\>\`
and
:ref:\`add_constant_central_force()\<class_PhysicsDirectBodyState2D_method_add_constant_central_force\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_constant_torque**() \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_get_constant_torque\>\`

Returns the body\'s total constant rotational forces applied during each
physics update.

See
:ref:\`add_constant_torque()\<class_PhysicsDirectBodyState2D_method_add_constant_torque\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_contact_collider**(contact_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_get_contact_collider\>\`

Returns the collider\'s :ref:\`RID\<class_RID\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_contact_collider_id**(contact_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_get_contact_collider_id\>\`

Returns the collider\'s object id.

------------------------------------------------------------------------

:ref:\`Object\<class_Object\>\`
**get_contact_collider_object**(contact_idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_get_contact_collider_object\>\`

Returns the collider object. This depends on how it was created (will
return a scene node if such was used to create it).

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**get_contact_collider_position**(contact_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_get_contact_collider_position\>\`

Returns the position of the contact point on the collider in the global
coordinate system.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_contact_collider_shape**(contact_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_get_contact_collider_shape\>\`

Returns the collider\'s shape index.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**get_contact_collider_velocity_at_position**(contact_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_get_contact_collider_velocity_at_position\>\`

Returns the velocity vector at the collider\'s contact point.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_contact_count**() \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_get_contact_count\>\`

Returns the number of contacts this body has with other bodies.

**Note:** By default, this returns 0 unless bodies are configured to
monitor contacts. See
:ref:\`RigidBody2D.contact_monitor\<class_RigidBody2D_property_contact_monitor\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_contact_impulse**(contact_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_get_contact_impulse\>\`

Returns the impulse created by the contact.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**get_contact_local_normal**(contact_idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_get_contact_local_normal\>\`

Returns the local normal at the contact point.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**get_contact_local_position**(contact_idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_get_contact_local_position\>\`

Returns the position of the contact point on the body in the global
coordinate system.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_contact_local_shape**(contact_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_get_contact_local_shape\>\`

Returns the local shape index of the collision.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**get_contact_local_velocity_at_position**(contact_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_get_contact_local_velocity_at_position\>\`

Returns the velocity vector at the body\'s contact point.

------------------------------------------------------------------------

:ref:\`PhysicsDirectSpaceState2D\<class_PhysicsDirectSpaceState2D\>\`
**get_space_state**()
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_get_space_state\>\`

Returns the current state of the space, useful for queries.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**get_velocity_at_local_position**(local_position:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_get_velocity_at_local_position\>\`

Returns the body\'s velocity at the given relative position, including
both translation and rotation.

------------------------------------------------------------------------

\|void\| **integrate_forces**()
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_integrate_forces\>\`

Updates the body\'s linear and angular velocity by applying gravity and
damping for the equivalent of one physics tick.

------------------------------------------------------------------------

\|void\| **set_constant_force**(force:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_set_constant_force\>\`

Sets the body\'s total constant positional forces applied during each
physics update.

See
:ref:\`add_constant_force()\<class_PhysicsDirectBodyState2D_method_add_constant_force\>\`
and
:ref:\`add_constant_central_force()\<class_PhysicsDirectBodyState2D_method_add_constant_central_force\>\`.

------------------------------------------------------------------------

\|void\| **set_constant_torque**(torque: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_PhysicsDirectBodyState2D_method_set_constant_torque\>\`

Sets the body\'s total constant rotational forces applied during each
physics update.

See
:ref:\`add_constant_torque()\<class_PhysicsDirectBodyState2D_method_add_constant_torque\>\`.
:::
:::::::::
::::::::::
