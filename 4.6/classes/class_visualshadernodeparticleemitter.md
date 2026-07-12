::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#visualshadernodeparticleemitter .section}
[]{#class-visualshadernodeparticleemitter}

# VisualShaderNodeParticleEmitter

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`VisualShaderNodeParticleBoxEmitter\<class_VisualShaderNodeParticleBoxEmitter\>\`,
:ref:\`VisualShaderNodeParticleMeshEmitter\<class_VisualShaderNodeParticleMeshEmitter\>\`,
:ref:\`VisualShaderNodeParticleRingEmitter\<class_VisualShaderNodeParticleRingEmitter\>\`,
:ref:\`VisualShaderNodeParticleSphereEmitter\<class_VisualShaderNodeParticleSphereEmitter\>\`

A base class for particle emitters.

::: {#description .classref-introduction-group .section}
## Description

Particle emitter nodes can be used in \"start\" step of particle shaders
and they define the starting position of the particles. Connect them to
the Position output port.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ---------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`mode_2d\<class_VisualShaderNodeParticleEmitter_property_mode_2d\>\`   `false`{.docutils .literal}
  ----------------------------- ---------------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **mode_2d** = `false`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeParticleEmitter_property_mode_2d\>\`

- \|void\| **set_mode_2d**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_mode_2d**()

If `true`{.docutils .literal}, the result of this emitter is projected
to 2D space. By default it is `false`{.docutils .literal} and meant for
use in 3D space.
:::
::::::
:::::::
