::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#gpuparticlescollisionsphere3d .section}
[]{#class-gpuparticlescollisionsphere3d}

# GPUParticlesCollisionSphere3D

**Inherits:**
:ref:\`GPUParticlesCollision3D\<class_GPUParticlesCollision3D\>\` **\<**
:ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A sphere-shaped 3D particle collision shape affecting
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\` nodes.

::: {#description .classref-introduction-group .section}
## Description

A sphere-shaped 3D particle collision shape affecting
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\` nodes.

Particle collision shapes work in real-time and can be moved, rotated
and scaled during gameplay. Unlike attractors, non-uniform scaling of
collision shapes is *not* supported.

**Note:**
:ref:\`ParticleProcessMaterial.collision_mode\<class_ParticleProcessMaterial_property_collision_mode\>\`
must be
:ref:\`ParticleProcessMaterial.COLLISION_RIGID\<class_ParticleProcessMaterial_constant_COLLISION_RIGID\>\`
or
:ref:\`ParticleProcessMaterial.COLLISION_HIDE_ON_CONTACT\<class_ParticleProcessMaterial_constant_COLLISION_HIDE_ON_CONTACT\>\`
on the :ref:\`GPUParticles3D\<class_GPUParticles3D\>\`\'s process
material for collision to work.

**Note:** Particle collision only affects
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\`, not
:ref:\`CPUParticles3D\<class_CPUParticles3D\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------------ ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`radius\<class_GPUParticlesCollisionSphere3D_property_radius\>\`   `1.0`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------------ ---------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **radius** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_GPUParticlesCollisionSphere3D_property_radius\>\`

- \|void\| **set_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_radius**()

The collision sphere\'s radius in 3D units.
:::
::::::
:::::::
