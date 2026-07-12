:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodeparticleaccelerator .section}
[]{#class-visualshadernodeparticleaccelerator}

# VisualShaderNodeParticleAccelerator

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A visual shader node that accelerates particles.

::: {#description .classref-introduction-group .section}
## Description

Particle accelerator can be used in \"process\" step of particle shader.
It will accelerate the particles. Connect it to the Velocity output
port.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------- -------------------------------------------------------------------------- -------------------------
  :ref:\`Mode\<enum_VisualShaderNodeParticleAccelerator_Mode\>\`   :ref:\`mode\<class_VisualShaderNodeParticleAccelerator_property_mode\>\`   `0`{.docutils .literal}
  ---------------------------------------------------------------- -------------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Mode**:
:ref:\`🔗\<enum_VisualShaderNodeParticleAccelerator_Mode\>\`

:ref:\`Mode\<enum_VisualShaderNodeParticleAccelerator_Mode\>\`
**MODE_LINEAR** = `0`{.docutils .literal}

The particles will be accelerated based on their velocity.

:ref:\`Mode\<enum_VisualShaderNodeParticleAccelerator_Mode\>\`
**MODE_RADIAL** = `1`{.docutils .literal}

The particles will be accelerated towards or away from the center.

:ref:\`Mode\<enum_VisualShaderNodeParticleAccelerator_Mode\>\`
**MODE_TANGENTIAL** = `2`{.docutils .literal}

The particles will be accelerated tangentially to the radius vector from
center to their position.

:ref:\`Mode\<enum_VisualShaderNodeParticleAccelerator_Mode\>\`
**MODE_MAX** = `3`{.docutils .literal}

Represents the size of the
:ref:\`Mode\<enum_VisualShaderNodeParticleAccelerator_Mode\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Mode\<enum_VisualShaderNodeParticleAccelerator_Mode\>\` **mode**
= `0`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeParticleAccelerator_property_mode\>\`

- \|void\| **set_mode**(value:
  :ref:\`Mode\<enum_VisualShaderNodeParticleAccelerator_Mode\>\`)
- :ref:\`Mode\<enum_VisualShaderNodeParticleAccelerator_Mode\>\`
  **get_mode**()

Defines in what manner the particles will be accelerated.
:::
:::::::
::::::::
