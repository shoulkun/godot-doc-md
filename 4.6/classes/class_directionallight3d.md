::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#directionallight3d .section}
[]{#class-directionallight3d}

# DirectionalLight3D

**Inherits:** :ref:\`Light3D\<class_Light3D\>\` **\<**
:ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

Directional light from a distance, as from the Sun.

::: {#description .classref-introduction-group .section}
## Description

A directional light is a type of :ref:\`Light3D\<class_Light3D\>\` node
that models an infinite number of parallel rays covering the entire
scene. It is used for lights with strong intensity that are located far
away from the scene to model sunlight or moonlight.

Light is emitted in the -Z direction of the node\'s global basis. For an
unrotated light, this means that the light is emitted forwards,
illuminating the front side of a 3D model (see
:ref:\`Vector3.FORWARD\<class_Vector3_constant_FORWARD\>\` and
:ref:\`Vector3.MODEL_FRONT\<class_Vector3_constant_MODEL_FRONT\>\`). The
position of the node is ignored; only the basis is used to determine
light direction.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`3D lights and shadows \<../tutorials/3d/lights_and_shadows\>\`
- :doc:\`Faking global illumination
  \<../tutorials/3d/global_illumination/faking_global_illumination\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------- --------------------------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`                                 :ref:\`directional_shadow_blend_splits\<class_DirectionalLight3D_property_directional_shadow_blend_splits\>\`   `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                               :ref:\`directional_shadow_fade_start\<class_DirectionalLight3D_property_directional_shadow_fade_start\>\`       `0.8`{.docutils .literal}
  :ref:\`float\<class_float\>\`                               :ref:\`directional_shadow_max_distance\<class_DirectionalLight3D_property_directional_shadow_max_distance\>\`   `100.0`{.docutils .literal}
  :ref:\`ShadowMode\<enum_DirectionalLight3D_ShadowMode\>\`   :ref:\`directional_shadow_mode\<class_DirectionalLight3D_property_directional_shadow_mode\>\`                   `2`{.docutils .literal}
  :ref:\`float\<class_float\>\`                               :ref:\`directional_shadow_pancake_size\<class_DirectionalLight3D_property_directional_shadow_pancake_size\>\`   `20.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                               :ref:\`directional_shadow_split_1\<class_DirectionalLight3D_property_directional_shadow_split_1\>\`             `0.1`{.docutils .literal}
  :ref:\`float\<class_float\>\`                               :ref:\`directional_shadow_split_2\<class_DirectionalLight3D_property_directional_shadow_split_2\>\`             `0.2`{.docutils .literal}
  :ref:\`float\<class_float\>\`                               :ref:\`directional_shadow_split_3\<class_DirectionalLight3D_property_directional_shadow_split_3\>\`             `0.5`{.docutils .literal}
  :ref:\`SkyMode\<enum_DirectionalLight3D_SkyMode\>\`         :ref:\`sky_mode\<class_DirectionalLight3D_property_sky_mode\>\`                                                 `0`{.docutils .literal}
  ----------------------------------------------------------- --------------------------------------------------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ShadowMode**: :ref:\`🔗\<enum_DirectionalLight3D_ShadowMode\>\`

:ref:\`ShadowMode\<enum_DirectionalLight3D_ShadowMode\>\`
**SHADOW_ORTHOGONAL** = `0`{.docutils .literal}

Renders the entire scene\'s shadow map from an orthogonal point of view.
This is the fastest directional shadow mode. May result in blurrier
shadows on close objects.

:ref:\`ShadowMode\<enum_DirectionalLight3D_ShadowMode\>\`
**SHADOW_PARALLEL_2_SPLITS** = `1`{.docutils .literal}

Splits the view frustum in 2 areas, each with its own shadow map. This
shadow mode is a compromise between
:ref:\`SHADOW_ORTHOGONAL\<class_DirectionalLight3D_constant_SHADOW_ORTHOGONAL\>\`
and
:ref:\`SHADOW_PARALLEL_4_SPLITS\<class_DirectionalLight3D_constant_SHADOW_PARALLEL_4_SPLITS\>\`
in terms of performance.

:ref:\`ShadowMode\<enum_DirectionalLight3D_ShadowMode\>\`
**SHADOW_PARALLEL_4_SPLITS** = `2`{.docutils .literal}

Splits the view frustum in 4 areas, each with its own shadow map. This
is the slowest directional shadow mode.

------------------------------------------------------------------------

enum **SkyMode**: :ref:\`🔗\<enum_DirectionalLight3D_SkyMode\>\`

:ref:\`SkyMode\<enum_DirectionalLight3D_SkyMode\>\`
**SKY_MODE_LIGHT_AND_SKY** = `0`{.docutils .literal}

Makes the light visible in both scene lighting and sky rendering.

:ref:\`SkyMode\<enum_DirectionalLight3D_SkyMode\>\`
**SKY_MODE_LIGHT_ONLY** = `1`{.docutils .literal}

Makes the light visible in scene lighting only (including direct
lighting and global illumination). When using this mode, the light will
not be visible from sky shaders.

:ref:\`SkyMode\<enum_DirectionalLight3D_SkyMode\>\`
**SKY_MODE_SKY_ONLY** = `2`{.docutils .literal}

Makes the light visible to sky shaders only. When using this mode the
light will not cast light into the scene (either through direct lighting
or through global illumination), but can be accessed through sky
shaders. This can be useful, for example, when you want to control sky
effects without illuminating the scene (during a night cycle, for
example).
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **directional_shadow_blend_splits** =
`false`{.docutils .literal}
:ref:\`🔗\<class_DirectionalLight3D_property_directional_shadow_blend_splits\>\`

- \|void\| **set_blend_splits**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_blend_splits_enabled**()

If `true`{.docutils .literal}, shadow detail is sacrificed in exchange
for smoother transitions between splits. Enabling shadow blend splitting
also has a moderate performance cost. This is ignored when
:ref:\`directional_shadow_mode\<class_DirectionalLight3D_property_directional_shadow_mode\>\`
is
:ref:\`SHADOW_ORTHOGONAL\<class_DirectionalLight3D_constant_SHADOW_ORTHOGONAL\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **directional_shadow_fade_start** =
`0.8`{.docutils .literal}
:ref:\`🔗\<class_DirectionalLight3D_property_directional_shadow_fade_start\>\`

- \|void\| **set_param**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**()

Proportion of
:ref:\`directional_shadow_max_distance\<class_DirectionalLight3D_property_directional_shadow_max_distance\>\`
at which point the shadow starts to fade. At
:ref:\`directional_shadow_max_distance\<class_DirectionalLight3D_property_directional_shadow_max_distance\>\`,
the shadow will disappear. The default value is a balance between smooth
fading and distant shadow visibility. If the camera moves fast and the
:ref:\`directional_shadow_max_distance\<class_DirectionalLight3D_property_directional_shadow_max_distance\>\`
is low, consider lowering
:ref:\`directional_shadow_fade_start\<class_DirectionalLight3D_property_directional_shadow_fade_start\>\`
below `0.8`{.docutils .literal} to make shadow transitions less
noticeable. On the other hand, if you tuned
:ref:\`directional_shadow_max_distance\<class_DirectionalLight3D_property_directional_shadow_max_distance\>\`
to cover the entire scene, you can set
:ref:\`directional_shadow_fade_start\<class_DirectionalLight3D_property_directional_shadow_fade_start\>\`
to `1.0`{.docutils .literal} to prevent the shadow from fading in the
distance (it will suddenly cut off instead).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **directional_shadow_max_distance** =
`100.0`{.docutils .literal}
:ref:\`🔗\<class_DirectionalLight3D_property_directional_shadow_max_distance\>\`

- \|void\| **set_param**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**()

The maximum distance for shadow splits. Increasing this value will make
directional shadows visible from further away, at the cost of lower
overall shadow detail and performance (since more objects need to be
included in the directional shadow rendering).

------------------------------------------------------------------------

:ref:\`ShadowMode\<enum_DirectionalLight3D_ShadowMode\>\`
**directional_shadow_mode** = `2`{.docutils .literal}
:ref:\`🔗\<class_DirectionalLight3D_property_directional_shadow_mode\>\`

- \|void\| **set_shadow_mode**(value:
  :ref:\`ShadowMode\<enum_DirectionalLight3D_ShadowMode\>\`)
- :ref:\`ShadowMode\<enum_DirectionalLight3D_ShadowMode\>\`
  **get_shadow_mode**()

The light\'s shadow rendering algorithm.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **directional_shadow_pancake_size** =
`20.0`{.docutils .literal}
:ref:\`🔗\<class_DirectionalLight3D_property_directional_shadow_pancake_size\>\`

- \|void\| **set_param**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**()

Sets the size of the directional shadow pancake. The pancake offsets the
start of the shadow\'s camera frustum to provide a higher effective
depth resolution for the shadow. However, a high pancake size can cause
artifacts in the shadows of large objects that are close to the edge of
the frustum. Reducing the pancake size can help. Setting the size to
`0`{.docutils .literal} turns off the pancaking effect.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **directional_shadow_split_1** =
`0.1`{.docutils .literal}
:ref:\`🔗\<class_DirectionalLight3D_property_directional_shadow_split_1\>\`

- \|void\| **set_param**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**()

The distance from camera to shadow split 1. Relative to
:ref:\`directional_shadow_max_distance\<class_DirectionalLight3D_property_directional_shadow_max_distance\>\`.
Only used when
:ref:\`directional_shadow_mode\<class_DirectionalLight3D_property_directional_shadow_mode\>\`
is
:ref:\`SHADOW_PARALLEL_2_SPLITS\<class_DirectionalLight3D_constant_SHADOW_PARALLEL_2_SPLITS\>\`
or
:ref:\`SHADOW_PARALLEL_4_SPLITS\<class_DirectionalLight3D_constant_SHADOW_PARALLEL_4_SPLITS\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **directional_shadow_split_2** =
`0.2`{.docutils .literal}
:ref:\`🔗\<class_DirectionalLight3D_property_directional_shadow_split_2\>\`

- \|void\| **set_param**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**()

The distance from shadow split 1 to split 2. Relative to
:ref:\`directional_shadow_max_distance\<class_DirectionalLight3D_property_directional_shadow_max_distance\>\`.
Only used when
:ref:\`directional_shadow_mode\<class_DirectionalLight3D_property_directional_shadow_mode\>\`
is
:ref:\`SHADOW_PARALLEL_4_SPLITS\<class_DirectionalLight3D_constant_SHADOW_PARALLEL_4_SPLITS\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **directional_shadow_split_3** =
`0.5`{.docutils .literal}
:ref:\`🔗\<class_DirectionalLight3D_property_directional_shadow_split_3\>\`

- \|void\| **set_param**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**()

The distance from shadow split 2 to split 3. Relative to
:ref:\`directional_shadow_max_distance\<class_DirectionalLight3D_property_directional_shadow_max_distance\>\`.
Only used when
:ref:\`directional_shadow_mode\<class_DirectionalLight3D_property_directional_shadow_mode\>\`
is
:ref:\`SHADOW_PARALLEL_4_SPLITS\<class_DirectionalLight3D_constant_SHADOW_PARALLEL_4_SPLITS\>\`.

------------------------------------------------------------------------

:ref:\`SkyMode\<enum_DirectionalLight3D_SkyMode\>\` **sky_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_DirectionalLight3D_property_sky_mode\>\`

- \|void\| **set_sky_mode**(value:
  :ref:\`SkyMode\<enum_DirectionalLight3D_SkyMode\>\`)
- :ref:\`SkyMode\<enum_DirectionalLight3D_SkyMode\>\` **get_sky_mode**()

Whether this **DirectionalLight3D** is visible in the sky, in the scene,
or both in the sky and in the scene.
:::
::::::::
:::::::::
