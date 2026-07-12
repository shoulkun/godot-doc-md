:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#decal .section}
[]{#class-decal}

# Decal

**Inherits:** :ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

Node that projects a texture onto a
:ref:\`MeshInstance3D\<class_MeshInstance3D\>\`.

::: {#description .classref-introduction-group .section}
## Description

**Decal**s are used to project a texture onto a
:ref:\`Mesh\<class_Mesh\>\` in the scene. Use Decals to add detail to a
scene without affecting the underlying :ref:\`Mesh\<class_Mesh\>\`. They
are often used to add weathering to building, add dirt or mud to the
ground, or add variety to props. Decals can be moved at any time, making
them suitable for things like blob shadows or laser sight dots.

They are made of an :ref:\`AABB\<class_AABB\>\` and a group of
:ref:\`Texture2D\<class_Texture2D\>\`s specifying
:ref:\`Color\<class_Color\>\`, normal, ORM (ambient occlusion,
roughness, metallic), and emission. Decals are projected within their
:ref:\`AABB\<class_AABB\>\` so altering the orientation of the Decal
affects the direction in which they are projected. By default, Decals
are projected down (i.e. from positive Y to negative Y).

The :ref:\`Texture2D\<class_Texture2D\>\`s associated with the Decal are
automatically stored in a texture atlas which is used for drawing the
decals so all decals can be drawn at once. Godot uses clustered decals,
meaning they are stored in cluster data and drawn when the mesh is
drawn, they are not drawn as a post-processing effect after.

**Note:** Decals cannot affect an underlying material\'s transparency,
regardless of its transparency mode (alpha blend, alpha scissor, alpha
hash, opaque pre-pass). This means translucent or transparent areas of a
material will remain translucent or transparent even if an opaque decal
is applied on them.

**Note:** Decals are only supported in the Forward+ and Mobile rendering
methods, not Compatibility. When using the Mobile rendering method, only
8 decals can be displayed on each mesh resource. Attempting to display
more than 8 decals on a single mesh resource will result in decals
flickering in and out as the camera moves.

**Note:** When using the Mobile rendering method, decals will only
correctly affect meshes whose visibility AABB intersects with the
decal\'s AABB. If using a shader to deform the mesh in a way that makes
it go outside its AABB,
:ref:\`GeometryInstance3D.extra_cull_margin\<class_GeometryInstance3D_property_extra_cull_margin\>\`
must be increased on the mesh. Otherwise, the decal may not be visible
on the mesh.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------- ------------------------------------------------------------------------------ -----------------------------------------
  :ref:\`float\<class_float\>\`           :ref:\`albedo_mix\<class_Decal_property_albedo_mix\>\`                         `1.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`cull_mask\<class_Decal_property_cull_mask\>\`                           `1048575`{.docutils .literal}
  :ref:\`float\<class_float\>\`           :ref:\`distance_fade_begin\<class_Decal_property_distance_fade_begin\>\`       `40.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`             :ref:\`distance_fade_enabled\<class_Decal_property_distance_fade_enabled\>\`   `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`           :ref:\`distance_fade_length\<class_Decal_property_distance_fade_length\>\`     `10.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`           :ref:\`emission_energy\<class_Decal_property_emission_energy\>\`               `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`           :ref:\`lower_fade\<class_Decal_property_lower_fade\>\`                         `0.3`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`modulate\<class_Decal_property_modulate\>\`                             `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`float\<class_float\>\`           :ref:\`normal_fade\<class_Decal_property_normal_fade\>\`                       `0.0`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`       :ref:\`size\<class_Decal_property_size\>\`                                     `Vector3(2, 2, 2)`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`texture_albedo\<class_Decal_property_texture_albedo\>\`                  
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`texture_emission\<class_Decal_property_texture_emission\>\`              
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`texture_normal\<class_Decal_property_texture_normal\>\`                  
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`texture_orm\<class_Decal_property_texture_orm\>\`                        
  :ref:\`float\<class_float\>\`           :ref:\`upper_fade\<class_Decal_property_upper_fade\>\`                         `0.3`{.docutils .literal}
  --------------------------------------- ------------------------------------------------------------------------------ -----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`get_texture\<class_Decal_method_get_texture\>\`(type: :ref:\`DecalTexture\<enum_Decal_DecalTexture\>\`) \|const\|
  \|void\|                                :ref:\`set_texture\<class_Decal_method_set_texture\>\`(type: :ref:\`DecalTexture\<enum_Decal_DecalTexture\>\`, texture: :ref:\`Texture2D\<class_Texture2D\>\`)
  --------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **DecalTexture**: :ref:\`🔗\<enum_Decal_DecalTexture\>\`

:ref:\`DecalTexture\<enum_Decal_DecalTexture\>\` **TEXTURE_ALBEDO** =
`0`{.docutils .literal}

:ref:\`Texture2D\<class_Texture2D\>\` corresponding to
:ref:\`texture_albedo\<class_Decal_property_texture_albedo\>\`.

:ref:\`DecalTexture\<enum_Decal_DecalTexture\>\` **TEXTURE_NORMAL** =
`1`{.docutils .literal}

:ref:\`Texture2D\<class_Texture2D\>\` corresponding to
:ref:\`texture_normal\<class_Decal_property_texture_normal\>\`.

:ref:\`DecalTexture\<enum_Decal_DecalTexture\>\` **TEXTURE_ORM** =
`2`{.docutils .literal}

:ref:\`Texture2D\<class_Texture2D\>\` corresponding to
:ref:\`texture_orm\<class_Decal_property_texture_orm\>\`.

:ref:\`DecalTexture\<enum_Decal_DecalTexture\>\` **TEXTURE_EMISSION** =
`3`{.docutils .literal}

:ref:\`Texture2D\<class_Texture2D\>\` corresponding to
:ref:\`texture_emission\<class_Decal_property_texture_emission\>\`.

:ref:\`DecalTexture\<enum_Decal_DecalTexture\>\` **TEXTURE_MAX** =
`4`{.docutils .literal}

Max size of :ref:\`DecalTexture\<enum_Decal_DecalTexture\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **albedo_mix** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_Decal_property_albedo_mix\>\`

- \|void\| **set_albedo_mix**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_albedo_mix**()

Blends the albedo :ref:\`Color\<class_Color\>\` of the decal with albedo
:ref:\`Color\<class_Color\>\` of the underlying mesh. This can be set to
`0.0`{.docutils .literal} to create a decal that only affects normal or
ORM. In this case, an albedo texture is still required as its alpha
channel will determine where the normal and ORM will be overridden. See
also :ref:\`modulate\<class_Decal_property_modulate\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **cull_mask** = `1048575`{.docutils .literal}
:ref:\`🔗\<class_Decal_property_cull_mask\>\`

- \|void\| **set_cull_mask**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_cull_mask**()

Specifies which
:ref:\`VisualInstance3D.layers\<class_VisualInstance3D_property_layers\>\`
this decal will project on. By default, Decals affect all layers. This
is used so you can specify which types of objects receive the Decal and
which do not. This is especially useful so you can ensure that dynamic
objects don\'t accidentally receive a Decal intended for the terrain
under them.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **distance_fade_begin** = `40.0`{.docutils
.literal} :ref:\`🔗\<class_Decal_property_distance_fade_begin\>\`

- \|void\| **set_distance_fade_begin**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_distance_fade_begin**()

The distance from the camera at which the Decal begins to fade away (in
3D units).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **distance_fade_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_Decal_property_distance_fade_enabled\>\`

- \|void\| **set_enable_distance_fade**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_distance_fade_enabled**()

If `true`{.docutils .literal}, decals will smoothly fade away when far
from the active :ref:\`Camera3D\<class_Camera3D\>\` starting at
:ref:\`distance_fade_begin\<class_Decal_property_distance_fade_begin\>\`.
The Decal will fade out over
:ref:\`distance_fade_begin\<class_Decal_property_distance_fade_begin\>\` +
:ref:\`distance_fade_length\<class_Decal_property_distance_fade_length\>\`,
after which it will be culled and not sent to the shader at all. Use
this to reduce the number of active Decals in a scene and thus improve
performance.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **distance_fade_length** =
`10.0`{.docutils .literal}
:ref:\`🔗\<class_Decal_property_distance_fade_length\>\`

- \|void\| **set_distance_fade_length**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_distance_fade_length**()

The distance over which the Decal fades (in 3D units). The Decal becomes
slowly more transparent over this distance and is completely invisible
at the end. Higher values result in a smoother fade-out transition,
which is more suited when the camera moves fast.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **emission_energy** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_Decal_property_emission_energy\>\`

- \|void\| **set_emission_energy**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_emission_energy**()

Energy multiplier for the emission texture. This will make the decal
emit light at a higher or lower intensity, independently of the albedo
color. See also :ref:\`modulate\<class_Decal_property_modulate\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **lower_fade** = `0.3`{.docutils .literal}
:ref:\`🔗\<class_Decal_property_lower_fade\>\`

- \|void\| **set_lower_fade**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_lower_fade**()

Sets the curve over which the decal will fade as the surface gets
further from the center of the :ref:\`AABB\<class_AABB\>\`. Only
positive values are valid (negative values will be clamped to
`0.0`{.docutils .literal}). See also
:ref:\`upper_fade\<class_Decal_property_upper_fade\>\`.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **modulate** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Decal_property_modulate\>\`

- \|void\| **set_modulate**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_modulate**()

Changes the :ref:\`Color\<class_Color\>\` of the Decal by multiplying
the albedo and emission colors with this value. The alpha component is
only taken into account when multiplying the albedo color, not the
emission color. See also
:ref:\`emission_energy\<class_Decal_property_emission_energy\>\` and
:ref:\`albedo_mix\<class_Decal_property_albedo_mix\>\` to change the
emission and albedo intensity independently of each other.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **normal_fade** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_Decal_property_normal_fade\>\`

- \|void\| **set_normal_fade**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_normal_fade**()

Fades the Decal if the angle between the Decal\'s
:ref:\`AABB\<class_AABB\>\` and the target surface becomes too large. A
value of `0`{.docutils .literal} projects the Decal regardless of angle,
a value of `1`{.docutils .literal} limits the Decal to surfaces that are
nearly perpendicular.

**Note:** Setting
:ref:\`normal_fade\<class_Decal_property_normal_fade\>\` to a value
greater than `0.0`{.docutils .literal} has a small performance cost due
to the added normal angle computations.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **size** =
`Vector3(2, 2, 2)`{.docutils .literal}
:ref:\`🔗\<class_Decal_property_size\>\`

- \|void\| **set_size**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_size**()

Sets the size of the :ref:\`AABB\<class_AABB\>\` used by the decal. All
dimensions must be set to a value greater than zero (they will be
clamped to `0.001`{.docutils .literal} if this is not the case). The
AABB goes from [`-size/2`{.docutils .literal}](.pre) to
`size/2`{.docutils .literal}.

**Note:** To improve culling efficiency of \"hard surface\" decals, set
their :ref:\`upper_fade\<class_Decal_property_upper_fade\>\` and
:ref:\`lower_fade\<class_Decal_property_lower_fade\>\` to
`0.0`{.docutils .literal} and set the Y component of the
:ref:\`size\<class_Decal_property_size\>\` as low as possible. This will
reduce the decals\' AABB size without affecting their appearance.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture_albedo**
:ref:\`🔗\<class_Decal_property_texture_albedo\>\`

- \|void\| **set_texture**(type:
  :ref:\`DecalTexture\<enum_Decal_DecalTexture\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(type:
  :ref:\`DecalTexture\<enum_Decal_DecalTexture\>\`) \|const\|

:ref:\`Texture2D\<class_Texture2D\>\` with the base
:ref:\`Color\<class_Color\>\` of the Decal. Either this or the
:ref:\`texture_emission\<class_Decal_property_texture_emission\>\` must
be set for the Decal to be visible. Use the alpha channel like a mask to
smoothly blend the edges of the decal with the underlying object.

**Note:** Unlike :ref:\`BaseMaterial3D\<class_BaseMaterial3D\>\` whose
filter mode can be adjusted on a per-material basis, the filter mode for
**Decal** textures is set globally with
:ref:\`ProjectSettings.rendering/textures/decals/filter\<class_ProjectSettings_property_rendering/textures/decals/filter\>\`.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture_emission**
:ref:\`🔗\<class_Decal_property_texture_emission\>\`

- \|void\| **set_texture**(type:
  :ref:\`DecalTexture\<enum_Decal_DecalTexture\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(type:
  :ref:\`DecalTexture\<enum_Decal_DecalTexture\>\`) \|const\|

:ref:\`Texture2D\<class_Texture2D\>\` with the emission
:ref:\`Color\<class_Color\>\` of the Decal. Either this or the
:ref:\`texture_albedo\<class_Decal_property_texture_albedo\>\` must be
set for the Decal to be visible. Use the alpha channel like a mask to
smoothly blend the edges of the decal with the underlying object.

**Note:** Unlike :ref:\`BaseMaterial3D\<class_BaseMaterial3D\>\` whose
filter mode can be adjusted on a per-material basis, the filter mode for
**Decal** textures is set globally with
:ref:\`ProjectSettings.rendering/textures/decals/filter\<class_ProjectSettings_property_rendering/textures/decals/filter\>\`.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture_normal**
:ref:\`🔗\<class_Decal_property_texture_normal\>\`

- \|void\| **set_texture**(type:
  :ref:\`DecalTexture\<enum_Decal_DecalTexture\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(type:
  :ref:\`DecalTexture\<enum_Decal_DecalTexture\>\`) \|const\|

:ref:\`Texture2D\<class_Texture2D\>\` with the per-pixel normal map for
the decal. Use this to add extra detail to decals.

**Note:** Unlike :ref:\`BaseMaterial3D\<class_BaseMaterial3D\>\` whose
filter mode can be adjusted on a per-material basis, the filter mode for
**Decal** textures is set globally with
:ref:\`ProjectSettings.rendering/textures/decals/filter\<class_ProjectSettings_property_rendering/textures/decals/filter\>\`.

**Note:** Setting this texture alone will not result in a visible decal,
as :ref:\`texture_albedo\<class_Decal_property_texture_albedo\>\` must
also be set. To create a normal-only decal, load an albedo texture into
:ref:\`texture_albedo\<class_Decal_property_texture_albedo\>\` and set
:ref:\`albedo_mix\<class_Decal_property_albedo_mix\>\` to
`0.0`{.docutils .literal}. The albedo texture\'s alpha channel will be
used to determine where the underlying surface\'s normal map should be
overridden (and its intensity).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture_orm**
:ref:\`🔗\<class_Decal_property_texture_orm\>\`

- \|void\| **set_texture**(type:
  :ref:\`DecalTexture\<enum_Decal_DecalTexture\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(type:
  :ref:\`DecalTexture\<enum_Decal_DecalTexture\>\`) \|const\|

:ref:\`Texture2D\<class_Texture2D\>\` storing ambient occlusion,
roughness, and metallic for the decal. Use this to add extra detail to
decals.

**Note:** Unlike :ref:\`BaseMaterial3D\<class_BaseMaterial3D\>\` whose
filter mode can be adjusted on a per-material basis, the filter mode for
**Decal** textures is set globally with
:ref:\`ProjectSettings.rendering/textures/decals/filter\<class_ProjectSettings_property_rendering/textures/decals/filter\>\`.

**Note:** Setting this texture alone will not result in a visible decal,
as :ref:\`texture_albedo\<class_Decal_property_texture_albedo\>\` must
also be set. To create an ORM-only decal, load an albedo texture into
:ref:\`texture_albedo\<class_Decal_property_texture_albedo\>\` and set
:ref:\`albedo_mix\<class_Decal_property_albedo_mix\>\` to
`0.0`{.docutils .literal}. The albedo texture\'s alpha channel will be
used to determine where the underlying surface\'s ORM map should be
overridden (and its intensity).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **upper_fade** = `0.3`{.docutils .literal}
:ref:\`🔗\<class_Decal_property_upper_fade\>\`

- \|void\| **set_upper_fade**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_upper_fade**()

Sets the curve over which the decal will fade as the surface gets
further from the center of the :ref:\`AABB\<class_AABB\>\`. Only
positive values are valid (negative values will be clamped to
`0.0`{.docutils .literal}). See also
:ref:\`lower_fade\<class_Decal_property_lower_fade\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(type:
:ref:\`DecalTexture\<enum_Decal_DecalTexture\>\`) \|const\|
:ref:\`🔗\<class_Decal_method_get_texture\>\`

Returns the :ref:\`Texture2D\<class_Texture2D\>\` associated with the
specified :ref:\`DecalTexture\<enum_Decal_DecalTexture\>\`. This is a
convenience method, in most cases you should access the texture
directly.

For example, instead of
`albedo_tex = $Decal.get_texture(Decal.TEXTURE_ALBEDO)`{.docutils
.literal}, use `albedo_tex = $Decal.texture_albedo`{.docutils .literal}.

One case where this is better than accessing the texture directly is
when you want to copy one Decal\'s textures to another. For example:

------------------------------------------------------------------------

\|void\| **set_texture**(type:
:ref:\`DecalTexture\<enum_Decal_DecalTexture\>\`, texture:
:ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_Decal_method_set_texture\>\`

Sets the :ref:\`Texture2D\<class_Texture2D\>\` associated with the
specified :ref:\`DecalTexture\<enum_Decal_DecalTexture\>\`. This is a
convenience method, in most cases you should access the texture
directly.

For example, instead of
`$Decal.set_texture(Decal.TEXTURE_ALBEDO, albedo_tex)`{.docutils
.literal}, use `$Decal.texture_albedo = albedo_tex`{.docutils .literal}.

One case where this is better than accessing the texture directly is
when you want to copy one Decal\'s textures to another. For example:
:::
:::::::::
::::::::::
