:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#visualshadernodeparticleemit .section}
[]{#class-visualshadernodeparticleemit}

# VisualShaderNodeParticleEmit

**Inherits:** :ref:\`VisualShaderNode\<class_VisualShaderNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A visual shader node that forces to emit a particle from a sub-emitter.

::: {#description .classref-introduction-group .section}
## Description

This node internally calls `emit_subparticle`{.docutils .literal} shader
method. It will emit a particle from the configured sub-emitter and also
allows to customize how its emitted. Requires a sub-emitter assigned to
the particles node with this shader.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------- --------------------------------------------------------------------- --------------------------
  :ref:\`EmitFlags\<enum_VisualShaderNodeParticleEmit_EmitFlags\>\`   :ref:\`flags\<class_VisualShaderNodeParticleEmit_property_flags\>\`   `31`{.docutils .literal}
  ------------------------------------------------------------------- --------------------------------------------------------------------- --------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **EmitFlags**:
:ref:\`🔗\<enum_VisualShaderNodeParticleEmit_EmitFlags\>\`

:ref:\`EmitFlags\<enum_VisualShaderNodeParticleEmit_EmitFlags\>\`
**EMIT_FLAG_POSITION** = `1`{.docutils .literal}

If enabled, the particle starts with the position defined by this node.

:ref:\`EmitFlags\<enum_VisualShaderNodeParticleEmit_EmitFlags\>\`
**EMIT_FLAG_ROT_SCALE** = `2`{.docutils .literal}

If enabled, the particle starts with the rotation and scale defined by
this node.

:ref:\`EmitFlags\<enum_VisualShaderNodeParticleEmit_EmitFlags\>\`
**EMIT_FLAG_VELOCITY** = `4`{.docutils .literal}

If enabled,the particle starts with the velocity defined by this node.

:ref:\`EmitFlags\<enum_VisualShaderNodeParticleEmit_EmitFlags\>\`
**EMIT_FLAG_COLOR** = `8`{.docutils .literal}

If enabled, the particle starts with the color defined by this node.

:ref:\`EmitFlags\<enum_VisualShaderNodeParticleEmit_EmitFlags\>\`
**EMIT_FLAG_CUSTOM** = `16`{.docutils .literal}

If enabled, the particle starts with the `CUSTOM`{.docutils .literal}
data defined by this node.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`EmitFlags\<enum_VisualShaderNodeParticleEmit_EmitFlags\>\`
**flags** = `31`{.docutils .literal}
:ref:\`🔗\<class_VisualShaderNodeParticleEmit_property_flags\>\`

- \|void\| **set_flags**(value:
  :ref:\`EmitFlags\<enum_VisualShaderNodeParticleEmit_EmitFlags\>\`)
- :ref:\`EmitFlags\<enum_VisualShaderNodeParticleEmit_EmitFlags\>\`
  **get_flags**()

Flags used to override the properties defined in the sub-emitter\'s
process material.
:::
:::::::
::::::::
