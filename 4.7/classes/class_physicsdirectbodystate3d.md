github_url
:   hide

# PhysicsDirectBodyState3D {#class_PhysicsDirectBodyState3D}

**Inherits:** [Object](#class_Object)

**Inherited By:** [PhysicsDirectBodyState3DExtension](#class_PhysicsDirectBodyState3DExtension)

Provides direct access to a physics body in the [PhysicsServer3D](#class_PhysicsServer3D).

## Description

Provides direct access to a physics body in the [PhysicsServer3D](#class_PhysicsServer3D), allowing safe changes to physics properties. This object is passed via the direct state callback of [RigidBody3D](#class_RigidBody3D), and is intended for changing the direct state of that body. See [RigidBody3D.\_integrate_forces()](#class_RigidBody3D_private_method__integrate_forces).

## Tutorials

- [Physics introduction](tutorials/physics/physics_introduction.md)
- [Ray-casting](tutorials/physics/ray-casting.md)

## Properties

## Methods

------------------------------------------------------------------------

## Property Descriptions

::: {#class_PhysicsDirectBodyState3D_property_angular_velocity}
:::

[Vector3](#class_Vector3) **angular_velocity** [🔗](#class_PhysicsDirectBodyState3D_property_angular_velocity)

- void (No return value.) **set_angular_velocity**(value: [Vector3](#class_Vector3))
- [Vector3](#class_Vector3) **get_angular_velocity**()

The body\'s rotational velocity in *radians* per second.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_property_center_of_mass}
:::

[Vector3](#class_Vector3) **center_of_mass** [🔗](#class_PhysicsDirectBodyState3D_property_center_of_mass)

- [Vector3](#class_Vector3) **get_center_of_mass**()

The body\'s center of mass position relative to the body\'s center in the global coordinate system.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_property_center_of_mass_local}
:::

[Vector3](#class_Vector3) **center_of_mass_local** [🔗](#class_PhysicsDirectBodyState3D_property_center_of_mass_local)

- [Vector3](#class_Vector3) **get_center_of_mass_local**()

The body\'s center of mass position in the body\'s local coordinate system.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_property_collision_layer}
:::

[int](#class_int) **collision_layer** [🔗](#class_PhysicsDirectBodyState3D_property_collision_layer)

- void (No return value.) **set_collision_layer**(value: [int](#class_int))
- [int](#class_int) **get_collision_layer**()

The body\'s collision layer.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_property_collision_mask}
:::

[int](#class_int) **collision_mask** [🔗](#class_PhysicsDirectBodyState3D_property_collision_mask)

- void (No return value.) **set_collision_mask**(value: [int](#class_int))
- [int](#class_int) **get_collision_mask**()

The body\'s collision mask.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_property_inverse_inertia}
:::

[Vector3](#class_Vector3) **inverse_inertia** [🔗](#class_PhysicsDirectBodyState3D_property_inverse_inertia)

- [Vector3](#class_Vector3) **get_inverse_inertia**()

The inverse of the inertia of the body.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_property_inverse_inertia_tensor}
:::

[Basis](#class_Basis) **inverse_inertia_tensor** [🔗](#class_PhysicsDirectBodyState3D_property_inverse_inertia_tensor)

- [Basis](#class_Basis) **get_inverse_inertia_tensor**()

The inverse of the inertia tensor of the body.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_property_inverse_mass}
:::

[float](#class_float) **inverse_mass** [🔗](#class_PhysicsDirectBodyState3D_property_inverse_mass)

- [float](#class_float) **get_inverse_mass**()

The inverse of the mass of the body.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_property_linear_velocity}
:::

[Vector3](#class_Vector3) **linear_velocity** [🔗](#class_PhysicsDirectBodyState3D_property_linear_velocity)

- void (No return value.) **set_linear_velocity**(value: [Vector3](#class_Vector3))
- [Vector3](#class_Vector3) **get_linear_velocity**()

The body\'s linear velocity in units per second.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_property_principal_inertia_axes}
:::

[Basis](#class_Basis) **principal_inertia_axes** [🔗](#class_PhysicsDirectBodyState3D_property_principal_inertia_axes)

- [Basis](#class_Basis) **get_principal_inertia_axes**()

::: {.container .contribute}
There is currently no description for this property. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_property_sleeping}
:::

[bool](#class_bool) **sleeping** [🔗](#class_PhysicsDirectBodyState3D_property_sleeping)

- void (No return value.) **set_sleep_state**(value: [bool](#class_bool))
- [bool](#class_bool) **is_sleeping**()

If `true`, this body is currently sleeping (not active).

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_property_step}
:::

[float](#class_float) **step** [🔗](#class_PhysicsDirectBodyState3D_property_step)

- [float](#class_float) **get_step**()

The timestep (delta) used for the simulation.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_property_total_angular_damp}
:::

[float](#class_float) **total_angular_damp** [🔗](#class_PhysicsDirectBodyState3D_property_total_angular_damp)

- [float](#class_float) **get_total_angular_damp**()

The rate at which the body stops rotating, if there are not any other forces moving it.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_property_total_gravity}
:::

[Vector3](#class_Vector3) **total_gravity** [🔗](#class_PhysicsDirectBodyState3D_property_total_gravity)

- [Vector3](#class_Vector3) **get_total_gravity**()

The total gravity vector being currently applied to this body.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_property_total_linear_damp}
:::

[float](#class_float) **total_linear_damp** [🔗](#class_PhysicsDirectBodyState3D_property_total_linear_damp)

- [float](#class_float) **get_total_linear_damp**()

The rate at which the body stops moving, if there are not any other forces moving it.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_property_transform}
:::

[Transform3D](#class_Transform3D) **transform** [🔗](#class_PhysicsDirectBodyState3D_property_transform)

- void (No return value.) **set_transform**(value: [Transform3D](#class_Transform3D))
- [Transform3D](#class_Transform3D) **get_transform**()

The body\'s transformation matrix.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_PhysicsDirectBodyState3D_method_add_constant_central_force}
:::

void (No return value.) **add_constant_central_force**(force: [Vector3](#class_Vector3) = Vector3(0, 0, 0)) [🔗](#class_PhysicsDirectBodyState3D_method_add_constant_central_force)

Adds a constant directional force without affecting rotation that keeps being applied over time until cleared with `constant_force = Vector3(0, 0, 0)`.

This is equivalent to using [add_constant_force()](#class_PhysicsDirectBodyState3D_method_add_constant_force) at the body\'s center of mass.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_add_constant_force}
:::

void (No return value.) **add_constant_force**(force: [Vector3](#class_Vector3), position: [Vector3](#class_Vector3) = Vector3(0, 0, 0)) [🔗](#class_PhysicsDirectBodyState3D_method_add_constant_force)

Adds a constant positioned force to the body that keeps being applied over time until cleared with `constant_force = Vector3(0, 0, 0)`.

`position` is the offset from the body origin in global coordinates.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_add_constant_torque}
:::

void (No return value.) **add_constant_torque**(torque: [Vector3](#class_Vector3)) [🔗](#class_PhysicsDirectBodyState3D_method_add_constant_torque)

Adds a constant rotational force without affecting position that keeps being applied over time until cleared with `constant_torque = Vector3(0, 0, 0)`.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_apply_central_force}
:::

void (No return value.) **apply_central_force**(force: [Vector3](#class_Vector3) = Vector3(0, 0, 0)) [🔗](#class_PhysicsDirectBodyState3D_method_apply_central_force)

Applies a directional force without affecting rotation. A force is time dependent and meant to be applied every physics update.

This is equivalent to using [apply_force()](#class_PhysicsDirectBodyState3D_method_apply_force) at the body\'s center of mass.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_apply_central_impulse}
:::

void (No return value.) **apply_central_impulse**(impulse: [Vector3](#class_Vector3) = Vector3(0, 0, 0)) [🔗](#class_PhysicsDirectBodyState3D_method_apply_central_impulse)

Applies a directional impulse without affecting rotation.

An impulse is time-independent! Applying an impulse every frame would result in a framerate-dependent force. For this reason, it should only be used when simulating one-time impacts (use the \"\_force\" functions otherwise).

This is equivalent to using [apply_impulse()](#class_PhysicsDirectBodyState3D_method_apply_impulse) at the body\'s center of mass.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_apply_force}
:::

void (No return value.) **apply_force**(force: [Vector3](#class_Vector3), position: [Vector3](#class_Vector3) = Vector3(0, 0, 0)) [🔗](#class_PhysicsDirectBodyState3D_method_apply_force)

Applies a positioned force to the body. A force is time dependent and meant to be applied every physics update.

`position` is the offset from the body origin in global coordinates.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_apply_impulse}
:::

void (No return value.) **apply_impulse**(impulse: [Vector3](#class_Vector3), position: [Vector3](#class_Vector3) = Vector3(0, 0, 0)) [🔗](#class_PhysicsDirectBodyState3D_method_apply_impulse)

Applies a positioned impulse to the body.

An impulse is time-independent! Applying an impulse every frame would result in a framerate-dependent force. For this reason, it should only be used when simulating one-time impacts (use the \"\_force\" functions otherwise).

`position` is the offset from the body origin in global coordinates.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_apply_torque}
:::

void (No return value.) **apply_torque**(torque: [Vector3](#class_Vector3)) [🔗](#class_PhysicsDirectBodyState3D_method_apply_torque)

Applies a rotational force without affecting position. A force is time dependent and meant to be applied every physics update.

\*\*Note:\*\* [inverse_inertia](#class_PhysicsDirectBodyState3D_property_inverse_inertia) is required for this to work. To have [inverse_inertia](#class_PhysicsDirectBodyState3D_property_inverse_inertia), an active [CollisionShape3D](#class_CollisionShape3D) must be a child of the node, or you can manually set [inverse_inertia](#class_PhysicsDirectBodyState3D_property_inverse_inertia).

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_apply_torque_impulse}
:::

void (No return value.) **apply_torque_impulse**(impulse: [Vector3](#class_Vector3)) [🔗](#class_PhysicsDirectBodyState3D_method_apply_torque_impulse)

Applies a rotational impulse to the body without affecting the position.

An impulse is time-independent! Applying an impulse every frame would result in a framerate-dependent force. For this reason, it should only be used when simulating one-time impacts (use the \"\_force\" functions otherwise).

\*\*Note:\*\* [inverse_inertia](#class_PhysicsDirectBodyState3D_property_inverse_inertia) is required for this to work. To have [inverse_inertia](#class_PhysicsDirectBodyState3D_property_inverse_inertia), an active [CollisionShape3D](#class_CollisionShape3D) must be a child of the node, or you can manually set [inverse_inertia](#class_PhysicsDirectBodyState3D_property_inverse_inertia).

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_get_constant_force}
:::

[Vector3](#class_Vector3) **get_constant_force**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsDirectBodyState3D_method_get_constant_force)

Returns the body\'s total constant positional forces applied during each physics update.

See [add_constant_force()](#class_PhysicsDirectBodyState3D_method_add_constant_force) and [add_constant_central_force()](#class_PhysicsDirectBodyState3D_method_add_constant_central_force).

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_get_constant_torque}
:::

[Vector3](#class_Vector3) **get_constant_torque**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsDirectBodyState3D_method_get_constant_torque)

Returns the body\'s total constant rotational forces applied during each physics update.

See [add_constant_torque()](#class_PhysicsDirectBodyState3D_method_add_constant_torque).

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_get_contact_collider}
:::

[RID](#class_RID) **get_contact_collider**(contact_idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsDirectBodyState3D_method_get_contact_collider)

Returns the collider\'s [RID](#class_RID).

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_get_contact_collider_id}
:::

[int](#class_int) **get_contact_collider_id**(contact_idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsDirectBodyState3D_method_get_contact_collider_id)

Returns the collider\'s object id.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_get_contact_collider_object}
:::

[Object](#class_Object) **get_contact_collider_object**(contact_idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsDirectBodyState3D_method_get_contact_collider_object)

Returns the collider object.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_get_contact_collider_position}
:::

[Vector3](#class_Vector3) **get_contact_collider_position**(contact_idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsDirectBodyState3D_method_get_contact_collider_position)

Returns the position of the contact point on the collider in the global coordinate system.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_get_contact_collider_shape}
:::

[int](#class_int) **get_contact_collider_shape**(contact_idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsDirectBodyState3D_method_get_contact_collider_shape)

Returns the collider\'s shape index.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_get_contact_collider_velocity_at_position}
:::

[Vector3](#class_Vector3) **get_contact_collider_velocity_at_position**(contact_idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsDirectBodyState3D_method_get_contact_collider_velocity_at_position)

Returns the linear velocity vector at the collider\'s contact point.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_get_contact_count}
:::

[int](#class_int) **get_contact_count**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsDirectBodyState3D_method_get_contact_count)

Returns the number of contacts this body has with other bodies.

\*\*Note:\*\* By default, this returns 0 unless bodies are configured to monitor contacts. See [RigidBody3D.contact_monitor](#class_RigidBody3D_property_contact_monitor).

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_get_contact_impulse}
:::

[Vector3](#class_Vector3) **get_contact_impulse**(contact_idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsDirectBodyState3D_method_get_contact_impulse)

Impulse created by the contact.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_get_contact_local_normal}
:::

[Vector3](#class_Vector3) **get_contact_local_normal**(contact_idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsDirectBodyState3D_method_get_contact_local_normal)

Returns the local normal at the contact point.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_get_contact_local_position}
:::

[Vector3](#class_Vector3) **get_contact_local_position**(contact_idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsDirectBodyState3D_method_get_contact_local_position)

Returns the position of the contact point on the body in the global coordinate system.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_get_contact_local_shape}
:::

[int](#class_int) **get_contact_local_shape**(contact_idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsDirectBodyState3D_method_get_contact_local_shape)

Returns the local shape index of the collision.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_get_contact_local_velocity_at_position}
:::

[Vector3](#class_Vector3) **get_contact_local_velocity_at_position**(contact_idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsDirectBodyState3D_method_get_contact_local_velocity_at_position)

Returns the linear velocity vector at the body\'s contact point.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_get_space_state}
:::

[PhysicsDirectSpaceState3D](#class_PhysicsDirectSpaceState3D) **get_space_state**() [🔗](#class_PhysicsDirectBodyState3D_method_get_space_state)

Returns the current state of the space, useful for queries.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_get_velocity_at_local_position}
:::

[Vector3](#class_Vector3) **get_velocity_at_local_position**(local_position: [Vector3](#class_Vector3)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_PhysicsDirectBodyState3D_method_get_velocity_at_local_position)

Returns the body\'s velocity at the given relative position.

`local_position` is the offset from the body origin in global coordinates.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_integrate_forces}
:::

void (No return value.) **integrate_forces**() [🔗](#class_PhysicsDirectBodyState3D_method_integrate_forces)

Updates the body\'s linear and angular velocity by applying gravity and damping for the equivalent of one physics tick.

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_set_constant_force}
:::

void (No return value.) **set_constant_force**(force: [Vector3](#class_Vector3)) [🔗](#class_PhysicsDirectBodyState3D_method_set_constant_force)

Sets the body\'s total constant positional forces applied during each physics update.

See [add_constant_force()](#class_PhysicsDirectBodyState3D_method_add_constant_force) and [add_constant_central_force()](#class_PhysicsDirectBodyState3D_method_add_constant_central_force).

------------------------------------------------------------------------

::: {#class_PhysicsDirectBodyState3D_method_set_constant_torque}
:::

void (No return value.) **set_constant_torque**(torque: [Vector3](#class_Vector3)) [🔗](#class_PhysicsDirectBodyState3D_method_set_constant_torque)

Sets the body\'s total constant rotational forces applied during each physics update.

See [add_constant_torque()](#class_PhysicsDirectBodyState3D_method_add_constant_torque).
