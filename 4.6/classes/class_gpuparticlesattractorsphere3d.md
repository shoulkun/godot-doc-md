::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#gpuparticlesattractorsphere3d .section}
[]{#class-gpuparticlesattractorsphere3d}

# GPUParticlesAttractorSphere3D

**Inherits:**
:ref:\`GPUParticlesAttractor3D\<class_GPUParticlesAttractor3D\>\` **\<**
:ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A spheroid-shaped attractor that influences particles from
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\` nodes.

::: {#description .classref-introduction-group .section}
## Description

A spheroid-shaped attractor that influences particles from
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

  ------------------------------- ------------------------------------------------------------------------ ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`radius\<class_GPUParticlesAttractorSphere3D_property_radius\>\`   `1.0`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------------ ---------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **radius** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_GPUParticlesAttractorSphere3D_property_radius\>\`

- \|void\| **set_radius**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_radius**()

The attractor sphere\'s radius in 3D units.

**Note:** Stretched ellipses can be obtained by using non-uniform
scaling on the **GPUParticlesAttractorSphere3D** node.
:::
::::::
:::::::
