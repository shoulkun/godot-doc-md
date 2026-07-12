::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#visualshadernodeparticlemeshemitter .section}
[]{#class-visualshadernodeparticlemeshemitter}

# VisualShaderNodeParticleMeshEmitter

**Inherits:**
:ref:\`VisualShaderNodeParticleEmitter\<class_VisualShaderNodeParticleEmitter\>\`
**\<** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A visual shader node that makes particles emitted in a shape defined by
a :ref:\`Mesh\<class_Mesh\>\`.

::: {#description .classref-introduction-group .section}
## Description

:ref:\`VisualShaderNodeParticleEmitter\<class_VisualShaderNodeParticleEmitter\>\`
that makes the particles emitted in a shape of the assigned
:ref:\`mesh\<class_VisualShaderNodeParticleMeshEmitter_property_mesh\>\`.
It will emit from the mesh\'s surfaces, either all or only the specified
one.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- -------------------------------------------------------------------------------------------------- ----------------------------
  :ref:\`Mesh\<class_Mesh\>\`   :ref:\`mesh\<class_VisualShaderNodeParticleMeshEmitter_property_mesh\>\`                            
  :ref:\`int\<class_int\>\`     :ref:\`surface_index\<class_VisualShaderNodeParticleMeshEmitter_property_surface_index\>\`         `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   :ref:\`use_all_surfaces\<class_VisualShaderNodeParticleMeshEmitter_property_use_all_surfaces\>\`   `true`{.docutils .literal}
  ----------------------------- -------------------------------------------------------------------------------------------------- ----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Mesh\<class_Mesh\>\` **mesh**
:ref:\`🔗\<class_VisualShaderNodeParticleMeshEmitter_property_mesh\>\`

- \|void\| **set_mesh**(value: :ref:\`Mesh\<class_Mesh\>\`)
- :ref:\`Mesh\<class_Mesh\>\` **get_mesh**()

The :ref:\`Mesh\<class_Mesh\>\` that defines emission shape.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **surface_index** = `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeParticleMeshEmitter_property_surface_index\>\`

- \|void\| **set_surface_index**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_surface_index**()

Index of the surface that emits particles.
:ref:\`use_all_surfaces\<class_VisualShaderNodeParticleMeshEmitter_property_use_all_surfaces\>\`
must be `false`{.docutils .literal} for this to take effect.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_all_surfaces** = `true`{.docutils
.literal}
:ref:\`🔗\<class_VisualShaderNodeParticleMeshEmitter_property_use_all_surfaces\>\`

- \|void\| **set_use_all_surfaces**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_use_all_surfaces**()

If `true`{.docutils .literal}, the particles will emit from all surfaces
of the mesh.
:::
::::::
:::::::
