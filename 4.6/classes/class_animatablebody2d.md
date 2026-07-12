:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#animatablebody2d .section}
[]{#class-animatablebody2d}

# AnimatableBody2D

**Inherits:** :ref:\`StaticBody2D\<class_StaticBody2D\>\` **\<**
:ref:\`PhysicsBody2D\<class_PhysicsBody2D\>\` **\<**
:ref:\`CollisionObject2D\<class_CollisionObject2D\>\` **\<**
:ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A 2D physics body that can\'t be moved by external forces. When moved
manually, it affects other bodies in its path.

::: {#description .classref-introduction-group .section}
## Description

An animatable 2D physics body. It can\'t be moved by external forces or
contacts, but can be moved manually by other means such as code,
:ref:\`AnimationMixer\<class_AnimationMixer\>\`s (with
:ref:\`AnimationMixer.callback_mode_process\<class_AnimationMixer_property_callback_mode_process\>\`
set to
:ref:\`AnimationMixer.ANIMATION_CALLBACK_MODE_PROCESS_PHYSICS\<class_AnimationMixer_constant_ANIMATION_CALLBACK_MODE_PROCESS_PHYSICS\>\`),
and :ref:\`RemoteTransform2D\<class_RemoteTransform2D\>\`.

When **AnimatableBody2D** is moved, its linear and angular velocity are
estimated and used to affect other physics bodies in its path. This
makes it useful for moving platforms, doors, and other moving objects.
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

  ----------------------------- ----------------------------------------------------------------------------- ----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`sync_to_physics\<class_AnimatableBody2D_property_sync_to_physics\>\`   `true`{.docutils .literal}
  ----------------------------- ----------------------------------------------------------------------------- ----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **sync_to_physics** = `true`{.docutils
.literal} :ref:\`🔗\<class_AnimatableBody2D_property_sync_to_physics\>\`

- \|void\| **set_sync_to_physics**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_sync_to_physics_enabled**()

If `true`{.docutils .literal}, the body\'s movement will be synchronized
to the physics frame. This is useful when animating movement via
:ref:\`AnimationPlayer\<class_AnimationPlayer\>\`, for example on moving
platforms. Do **not** use together with
:ref:\`PhysicsBody2D.move_and_collide()\<class_PhysicsBody2D_method_move_and_collide\>\`.
:::
:::::::
::::::::
