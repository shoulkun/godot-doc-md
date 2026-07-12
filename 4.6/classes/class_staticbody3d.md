:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#staticbody3d .section}
[]{#class-staticbody3d}

# StaticBody3D

**Inherits:** :ref:\`PhysicsBody3D\<class_PhysicsBody3D\>\` **\<**
:ref:\`CollisionObject3D\<class_CollisionObject3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`AnimatableBody3D\<class_AnimatableBody3D\>\`

A 3D physics body that can\'t be moved by external forces. When moved
manually, it doesn\'t affect other bodies in its path.

::: {#description .classref-introduction-group .section}
## Description

A static 3D physics body. It can\'t be moved by external forces or
contacts, but can be moved manually by other means such as code,
:ref:\`AnimationMixer\<class_AnimationMixer\>\`s (with
:ref:\`AnimationMixer.callback_mode_process\<class_AnimationMixer_property_callback_mode_process\>\`
set to
:ref:\`AnimationMixer.ANIMATION_CALLBACK_MODE_PROCESS_PHYSICS\<class_AnimationMixer_constant_ANIMATION_CALLBACK_MODE_PROCESS_PHYSICS\>\`),
and :ref:\`RemoteTransform3D\<class_RemoteTransform3D\>\`.

When **StaticBody3D** is moved, it is teleported to its new position
without affecting other physics bodies in its path. If this is not
desired, use :ref:\`AnimatableBody3D\<class_AnimatableBody3D\>\`
instead.

**StaticBody3D** is useful for completely static objects like floors and
walls, as well as moving surfaces like conveyor belts and circular
revolving platforms (by using
:ref:\`constant_linear_velocity\<class_StaticBody3D_property_constant_linear_velocity\>\`
and
:ref:\`constant_angular_velocity\<class_StaticBody3D_property_constant_angular_velocity\>\`).
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Physics introduction
  \<../tutorials/physics/physics_introduction\>\`
- :doc:\`Troubleshooting physics issues
  \<../tutorials/physics/troubleshooting_physics_issues\>\`
- [3D Physics Tests
  Demo](https://godotengine.org/asset-library/asset/2747){.reference
  .external}
- [Third Person Shooter (TPS)
  Demo](https://godotengine.org/asset-library/asset/2710){.reference
  .external}
- [3D Voxel
  Demo](https://godotengine.org/asset-library/asset/2755){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------- --------------------------------------------------------------------------------------------- ----------------------------------------
  :ref:\`Vector3\<class_Vector3\>\`                   :ref:\`constant_angular_velocity\<class_StaticBody3D_property_constant_angular_velocity\>\`   `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                   :ref:\`constant_linear_velocity\<class_StaticBody3D_property_constant_linear_velocity\>\`     `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\`   :ref:\`physics_material_override\<class_StaticBody3D_property_physics_material_override\>\`    
  --------------------------------------------------- --------------------------------------------------------------------------------------------- ----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector3\<class_Vector3\>\` **constant_angular_velocity** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_StaticBody3D_property_constant_angular_velocity\>\`

- \|void\| **set_constant_angular_velocity**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_constant_angular_velocity**()

The body\'s constant angular velocity. This does not rotate the body,
but affects touching bodies, as if it were rotating.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **constant_linear_velocity** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_StaticBody3D_property_constant_linear_velocity\>\`

- \|void\| **set_constant_linear_velocity**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_constant_linear_velocity**()

The body\'s constant linear velocity. This does not move the body, but
affects touching bodies, as if it were moving.

------------------------------------------------------------------------

:ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\`
**physics_material_override**
:ref:\`🔗\<class_StaticBody3D_property_physics_material_override\>\`

- \|void\| **set_physics_material_override**(value:
  :ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\`)
- :ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\`
  **get_physics_material_override**()

The physics material override for the body.

If a material is assigned to this property, it will be used instead of
any other physics material, such as an inherited one.
:::
:::::::
::::::::
