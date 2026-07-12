:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#gpuparticlescollisionheightfield3d .section}
[]{#class-gpuparticlescollisionheightfield3d}

# GPUParticlesCollisionHeightField3D

**Inherits:**
:ref:\`GPUParticlesCollision3D\<class_GPUParticlesCollision3D\>\` **\<**
:ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A real-time heightmap-shaped 3D particle collision shape affecting
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\` nodes.

::: {#description .classref-introduction-group .section}
## Description

A real-time heightmap-shaped 3D particle collision shape affecting
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\` nodes.

Heightmap shapes allow for efficiently representing collisions for
convex and concave objects with a single \"floor\" (such as terrain).
This is less flexible than
:ref:\`GPUParticlesCollisionSDF3D\<class_GPUParticlesCollisionSDF3D\>\`,
but it doesn\'t require a baking step.

**GPUParticlesCollisionHeightField3D** can also be regenerated in
real-time when it is moved, when the camera moves, or even continuously.
This makes **GPUParticlesCollisionHeightField3D** a good choice for
weather effects such as rain and snow and games with highly dynamic
geometry. However, this class is limited since heightmaps cannot
represent overhangs (e.g. indoors or caves).

**Note:**
:ref:\`ParticleProcessMaterial.collision_mode\<class_ParticleProcessMaterial_property_collision_mode\>\`
must be `true`{.docutils .literal} on the
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\`\'s process material for
collision to work.

**Note:** Particle collision only affects
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\`, not
:ref:\`CPUParticles3D\<class_CPUParticles3D\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------- ----------------------------------------
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`follow_camera_enabled\<class_GPUParticlesCollisionHeightField3D_property_follow_camera_enabled\>\`   `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                   :ref:\`heightfield_mask\<class_GPUParticlesCollisionHeightField3D_property_heightfield_mask\>\`             `1048575`{.docutils .literal}
  :ref:\`Resolution\<enum_GPUParticlesCollisionHeightField3D_Resolution\>\`   :ref:\`resolution\<class_GPUParticlesCollisionHeightField3D_property_resolution\>\`                         `2`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                                           :ref:\`size\<class_GPUParticlesCollisionHeightField3D_property_size\>\`                                     `Vector3(2, 2, 2)`{.docutils .literal}
  :ref:\`UpdateMode\<enum_GPUParticlesCollisionHeightField3D_UpdateMode\>\`   :ref:\`update_mode\<class_GPUParticlesCollisionHeightField3D_property_update_mode\>\`                       `0`{.docutils .literal}
  --------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------- ----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`get_heightfield_mask_value\<class_GPUParticlesCollisionHeightField3D_method_get_heightfield_mask_value\>\`(layer_number: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                      :ref:\`set_heightfield_mask_value\<class_GPUParticlesCollisionHeightField3D_method_set_heightfield_mask_value\>\`(layer_number: :ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
  ----------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Resolution**:
:ref:\`🔗\<enum_GPUParticlesCollisionHeightField3D_Resolution\>\`

:ref:\`Resolution\<enum_GPUParticlesCollisionHeightField3D_Resolution\>\`
**RESOLUTION_256** = `0`{.docutils .literal}

Generate a 256×256 heightmap. Intended for small-scale scenes, or larger
scenes with no distant particles.

:ref:\`Resolution\<enum_GPUParticlesCollisionHeightField3D_Resolution\>\`
**RESOLUTION_512** = `1`{.docutils .literal}

Generate a 512×512 heightmap. Intended for medium-scale scenes, or
larger scenes with no distant particles.

:ref:\`Resolution\<enum_GPUParticlesCollisionHeightField3D_Resolution\>\`
**RESOLUTION_1024** = `2`{.docutils .literal}

Generate a 1024×1024 heightmap. Intended for large scenes with distant
particles.

:ref:\`Resolution\<enum_GPUParticlesCollisionHeightField3D_Resolution\>\`
**RESOLUTION_2048** = `3`{.docutils .literal}

Generate a 2048×2048 heightmap. Intended for very large scenes with
distant particles.

:ref:\`Resolution\<enum_GPUParticlesCollisionHeightField3D_Resolution\>\`
**RESOLUTION_4096** = `4`{.docutils .literal}

Generate a 4096×4096 heightmap. Intended for huge scenes with distant
particles.

:ref:\`Resolution\<enum_GPUParticlesCollisionHeightField3D_Resolution\>\`
**RESOLUTION_8192** = `5`{.docutils .literal}

Generate a 8192×8192 heightmap. Intended for gigantic scenes with
distant particles.

:ref:\`Resolution\<enum_GPUParticlesCollisionHeightField3D_Resolution\>\`
**RESOLUTION_MAX** = `6`{.docutils .literal}

Represents the size of the
:ref:\`Resolution\<enum_GPUParticlesCollisionHeightField3D_Resolution\>\`
enum.

------------------------------------------------------------------------

enum **UpdateMode**:
:ref:\`🔗\<enum_GPUParticlesCollisionHeightField3D_UpdateMode\>\`

:ref:\`UpdateMode\<enum_GPUParticlesCollisionHeightField3D_UpdateMode\>\`
**UPDATE_MODE_WHEN_MOVED** = `0`{.docutils .literal}

Only update the heightmap when the
**GPUParticlesCollisionHeightField3D** node is moved, or when the camera
moves if
:ref:\`follow_camera_enabled\<class_GPUParticlesCollisionHeightField3D_property_follow_camera_enabled\>\`
is `true`{.docutils .literal}. An update can be forced by slightly
moving the **GPUParticlesCollisionHeightField3D** in any direction, or
by calling
:ref:\`RenderingServer.particles_collision_height_field_update()\<class_RenderingServer_method_particles_collision_height_field_update\>\`.

:ref:\`UpdateMode\<enum_GPUParticlesCollisionHeightField3D_UpdateMode\>\`
**UPDATE_MODE_ALWAYS** = `1`{.docutils .literal}

Update the heightmap every frame. This has a significant performance
cost. This update should only be used when geometry that particles can
collide with changes significantly during gameplay.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **follow_camera_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_GPUParticlesCollisionHeightField3D_property_follow_camera_enabled\>\`

- \|void\| **set_follow_camera_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_follow_camera_enabled**()

If `true`{.docutils .literal}, the
**GPUParticlesCollisionHeightField3D** will follow the current camera in
global space. The **GPUParticlesCollisionHeightField3D** does not need
to be a child of the :ref:\`Camera3D\<class_Camera3D\>\` node for this
to work.

Following the camera has a performance cost, as it will force the
heightmap to update whenever the camera moves. Consider lowering
:ref:\`resolution\<class_GPUParticlesCollisionHeightField3D_property_resolution\>\`
to improve performance if
:ref:\`follow_camera_enabled\<class_GPUParticlesCollisionHeightField3D_property_follow_camera_enabled\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **heightfield_mask** = `1048575`{.docutils
.literal}
:ref:\`🔗\<class_GPUParticlesCollisionHeightField3D_property_heightfield_mask\>\`

- \|void\| **set_heightfield_mask**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_heightfield_mask**()

The visual layers to account for when updating the heightmap. Only
:ref:\`MeshInstance3D\<class_MeshInstance3D\>\`s whose
:ref:\`VisualInstance3D.layers\<class_VisualInstance3D_property_layers\>\`
match with this
:ref:\`heightfield_mask\<class_GPUParticlesCollisionHeightField3D_property_heightfield_mask\>\`
will be included in the heightmap collision update. By default, all 20
user-visible layers are taken into account for updating the heightmap
collision.

**Note:** Since the
:ref:\`heightfield_mask\<class_GPUParticlesCollisionHeightField3D_property_heightfield_mask\>\`
allows for 32 layers to be stored in total, there are an additional 12
layers that are only used internally by the engine and aren\'t exposed
in the editor. Setting
:ref:\`heightfield_mask\<class_GPUParticlesCollisionHeightField3D_property_heightfield_mask\>\`
using a script allows you to toggle those reserved layers, which can be
useful for editor plugins.

To adjust
:ref:\`heightfield_mask\<class_GPUParticlesCollisionHeightField3D_property_heightfield_mask\>\`
more easily using a script, use
:ref:\`get_heightfield_mask_value()\<class_GPUParticlesCollisionHeightField3D_method_get_heightfield_mask_value\>\`
and
:ref:\`set_heightfield_mask_value()\<class_GPUParticlesCollisionHeightField3D_method_set_heightfield_mask_value\>\`.

------------------------------------------------------------------------

:ref:\`Resolution\<enum_GPUParticlesCollisionHeightField3D_Resolution\>\`
**resolution** = `2`{.docutils .literal}
:ref:\`🔗\<class_GPUParticlesCollisionHeightField3D_property_resolution\>\`

- \|void\| **set_resolution**(value:
  :ref:\`Resolution\<enum_GPUParticlesCollisionHeightField3D_Resolution\>\`)
- :ref:\`Resolution\<enum_GPUParticlesCollisionHeightField3D_Resolution\>\`
  **get_resolution**()

Higher resolutions can represent small details more accurately in large
scenes, at the cost of lower performance. If
:ref:\`update_mode\<class_GPUParticlesCollisionHeightField3D_property_update_mode\>\`
is
:ref:\`UPDATE_MODE_ALWAYS\<class_GPUParticlesCollisionHeightField3D_constant_UPDATE_MODE_ALWAYS\>\`,
consider using the lowest resolution possible.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **size** =
`Vector3(2, 2, 2)`{.docutils .literal}
:ref:\`🔗\<class_GPUParticlesCollisionHeightField3D_property_size\>\`

- \|void\| **set_size**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_size**()

The collision heightmap\'s size in 3D units. To improve heightmap
quality,
:ref:\`size\<class_GPUParticlesCollisionHeightField3D_property_size\>\`
should be set as small as possible while covering the parts of the scene
you need.

------------------------------------------------------------------------

:ref:\`UpdateMode\<enum_GPUParticlesCollisionHeightField3D_UpdateMode\>\`
**update_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_GPUParticlesCollisionHeightField3D_property_update_mode\>\`

- \|void\| **set_update_mode**(value:
  :ref:\`UpdateMode\<enum_GPUParticlesCollisionHeightField3D_UpdateMode\>\`)
- :ref:\`UpdateMode\<enum_GPUParticlesCollisionHeightField3D_UpdateMode\>\`
  **get_update_mode**()

The update policy to use for the generated heightmap.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **get_heightfield_mask_value**(layer_number:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_GPUParticlesCollisionHeightField3D_method_get_heightfield_mask_value\>\`

Returns `true`{.docutils .literal} if the specified layer of the
:ref:\`heightfield_mask\<class_GPUParticlesCollisionHeightField3D_property_heightfield_mask\>\`
is enabled, given a `layer_number`{.docutils .literal} between
`1`{.docutils .literal} and `20`{.docutils .literal}, inclusive.

------------------------------------------------------------------------

\|void\| **set_heightfield_mask_value**(layer_number:
:ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_GPUParticlesCollisionHeightField3D_method_set_heightfield_mask_value\>\`

Based on `value`{.docutils .literal}, enables or disables the specified
layer in the
:ref:\`heightfield_mask\<class_GPUParticlesCollisionHeightField3D_property_heightfield_mask\>\`,
given a `layer_number`{.docutils .literal} between `1`{.docutils
.literal} and `20`{.docutils .literal}, inclusive.
:::
:::::::::
::::::::::
