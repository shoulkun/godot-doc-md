::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#gpuparticlescollisionbox3d .section}
[]{#class-gpuparticlescollisionbox3d}

# GPUParticlesCollisionBox3D

**Inherits:**
:ref:\`GPUParticlesCollision3D\<class_GPUParticlesCollision3D\>\` **\<**
:ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A box-shaped 3D particle collision shape affecting
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\` nodes.

::: {#description .classref-introduction-group .section}
## Description

A box-shaped 3D particle collision shape affecting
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

  ----------------------------------- ----------------------------------------------------------------- ----------------------------------------
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`size\<class_GPUParticlesCollisionBox3D_property_size\>\`   `Vector3(2, 2, 2)`{.docutils .literal}
  ----------------------------------- ----------------------------------------------------------------- ----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector3\<class_Vector3\>\` **size** =
`Vector3(2, 2, 2)`{.docutils .literal}
:ref:\`🔗\<class_GPUParticlesCollisionBox3D_property_size\>\`

- \|void\| **set_size**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_size**()

The collision box\'s size in 3D units.
:::
::::::
:::::::
