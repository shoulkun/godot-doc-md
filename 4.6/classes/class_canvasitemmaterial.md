:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#canvasitemmaterial .section}
[]{#class-canvasitemmaterial}

# CanvasItemMaterial

**Inherits:** :ref:\`Material\<class_Material\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A material for :ref:\`CanvasItem\<class_CanvasItem\>\`s.

::: {#description .classref-introduction-group .section}
## Description

**CanvasItemMaterial**s provide a means of modifying the textures
associated with a CanvasItem. They specialize in describing blend and
lighting behaviors for textures. Use a
:ref:\`ShaderMaterial\<class_ShaderMaterial\>\` to more fully customize
a material\'s interactions with a
:ref:\`CanvasItem\<class_CanvasItem\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------- ----------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`BlendMode\<enum_CanvasItemMaterial_BlendMode\>\`   :ref:\`blend_mode\<class_CanvasItemMaterial_property_blend_mode\>\`                             `0`{.docutils .literal}
  :ref:\`LightMode\<enum_CanvasItemMaterial_LightMode\>\`   :ref:\`light_mode\<class_CanvasItemMaterial_property_light_mode\>\`                             `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                 :ref:\`particles_anim_h_frames\<class_CanvasItemMaterial_property_particles_anim_h_frames\>\`    
  :ref:\`bool\<class_bool\>\`                               :ref:\`particles_anim_loop\<class_CanvasItemMaterial_property_particles_anim_loop\>\`            
  :ref:\`int\<class_int\>\`                                 :ref:\`particles_anim_v_frames\<class_CanvasItemMaterial_property_particles_anim_v_frames\>\`    
  :ref:\`bool\<class_bool\>\`                               :ref:\`particles_animation\<class_CanvasItemMaterial_property_particles_animation\>\`           `false`{.docutils .literal}
  --------------------------------------------------------- ----------------------------------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **BlendMode**: :ref:\`🔗\<enum_CanvasItemMaterial_BlendMode\>\`

:ref:\`BlendMode\<enum_CanvasItemMaterial_BlendMode\>\`
**BLEND_MODE_MIX** = `0`{.docutils .literal}

Mix blending mode. Colors are assumed to be independent of the alpha
(opacity) value.

:ref:\`BlendMode\<enum_CanvasItemMaterial_BlendMode\>\`
**BLEND_MODE_ADD** = `1`{.docutils .literal}

Additive blending mode.

:ref:\`BlendMode\<enum_CanvasItemMaterial_BlendMode\>\`
**BLEND_MODE_SUB** = `2`{.docutils .literal}

Subtractive blending mode.

:ref:\`BlendMode\<enum_CanvasItemMaterial_BlendMode\>\`
**BLEND_MODE_MUL** = `3`{.docutils .literal}

Multiplicative blending mode.

:ref:\`BlendMode\<enum_CanvasItemMaterial_BlendMode\>\`
**BLEND_MODE_PREMULT_ALPHA** = `4`{.docutils .literal}

Mix blending mode. Colors are assumed to be premultiplied by the alpha
(opacity) value.

------------------------------------------------------------------------

enum **LightMode**: :ref:\`🔗\<enum_CanvasItemMaterial_LightMode\>\`

:ref:\`LightMode\<enum_CanvasItemMaterial_LightMode\>\`
**LIGHT_MODE_NORMAL** = `0`{.docutils .literal}

Render the material using both light and non-light sensitive material
properties.

:ref:\`LightMode\<enum_CanvasItemMaterial_LightMode\>\`
**LIGHT_MODE_UNSHADED** = `1`{.docutils .literal}

Render the material as if there were no light.

:ref:\`LightMode\<enum_CanvasItemMaterial_LightMode\>\`
**LIGHT_MODE_LIGHT_ONLY** = `2`{.docutils .literal}

Render the material as if there were only light.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`BlendMode\<enum_CanvasItemMaterial_BlendMode\>\` **blend_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_CanvasItemMaterial_property_blend_mode\>\`

- \|void\| **set_blend_mode**(value:
  :ref:\`BlendMode\<enum_CanvasItemMaterial_BlendMode\>\`)
- :ref:\`BlendMode\<enum_CanvasItemMaterial_BlendMode\>\`
  **get_blend_mode**()

The manner in which a material\'s rendering is applied to underlying
textures.

------------------------------------------------------------------------

:ref:\`LightMode\<enum_CanvasItemMaterial_LightMode\>\` **light_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_CanvasItemMaterial_property_light_mode\>\`

- \|void\| **set_light_mode**(value:
  :ref:\`LightMode\<enum_CanvasItemMaterial_LightMode\>\`)
- :ref:\`LightMode\<enum_CanvasItemMaterial_LightMode\>\`
  **get_light_mode**()

The manner in which material reacts to lighting.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **particles_anim_h_frames**
:ref:\`🔗\<class_CanvasItemMaterial_property_particles_anim_h_frames\>\`

- \|void\| **set_particles_anim_h_frames**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_particles_anim_h_frames**()

The number of columns in the spritesheet assigned as
:ref:\`Texture2D\<class_Texture2D\>\` for a
:ref:\`GPUParticles2D\<class_GPUParticles2D\>\` or
:ref:\`CPUParticles2D\<class_CPUParticles2D\>\`.

**Note:** This property is only used and visible in the editor if
:ref:\`particles_animation\<class_CanvasItemMaterial_property_particles_animation\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **particles_anim_loop**
:ref:\`🔗\<class_CanvasItemMaterial_property_particles_anim_loop\>\`

- \|void\| **set_particles_anim_loop**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_particles_anim_loop**()

If `true`{.docutils .literal}, the particles animation will loop.

**Note:** This property is only used and visible in the editor if
:ref:\`particles_animation\<class_CanvasItemMaterial_property_particles_animation\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **particles_anim_v_frames**
:ref:\`🔗\<class_CanvasItemMaterial_property_particles_anim_v_frames\>\`

- \|void\| **set_particles_anim_v_frames**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_particles_anim_v_frames**()

The number of rows in the spritesheet assigned as
:ref:\`Texture2D\<class_Texture2D\>\` for a
:ref:\`GPUParticles2D\<class_GPUParticles2D\>\` or
:ref:\`CPUParticles2D\<class_CPUParticles2D\>\`.

**Note:** This property is only used and visible in the editor if
:ref:\`particles_animation\<class_CanvasItemMaterial_property_particles_animation\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **particles_animation** = `false`{.docutils
.literal}
:ref:\`🔗\<class_CanvasItemMaterial_property_particles_animation\>\`

- \|void\| **set_particles_animation**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_particles_animation**()

If `true`{.docutils .literal}, enable spritesheet-based animation
features when assigned to
:ref:\`GPUParticles2D\<class_GPUParticles2D\>\` and
:ref:\`CPUParticles2D\<class_CPUParticles2D\>\` nodes. The
:ref:\`ParticleProcessMaterial.anim_speed_max\<class_ParticleProcessMaterial_property_anim_speed_max\>\`
or
:ref:\`CPUParticles2D.anim_speed_max\<class_CPUParticles2D_property_anim_speed_max\>\`
should also be set to a positive value for the animation to play.

This property (and other `particles_anim_*`{.docutils .literal}
properties that depend on it) has no effect on other types of nodes.
:::
:::::::
::::::::
