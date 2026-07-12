::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#gpuparticlesattractorbox3d .section}
[]{#class-gpuparticlesattractorbox3d}

# GPUParticlesAttractorBox3D

**Inherits:**
:ref:\`GPUParticlesAttractor3D\<class_GPUParticlesAttractor3D\>\` **\<**
:ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A box-shaped attractor that influences particles from
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\` nodes.

::: {#description .classref-introduction-group .section}
## Description

A box-shaped attractor that influences particles from
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\` nodes. Can be used to
attract particles towards its origin, or to push them away from its
origin.

Particle attractors work in real-time and can be moved, rotated and
scaled during gameplay. Unlike collision shapes, non-uniform scaling of
attractors is also supported.

**Note:** Particle attractors only affect
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\`, not
:ref:\`CPUParticles3D\<class_CPUParticles3D\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ----------------------------------------------------------------- ----------------------------------------
  :ref:\`Vector3\<class_Vector3\>\`   :ref:\`size\<class_GPUParticlesAttractorBox3D_property_size\>\`   `Vector3(2, 2, 2)`{.docutils .literal}
  ----------------------------------- ----------------------------------------------------------------- ----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector3\<class_Vector3\>\` **size** =
`Vector3(2, 2, 2)`{.docutils .literal}
:ref:\`🔗\<class_GPUParticlesAttractorBox3D_property_size\>\`

- \|void\| **set_size**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_size**()

The attractor box\'s size in 3D units.
:::
::::::
:::::::
