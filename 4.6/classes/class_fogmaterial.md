::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#fogmaterial .section}
[]{#class-fogmaterial}

# FogMaterial

**Inherits:** :ref:\`Material\<class_Material\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A material that controls how volumetric fog is rendered, to be assigned
to a :ref:\`FogVolume\<class_FogVolume\>\`.

::: {#description .classref-introduction-group .section}
## Description

A :ref:\`Material\<class_Material\>\` resource that can be used by
:ref:\`FogVolume\<class_FogVolume\>\`s to draw volumetric effects.

If you need more advanced effects, use a custom :doc:\`fog shader
\<../tutorials/shaders/shader_reference/fog_shader\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------- ------------------------------------------------------------------------ -----------------------------------------
  :ref:\`Color\<class_Color\>\`           :ref:\`albedo\<class_FogMaterial_property_albedo\>\`                     `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`float\<class_float\>\`           :ref:\`density\<class_FogMaterial_property_density\>\`                   `1.0`{.docutils .literal}
  :ref:\`Texture3D\<class_Texture3D\>\`   :ref:\`density_texture\<class_FogMaterial_property_density_texture\>\`    
  :ref:\`float\<class_float\>\`           :ref:\`edge_fade\<class_FogMaterial_property_edge_fade\>\`               `0.1`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`emission\<class_FogMaterial_property_emission\>\`                 `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`float\<class_float\>\`           :ref:\`height_falloff\<class_FogMaterial_property_height_falloff\>\`     `0.0`{.docutils .literal}
  --------------------------------------- ------------------------------------------------------------------------ -----------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Color\<class_Color\>\` **albedo** = `Color(1, 1, 1, 1)`{.docutils
.literal} :ref:\`🔗\<class_FogMaterial_property_albedo\>\`

- \|void\| **set_albedo**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_albedo**()

The single-scattering :ref:\`Color\<class_Color\>\` of the
:ref:\`FogVolume\<class_FogVolume\>\`. Internally,
:ref:\`albedo\<class_FogMaterial_property_albedo\>\` is converted into
single-scattering, which is additively blended with other
:ref:\`FogVolume\<class_FogVolume\>\`s and the
:ref:\`Environment.volumetric_fog_albedo\<class_Environment_property_volumetric_fog_albedo\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **density** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_FogMaterial_property_density\>\`

- \|void\| **set_density**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_density**()

The density of the :ref:\`FogVolume\<class_FogVolume\>\`. Denser objects
are more opaque, but may suffer from under-sampling artifacts that look
like stripes. Negative values can be used to subtract fog from other
:ref:\`FogVolume\<class_FogVolume\>\`s or global volumetric fog.

**Note:** Due to limited precision,
:ref:\`density\<class_FogMaterial_property_density\>\` values between
[`-0.001`{.docutils .literal}](.pre) and `0.001`{.docutils .literal}
(exclusive) act like `0.0`{.docutils .literal}. This does not apply to
:ref:\`Environment.volumetric_fog_density\<class_Environment_property_volumetric_fog_density\>\`.

------------------------------------------------------------------------

:ref:\`Texture3D\<class_Texture3D\>\` **density_texture**
:ref:\`🔗\<class_FogMaterial_property_density_texture\>\`

- \|void\| **set_density_texture**(value:
  :ref:\`Texture3D\<class_Texture3D\>\`)
- :ref:\`Texture3D\<class_Texture3D\>\` **get_density_texture**()

The 3D texture that is used to scale the
:ref:\`density\<class_FogMaterial_property_density\>\` of the
:ref:\`FogVolume\<class_FogVolume\>\`. This can be used to vary fog
density within the :ref:\`FogVolume\<class_FogVolume\>\` with any kind
of static pattern. For animated effects, consider using a custom
:doc:\`fog shader
\<../tutorials/shaders/shader_reference/fog_shader\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **edge_fade** = `0.1`{.docutils .literal}
:ref:\`🔗\<class_FogMaterial_property_edge_fade\>\`

- \|void\| **set_edge_fade**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_edge_fade**()

The hardness of the edges of the :ref:\`FogVolume\<class_FogVolume\>\`.
A higher value will result in softer edges, while a lower value will
result in harder edges.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **emission** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_FogMaterial_property_emission\>\`

- \|void\| **set_emission**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_emission**()

The :ref:\`Color\<class_Color\>\` of the light emitted by the
:ref:\`FogVolume\<class_FogVolume\>\`. Emitted light will not cast light
or shadows on other objects, but can be useful for modulating the
:ref:\`Color\<class_Color\>\` of the
:ref:\`FogVolume\<class_FogVolume\>\` independently from light sources.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **height_falloff** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_FogMaterial_property_height_falloff\>\`

- \|void\| **set_height_falloff**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_height_falloff**()

The rate by which the height-based fog decreases in density as height
increases in world space. A high falloff will result in a sharp
transition, while a low falloff will result in a smoother transition. A
value of `0.0`{.docutils .literal} results in uniform-density fog. The
height threshold is determined by the height of the associated
:ref:\`FogVolume\<class_FogVolume\>\`.
:::
::::::
:::::::
