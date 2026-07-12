:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#staticbody2d .section}
[]{#class-staticbody2d}

# StaticBody2D

**Inherits:** :ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\` **\<**
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\` **\<**
:ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`AnimatableBody2D\<class_AnimatableBody2D\>\`

A 2D physics body that can\'t be moved by external forces. When moved
manually, it doesn\'t affect other bodies in its path.

::: {#description .classref-introduction-group .section}
## Description

A static 2D physics body. It can\'t be moved by external forces or
contacts, but can be moved manually by other means such as code,
:ref:\`AnimationMixer\<class_AnimationMixer\>\`s (with
:ref:\`AnimationMixer.callback_mode_process\<class_AnimationMixer_property_callback_mode_process\>\`
set to
:ref:\`AnimationMixer.ANIMATION_CALLBACK_MODE_PROCESS_PHYSICS\<class_AnimationMixer_constant_ANIMATION_CALLBACK_MODE_PROCESS_PHYSICS\>\`),
and :ref:\`RemoteTransform2D\<class_RemoteTransform2D\>\`.

When **StaticBody2D** is moved, it is teleported to its new position
without affecting other physics bodies in its path. If this is not
desired, use :ref:\`AnimatableBody2D\<class_AnimatableBody2D\>\`
instead.

**StaticBody2D** is useful for completely static objects like floors and
walls, as well as moving surfaces like conveyor belts and circular
revolving platforms (by using
:ref:\`constant_linear_velocity\<class_StaticBody2D_property_constant_linear_velocity\>\`
and
:ref:\`constant_angular_velocity\<class_StaticBody2D_property_constant_angular_velocity\>\`).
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

  --------------------------------------------------- --------------------------------------------------------------------------------------------- -------------------------------------
  :ref:\`float\<class_float\>\`                       :ref:\`constant_angular_velocity\<class_StaticBody2D_property_constant_angular_velocity\>\`   `0.0`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                   :ref:\`constant_linear_velocity\<class_StaticBody2D_property_constant_linear_velocity\>\`     `Vector2(0, 0)`{.docutils .literal}
  :ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\`   :ref:\`physics_material_override\<class_StaticBody2D_property_physics_material_override\>\`    
  --------------------------------------------------- --------------------------------------------------------------------------------------------- -------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **constant_angular_velocity** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_StaticBody2D_property_constant_angular_velocity\>\`

- \|void\| **set_constant_angular_velocity**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_constant_angular_velocity**()

The body\'s constant angular velocity. This does not rotate the body,
but affects touching bodies, as if it were rotating.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **constant_linear_velocity** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_StaticBody2D_property_constant_linear_velocity\>\`

- \|void\| **set_constant_linear_velocity**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_constant_linear_velocity**()

The body\'s constant linear velocity. This does not move the body, but
affects touching bodies, as if it were moving.

------------------------------------------------------------------------

:ref:\`PhysicsMaterial\<class_PhysicsMaterial\>\`
**physics_material_override**
:ref:\`🔗\<class_StaticBody2D_property_physics_material_override\>\`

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
