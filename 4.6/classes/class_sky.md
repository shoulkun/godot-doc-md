:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#sky .section}
[]{#class-sky}

# Sky

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Defines a 3D environment\'s background by using a
:ref:\`Material\<class_Material\>\`.

::: {#description .classref-introduction-group .section}
## Description

The **Sky** class uses a :ref:\`Material\<class_Material\>\` to render a
3D environment\'s background and the light it emits by updating the
reflection/radiance cubemaps.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------ ------------------------------------------------------------ -------------------------
  :ref:\`ProcessMode\<enum_Sky_ProcessMode\>\`     :ref:\`process_mode\<class_Sky_property_process_mode\>\`     `0`{.docutils .literal}
  :ref:\`RadianceSize\<enum_Sky_RadianceSize\>\`   :ref:\`radiance_size\<class_Sky_property_radiance_size\>\`   `3`{.docutils .literal}
  :ref:\`Material\<class_Material\>\`              :ref:\`sky_material\<class_Sky_property_sky_material\>\`      
  ------------------------------------------------ ------------------------------------------------------------ -------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **RadianceSize**: :ref:\`🔗\<enum_Sky_RadianceSize\>\`

:ref:\`RadianceSize\<enum_Sky_RadianceSize\>\` **RADIANCE_SIZE_32** =
`0`{.docutils .literal}

Radiance texture size is 32×32 pixels.

:ref:\`RadianceSize\<enum_Sky_RadianceSize\>\` **RADIANCE_SIZE_64** =
`1`{.docutils .literal}

Radiance texture size is 64×64 pixels.

:ref:\`RadianceSize\<enum_Sky_RadianceSize\>\` **RADIANCE_SIZE_128** =
`2`{.docutils .literal}

Radiance texture size is 128×128 pixels.

:ref:\`RadianceSize\<enum_Sky_RadianceSize\>\` **RADIANCE_SIZE_256** =
`3`{.docutils .literal}

Radiance texture size is 256×256 pixels.

:ref:\`RadianceSize\<enum_Sky_RadianceSize\>\` **RADIANCE_SIZE_512** =
`4`{.docutils .literal}

Radiance texture size is 512×512 pixels.

:ref:\`RadianceSize\<enum_Sky_RadianceSize\>\` **RADIANCE_SIZE_1024** =
`5`{.docutils .literal}

Radiance texture size is 1024×1024 pixels.

:ref:\`RadianceSize\<enum_Sky_RadianceSize\>\` **RADIANCE_SIZE_2048** =
`6`{.docutils .literal}

Radiance texture size is 2048×2048 pixels.

:ref:\`RadianceSize\<enum_Sky_RadianceSize\>\` **RADIANCE_SIZE_MAX** =
`7`{.docutils .literal}

Represents the size of the
:ref:\`RadianceSize\<enum_Sky_RadianceSize\>\` enum.

------------------------------------------------------------------------

enum **ProcessMode**: :ref:\`🔗\<enum_Sky_ProcessMode\>\`

:ref:\`ProcessMode\<enum_Sky_ProcessMode\>\` **PROCESS_MODE_AUTOMATIC**
= `0`{.docutils .literal}

Automatically selects the appropriate process mode based on your sky
shader. If your shader uses `TIME`{.docutils .literal} or
`POSITION`{.docutils .literal}, this will use
:ref:\`PROCESS_MODE_REALTIME\<class_Sky_constant_PROCESS_MODE_REALTIME\>\`.
If your shader uses any of the `LIGHT_*`{.docutils .literal} variables
or any custom uniforms, this uses
:ref:\`PROCESS_MODE_INCREMENTAL\<class_Sky_constant_PROCESS_MODE_INCREMENTAL\>\`.
Otherwise, this defaults to
:ref:\`PROCESS_MODE_QUALITY\<class_Sky_constant_PROCESS_MODE_QUALITY\>\`.

:ref:\`ProcessMode\<enum_Sky_ProcessMode\>\` **PROCESS_MODE_QUALITY** =
`1`{.docutils .literal}

Uses high quality importance sampling to process the radiance map. In
general, this results in much higher quality than
:ref:\`PROCESS_MODE_REALTIME\<class_Sky_constant_PROCESS_MODE_REALTIME\>\`
but takes much longer to generate. This should not be used if you plan
on changing the sky at runtime. If you are finding that the reflection
is not blurry enough and is showing sparkles or fireflies, try
increasing
:ref:\`ProjectSettings.rendering/reflections/sky_reflections/ggx_samples\<class_ProjectSettings_property_rendering/reflections/sky_reflections/ggx_samples\>\`.

:ref:\`ProcessMode\<enum_Sky_ProcessMode\>\`
**PROCESS_MODE_INCREMENTAL** = `2`{.docutils .literal}

Uses the same high quality importance sampling to process the radiance
map as
:ref:\`PROCESS_MODE_QUALITY\<class_Sky_constant_PROCESS_MODE_QUALITY\>\`,
but updates over several frames. The number of frames is determined by
:ref:\`ProjectSettings.rendering/reflections/sky_reflections/roughness_layers\<class_ProjectSettings_property_rendering/reflections/sky_reflections/roughness_layers\>\`.
Use this when you need highest quality radiance maps, but have a sky
that updates slowly.

:ref:\`ProcessMode\<enum_Sky_ProcessMode\>\` **PROCESS_MODE_REALTIME** =
`3`{.docutils .literal}

Uses the fast filtering algorithm to process the radiance map. In
general this results in lower quality, but substantially faster run
times. If you need better quality, but still need to update the sky
every frame, consider turning on
:ref:\`ProjectSettings.rendering/reflections/sky_reflections/fast_filter_high_quality\<class_ProjectSettings_property_rendering/reflections/sky_reflections/fast_filter_high_quality\>\`.

**Note:** The fast filtering algorithm is limited to 256×256 cubemaps,
so :ref:\`radiance_size\<class_Sky_property_radiance_size\>\` must be
set to
:ref:\`RADIANCE_SIZE_256\<class_Sky_constant_RADIANCE_SIZE_256\>\`.
Otherwise, a warning is printed and the overridden radiance size is
ignored.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`ProcessMode\<enum_Sky_ProcessMode\>\` **process_mode** =
`0`{.docutils .literal} :ref:\`🔗\<class_Sky_property_process_mode\>\`

- \|void\| **set_process_mode**(value:
  :ref:\`ProcessMode\<enum_Sky_ProcessMode\>\`)
- :ref:\`ProcessMode\<enum_Sky_ProcessMode\>\` **get_process_mode**()

The method for generating the radiance map from the sky. The radiance
map is a cubemap with increasingly blurry versions of the sky
corresponding to different levels of roughness. Radiance maps can be
expensive to calculate.

------------------------------------------------------------------------

:ref:\`RadianceSize\<enum_Sky_RadianceSize\>\` **radiance_size** =
`3`{.docutils .literal} :ref:\`🔗\<class_Sky_property_radiance_size\>\`

- \|void\| **set_radiance_size**(value:
  :ref:\`RadianceSize\<enum_Sky_RadianceSize\>\`)
- :ref:\`RadianceSize\<enum_Sky_RadianceSize\>\` **get_radiance_size**()

The **Sky**\'s radiance map size. The higher the radiance map size, the
more detailed the lighting from the **Sky** will be.

**Note:** Some hardware will have trouble with higher radiance sizes,
especially
:ref:\`RADIANCE_SIZE_512\<class_Sky_constant_RADIANCE_SIZE_512\>\` and
above. Only use such high values on high-end hardware.

------------------------------------------------------------------------

:ref:\`Material\<class_Material\>\` **sky_material**
:ref:\`🔗\<class_Sky_property_sky_material\>\`

- \|void\| **set_material**(value: :ref:\`Material\<class_Material\>\`)
- :ref:\`Material\<class_Material\>\` **get_material**()

:ref:\`Material\<class_Material\>\` used to draw the background. Can be
:ref:\`PanoramaSkyMaterial\<class_PanoramaSkyMaterial\>\`,
:ref:\`ProceduralSkyMaterial\<class_ProceduralSkyMaterial\>\`,
:ref:\`PhysicalSkyMaterial\<class_PhysicalSkyMaterial\>\`, or even a
:ref:\`ShaderMaterial\<class_ShaderMaterial\>\` if you want to use your
own custom shader.
:::
:::::::
::::::::
