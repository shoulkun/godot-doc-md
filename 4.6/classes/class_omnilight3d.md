:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#omnilight3d .section}
[]{#class-omnilight3d}

# OmniLight3D

**Inherits:** :ref:\`Light3D\<class_Light3D\>\` **\<**
:ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

Omnidirectional light, such as a light bulb or a candle.

::: {#description .classref-introduction-group .section}
## Description

An Omnidirectional light is a type of :ref:\`Light3D\<class_Light3D\>\`
that emits light in all directions. The light is attenuated by distance
and this attenuation can be configured by changing its energy, radius,
and attenuation parameters.

**Note:** When using the Mobile rendering method, only 8 omni lights can
be displayed on each mesh resource. Attempting to display more than 8
omni lights on a single mesh resource will result in omni lights
flickering in and out as the camera moves. When using the Compatibility
rendering method, only 8 omni lights can be displayed on each mesh
resource by default, but this can be increased by adjusting
:ref:\`ProjectSettings.rendering/limits/opengl/max_lights_per_object\<class_ProjectSettings_property_rendering/limits/opengl/max_lights_per_object\>\`.

**Note:** When using the Mobile or Compatibility rendering methods, omni
lights will only correctly affect meshes whose visibility AABB
intersects with the light\'s AABB. If using a shader to deform the mesh
in a way that makes it go outside its AABB,
:ref:\`GeometryInstance3D.extra_cull_margin\<class_GeometryInstance3D_property_extra_cull_margin\>\`
must be increased on the mesh. Otherwise, the light may not be visible
on the mesh.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`3D lights and shadows \<../tutorials/3d/lights_and_shadows\>\`
- :doc:\`Faking global illumination
  \<../tutorials/3d/global_illumination/faking_global_illumination\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------- -------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`                        light_specular                                                             `0.5`{.docutils .literal} (overrides :ref:\`Light3D\<class_Light3D_property_light_specular\>\`)
  :ref:\`float\<class_float\>\`                        :ref:\`omni_attenuation\<class_OmniLight3D_property_omni_attenuation\>\`   `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                        :ref:\`omni_range\<class_OmniLight3D_property_omni_range\>\`               `5.0`{.docutils .literal}
  :ref:\`ShadowMode\<enum_OmniLight3D_ShadowMode\>\`   :ref:\`omni_shadow_mode\<class_OmniLight3D_property_omni_shadow_mode\>\`   `1`{.docutils .literal}
  :ref:\`float\<class_float\>\`                        shadow_normal_bias                                                         `1.0`{.docutils .literal} (overrides :ref:\`Light3D\<class_Light3D_property_shadow_normal_bias\>\`)
  ---------------------------------------------------- -------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ShadowMode**: :ref:\`🔗\<enum_OmniLight3D_ShadowMode\>\`

:ref:\`ShadowMode\<enum_OmniLight3D_ShadowMode\>\`
**SHADOW_DUAL_PARABOLOID** = `0`{.docutils .literal}

Shadows are rendered to a dual-paraboloid texture. Faster than
:ref:\`SHADOW_CUBE\<class_OmniLight3D_constant_SHADOW_CUBE\>\`, but
lower-quality.

:ref:\`ShadowMode\<enum_OmniLight3D_ShadowMode\>\` **SHADOW_CUBE** =
`1`{.docutils .literal}

Shadows are rendered to a cubemap. Slower than
:ref:\`SHADOW_DUAL_PARABOLOID\<class_OmniLight3D_constant_SHADOW_DUAL_PARABOLOID\>\`,
but higher-quality.
:::

------------------------------------------------------------------------

:::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **omni_attenuation** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_OmniLight3D_property_omni_attenuation\>\`

- \|void\| **set_param**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**()

Controls the distance attenuation function for omnilights.

A value of `0.0`{.docutils .literal} will maintain a constant brightness
through most of the range, but smoothly attenuate the light at the edge
of the range. Use a value of `2.0`{.docutils .literal} for physically
accurate lights as it results in the proper inverse square attenutation.

**Note:** Setting attenuation to `2.0`{.docutils .literal} or higher may
result in distant objects receiving minimal light, even within range.
For example, with a range of `4096`{.docutils .literal}, an object at
`100`{.docutils .literal} units is attenuated by a factor of
`0.0001`{.docutils .literal}. With a default brightness of `1`{.docutils
.literal}, the light would not be visible at that distance.

**Note:** Using negative or values higher than `10.0`{.docutils
.literal} may lead to unexpected results.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **omni_range** = `5.0`{.docutils .literal}
:ref:\`🔗\<class_OmniLight3D_property_omni_range\>\`

- \|void\| **set_param**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param**()

The light\'s radius. Note that the effectively lit area may appear to be
smaller depending on the
:ref:\`omni_attenuation\<class_OmniLight3D_property_omni_attenuation\>\`
in use. No matter the
:ref:\`omni_attenuation\<class_OmniLight3D_property_omni_attenuation\>\`
in use, the light will never reach anything outside this radius.

**Note:** :ref:\`omni_range\<class_OmniLight3D_property_omni_range\>\`
is not affected by :ref:\`Node3D.scale\<class_Node3D_property_scale\>\`
(the light\'s scale or its parent\'s scale).

------------------------------------------------------------------------

:ref:\`ShadowMode\<enum_OmniLight3D_ShadowMode\>\` **omni_shadow_mode**
= `1`{.docutils .literal}
:ref:\`🔗\<class_OmniLight3D_property_omni_shadow_mode\>\`

- \|void\| **set_shadow_mode**(value:
  :ref:\`ShadowMode\<enum_OmniLight3D_ShadowMode\>\`)
- :ref:\`ShadowMode\<enum_OmniLight3D_ShadowMode\>\`
  **get_shadow_mode**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::
::::
:::::::::
::::::::::
