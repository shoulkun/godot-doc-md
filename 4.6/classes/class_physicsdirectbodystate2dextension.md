::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#physicsdirectbodystate2dextension .section}
[]{#class-physicsdirectbodystate2dextension}

# PhysicsDirectBodyState2DExtension

**Inherits:**
:ref:\`PhysicsDirectBodyState2D\<class_PhysicsDirectBodyState2D\>\`
**\<** :ref:\`Object\<class_Object\>\`

Provides virtual methods that can be overridden to create custom
:ref:\`PhysicsDirectBodyState2D\<class_PhysicsDirectBodyState2D\>\`
implementations.

::: {#description .classref-introduction-group .section}
## Description

This class extends
:ref:\`PhysicsDirectBodyState2D\<class_PhysicsDirectBodyState2D\>\` by
providing additional virtual methods that can be overridden. When these
methods are overridden, they will be called instead of the internal
methods of the physics server.

Intended for use with GDExtension to create custom implementations of
:ref:\`PhysicsDirectBodyState2D\<class_PhysicsDirectBodyState2D\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                :ref:\`_add_constant_central_force\<class_PhysicsDirectBodyState2DExtension_private_method__add_constant_central_force\>\`(force: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
  \|void\|                                                                :ref:\`_add_constant_force\<class_PhysicsDirectBodyState2DExtension_private_method__add_constant_force\>\`(force: :ref:\`Vector2\<class_Vector2\>\`, position: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
  \|void\|                                                                :ref:\`_add_constant_torque\<class_PhysicsDirectBodyState2DExtension_private_method__add_constant_torque\>\`(torque: :ref:\`float\<class_float\>\`) \|virtual\| \|required\|
  \|void\|                                                                :ref:\`_apply_central_force\<class_PhysicsDirectBodyState2DExtension_private_method__apply_central_force\>\`(force: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
  \|void\|                                                                :ref:\`_apply_central_impulse\<class_PhysicsDirectBodyState2DExtension_private_method__apply_central_impulse\>\`(impulse: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
  \|void\|                                                                :ref:\`_apply_force\<class_PhysicsDirectBodyState2DExtension_private_method__apply_force\>\`(force: :ref:\`Vector2\<class_Vector2\>\`, position: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
  \|void\|                                                                :ref:\`_apply_impulse\<class_PhysicsDirectBodyState2DExtension_private_method__apply_impulse\>\`(impulse: :ref:\`Vector2\<class_Vector2\>\`, position: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
  \|void\|                                                                :ref:\`_apply_torque\<class_PhysicsDirectBodyState2DExtension_private_method__apply_torque\>\`(torque: :ref:\`float\<class_float\>\`) \|virtual\| \|required\|
  \|void\|                                                                :ref:\`_apply_torque_impulse\<class_PhysicsDirectBodyState2DExtension_private_method__apply_torque_impulse\>\`(impulse: :ref:\`float\<class_float\>\`) \|virtual\| \|required\|
  :ref:\`float\<class_float\>\`                                           :ref:\`_get_angular_velocity\<class_PhysicsDirectBodyState2DExtension_private_method__get_angular_velocity\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`_get_center_of_mass\<class_PhysicsDirectBodyState2DExtension_private_method__get_center_of_mass\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`_get_center_of_mass_local\<class_PhysicsDirectBodyState2DExtension_private_method__get_center_of_mass_local\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`_get_collision_layer\<class_PhysicsDirectBodyState2DExtension_private_method__get_collision_layer\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`_get_collision_mask\<class_PhysicsDirectBodyState2DExtension_private_method__get_collision_mask\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`_get_constant_force\<class_PhysicsDirectBodyState2DExtension_private_method__get_constant_force\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`float\<class_float\>\`                                           :ref:\`_get_constant_torque\<class_PhysicsDirectBodyState2DExtension_private_method__get_constant_torque\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`RID\<class_RID\>\`                                               :ref:\`_get_contact_collider\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_collider\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`_get_contact_collider_id\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_collider_id\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Object\<class_Object\>\`                                         :ref:\`_get_contact_collider_object\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_collider_object\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`_get_contact_collider_position\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_collider_position\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`_get_contact_collider_shape\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_collider_shape\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`_get_contact_collider_velocity_at_position\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_collider_velocity_at_position\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`_get_contact_count\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_count\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`_get_contact_impulse\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_impulse\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`_get_contact_local_normal\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_local_normal\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`_get_contact_local_position\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_local_position\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                               :ref:\`_get_contact_local_shape\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_local_shape\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`_get_contact_local_velocity_at_position\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_local_velocity_at_position\>\`(contact_idx: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`float\<class_float\>\`                                           :ref:\`_get_inverse_inertia\<class_PhysicsDirectBodyState2DExtension_private_method__get_inverse_inertia\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`float\<class_float\>\`                                           :ref:\`_get_inverse_mass\<class_PhysicsDirectBodyState2DExtension_private_method__get_inverse_mass\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`_get_linear_velocity\<class_PhysicsDirectBodyState2DExtension_private_method__get_linear_velocity\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`PhysicsDirectSpaceState2D\<class_PhysicsDirectSpaceState2D\>\`   :ref:\`_get_space_state\<class_PhysicsDirectBodyState2DExtension_private_method__get_space_state\>\`() \|virtual\| \|required\|
  :ref:\`float\<class_float\>\`                                           :ref:\`_get_step\<class_PhysicsDirectBodyState2DExtension_private_method__get_step\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`float\<class_float\>\`                                           :ref:\`_get_total_angular_damp\<class_PhysicsDirectBodyState2DExtension_private_method__get_total_angular_damp\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`_get_total_gravity\<class_PhysicsDirectBodyState2DExtension_private_method__get_total_gravity\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`float\<class_float\>\`                                           :ref:\`_get_total_linear_damp\<class_PhysicsDirectBodyState2DExtension_private_method__get_total_linear_damp\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`Transform2D\<class_Transform2D\>\`                               :ref:\`_get_transform\<class_PhysicsDirectBodyState2DExtension_private_method__get_transform\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                       :ref:\`_get_velocity_at_local_position\<class_PhysicsDirectBodyState2DExtension_private_method__get_velocity_at_local_position\>\`(local_position: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\| \|const\|
  \|void\|                                                                :ref:\`_integrate_forces\<class_PhysicsDirectBodyState2DExtension_private_method__integrate_forces\>\`() \|virtual\| \|required\|
  :ref:\`bool\<class_bool\>\`                                             :ref:\`_is_sleeping\<class_PhysicsDirectBodyState2DExtension_private_method__is_sleeping\>\`() \|virtual\| \|required\| \|const\|
  \|void\|                                                                :ref:\`_set_angular_velocity\<class_PhysicsDirectBodyState2DExtension_private_method__set_angular_velocity\>\`(velocity: :ref:\`float\<class_float\>\`) \|virtual\| \|required\|
  \|void\|                                                                :ref:\`_set_collision_layer\<class_PhysicsDirectBodyState2DExtension_private_method__set_collision_layer\>\`(layer: :ref:\`int\<class_int\>\`) \|virtual\| \|required\|
  \|void\|                                                                :ref:\`_set_collision_mask\<class_PhysicsDirectBodyState2DExtension_private_method__set_collision_mask\>\`(mask: :ref:\`int\<class_int\>\`) \|virtual\| \|required\|
  \|void\|                                                                :ref:\`_set_constant_force\<class_PhysicsDirectBodyState2DExtension_private_method__set_constant_force\>\`(force: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
  \|void\|                                                                :ref:\`_set_constant_torque\<class_PhysicsDirectBodyState2DExtension_private_method__set_constant_torque\>\`(torque: :ref:\`float\<class_float\>\`) \|virtual\| \|required\|
  \|void\|                                                                :ref:\`_set_linear_velocity\<class_PhysicsDirectBodyState2DExtension_private_method__set_linear_velocity\>\`(velocity: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
  \|void\|                                                                :ref:\`_set_sleep_state\<class_PhysicsDirectBodyState2DExtension_private_method__set_sleep_state\>\`(enabled: :ref:\`bool\<class_bool\>\`) \|virtual\| \|required\|
  \|void\|                                                                :ref:\`_set_transform\<class_PhysicsDirectBodyState2DExtension_private_method__set_transform\>\`(transform: :ref:\`Transform2D\<class_Transform2D\>\`) \|virtual\| \|required\|
  ----------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::::::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_add_constant_central_force**(force:
:ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__add_constant_central_force\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.add_constant_central_force()\<class_PhysicsDirectBodyState2D_method_add_constant_central_force\>\`.

------------------------------------------------------------------------

\|void\| **_add_constant_force**(force:
:ref:\`Vector2\<class_Vector2\>\`, position:
:ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__add_constant_force\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.add_constant_force()\<class_PhysicsDirectBodyState2D_method_add_constant_force\>\`.

------------------------------------------------------------------------

\|void\| **_add_constant_torque**(torque:
:ref:\`float\<class_float\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__add_constant_torque\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.add_constant_torque()\<class_PhysicsDirectBodyState2D_method_add_constant_torque\>\`.

------------------------------------------------------------------------

\|void\| **_apply_central_force**(force:
:ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__apply_central_force\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.apply_central_force()\<class_PhysicsDirectBodyState2D_method_apply_central_force\>\`.

------------------------------------------------------------------------

\|void\| **_apply_central_impulse**(impulse:
:ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__apply_central_impulse\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.apply_central_impulse()\<class_PhysicsDirectBodyState2D_method_apply_central_impulse\>\`.

------------------------------------------------------------------------

\|void\| **_apply_force**(force: :ref:\`Vector2\<class_Vector2\>\`,
position: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__apply_force\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.apply_force()\<class_PhysicsDirectBodyState2D_method_apply_force\>\`.

------------------------------------------------------------------------

\|void\| **_apply_impulse**(impulse: :ref:\`Vector2\<class_Vector2\>\`,
position: :ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__apply_impulse\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.apply_impulse()\<class_PhysicsDirectBodyState2D_method_apply_impulse\>\`.

------------------------------------------------------------------------

\|void\| **_apply_torque**(torque: :ref:\`float\<class_float\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__apply_torque\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.apply_torque()\<class_PhysicsDirectBodyState2D_method_apply_torque\>\`.

------------------------------------------------------------------------

\|void\| **_apply_torque_impulse**(impulse:
:ref:\`float\<class_float\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__apply_torque_impulse\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.apply_torque_impulse()\<class_PhysicsDirectBodyState2D_method_apply_torque_impulse\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_get_angular_velocity**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_angular_velocity\>\`

Implement to override the behavior of
:ref:\`PhysicsDirectBodyState2D.angular_velocity\<class_PhysicsDirectBodyState2D_property_angular_velocity\>\`
and its respective getter.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **_get_center_of_mass**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_center_of_mass\>\`

Implement to override the behavior of
:ref:\`PhysicsDirectBodyState2D.center_of_mass\<class_PhysicsDirectBodyState2D_property_center_of_mass\>\`
and its respective getter.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **_get_center_of_mass_local**()
\|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_center_of_mass_local\>\`

Implement to override the behavior of
:ref:\`PhysicsDirectBodyState2D.center_of_mass_local\<class_PhysicsDirectBodyState2D_property_center_of_mass_local\>\`
and its respective getter.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_collision_layer**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_collision_layer\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_collision_mask**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_collision_mask\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **_get_constant_force**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_constant_force\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.get_constant_force()\<class_PhysicsDirectBodyState2D_method_get_constant_force\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_get_constant_torque**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_constant_torque\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.get_constant_torque()\<class_PhysicsDirectBodyState2D_method_get_constant_torque\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **_get_contact_collider**(contact_idx:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_collider\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.get_contact_collider()\<class_PhysicsDirectBodyState2D_method_get_contact_collider\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_contact_collider_id**(contact_idx:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_collider_id\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.get_contact_collider_id()\<class_PhysicsDirectBodyState2D_method_get_contact_collider_id\>\`.

------------------------------------------------------------------------

:ref:\`Object\<class_Object\>\`
**_get_contact_collider_object**(contact_idx:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_collider_object\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.get_contact_collider_object()\<class_PhysicsDirectBodyState2D_method_get_contact_collider_object\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**_get_contact_collider_position**(contact_idx:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_collider_position\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.get_contact_collider_position()\<class_PhysicsDirectBodyState2D_method_get_contact_collider_position\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_contact_collider_shape**(contact_idx:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_collider_shape\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.get_contact_collider_shape()\<class_PhysicsDirectBodyState2D_method_get_contact_collider_shape\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**_get_contact_collider_velocity_at_position**(contact_idx:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_collider_velocity_at_position\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.get_contact_collider_velocity_at_position()\<class_PhysicsDirectBodyState2D_method_get_contact_collider_velocity_at_position\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_contact_count**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_count\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.get_contact_count()\<class_PhysicsDirectBodyState2D_method_get_contact_count\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **_get_contact_impulse**(contact_idx:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_impulse\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.get_contact_impulse()\<class_PhysicsDirectBodyState2D_method_get_contact_impulse\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**_get_contact_local_normal**(contact_idx: :ref:\`int\<class_int\>\`)
\|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_local_normal\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.get_contact_local_normal()\<class_PhysicsDirectBodyState2D_method_get_contact_local_normal\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**_get_contact_local_position**(contact_idx: :ref:\`int\<class_int\>\`)
\|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_local_position\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.get_contact_local_position()\<class_PhysicsDirectBodyState2D_method_get_contact_local_position\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_contact_local_shape**(contact_idx:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_local_shape\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.get_contact_local_shape()\<class_PhysicsDirectBodyState2D_method_get_contact_local_shape\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**_get_contact_local_velocity_at_position**(contact_idx:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_contact_local_velocity_at_position\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.get_contact_local_velocity_at_position()\<class_PhysicsDirectBodyState2D_method_get_contact_local_velocity_at_position\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_get_inverse_inertia**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_inverse_inertia\>\`

Implement to override the behavior of
:ref:\`PhysicsDirectBodyState2D.inverse_inertia\<class_PhysicsDirectBodyState2D_property_inverse_inertia\>\`
and its respective getter.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_get_inverse_mass**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_inverse_mass\>\`

Implement to override the behavior of
:ref:\`PhysicsDirectBodyState2D.inverse_mass\<class_PhysicsDirectBodyState2D_property_inverse_mass\>\`
and its respective getter.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **_get_linear_velocity**()
\|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_linear_velocity\>\`

Implement to override the behavior of
:ref:\`PhysicsDirectBodyState2D.linear_velocity\<class_PhysicsDirectBodyState2D_property_linear_velocity\>\`
and its respective getter.

------------------------------------------------------------------------

:ref:\`PhysicsDirectSpaceState2D\<class_PhysicsDirectSpaceState2D\>\`
**_get_space_state**() \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_space_state\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.get_space_state()\<class_PhysicsDirectBodyState2D_method_get_space_state\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_get_step**() \|virtual\| \|required\|
\|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_step\>\`

Implement to override the behavior of
:ref:\`PhysicsDirectBodyState2D.step\<class_PhysicsDirectBodyState2D_property_step\>\`
and its respective getter.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_get_total_angular_damp**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_total_angular_damp\>\`

Implement to override the behavior of
:ref:\`PhysicsDirectBodyState2D.total_angular_damp\<class_PhysicsDirectBodyState2D_property_total_angular_damp\>\`
and its respective getter.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **_get_total_gravity**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_total_gravity\>\`

Implement to override the behavior of
:ref:\`PhysicsDirectBodyState2D.total_gravity\<class_PhysicsDirectBodyState2D_property_total_gravity\>\`
and its respective getter.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_get_total_linear_damp**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_total_linear_damp\>\`

Implement to override the behavior of
:ref:\`PhysicsDirectBodyState2D.total_linear_damp\<class_PhysicsDirectBodyState2D_property_total_linear_damp\>\`
and its respective getter.

------------------------------------------------------------------------

:ref:\`Transform2D\<class_Transform2D\>\` **_get_transform**()
\|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_transform\>\`

Implement to override the behavior of
:ref:\`PhysicsDirectBodyState2D.transform\<class_PhysicsDirectBodyState2D_property_transform\>\`
and its respective getter.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**_get_velocity_at_local_position**(local_position:
:ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__get_velocity_at_local_position\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.get_velocity_at_local_position()\<class_PhysicsDirectBodyState2D_method_get_velocity_at_local_position\>\`.

------------------------------------------------------------------------

\|void\| **_integrate_forces**() \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__integrate_forces\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.integrate_forces()\<class_PhysicsDirectBodyState2D_method_integrate_forces\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_is_sleeping**() \|virtual\| \|required\|
\|const\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__is_sleeping\>\`

Implement to override the behavior of
:ref:\`PhysicsDirectBodyState2D.sleeping\<class_PhysicsDirectBodyState2D_property_sleeping\>\`
and its respective getter.

------------------------------------------------------------------------

\|void\| **_set_angular_velocity**(velocity:
:ref:\`float\<class_float\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__set_angular_velocity\>\`

Implement to override the behavior of
:ref:\`PhysicsDirectBodyState2D.angular_velocity\<class_PhysicsDirectBodyState2D_property_angular_velocity\>\`
and its respective setter.

------------------------------------------------------------------------

\|void\| **_set_collision_layer**(layer: :ref:\`int\<class_int\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__set_collision_layer\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **_set_collision_mask**(mask: :ref:\`int\<class_int\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__set_collision_mask\>\`

::: {.contribute .docutils .container}
There is currently no description for this method. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

\|void\| **_set_constant_force**(force:
:ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__set_constant_force\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.set_constant_force()\<class_PhysicsDirectBodyState2D_method_set_constant_force\>\`.

------------------------------------------------------------------------

\|void\| **_set_constant_torque**(torque:
:ref:\`float\<class_float\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__set_constant_torque\>\`

Overridable version of
:ref:\`PhysicsDirectBodyState2D.set_constant_torque()\<class_PhysicsDirectBodyState2D_method_set_constant_torque\>\`.

------------------------------------------------------------------------

\|void\| **_set_linear_velocity**(velocity:
:ref:\`Vector2\<class_Vector2\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__set_linear_velocity\>\`

Implement to override the behavior of
:ref:\`PhysicsDirectBodyState2D.linear_velocity\<class_PhysicsDirectBodyState2D_property_linear_velocity\>\`
and its respective setter.

------------------------------------------------------------------------

\|void\| **_set_sleep_state**(enabled: :ref:\`bool\<class_bool\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__set_sleep_state\>\`

Implement to override the behavior of
:ref:\`PhysicsDirectBodyState2D.sleeping\<class_PhysicsDirectBodyState2D_property_sleeping\>\`
and its respective setter.

------------------------------------------------------------------------

\|void\| **_set_transform**(transform:
:ref:\`Transform2D\<class_Transform2D\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_PhysicsDirectBodyState2DExtension_private_method__set_transform\>\`

Implement to override the behavior of
:ref:\`PhysicsDirectBodyState2D.transform\<class_PhysicsDirectBodyState2D_property_transform\>\`
and its respective setter.
:::::::
::::::::::
:::::::::::
