github_url
:   hide

# GeometryInstance3D {#class_GeometryInstance3D}

**Inherits:** [VisualInstance3D](#class_VisualInstance3D) **\<** [Node3D](#class_Node3D) **\<** [Node](#class_Node) **\<** [Object](#class_Object)

**Inherited By:** [CPUParticles3D](#class_CPUParticles3D), [CSGShape3D](#class_CSGShape3D), [GPUParticles3D](#class_GPUParticles3D), [Label3D](#class_Label3D), [MeshInstance3D](#class_MeshInstance3D), [MultiMeshInstance3D](#class_MultiMeshInstance3D), [SpriteBase3D](#class_SpriteBase3D)

Base node for geometry-based visual instances.

## Description

Base node for geometry-based visual instances. Shares some common functionality like visibility and custom materials.

## Tutorials

- [Visibility ranges (HLOD)](tutorials/3d/visibility_ranges.md)

## Properties

## Methods

------------------------------------------------------------------------

## Enumerations

::: {#enum_GeometryInstance3D_ShadowCastingSetting}
:::

enum **ShadowCastingSetting**: [🔗](#enum_GeometryInstance3D_ShadowCastingSetting)

::: {#class_GeometryInstance3D_constant_SHADOW_CASTING_SETTING_OFF}
:::

[ShadowCastingSetting](#enum_GeometryInstance3D_ShadowCastingSetting) **SHADOW_CASTING_SETTING_OFF** = `0`

Will not cast any shadows. Use this to improve performance for small geometry that is unlikely to cast noticeable shadows (such as debris).

::: {#class_GeometryInstance3D_constant_SHADOW_CASTING_SETTING_ON}
:::

[ShadowCastingSetting](#enum_GeometryInstance3D_ShadowCastingSetting) **SHADOW_CASTING_SETTING_ON** = `1`

Will cast shadows from all visible faces in the GeometryInstance3D.

Will take culling into account, so faces not being rendered will not be taken into account when shadow casting.

::: {#class_GeometryInstance3D_constant_SHADOW_CASTING_SETTING_DOUBLE_SIDED}
:::

[ShadowCastingSetting](#enum_GeometryInstance3D_ShadowCastingSetting) **SHADOW_CASTING_SETTING_DOUBLE_SIDED** = `2`

Will cast shadows from all visible faces in the GeometryInstance3D.

Will not take culling into account, so all faces will be taken into account when shadow casting.

::: {#class_GeometryInstance3D_constant_SHADOW_CASTING_SETTING_SHADOWS_ONLY}
:::

[ShadowCastingSetting](#enum_GeometryInstance3D_ShadowCastingSetting) **SHADOW_CASTING_SETTING_SHADOWS_ONLY** = `3`

Will only show the shadows casted from this object.

In other words, the actual mesh will not be visible, only the shadows casted from the mesh will be.

------------------------------------------------------------------------

::: {#enum_GeometryInstance3D_GIMode}
:::

enum **GIMode**: [🔗](#enum_GeometryInstance3D_GIMode)

::: {#class_GeometryInstance3D_constant_GI_MODE_DISABLED}
:::

[GIMode](#enum_GeometryInstance3D_GIMode) **GI_MODE_DISABLED** = `0`

Disabled global illumination mode. Use for dynamic objects that do not contribute to global illumination (such as characters). When using [VoxelGI](#class_VoxelGI) and SDFGI, the geometry will *receive* indirect lighting and reflections but the geometry will not be considered in GI baking.

::: {#class_GeometryInstance3D_constant_GI_MODE_STATIC}
:::

[GIMode](#enum_GeometryInstance3D_GIMode) **GI_MODE_STATIC** = `1`

Baked global illumination mode. Use for static objects that contribute to global illumination (such as level geometry). This GI mode is effective when using [VoxelGI](#class_VoxelGI), SDFGI and [LightmapGI](#class_LightmapGI).

::: {#class_GeometryInstance3D_constant_GI_MODE_DYNAMIC}
:::

[GIMode](#enum_GeometryInstance3D_GIMode) **GI_MODE_DYNAMIC** = `2`

Dynamic global illumination mode. Use for dynamic objects that contribute to global illumination. This GI mode is only effective when using [VoxelGI](#class_VoxelGI), but it has a higher performance impact than [GI_MODE_STATIC](#class_GeometryInstance3D_constant_GI_MODE_STATIC). When using other GI methods, this will act the same as [GI_MODE_DISABLED](#class_GeometryInstance3D_constant_GI_MODE_DISABLED). When using [LightmapGI](#class_LightmapGI), the object will receive indirect lighting using lightmap probes instead of using the baked lightmap texture.

------------------------------------------------------------------------

::: {#enum_GeometryInstance3D_LightmapScale}
:::

enum **LightmapScale**: [🔗](#enum_GeometryInstance3D_LightmapScale)

::: {#class_GeometryInstance3D_constant_LIGHTMAP_SCALE_1X}
:::

[LightmapScale](#enum_GeometryInstance3D_LightmapScale) **LIGHTMAP_SCALE_1X** = `0`

**Deprecated:** Use [gi_lightmap_texel_scale](#class_GeometryInstance3D_property_gi_lightmap_texel_scale) instead.

The standard texel density for lightmapping with [LightmapGI](#class_LightmapGI).

::: {#class_GeometryInstance3D_constant_LIGHTMAP_SCALE_2X}
:::

[LightmapScale](#enum_GeometryInstance3D_LightmapScale) **LIGHTMAP_SCALE_2X** = `1`

**Deprecated:** Use [gi_lightmap_texel_scale](#class_GeometryInstance3D_property_gi_lightmap_texel_scale) instead.

Multiplies texel density by 2× for lightmapping with [LightmapGI](#class_LightmapGI). To ensure consistency in texel density, use this when scaling a mesh by a factor between 1.5 and 3.0.

::: {#class_GeometryInstance3D_constant_LIGHTMAP_SCALE_4X}
:::

[LightmapScale](#enum_GeometryInstance3D_LightmapScale) **LIGHTMAP_SCALE_4X** = `2`

**Deprecated:** Use [gi_lightmap_texel_scale](#class_GeometryInstance3D_property_gi_lightmap_texel_scale) instead.

Multiplies texel density by 4× for lightmapping with [LightmapGI](#class_LightmapGI). To ensure consistency in texel density, use this when scaling a mesh by a factor between 3.0 and 6.0.

::: {#class_GeometryInstance3D_constant_LIGHTMAP_SCALE_8X}
:::

[LightmapScale](#enum_GeometryInstance3D_LightmapScale) **LIGHTMAP_SCALE_8X** = `3`

**Deprecated:** Use [gi_lightmap_texel_scale](#class_GeometryInstance3D_property_gi_lightmap_texel_scale) instead.

Multiplies texel density by 8× for lightmapping with [LightmapGI](#class_LightmapGI). To ensure consistency in texel density, use this when scaling a mesh by a factor greater than 6.0.

::: {#class_GeometryInstance3D_constant_LIGHTMAP_SCALE_MAX}
:::

[LightmapScale](#enum_GeometryInstance3D_LightmapScale) **LIGHTMAP_SCALE_MAX** = `4`

**Deprecated:** Use [gi_lightmap_texel_scale](#class_GeometryInstance3D_property_gi_lightmap_texel_scale) instead.

Represents the size of the [LightmapScale](#enum_GeometryInstance3D_LightmapScale) enum.

------------------------------------------------------------------------

::: {#enum_GeometryInstance3D_VisibilityRangeFadeMode}
:::

enum **VisibilityRangeFadeMode**: [🔗](#enum_GeometryInstance3D_VisibilityRangeFadeMode)

::: {#class_GeometryInstance3D_constant_VISIBILITY_RANGE_FADE_DISABLED}
:::

[VisibilityRangeFadeMode](#enum_GeometryInstance3D_VisibilityRangeFadeMode) **VISIBILITY_RANGE_FADE_DISABLED** = `0`

Will not fade itself nor its visibility dependencies, hysteresis will be used instead. This is the fastest approach to manual LOD, but it can result in noticeable LOD transitions depending on how the LOD meshes are authored. See [visibility_range_begin](#class_GeometryInstance3D_property_visibility_range_begin) and [Node3D.visibility_parent](#class_Node3D_property_visibility_parent) for more information.

::: {#class_GeometryInstance3D_constant_VISIBILITY_RANGE_FADE_SELF}
:::

[VisibilityRangeFadeMode](#enum_GeometryInstance3D_VisibilityRangeFadeMode) **VISIBILITY_RANGE_FADE_SELF** = `1`

Will fade-out itself when reaching the limits of its own visibility range. This is slower than [VISIBILITY_RANGE_FADE_DISABLED](#class_GeometryInstance3D_constant_VISIBILITY_RANGE_FADE_DISABLED), but it can provide smoother transitions. The fading range is determined by [visibility_range_begin_margin](#class_GeometryInstance3D_property_visibility_range_begin_margin) and [visibility_range_end_margin](#class_GeometryInstance3D_property_visibility_range_end_margin).

\*\*Note:\*\* Only supported when using the Forward+ rendering method. When using the Mobile or Compatibility rendering method, this mode acts like [VISIBILITY_RANGE_FADE_DISABLED](#class_GeometryInstance3D_constant_VISIBILITY_RANGE_FADE_DISABLED) but with hysteresis disabled.

::: {#class_GeometryInstance3D_constant_VISIBILITY_RANGE_FADE_DEPENDENCIES}
:::

[VisibilityRangeFadeMode](#enum_GeometryInstance3D_VisibilityRangeFadeMode) **VISIBILITY_RANGE_FADE_DEPENDENCIES** = `2`

Will fade-in its visibility dependencies (see [Node3D.visibility_parent](#class_Node3D_property_visibility_parent)) when reaching the limits of its own visibility range. This is slower than [VISIBILITY_RANGE_FADE_DISABLED](#class_GeometryInstance3D_constant_VISIBILITY_RANGE_FADE_DISABLED), but it can provide smoother transitions. The fading range is determined by [visibility_range_begin_margin](#class_GeometryInstance3D_property_visibility_range_begin_margin) and [visibility_range_end_margin](#class_GeometryInstance3D_property_visibility_range_end_margin).

\*\*Note:\*\* Only supported when using the Forward+ rendering method. When using the Mobile or Compatibility rendering method, this mode acts like [VISIBILITY_RANGE_FADE_DISABLED](#class_GeometryInstance3D_constant_VISIBILITY_RANGE_FADE_DISABLED) but with hysteresis disabled.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_GeometryInstance3D_property_cast_shadow}
:::

[ShadowCastingSetting](#enum_GeometryInstance3D_ShadowCastingSetting) **cast_shadow** = `1` [🔗](#class_GeometryInstance3D_property_cast_shadow)

- void (No return value.) **set_cast_shadows_setting**(value: [ShadowCastingSetting](#enum_GeometryInstance3D_ShadowCastingSetting))
- [ShadowCastingSetting](#enum_GeometryInstance3D_ShadowCastingSetting) **get_cast_shadows_setting**()

The mode used to cast shadows from this instance.

------------------------------------------------------------------------

::: {#class_GeometryInstance3D_property_custom_aabb}
:::

[AABB](#class_AABB) **custom_aabb** = `AABB(0, 0, 0, 0, 0, 0)` [🔗](#class_GeometryInstance3D_property_custom_aabb)

- void (No return value.) **set_custom_aabb**(value: [AABB](#class_AABB))
- [AABB](#class_AABB) **get_custom_aabb**()

Overrides the bounding box of this node with a custom one. This can be used to avoid the expensive [AABB](#class_AABB) recalculation that happens when a skeleton is used with a [MeshInstance3D](#class_MeshInstance3D) or to have precise control over the [MeshInstance3D](#class_MeshInstance3D)\'s bounding box. To use the default AABB, set value to an [AABB](#class_AABB) with all fields set to `0.0`. To avoid frustum culling, set [custom_aabb](#class_GeometryInstance3D_property_custom_aabb) to a very large AABB that covers your entire game world such as `AABB(-10000, -10000, -10000, 20000, 20000, 20000)`. To disable all forms of culling (including occlusion and layer culling), call [RenderingServer.instance_set_ignore_culling()](#class_RenderingServer_method_instance_set_ignore_culling) on the **GeometryInstance3D**\'s [RID](#class_RID).

------------------------------------------------------------------------

::: {#class_GeometryInstance3D_property_extra_cull_margin}
:::

[float](#class_float) **extra_cull_margin** = `0.0` [🔗](#class_GeometryInstance3D_property_extra_cull_margin)

- void (No return value.) **set_extra_cull_margin**(value: [float](#class_float))
- [float](#class_float) **get_extra_cull_margin**()

The extra distance added to the GeometryInstance3D\'s bounding box ([AABB](#class_AABB)) to increase its cull box.

------------------------------------------------------------------------

::: {#class_GeometryInstance3D_property_gi_lightmap_scale}
:::

[LightmapScale](#enum_GeometryInstance3D_LightmapScale) **gi_lightmap_scale** = `0` [🔗](#class_GeometryInstance3D_property_gi_lightmap_scale)

- void (No return value.) **set_lightmap_scale**(value: [LightmapScale](#enum_GeometryInstance3D_LightmapScale))
- [LightmapScale](#enum_GeometryInstance3D_LightmapScale) **get_lightmap_scale**()

**Deprecated:** Use [gi_lightmap_texel_scale](#class_GeometryInstance3D_property_gi_lightmap_texel_scale) instead.

The texel density to use for lightmapping in [LightmapGI](#class_LightmapGI).

------------------------------------------------------------------------

::: {#class_GeometryInstance3D_property_gi_lightmap_texel_scale}
:::

[float](#class_float) **gi_lightmap_texel_scale** = `1.0` [🔗](#class_GeometryInstance3D_property_gi_lightmap_texel_scale)

- void (No return value.) **set_lightmap_texel_scale**(value: [float](#class_float))
- [float](#class_float) **get_lightmap_texel_scale**()

The texel density to use for lightmapping in [LightmapGI](#class_LightmapGI). Greater scale values provide higher resolution in the lightmap, which can result in sharper shadows for lights that have both direct and indirect light baked. However, greater scale values will also increase the space taken by the mesh in the lightmap texture, which increases the memory, storage, and bake time requirements. When using a single mesh at different scales, consider adjusting this value to keep the lightmap texel density consistent across meshes.

For example, doubling [gi_lightmap_texel_scale](#class_GeometryInstance3D_property_gi_lightmap_texel_scale) doubles the lightmap texture resolution for this object *on each axis*, so it will *quadruple* the texel count.

------------------------------------------------------------------------

::: {#class_GeometryInstance3D_property_gi_mode}
:::

[GIMode](#enum_GeometryInstance3D_GIMode) **gi_mode** = `1` [🔗](#class_GeometryInstance3D_property_gi_mode)

- void (No return value.) **set_gi_mode**(value: [GIMode](#enum_GeometryInstance3D_GIMode))
- [GIMode](#enum_GeometryInstance3D_GIMode) **get_gi_mode**()

The global illumination mode to use for the whole geometry. To avoid inconsistent results, use a mode that matches the purpose of the mesh during gameplay (static/dynamic).

\*\*Note:\*\* Lights\' bake mode will also affect the global illumination rendering. See [Light3D.light_bake_mode](#class_Light3D_property_light_bake_mode).

------------------------------------------------------------------------

::: {#class_GeometryInstance3D_property_ignore_occlusion_culling}
:::

[bool](#class_bool) **ignore_occlusion_culling** = `false` [🔗](#class_GeometryInstance3D_property_ignore_occlusion_culling)

- void (No return value.) **set_ignore_occlusion_culling**(value: [bool](#class_bool))
- [bool](#class_bool) **is_ignoring_occlusion_culling**()

If `true`, disables occlusion culling for this instance. Useful for gizmos that must be rendered even when occlusion culling is in use.

\*\*Note:\*\* [ignore_occlusion_culling](#class_GeometryInstance3D_property_ignore_occlusion_culling) does not affect frustum culling (which is what happens when an object is not visible given the camera\'s angle). To avoid frustum culling, set [custom_aabb](#class_GeometryInstance3D_property_custom_aabb) to a very large AABB that covers your entire game world such as `AABB(-10000, -10000, -10000, 20000, 20000, 20000)`.

------------------------------------------------------------------------

::: {#class_GeometryInstance3D_property_lod_bias}
:::

[float](#class_float) **lod_bias** = `1.0` [🔗](#class_GeometryInstance3D_property_lod_bias)

- void (No return value.) **set_lod_bias**(value: [float](#class_float))
- [float](#class_float) **get_lod_bias**()

Changes how quickly the mesh transitions to a lower level of detail. A value of 0 will force the mesh to its lowest level of detail, a value of 1 will use the default settings, and larger values will keep the mesh in a higher level of detail at farther distances.

Useful for testing level of detail transitions in the editor.

------------------------------------------------------------------------

::: {#class_GeometryInstance3D_property_material_overlay}
:::

[Material](#class_Material) **material_overlay** [🔗](#class_GeometryInstance3D_property_material_overlay)

- void (No return value.) **set_material_overlay**(value: [Material](#class_Material))
- [Material](#class_Material) **get_material_overlay**()

The material overlay for the whole geometry.

If a material is assigned to this property, it will be rendered on top of any other active material for all the surfaces.

------------------------------------------------------------------------

::: {#class_GeometryInstance3D_property_material_override}
:::

[Material](#class_Material) **material_override** [🔗](#class_GeometryInstance3D_property_material_override)

- void (No return value.) **set_material_override**(value: [Material](#class_Material))
- [Material](#class_Material) **get_material_override**()

The material override for the whole geometry.

If a material is assigned to this property, it will be used instead of any material set in any material slot of the mesh.

------------------------------------------------------------------------

::: {#class_GeometryInstance3D_property_transparency}
:::

[float](#class_float) **transparency** = `0.0` [🔗](#class_GeometryInstance3D_property_transparency)

- void (No return value.) **set_transparency**(value: [float](#class_float))
- [float](#class_float) **get_transparency**()

The transparency applied to the whole geometry (as a multiplier of the materials\' existing transparency). `0.0` is fully opaque, while `1.0` is fully transparent. Values greater than `0.0` (exclusive) will force the geometry\'s materials to go through the transparent pipeline, which is slower to render and can exhibit rendering issues due to incorrect transparency sorting. However, unlike using a transparent material, setting [transparency](#class_GeometryInstance3D_property_transparency) to a value greater than `0.0` (exclusive) will *not* disable shadow rendering.

In spatial shaders, `1.0 - transparency` is set as the default value of the `ALPHA` built-in.

\*\*Note:\*\* [transparency](#class_GeometryInstance3D_property_transparency) is clamped between `0.0` and `1.0`, so this property cannot be used to make transparent materials more opaque than they originally are.

\*\*Note:\*\* Only supported when using the Forward+ rendering method. When using the Mobile or Compatibility rendering method, [transparency](#class_GeometryInstance3D_property_transparency) is ignored and is considered as always being `0.0`.

------------------------------------------------------------------------

::: {#class_GeometryInstance3D_property_visibility_range_begin}
:::

[float](#class_float) **visibility_range_begin** = `0.0` [🔗](#class_GeometryInstance3D_property_visibility_range_begin)

- void (No return value.) **set_visibility_range_begin**(value: [float](#class_float))
- [float](#class_float) **get_visibility_range_begin**()

Starting distance from which the GeometryInstance3D will be visible, taking [visibility_range_begin_margin](#class_GeometryInstance3D_property_visibility_range_begin_margin) into account as well. The default value of 0 is used to disable the range check.

------------------------------------------------------------------------

::: {#class_GeometryInstance3D_property_visibility_range_begin_margin}
:::

[float](#class_float) **visibility_range_begin_margin** = `0.0` [🔗](#class_GeometryInstance3D_property_visibility_range_begin_margin)

- void (No return value.) **set_visibility_range_begin_margin**(value: [float](#class_float))
- [float](#class_float) **get_visibility_range_begin_margin**()

Margin for the [visibility_range_begin](#class_GeometryInstance3D_property_visibility_range_begin) threshold. The GeometryInstance3D will only change its visibility state when it goes over or under the [visibility_range_begin](#class_GeometryInstance3D_property_visibility_range_begin) threshold by this amount.

If [visibility_range_fade_mode](#class_GeometryInstance3D_property_visibility_range_fade_mode) is [VISIBILITY_RANGE_FADE_DISABLED](#class_GeometryInstance3D_constant_VISIBILITY_RANGE_FADE_DISABLED), this acts as a hysteresis distance. If [visibility_range_fade_mode](#class_GeometryInstance3D_property_visibility_range_fade_mode) is [VISIBILITY_RANGE_FADE_SELF](#class_GeometryInstance3D_constant_VISIBILITY_RANGE_FADE_SELF) or [VISIBILITY_RANGE_FADE_DEPENDENCIES](#class_GeometryInstance3D_constant_VISIBILITY_RANGE_FADE_DEPENDENCIES), this acts as a fade transition distance and must be set to a value greater than `0.0` for the effect to be noticeable.

------------------------------------------------------------------------

::: {#class_GeometryInstance3D_property_visibility_range_end}
:::

[float](#class_float) **visibility_range_end** = `0.0` [🔗](#class_GeometryInstance3D_property_visibility_range_end)

- void (No return value.) **set_visibility_range_end**(value: [float](#class_float))
- [float](#class_float) **get_visibility_range_end**()

Distance from which the GeometryInstance3D will be hidden, taking [visibility_range_end_margin](#class_GeometryInstance3D_property_visibility_range_end_margin) into account as well. The default value of 0 is used to disable the range check.

------------------------------------------------------------------------

::: {#class_GeometryInstance3D_property_visibility_range_end_margin}
:::

[float](#class_float) **visibility_range_end_margin** = `0.0` [🔗](#class_GeometryInstance3D_property_visibility_range_end_margin)

- void (No return value.) **set_visibility_range_end_margin**(value: [float](#class_float))
- [float](#class_float) **get_visibility_range_end_margin**()

Margin for the [visibility_range_end](#class_GeometryInstance3D_property_visibility_range_end) threshold. The GeometryInstance3D will only change its visibility state when it goes over or under the [visibility_range_end](#class_GeometryInstance3D_property_visibility_range_end) threshold by this amount.

If [visibility_range_fade_mode](#class_GeometryInstance3D_property_visibility_range_fade_mode) is [VISIBILITY_RANGE_FADE_DISABLED](#class_GeometryInstance3D_constant_VISIBILITY_RANGE_FADE_DISABLED), this acts as a hysteresis distance. If [visibility_range_fade_mode](#class_GeometryInstance3D_property_visibility_range_fade_mode) is [VISIBILITY_RANGE_FADE_SELF](#class_GeometryInstance3D_constant_VISIBILITY_RANGE_FADE_SELF) or [VISIBILITY_RANGE_FADE_DEPENDENCIES](#class_GeometryInstance3D_constant_VISIBILITY_RANGE_FADE_DEPENDENCIES), this acts as a fade transition distance and must be set to a value greater than `0.0` for the effect to be noticeable.

------------------------------------------------------------------------

::: {#class_GeometryInstance3D_property_visibility_range_fade_mode}
:::

[VisibilityRangeFadeMode](#enum_GeometryInstance3D_VisibilityRangeFadeMode) **visibility_range_fade_mode** = `0` [🔗](#class_GeometryInstance3D_property_visibility_range_fade_mode)

- void (No return value.) **set_visibility_range_fade_mode**(value: [VisibilityRangeFadeMode](#enum_GeometryInstance3D_VisibilityRangeFadeMode))
- [VisibilityRangeFadeMode](#enum_GeometryInstance3D_VisibilityRangeFadeMode) **get_visibility_range_fade_mode**()

Controls which instances will be faded when approaching the limits of the visibility range.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_GeometryInstance3D_method_get_instance_shader_parameter}
:::

[Variant](#class_Variant) **get_instance_shader_parameter**(name: [StringName](#class_StringName)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_GeometryInstance3D_method_get_instance_shader_parameter)

Get the value of a shader parameter as set on this instance.

------------------------------------------------------------------------

::: {#class_GeometryInstance3D_method_set_instance_shader_parameter}
:::

void (No return value.) **set_instance_shader_parameter**(name: [StringName](#class_StringName), value: [Variant](#class_Variant)) [🔗](#class_GeometryInstance3D_method_set_instance_shader_parameter)

Set the value of a shader uniform for this instance only ([per-instance uniform](../tutorials/shaders/shader_reference/shading_language.html#per-instance-uniforms)). See also [ShaderMaterial.set_shader_parameter()](#class_ShaderMaterial_method_set_shader_parameter) to assign a uniform on all instances using the same [ShaderMaterial](#class_ShaderMaterial).

\*\*Note:\*\* For a shader uniform to be assignable on a per-instance basis, it *must* be defined with `instance uniform ...` rather than `uniform ...` in the shader code.

\*\*Note:\*\* `name` is case-sensitive and must match the name of the uniform in the code exactly (not the capitalized name in the inspector).

\*\*Note:\*\* Per-instance shader uniforms are only available in Spatial and CanvasItem shaders, but not for Fog, Sky, or Particles shaders.
