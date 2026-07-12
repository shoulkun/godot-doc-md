::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#gpuparticlesattractorvectorfield3d .section}
[]{#class-gpuparticlesattractorvectorfield3d}

# GPUParticlesAttractorVectorField3D

**Inherits:**
:ref:\`GPUParticlesAttractor3D\<class_GPUParticlesAttractor3D\>\` **\<**
:ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A box-shaped attractor with varying directions and strengths defined in
it that influences particles from
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\` nodes.

::: {#description .classref-introduction-group .section}
## Description

A box-shaped attractor with varying directions and strengths defined in
it that influences particles from
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\` nodes.

Unlike
:ref:\`GPUParticlesAttractorBox3D\<class_GPUParticlesAttractorBox3D\>\`,
**GPUParticlesAttractorVectorField3D** uses a
:ref:\`texture\<class_GPUParticlesAttractorVectorField3D_property_texture\>\`
to affect attraction strength within the box. This can be used to create
complex attraction scenarios where particles travel in different
directions depending on their location. This can be useful for weather
effects such as sandstorms.

Particle attractors work in real-time and can be moved, rotated and
scaled during gameplay. Unlike collision shapes, non-uniform scaling of
attractors is also supported.

**Note:** Particle attractors only affect
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\`, not
:ref:\`CPUParticles3D\<class_CPUParticles3D\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------- ------------------------------------------------------------------------------- ----------------------------------------
  :ref:\`Vector3\<class_Vector3\>\`       :ref:\`size\<class_GPUParticlesAttractorVectorField3D_property_size\>\`         `Vector3(2, 2, 2)`{.docutils .literal}
  :ref:\`Texture3D\<class_Texture3D\>\`   :ref:\`texture\<class_GPUParticlesAttractorVectorField3D_property_texture\>\`    
  --------------------------------------- ------------------------------------------------------------------------------- ----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector3\<class_Vector3\>\` **size** =
`Vector3(2, 2, 2)`{.docutils .literal}
:ref:\`🔗\<class_GPUParticlesAttractorVectorField3D_property_size\>\`

- \|void\| **set_size**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_size**()

The size of the vector field box in 3D units.

------------------------------------------------------------------------

:ref:\`Texture3D\<class_Texture3D\>\` **texture**
:ref:\`🔗\<class_GPUParticlesAttractorVectorField3D_property_texture\>\`

- \|void\| **set_texture**(value: :ref:\`Texture3D\<class_Texture3D\>\`)
- :ref:\`Texture3D\<class_Texture3D\>\` **get_texture**()

The 3D texture to be used. Values are linearly interpolated between the
texture\'s pixels.

**Note:** To get better performance, the 3D texture\'s resolution should
reflect the
:ref:\`size\<class_GPUParticlesAttractorVectorField3D_property_size\>\`
of the attractor. Since particle attraction is usually low-frequency
data, the texture can be kept at a low resolution such as 64×64×64.
:::
::::::
:::::::
