::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#physicalbone3d .section}
[]{#class-physicalbone3d}

# PhysicalBone3D

**Inherits:** :ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` **\<**
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A physics body used to make bones in a
:ref:\`Skeleton3D\<class_Skeleton3D\>\` react to physics.

::: {#description .classref-introduction-group .section}
## Description

The **PhysicalBone3D** node is a physics body that can be used to make
bones in a :ref:\`Skeleton3D\<class_Skeleton3D\>\` react to physics.

**Note:** In order to detect physical bones with raycasts, the
:ref:\`SkeletonModifier3D.active\<class_SkeletonModifier3D_property_active\>\`
property of the parent
:ref:\`PhysicalBoneSimulator3D\<class_PhysicalBoneSimulator3D\>\` must
be `true`{.docutils .literal} and the
:ref:\`Skeleton3D\<class_Skeleton3D\>\`\'s bone must be assigned to
**PhysicalBone3D** correctly; it means that
:ref:\`get_bone_id()\<class_PhysicalBone3D_method_get_bone_id\>\` should
return a valid id (`>= 0`{.docutils .literal}).
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Ragdoll System \<../tutorials/physics/ragdoll_system\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------- ------------------------------------------------------------------------------- -----------------------------------------------------------------------
  :ref:\`float\<class_float\>\`                         :ref:\`angular_damp\<class_PhysicalBone3D_property_angular_damp\>\`             `0.0`{.docutils .literal}
  :ref:\`DampMode\<enum_PhysicalBone3D_DampMode\>\`     :ref:\`angular_damp_mode\<class_PhysicalBone3D_property_angular_damp_mode\>\`   `0`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                     :ref:\`angular_velocity\<class_PhysicalBone3D_property_angular_velocity\>\`     `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`Transform3D\<class_Transform3D\>\`             :ref:\`body_offset\<class_PhysicalBone3D_property_body_offset\>\`               `Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0)`{.docutils .literal}
  :ref:\`float\<class_float\>\`                         :ref:\`bounce\<class_PhysicalBone3D_property_bounce\>\`                         `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`can_sleep\<class_PhysicalBone3D_property_can_sleep\>\`                   `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`custom_integrator\<class_PhysicalBone3D_property_custom_integrator\>\`   `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                         :ref:\`friction\<class_PhysicalBone3D_property_friction\>\`                     `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                         :ref:\`gravity_scale\<class_PhysicalBone3D_property_gravity_scale\>\`           `1.0`{.docutils .literal}
  :ref:\`Transform3D\<class_Transform3D\>\`             :ref:\`joint_offset\<class_PhysicalBone3D_property_joint_offset\>\`             `Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0)`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                     :ref:\`joint_rotation\<class_PhysicalBone3D_property_joint_rotation\>\`         `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`JointType\<enum_PhysicalBone3D_JointType\>\`   :ref:\`joint_type\<class_PhysicalBone3D_property_joint_type\>\`                 `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                         :ref:\`linear_damp\<class_PhysicalBone3D_property_linear_damp\>\`               `0.0`{.docutils .literal}
  :ref:\`DampMode\<enum_PhysicalBone3D_DampMode\>\`     :ref:\`linear_damp_mode\<class_PhysicalBone3D_property_linear_damp_mode\>\`     `0`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                     :ref:\`linear_velocity\<class_PhysicalBone3D_property_linear_velocity\>\`       `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`float\<class_float\>\`                         :ref:\`mass\<class_PhysicalBone3D_property_mass\>\`                             `1.0`{.docutils .literal}
  ----------------------------------------------------- ------------------------------------------------------------------------------- -----------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                      :ref:\`_integrate_forces\<class_PhysicalBone3D_private_method__integrate_forces\>\`(state: :ref:\`PhysicsDirectBodyState3D\<class_PhysicsDirectBodyState3D\>\`) \|virtual\|
  \|void\|                      :ref:\`apply_central_impulse\<class_PhysicalBone3D_method_apply_central_impulse\>\`(impulse: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                      :ref:\`apply_impulse\<class_PhysicalBone3D_method_apply_impulse\>\`(impulse: :ref:\`Vector3\<class_Vector3\>\`, position: :ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0))
  :ref:\`int\<class_int\>\`     :ref:\`get_bone_id\<class_PhysicalBone3D_method_get_bone_id\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`   :ref:\`get_simulate_physics\<class_PhysicalBone3D_method_get_simulate_physics\>\`()
  :ref:\`bool\<class_bool\>\`   :ref:\`is_simulating_physics\<class_PhysicalBone3D_method_is_simulating_physics\>\`()
  ----------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **DampMode**: :ref:\`🔗\<enum_PhysicalBone3D_DampMode\>\`

:ref:\`DampMode\<enum_PhysicalBone3D_DampMode\>\` **DAMP_MODE_COMBINE**
= `0`{.docutils .literal}

In this mode, the body\'s damping value is added to any value set in
areas or the default value.

:ref:\`DampMode\<enum_PhysicalBone3D_DampMode\>\` **DAMP_MODE_REPLACE**
= `1`{.docutils .literal}

In this mode, the body\'s damping value replaces any value set in areas
or the default value.

------------------------------------------------------------------------

enum **JointType**: :ref:\`🔗\<enum_PhysicalBone3D_JointType\>\`

:ref:\`JointType\<enum_PhysicalBone3D_JointType\>\` **JOINT_TYPE_NONE**
= `0`{.docutils .literal}

No joint is applied to the PhysicsBone3D.

:ref:\`JointType\<enum_PhysicalBone3D_JointType\>\` **JOINT_TYPE_PIN** =
`1`{.docutils .literal}

A pin joint is applied to the PhysicsBone3D.

:ref:\`JointType\<enum_PhysicalBone3D_JointType\>\` **JOINT_TYPE_CONE**
= `2`{.docutils .literal}

A cone joint is applied to the PhysicsBone3D.

:ref:\`JointType\<enum_PhysicalBone3D_JointType\>\` **JOINT_TYPE_HINGE**
= `3`{.docutils .literal}

A hinge joint is applied to the PhysicsBone3D.

:ref:\`JointType\<enum_PhysicalBone3D_JointType\>\`
**JOINT_TYPE_SLIDER** = `4`{.docutils .literal}

A slider joint is applied to the PhysicsBone3D.

:ref:\`JointType\<enum_PhysicalBone3D_JointType\>\` **JOINT_TYPE_6DOF**
= `5`{.docutils .literal}

A 6 degrees of freedom joint is applied to the PhysicsBone3D.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **angular_damp** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_PhysicalBone3D_property_angular_damp\>\`

- \|void\| **set_angular_damp**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_angular_damp**()

Damps the body\'s rotation. By default, the body will use the
:ref:\`ProjectSettings.physics/3d/default_angular_damp\<class_ProjectSettings_property_physics/3d/default_angular_damp\>\`
project setting or any value override set by an
:ref:\`Area3D\<class_Area3D\>\` the body is in. Depending on
:ref:\`angular_damp_mode\<class_PhysicalBone3D_property_angular_damp_mode\>\`,
you can set
:ref:\`angular_damp\<class_PhysicalBone3D_property_angular_damp\>\` to
be added to or to replace the body\'s damping value.

See
:ref:\`ProjectSettings.physics/3d/default_angular_damp\<class_ProjectSettings_property_physics/3d/default_angular_damp\>\`
for more details about damping.

------------------------------------------------------------------------

:ref:\`DampMode\<enum_PhysicalBone3D_DampMode\>\` **angular_damp_mode**
= `0`{.docutils .literal}
:ref:\`🔗\<class_PhysicalBone3D_property_angular_damp_mode\>\`

- \|void\| **set_angular_damp_mode**(value:
  :ref:\`DampMode\<enum_PhysicalBone3D_DampMode\>\`)
- :ref:\`DampMode\<enum_PhysicalBone3D_DampMode\>\`
  **get_angular_damp_mode**()

Defines how
:ref:\`angular_damp\<class_PhysicalBone3D_property_angular_damp\>\` is
applied.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **angular_velocity** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_PhysicalBone3D_property_angular_velocity\>\`

- \|void\| **set_angular_velocity**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_angular_velocity**()

The PhysicalBone3D\'s rotational velocity in *radians* per second.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\` **body_offset** =
`Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_PhysicalBone3D_property_body_offset\>\`

- \|void\| **set_body_offset**(value:
  :ref:\`Transform3D\<class_Transform3D\>\`)
- :ref:\`Transform3D\<class_Transform3D\>\` **get_body_offset**()

Sets the body\'s transform.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **bounce** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_PhysicalBone3D_property_bounce\>\`

- \|void\| **set_bounce**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_bounce**()

The body\'s bounciness. Values range from `0`{.docutils .literal} (no
bounce) to `1`{.docutils .literal} (full bounciness).

**Note:** Even with
:ref:\`bounce\<class_PhysicalBone3D_property_bounce\>\` set to
`1.0`{.docutils .literal}, some energy will be lost over time due to
linear and angular damping. To have a **PhysicalBone3D** that preserves
all its energy over time, set
:ref:\`bounce\<class_PhysicalBone3D_property_bounce\>\` to
`1.0`{.docutils .literal},
:ref:\`linear_damp_mode\<class_PhysicalBone3D_property_linear_damp_mode\>\`
to
:ref:\`DAMP_MODE_REPLACE\<class_PhysicalBone3D_constant_DAMP_MODE_REPLACE\>\`,
:ref:\`linear_damp\<class_PhysicalBone3D_property_linear_damp\>\` to
`0.0`{.docutils .literal},
:ref:\`angular_damp_mode\<class_PhysicalBone3D_property_angular_damp_mode\>\`
to
:ref:\`DAMP_MODE_REPLACE\<class_PhysicalBone3D_constant_DAMP_MODE_REPLACE\>\`,
and :ref:\`angular_damp\<class_PhysicalBone3D_property_angular_damp\>\`
to `0.0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **can_sleep** = `true`{.docutils .literal}
:ref:\`🔗\<class_PhysicalBone3D_property_can_sleep\>\`

- \|void\| **set_can_sleep**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_able_to_sleep**()

If `true`{.docutils .literal}, the body is deactivated when there is no
movement, so it will not take part in the simulation until it is
awakened by an external force.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **custom_integrator** = `false`{.docutils
.literal} :ref:\`🔗\<class_PhysicalBone3D_property_custom_integrator\>\`

- \|void\| **set_use_custom_integrator**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_using_custom_integrator**()

If `true`{.docutils .literal}, the standard force integration (like
gravity or damping) will be disabled for this body. Other than collision
response, the body will only move as determined by the
:ref:\`_integrate_forces()\<class_PhysicalBone3D_private_method__integrate_forces\>\`
method, if that virtual method is overridden.

Setting this property will call the method
:ref:\`PhysicsServer3D.body_set_omit_force_integration()\<class_PhysicsServer3D_method_body_set_omit_force_integration\>\`
internally.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **friction** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_PhysicalBone3D_property_friction\>\`

- \|void\| **set_friction**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_friction**()

The body\'s friction, from `0`{.docutils .literal} (frictionless) to
`1`{.docutils .literal} (max friction).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **gravity_scale** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_PhysicalBone3D_property_gravity_scale\>\`

- \|void\| **set_gravity_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_gravity_scale**()

This is multiplied by
:ref:\`ProjectSettings.physics/3d/default_gravity\<class_ProjectSettings_property_physics/3d/default_gravity\>\`
to produce this body\'s gravity. For example, a value of `1.0`{.docutils
.literal} will apply normal gravity, `2.0`{.docutils .literal} will
apply double the gravity, and `0.5`{.docutils .literal} will apply half
the gravity to this body.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\` **joint_offset** =
`Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_PhysicalBone3D_property_joint_offset\>\`

- \|void\| **set_joint_offset**(value:
  :ref:\`Transform3D\<class_Transform3D\>\`)
- :ref:\`Transform3D\<class_Transform3D\>\` **get_joint_offset**()

Sets the joint\'s transform.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **joint_rotation** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_PhysicalBone3D_property_joint_rotation\>\`

- \|void\| **set_joint_rotation**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_joint_rotation**()

Sets the joint\'s rotation in radians.

------------------------------------------------------------------------

:ref:\`JointType\<enum_PhysicalBone3D_JointType\>\` **joint_type** =
`0`{.docutils .literal}
:ref:\`🔗\<class_PhysicalBone3D_property_joint_type\>\`

- \|void\| **set_joint_type**(value:
  :ref:\`JointType\<enum_PhysicalBone3D_JointType\>\`)
- :ref:\`JointType\<enum_PhysicalBone3D_JointType\>\`
  **get_joint_type**()

Sets the joint type.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_damp** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_PhysicalBone3D_property_linear_damp\>\`

- \|void\| **set_linear_damp**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_linear_damp**()

Damps the body\'s movement. By default, the body will use
:ref:\`ProjectSettings.physics/3d/default_linear_damp\<class_ProjectSettings_property_physics/3d/default_linear_damp\>\`
or any value override set by an :ref:\`Area3D\<class_Area3D\>\` the body
is in. Depending on
:ref:\`linear_damp_mode\<class_PhysicalBone3D_property_linear_damp_mode\>\`,
:ref:\`linear_damp\<class_PhysicalBone3D_property_linear_damp\>\` may be
added to or replace the body\'s damping value.

See
:ref:\`ProjectSettings.physics/3d/default_linear_damp\<class_ProjectSettings_property_physics/3d/default_linear_damp\>\`
for more details about damping.

------------------------------------------------------------------------

:ref:\`DampMode\<enum_PhysicalBone3D_DampMode\>\` **linear_damp_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_PhysicalBone3D_property_linear_damp_mode\>\`

- \|void\| **set_linear_damp_mode**(value:
  :ref:\`DampMode\<enum_PhysicalBone3D_DampMode\>\`)
- :ref:\`DampMode\<enum_PhysicalBone3D_DampMode\>\`
  **get_linear_damp_mode**()

Defines how
:ref:\`linear_damp\<class_PhysicalBone3D_property_linear_damp\>\` is
applied.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **linear_velocity** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_PhysicalBone3D_property_linear_velocity\>\`

- \|void\| **set_linear_velocity**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_linear_velocity**()

The body\'s linear velocity in units per second. Can be used
sporadically, but **don\'t set this every frame**, because physics may
run in another thread and runs at a different granularity. Use
:ref:\`_integrate_forces()\<class_PhysicalBone3D_private_method__integrate_forces\>\`
as your process loop for precise control of the body state.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **mass** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_PhysicalBone3D_property_mass\>\`

- \|void\| **set_mass**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_mass**()

The body\'s mass.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_integrate_forces**(state:
:ref:\`PhysicsDirectBodyState3D\<class_PhysicsDirectBodyState3D\>\`)
\|virtual\|
:ref:\`🔗\<class_PhysicalBone3D_private_method__integrate_forces\>\`

Called during physics processing, allowing you to read and safely modify
the simulation state for the object. By default, it is called before the
standard force integration, but the
:ref:\`custom_integrator\<class_PhysicalBone3D_property_custom_integrator\>\`
property allows you to disable the standard force integration and do
fully custom force integration for a body.

------------------------------------------------------------------------

\|void\| **apply_central_impulse**(impulse:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_PhysicalBone3D_method_apply_central_impulse\>\`

Applies a directional impulse without affecting rotation.

An impulse is time-independent! Applying an impulse every frame would
result in a framerate-dependent force. For this reason, it should only
be used when simulating one-time impacts (use the \"_integrate_forces\"
functions otherwise).

This is equivalent to using
:ref:\`apply_impulse()\<class_PhysicalBone3D_method_apply_impulse\>\` at
the body\'s center of mass.

------------------------------------------------------------------------

\|void\| **apply_impulse**(impulse: :ref:\`Vector3\<class_Vector3\>\`,
position: :ref:\`Vector3\<class_Vector3\>\` = Vector3(0, 0, 0))
:ref:\`🔗\<class_PhysicalBone3D_method_apply_impulse\>\`

Applies a positioned impulse to the PhysicsBone3D.

An impulse is time-independent! Applying an impulse every frame would
result in a framerate-dependent force. For this reason, it should only
be used when simulating one-time impacts (use the \"_integrate_forces\"
functions otherwise).

`position`{.docutils .literal} is the offset from the PhysicsBone3D
origin in global coordinates.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_bone_id**() \|const\|
:ref:\`🔗\<class_PhysicalBone3D_method_get_bone_id\>\`

Returns the unique identifier of the PhysicsBone3D.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_simulate_physics**()
:ref:\`🔗\<class_PhysicalBone3D_method_get_simulate_physics\>\`

Returns `true`{.docutils .literal} if the PhysicsBone3D is allowed to
simulate physics.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_simulating_physics**()
:ref:\`🔗\<class_PhysicalBone3D_method_is_simulating_physics\>\`

Returns `true`{.docutils .literal} if the PhysicsBone3D is currently
simulating physics.
:::
::::::::::
:::::::::::
