::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#basematerial3d .section}
[]{#class-basematerial3d}

# BaseMaterial3D

**Inherits:** :ref:\`Material\<class_Material\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`ORMMaterial3D\<class_ORMMaterial3D\>\`,
:ref:\`StandardMaterial3D\<class_StandardMaterial3D\>\`

Abstract base class for defining the 3D rendering properties of meshes.

::: {#description .classref-introduction-group .section}
## Description

This class serves as a default material with a wide variety of rendering
features and properties without the need to write shader code. See the
tutorial below for details.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Standard Material 3D and ORM Material 3D
  \<../tutorials/3d/standard_material_3d\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------- -----------------------------------------
  :ref:\`Color\<class_Color\>\`                                         :ref:\`albedo_color\<class_BaseMaterial3D_property_albedo_color\>\`                                                     `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`albedo_texture\<class_BaseMaterial3D_property_albedo_texture\>\`                                                  
  :ref:\`bool\<class_bool\>\`                                           :ref:\`albedo_texture_force_srgb\<class_BaseMaterial3D_property_albedo_texture_force_srgb\>\`                           `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`albedo_texture_msdf\<class_BaseMaterial3D_property_albedo_texture_msdf\>\`                                       `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`alpha_antialiasing_edge\<class_BaseMaterial3D_property_alpha_antialiasing_edge\>\`                                
  :ref:\`AlphaAntiAliasing\<enum_BaseMaterial3D_AlphaAntiAliasing\>\`   :ref:\`alpha_antialiasing_mode\<class_BaseMaterial3D_property_alpha_antialiasing_mode\>\`                                
  :ref:\`float\<class_float\>\`                                         :ref:\`alpha_hash_scale\<class_BaseMaterial3D_property_alpha_hash_scale\>\`                                              
  :ref:\`float\<class_float\>\`                                         :ref:\`alpha_scissor_threshold\<class_BaseMaterial3D_property_alpha_scissor_threshold\>\`                                
  :ref:\`float\<class_float\>\`                                         :ref:\`anisotropy\<class_BaseMaterial3D_property_anisotropy\>\`                                                         `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`anisotropy_enabled\<class_BaseMaterial3D_property_anisotropy_enabled\>\`                                         `false`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`anisotropy_flowmap\<class_BaseMaterial3D_property_anisotropy_flowmap\>\`                                          
  :ref:\`bool\<class_bool\>\`                                           :ref:\`ao_enabled\<class_BaseMaterial3D_property_ao_enabled\>\`                                                         `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`ao_light_affect\<class_BaseMaterial3D_property_ao_light_affect\>\`                                               `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`ao_on_uv2\<class_BaseMaterial3D_property_ao_on_uv2\>\`                                                           `false`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`ao_texture\<class_BaseMaterial3D_property_ao_texture\>\`                                                          
  :ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`         :ref:\`ao_texture_channel\<class_BaseMaterial3D_property_ao_texture_channel\>\`                                         `0`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`                                         :ref:\`backlight\<class_BaseMaterial3D_property_backlight\>\`                                                           `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`backlight_enabled\<class_BaseMaterial3D_property_backlight_enabled\>\`                                           `false`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`backlight_texture\<class_BaseMaterial3D_property_backlight_texture\>\`                                            
  :ref:\`bool\<class_bool\>\`                                           :ref:\`bent_normal_enabled\<class_BaseMaterial3D_property_bent_normal_enabled\>\`                                       `false`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`bent_normal_texture\<class_BaseMaterial3D_property_bent_normal_texture\>\`                                        
  :ref:\`bool\<class_bool\>\`                                           :ref:\`billboard_keep_scale\<class_BaseMaterial3D_property_billboard_keep_scale\>\`                                     `false`{.docutils .literal}
  :ref:\`BillboardMode\<enum_BaseMaterial3D_BillboardMode\>\`           :ref:\`billboard_mode\<class_BaseMaterial3D_property_billboard_mode\>\`                                                 `0`{.docutils .literal}
  :ref:\`BlendMode\<enum_BaseMaterial3D_BlendMode\>\`                   :ref:\`blend_mode\<class_BaseMaterial3D_property_blend_mode\>\`                                                         `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`clearcoat\<class_BaseMaterial3D_property_clearcoat\>\`                                                           `1.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`clearcoat_enabled\<class_BaseMaterial3D_property_clearcoat_enabled\>\`                                           `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`clearcoat_roughness\<class_BaseMaterial3D_property_clearcoat_roughness\>\`                                       `0.5`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`clearcoat_texture\<class_BaseMaterial3D_property_clearcoat_texture\>\`                                            
  :ref:\`CullMode\<enum_BaseMaterial3D_CullMode\>\`                     :ref:\`cull_mode\<class_BaseMaterial3D_property_cull_mode\>\`                                                           `0`{.docutils .literal}
  :ref:\`DepthDrawMode\<enum_BaseMaterial3D_DepthDrawMode\>\`           :ref:\`depth_draw_mode\<class_BaseMaterial3D_property_depth_draw_mode\>\`                                               `0`{.docutils .literal}
  :ref:\`DepthTest\<enum_BaseMaterial3D_DepthTest\>\`                   :ref:\`depth_test\<class_BaseMaterial3D_property_depth_test\>\`                                                         `0`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`detail_albedo\<class_BaseMaterial3D_property_detail_albedo\>\`                                                    
  :ref:\`BlendMode\<enum_BaseMaterial3D_BlendMode\>\`                   :ref:\`detail_blend_mode\<class_BaseMaterial3D_property_detail_blend_mode\>\`                                           `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`detail_enabled\<class_BaseMaterial3D_property_detail_enabled\>\`                                                 `false`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`detail_mask\<class_BaseMaterial3D_property_detail_mask\>\`                                                        
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`detail_normal\<class_BaseMaterial3D_property_detail_normal\>\`                                                    
  :ref:\`DetailUV\<enum_BaseMaterial3D_DetailUV\>\`                     :ref:\`detail_uv_layer\<class_BaseMaterial3D_property_detail_uv_layer\>\`                                               `0`{.docutils .literal}
  :ref:\`DiffuseMode\<enum_BaseMaterial3D_DiffuseMode\>\`               :ref:\`diffuse_mode\<class_BaseMaterial3D_property_diffuse_mode\>\`                                                     `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`disable_ambient_light\<class_BaseMaterial3D_property_disable_ambient_light\>\`                                   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`disable_fog\<class_BaseMaterial3D_property_disable_fog\>\`                                                       `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`disable_receive_shadows\<class_BaseMaterial3D_property_disable_receive_shadows\>\`                               `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`disable_specular_occlusion\<class_BaseMaterial3D_property_disable_specular_occlusion\>\`                         `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`distance_fade_max_distance\<class_BaseMaterial3D_property_distance_fade_max_distance\>\`                         `10.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`distance_fade_min_distance\<class_BaseMaterial3D_property_distance_fade_min_distance\>\`                         `0.0`{.docutils .literal}
  :ref:\`DistanceFadeMode\<enum_BaseMaterial3D_DistanceFadeMode\>\`     :ref:\`distance_fade_mode\<class_BaseMaterial3D_property_distance_fade_mode\>\`                                         `0`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`                                         :ref:\`emission\<class_BaseMaterial3D_property_emission\>\`                                                             `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`emission_enabled\<class_BaseMaterial3D_property_emission_enabled\>\`                                             `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`emission_energy_multiplier\<class_BaseMaterial3D_property_emission_energy_multiplier\>\`                         `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`emission_intensity\<class_BaseMaterial3D_property_emission_intensity\>\`                                          
  :ref:\`bool\<class_bool\>\`                                           :ref:\`emission_on_uv2\<class_BaseMaterial3D_property_emission_on_uv2\>\`                                               `false`{.docutils .literal}
  :ref:\`EmissionOperator\<enum_BaseMaterial3D_EmissionOperator\>\`     :ref:\`emission_operator\<class_BaseMaterial3D_property_emission_operator\>\`                                           `0`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`emission_texture\<class_BaseMaterial3D_property_emission_texture\>\`                                              
  :ref:\`bool\<class_bool\>\`                                           :ref:\`fixed_size\<class_BaseMaterial3D_property_fixed_size\>\`                                                         `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`fov_override\<class_BaseMaterial3D_property_fov_override\>\`                                                     `75.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`grow\<class_BaseMaterial3D_property_grow\>\`                                                                     `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`grow_amount\<class_BaseMaterial3D_property_grow_amount\>\`                                                       `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`heightmap_deep_parallax\<class_BaseMaterial3D_property_heightmap_deep_parallax\>\`                               `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`heightmap_enabled\<class_BaseMaterial3D_property_heightmap_enabled\>\`                                           `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`heightmap_flip_binormal\<class_BaseMaterial3D_property_heightmap_flip_binormal\>\`                               `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`heightmap_flip_tangent\<class_BaseMaterial3D_property_heightmap_flip_tangent\>\`                                 `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`heightmap_flip_texture\<class_BaseMaterial3D_property_heightmap_flip_texture\>\`                                 `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                             :ref:\`heightmap_max_layers\<class_BaseMaterial3D_property_heightmap_max_layers\>\`                                      
  :ref:\`int\<class_int\>\`                                             :ref:\`heightmap_min_layers\<class_BaseMaterial3D_property_heightmap_min_layers\>\`                                      
  :ref:\`float\<class_float\>\`                                         :ref:\`heightmap_scale\<class_BaseMaterial3D_property_heightmap_scale\>\`                                               `5.0`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`heightmap_texture\<class_BaseMaterial3D_property_heightmap_texture\>\`                                            
  :ref:\`float\<class_float\>\`                                         :ref:\`metallic\<class_BaseMaterial3D_property_metallic\>\`                                                             `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`metallic_specular\<class_BaseMaterial3D_property_metallic_specular\>\`                                           `0.5`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`metallic_texture\<class_BaseMaterial3D_property_metallic_texture\>\`                                              
  :ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`         :ref:\`metallic_texture_channel\<class_BaseMaterial3D_property_metallic_texture_channel\>\`                             `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`msdf_outline_size\<class_BaseMaterial3D_property_msdf_outline_size\>\`                                           `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`msdf_pixel_range\<class_BaseMaterial3D_property_msdf_pixel_range\>\`                                             `4.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`no_depth_test\<class_BaseMaterial3D_property_no_depth_test\>\`                                                   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`normal_enabled\<class_BaseMaterial3D_property_normal_enabled\>\`                                                 `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`normal_scale\<class_BaseMaterial3D_property_normal_scale\>\`                                                     `1.0`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`normal_texture\<class_BaseMaterial3D_property_normal_texture\>\`                                                  
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`orm_texture\<class_BaseMaterial3D_property_orm_texture\>\`                                                        
  :ref:\`int\<class_int\>\`                                             :ref:\`particles_anim_h_frames\<class_BaseMaterial3D_property_particles_anim_h_frames\>\`                                
  :ref:\`bool\<class_bool\>\`                                           :ref:\`particles_anim_loop\<class_BaseMaterial3D_property_particles_anim_loop\>\`                                        
  :ref:\`int\<class_int\>\`                                             :ref:\`particles_anim_v_frames\<class_BaseMaterial3D_property_particles_anim_v_frames\>\`                                
  :ref:\`float\<class_float\>\`                                         :ref:\`point_size\<class_BaseMaterial3D_property_point_size\>\`                                                         `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`proximity_fade_distance\<class_BaseMaterial3D_property_proximity_fade_distance\>\`                               `1.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`proximity_fade_enabled\<class_BaseMaterial3D_property_proximity_fade_enabled\>\`                                 `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`refraction_enabled\<class_BaseMaterial3D_property_refraction_enabled\>\`                                         `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`refraction_scale\<class_BaseMaterial3D_property_refraction_scale\>\`                                             `0.05`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`refraction_texture\<class_BaseMaterial3D_property_refraction_texture\>\`                                          
  :ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`         :ref:\`refraction_texture_channel\<class_BaseMaterial3D_property_refraction_texture_channel\>\`                         `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`rim\<class_BaseMaterial3D_property_rim\>\`                                                                       `1.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`rim_enabled\<class_BaseMaterial3D_property_rim_enabled\>\`                                                       `false`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`rim_texture\<class_BaseMaterial3D_property_rim_texture\>\`                                                        
  :ref:\`float\<class_float\>\`                                         :ref:\`rim_tint\<class_BaseMaterial3D_property_rim_tint\>\`                                                             `0.5`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`roughness\<class_BaseMaterial3D_property_roughness\>\`                                                           `1.0`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`roughness_texture\<class_BaseMaterial3D_property_roughness_texture\>\`                                            
  :ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`         :ref:\`roughness_texture_channel\<class_BaseMaterial3D_property_roughness_texture_channel\>\`                           `0`{.docutils .literal}
  :ref:\`ShadingMode\<enum_BaseMaterial3D_ShadingMode\>\`               :ref:\`shading_mode\<class_BaseMaterial3D_property_shading_mode\>\`                                                     `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`shadow_to_opacity\<class_BaseMaterial3D_property_shadow_to_opacity\>\`                                           `false`{.docutils .literal}
  :ref:\`SpecularMode\<enum_BaseMaterial3D_SpecularMode\>\`             :ref:\`specular_mode\<class_BaseMaterial3D_property_specular_mode\>\`                                                   `0`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`                                         :ref:\`stencil_color\<class_BaseMaterial3D_property_stencil_color\>\`                                                   `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`StencilCompare\<enum_BaseMaterial3D_StencilCompare\>\`         :ref:\`stencil_compare\<class_BaseMaterial3D_property_stencil_compare\>\`                                               `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                             :ref:\`stencil_flags\<class_BaseMaterial3D_property_stencil_flags\>\`                                                   `0`{.docutils .literal}
  :ref:\`StencilMode\<enum_BaseMaterial3D_StencilMode\>\`               :ref:\`stencil_mode\<class_BaseMaterial3D_property_stencil_mode\>\`                                                     `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`stencil_outline_thickness\<class_BaseMaterial3D_property_stencil_outline_thickness\>\`                           `0.01`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                             :ref:\`stencil_reference\<class_BaseMaterial3D_property_stencil_reference\>\`                                           `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`subsurf_scatter_enabled\<class_BaseMaterial3D_property_subsurf_scatter_enabled\>\`                               `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`subsurf_scatter_skin_mode\<class_BaseMaterial3D_property_subsurf_scatter_skin_mode\>\`                           `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`subsurf_scatter_strength\<class_BaseMaterial3D_property_subsurf_scatter_strength\>\`                             `0.0`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`subsurf_scatter_texture\<class_BaseMaterial3D_property_subsurf_scatter_texture\>\`                                
  :ref:\`float\<class_float\>\`                                         :ref:\`subsurf_scatter_transmittance_boost\<class_BaseMaterial3D_property_subsurf_scatter_transmittance_boost\>\`       `0.0`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`                                         :ref:\`subsurf_scatter_transmittance_color\<class_BaseMaterial3D_property_subsurf_scatter_transmittance_color\>\`       `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`subsurf_scatter_transmittance_depth\<class_BaseMaterial3D_property_subsurf_scatter_transmittance_depth\>\`       `0.1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`subsurf_scatter_transmittance_enabled\<class_BaseMaterial3D_property_subsurf_scatter_transmittance_enabled\>\`   `false`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                 :ref:\`subsurf_scatter_transmittance_texture\<class_BaseMaterial3D_property_subsurf_scatter_transmittance_texture\>\`    
  :ref:\`TextureFilter\<enum_BaseMaterial3D_TextureFilter\>\`           :ref:\`texture_filter\<class_BaseMaterial3D_property_texture_filter\>\`                                                 `3`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`texture_repeat\<class_BaseMaterial3D_property_texture_repeat\>\`                                                 `true`{.docutils .literal}
  :ref:\`Transparency\<enum_BaseMaterial3D_Transparency\>\`             :ref:\`transparency\<class_BaseMaterial3D_property_transparency\>\`                                                     `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`use_fov_override\<class_BaseMaterial3D_property_use_fov_override\>\`                                             `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`use_particle_trails\<class_BaseMaterial3D_property_use_particle_trails\>\`                                       `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`use_point_size\<class_BaseMaterial3D_property_use_point_size\>\`                                                 `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`use_z_clip_scale\<class_BaseMaterial3D_property_use_z_clip_scale\>\`                                             `false`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                                     :ref:\`uv1_offset\<class_BaseMaterial3D_property_uv1_offset\>\`                                                         `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                                     :ref:\`uv1_scale\<class_BaseMaterial3D_property_uv1_scale\>\`                                                           `Vector3(1, 1, 1)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`uv1_triplanar\<class_BaseMaterial3D_property_uv1_triplanar\>\`                                                   `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`uv1_triplanar_sharpness\<class_BaseMaterial3D_property_uv1_triplanar_sharpness\>\`                               `1.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`uv1_world_triplanar\<class_BaseMaterial3D_property_uv1_world_triplanar\>\`                                       `false`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                                     :ref:\`uv2_offset\<class_BaseMaterial3D_property_uv2_offset\>\`                                                         `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                                     :ref:\`uv2_scale\<class_BaseMaterial3D_property_uv2_scale\>\`                                                           `Vector3(1, 1, 1)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`uv2_triplanar\<class_BaseMaterial3D_property_uv2_triplanar\>\`                                                   `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`uv2_triplanar_sharpness\<class_BaseMaterial3D_property_uv2_triplanar_sharpness\>\`                               `1.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`uv2_world_triplanar\<class_BaseMaterial3D_property_uv2_world_triplanar\>\`                                       `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`vertex_color_is_srgb\<class_BaseMaterial3D_property_vertex_color_is_srgb\>\`                                     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`vertex_color_use_as_albedo\<class_BaseMaterial3D_property_vertex_color_use_as_albedo\>\`                         `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`z_clip_scale\<class_BaseMaterial3D_property_z_clip_scale\>\`                                                     `1.0`{.docutils .literal}
  --------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------- -----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`             :ref:\`get_feature\<class_BaseMaterial3D_method_get_feature\>\`(feature: :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`             :ref:\`get_flag\<class_BaseMaterial3D_method_get_flag\>\`(flag: :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`get_texture\<class_BaseMaterial3D_method_get_texture\>\`(param: :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|
  \|void\|                                :ref:\`set_feature\<class_BaseMaterial3D_method_set_feature\>\`(feature: :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                :ref:\`set_flag\<class_BaseMaterial3D_method_set_flag\>\`(flag: :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                :ref:\`set_texture\<class_BaseMaterial3D_method_set_texture\>\`(param: :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture: :ref:\`Texture2D\<class_Texture2D\>\`)
  --------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **TextureParam**: :ref:\`🔗\<enum_BaseMaterial3D_TextureParam\>\`

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_ALBEDO** = `0`{.docutils .literal}

Texture specifying per-pixel color.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_METALLIC** = `1`{.docutils .literal}

Texture specifying per-pixel metallic value.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_ROUGHNESS** = `2`{.docutils .literal}

Texture specifying per-pixel roughness value.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_EMISSION** = `3`{.docutils .literal}

Texture specifying per-pixel emission color.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_NORMAL** = `4`{.docutils .literal}

Texture specifying per-pixel normal vector.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_BENT_NORMAL** = `18`{.docutils .literal}

Texture specifying per-pixel bent normal vector.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_RIM** = `5`{.docutils .literal}

Texture specifying per-pixel rim value.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_CLEARCOAT** = `6`{.docutils .literal}

Texture specifying per-pixel clearcoat value.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_FLOWMAP** = `7`{.docutils .literal}

Texture specifying per-pixel flowmap direction for use with
:ref:\`anisotropy\<class_BaseMaterial3D_property_anisotropy\>\`.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_AMBIENT_OCCLUSION** = `8`{.docutils .literal}

Texture specifying per-pixel ambient occlusion value.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_HEIGHTMAP** = `9`{.docutils .literal}

Texture specifying per-pixel height.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_SUBSURFACE_SCATTERING** = `10`{.docutils .literal}

Texture specifying per-pixel subsurface scattering.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_SUBSURFACE_TRANSMITTANCE** = `11`{.docutils .literal}

Texture specifying per-pixel transmittance for subsurface scattering.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_BACKLIGHT** = `12`{.docutils .literal}

Texture specifying per-pixel backlight color.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_REFRACTION** = `13`{.docutils .literal}

Texture specifying per-pixel refraction strength.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_DETAIL_MASK** = `14`{.docutils .literal}

Texture specifying per-pixel detail mask blending value.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_DETAIL_ALBEDO** = `15`{.docutils .literal}

Texture specifying per-pixel detail color.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_DETAIL_NORMAL** = `16`{.docutils .literal}

Texture specifying per-pixel detail normal.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_ORM** = `17`{.docutils .literal}

Texture holding ambient occlusion, roughness, and metallic.

:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`
**TEXTURE_MAX** = `19`{.docutils .literal}

Represents the size of the
:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\` enum.

------------------------------------------------------------------------

enum **TextureFilter**: :ref:\`🔗\<enum_BaseMaterial3D_TextureFilter\>\`

:ref:\`TextureFilter\<enum_BaseMaterial3D_TextureFilter\>\`
**TEXTURE_FILTER_NEAREST** = `0`{.docutils .literal}

The texture filter reads from the nearest pixel only. This makes the
texture look pixelated from up close, and grainy from a distance (due to
mipmaps not being sampled).

:ref:\`TextureFilter\<enum_BaseMaterial3D_TextureFilter\>\`
**TEXTURE_FILTER_LINEAR** = `1`{.docutils .literal}

The texture filter blends between the nearest 4 pixels. This makes the
texture look smooth from up close, and grainy from a distance (due to
mipmaps not being sampled).

:ref:\`TextureFilter\<enum_BaseMaterial3D_TextureFilter\>\`
**TEXTURE_FILTER_NEAREST_WITH_MIPMAPS** = `2`{.docutils .literal}

The texture filter reads from the nearest pixel and blends between the
nearest 2 mipmaps (or uses the nearest mipmap if
:ref:\`ProjectSettings.rendering/textures/default_filters/use_nearest_mipmap_filter\<class_ProjectSettings_property_rendering/textures/default_filters/use_nearest_mipmap_filter\>\`
is `true`{.docutils .literal}). This makes the texture look pixelated
from up close, and smooth from a distance.

:ref:\`TextureFilter\<enum_BaseMaterial3D_TextureFilter\>\`
**TEXTURE_FILTER_LINEAR_WITH_MIPMAPS** = `3`{.docutils .literal}

The texture filter blends between the nearest 4 pixels and between the
nearest 2 mipmaps (or uses the nearest mipmap if
:ref:\`ProjectSettings.rendering/textures/default_filters/use_nearest_mipmap_filter\<class_ProjectSettings_property_rendering/textures/default_filters/use_nearest_mipmap_filter\>\`
is `true`{.docutils .literal}). This makes the texture look smooth from
up close, and smooth from a distance.

:ref:\`TextureFilter\<enum_BaseMaterial3D_TextureFilter\>\`
**TEXTURE_FILTER_NEAREST_WITH_MIPMAPS_ANISOTROPIC** = `4`{.docutils
.literal}

The texture filter reads from the nearest pixel and blends between 2
mipmaps (or uses the nearest mipmap if
:ref:\`ProjectSettings.rendering/textures/default_filters/use_nearest_mipmap_filter\<class_ProjectSettings_property_rendering/textures/default_filters/use_nearest_mipmap_filter\>\`
is `true`{.docutils .literal}) based on the angle between the surface
and the camera view. This makes the texture look pixelated from up
close, and smooth from a distance. Anisotropic filtering improves
texture quality on surfaces that are almost in line with the camera, but
is slightly slower. The anisotropic filtering level can be changed by
adjusting
:ref:\`ProjectSettings.rendering/textures/default_filters/anisotropic_filtering_level\<class_ProjectSettings_property_rendering/textures/default_filters/anisotropic_filtering_level\>\`.

:ref:\`TextureFilter\<enum_BaseMaterial3D_TextureFilter\>\`
**TEXTURE_FILTER_LINEAR_WITH_MIPMAPS_ANISOTROPIC** = `5`{.docutils
.literal}

The texture filter blends between the nearest 4 pixels and blends
between 2 mipmaps (or uses the nearest mipmap if
:ref:\`ProjectSettings.rendering/textures/default_filters/use_nearest_mipmap_filter\<class_ProjectSettings_property_rendering/textures/default_filters/use_nearest_mipmap_filter\>\`
is `true`{.docutils .literal}) based on the angle between the surface
and the camera view. This makes the texture look smooth from up close,
and smooth from a distance. Anisotropic filtering improves texture
quality on surfaces that are almost in line with the camera, but is
slightly slower. The anisotropic filtering level can be changed by
adjusting
:ref:\`ProjectSettings.rendering/textures/default_filters/anisotropic_filtering_level\<class_ProjectSettings_property_rendering/textures/default_filters/anisotropic_filtering_level\>\`.

:ref:\`TextureFilter\<enum_BaseMaterial3D_TextureFilter\>\`
**TEXTURE_FILTER_MAX** = `6`{.docutils .literal}

Represents the size of the
:ref:\`TextureFilter\<enum_BaseMaterial3D_TextureFilter\>\` enum.

------------------------------------------------------------------------

enum **DetailUV**: :ref:\`🔗\<enum_BaseMaterial3D_DetailUV\>\`

:ref:\`DetailUV\<enum_BaseMaterial3D_DetailUV\>\` **DETAIL_UV_1** =
`0`{.docutils .literal}

Use `UV`{.docutils .literal} with the detail texture.

:ref:\`DetailUV\<enum_BaseMaterial3D_DetailUV\>\` **DETAIL_UV_2** =
`1`{.docutils .literal}

Use `UV2`{.docutils .literal} with the detail texture.

------------------------------------------------------------------------

enum **Transparency**: :ref:\`🔗\<enum_BaseMaterial3D_Transparency\>\`

:ref:\`Transparency\<enum_BaseMaterial3D_Transparency\>\`
**TRANSPARENCY_DISABLED** = `0`{.docutils .literal}

The material will not use transparency. This is the fastest to render.

:ref:\`Transparency\<enum_BaseMaterial3D_Transparency\>\`
**TRANSPARENCY_ALPHA** = `1`{.docutils .literal}

The material will use the texture\'s alpha values for transparency. This
is the slowest to render, and disables shadow casting.

:ref:\`Transparency\<enum_BaseMaterial3D_Transparency\>\`
**TRANSPARENCY_ALPHA_SCISSOR** = `2`{.docutils .literal}

The material will cut off all values below a threshold, the rest will
remain opaque. The opaque portions will be rendered in the depth
prepass. This is faster to render than alpha blending, but slower than
opaque rendering. This also supports casting shadows.

:ref:\`Transparency\<enum_BaseMaterial3D_Transparency\>\`
**TRANSPARENCY_ALPHA_HASH** = `3`{.docutils .literal}

The material will cut off all values below a spatially-deterministic
threshold, the rest will remain opaque. This is faster to render than
alpha blending, but slower than opaque rendering. This also supports
casting shadows. Alpha hashing is suited for hair rendering.

:ref:\`Transparency\<enum_BaseMaterial3D_Transparency\>\`
**TRANSPARENCY_ALPHA_DEPTH_PRE_PASS** = `4`{.docutils .literal}

The material will use the texture\'s alpha value for transparency, but
will discard fragments with an alpha of less than 0.99 during the depth
prepass and fragments with an alpha less than 0.1 during the shadow
pass. This also supports casting shadows.

:ref:\`Transparency\<enum_BaseMaterial3D_Transparency\>\`
**TRANSPARENCY_MAX** = `5`{.docutils .literal}

Represents the size of the
:ref:\`Transparency\<enum_BaseMaterial3D_Transparency\>\` enum.

------------------------------------------------------------------------

enum **ShadingMode**: :ref:\`🔗\<enum_BaseMaterial3D_ShadingMode\>\`

:ref:\`ShadingMode\<enum_BaseMaterial3D_ShadingMode\>\`
**SHADING_MODE_UNSHADED** = `0`{.docutils .literal}

The object will not receive shadows. This is the fastest to render, but
it disables all interactions with lights.

:ref:\`ShadingMode\<enum_BaseMaterial3D_ShadingMode\>\`
**SHADING_MODE_PER_PIXEL** = `1`{.docutils .literal}

The object will be shaded per pixel. Useful for realistic shading
effects.

:ref:\`ShadingMode\<enum_BaseMaterial3D_ShadingMode\>\`
**SHADING_MODE_PER_VERTEX** = `2`{.docutils .literal}

The object will be shaded per vertex. Useful when you want cheaper
shaders and do not care about visual quality.

:ref:\`ShadingMode\<enum_BaseMaterial3D_ShadingMode\>\`
**SHADING_MODE_MAX** = `3`{.docutils .literal}

Represents the size of the
:ref:\`ShadingMode\<enum_BaseMaterial3D_ShadingMode\>\` enum.

------------------------------------------------------------------------

enum **Feature**: :ref:\`🔗\<enum_BaseMaterial3D_Feature\>\`

:ref:\`Feature\<enum_BaseMaterial3D_Feature\>\` **FEATURE_EMISSION** =
`0`{.docutils .literal}

Constant for setting
:ref:\`emission_enabled\<class_BaseMaterial3D_property_emission_enabled\>\`.

:ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`
**FEATURE_NORMAL_MAPPING** = `1`{.docutils .literal}

Constant for setting
:ref:\`normal_enabled\<class_BaseMaterial3D_property_normal_enabled\>\`.

:ref:\`Feature\<enum_BaseMaterial3D_Feature\>\` **FEATURE_RIM** =
`2`{.docutils .literal}

Constant for setting
:ref:\`rim_enabled\<class_BaseMaterial3D_property_rim_enabled\>\`.

:ref:\`Feature\<enum_BaseMaterial3D_Feature\>\` **FEATURE_CLEARCOAT** =
`3`{.docutils .literal}

Constant for setting
:ref:\`clearcoat_enabled\<class_BaseMaterial3D_property_clearcoat_enabled\>\`.

:ref:\`Feature\<enum_BaseMaterial3D_Feature\>\` **FEATURE_ANISOTROPY** =
`4`{.docutils .literal}

Constant for setting
:ref:\`anisotropy_enabled\<class_BaseMaterial3D_property_anisotropy_enabled\>\`.

:ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`
**FEATURE_AMBIENT_OCCLUSION** = `5`{.docutils .literal}

Constant for setting
:ref:\`ao_enabled\<class_BaseMaterial3D_property_ao_enabled\>\`.

:ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`
**FEATURE_HEIGHT_MAPPING** = `6`{.docutils .literal}

Constant for setting
:ref:\`heightmap_enabled\<class_BaseMaterial3D_property_heightmap_enabled\>\`.

:ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`
**FEATURE_SUBSURFACE_SCATTERING** = `7`{.docutils .literal}

Constant for setting
:ref:\`subsurf_scatter_enabled\<class_BaseMaterial3D_property_subsurf_scatter_enabled\>\`.

:ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`
**FEATURE_SUBSURFACE_TRANSMITTANCE** = `8`{.docutils .literal}

Constant for setting
:ref:\`subsurf_scatter_transmittance_enabled\<class_BaseMaterial3D_property_subsurf_scatter_transmittance_enabled\>\`.

:ref:\`Feature\<enum_BaseMaterial3D_Feature\>\` **FEATURE_BACKLIGHT** =
`9`{.docutils .literal}

Constant for setting
:ref:\`backlight_enabled\<class_BaseMaterial3D_property_backlight_enabled\>\`.

:ref:\`Feature\<enum_BaseMaterial3D_Feature\>\` **FEATURE_REFRACTION** =
`10`{.docutils .literal}

Constant for setting
:ref:\`refraction_enabled\<class_BaseMaterial3D_property_refraction_enabled\>\`.

:ref:\`Feature\<enum_BaseMaterial3D_Feature\>\` **FEATURE_DETAIL** =
`11`{.docutils .literal}

Constant for setting
:ref:\`detail_enabled\<class_BaseMaterial3D_property_detail_enabled\>\`.

:ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`
**FEATURE_BENT_NORMAL_MAPPING** = `12`{.docutils .literal}

Constant for setting
:ref:\`bent_normal_enabled\<class_BaseMaterial3D_property_bent_normal_enabled\>\`.

:ref:\`Feature\<enum_BaseMaterial3D_Feature\>\` **FEATURE_MAX** =
`13`{.docutils .literal}

Represents the size of the
:ref:\`Feature\<enum_BaseMaterial3D_Feature\>\` enum.

------------------------------------------------------------------------

enum **BlendMode**: :ref:\`🔗\<enum_BaseMaterial3D_BlendMode\>\`

:ref:\`BlendMode\<enum_BaseMaterial3D_BlendMode\>\` **BLEND_MODE_MIX** =
`0`{.docutils .literal}

Default blend mode. The color of the object is blended over the
background based on the object\'s alpha value.

:ref:\`BlendMode\<enum_BaseMaterial3D_BlendMode\>\` **BLEND_MODE_ADD** =
`1`{.docutils .literal}

The color of the object is added to the background.

:ref:\`BlendMode\<enum_BaseMaterial3D_BlendMode\>\` **BLEND_MODE_SUB** =
`2`{.docutils .literal}

The color of the object is subtracted from the background.

:ref:\`BlendMode\<enum_BaseMaterial3D_BlendMode\>\` **BLEND_MODE_MUL** =
`3`{.docutils .literal}

The color of the object is multiplied by the background.

:ref:\`BlendMode\<enum_BaseMaterial3D_BlendMode\>\`
**BLEND_MODE_PREMULT_ALPHA** = `4`{.docutils .literal}

The color of the object is added to the background and the alpha channel
is used to mask out the background. This is effectively a hybrid of the
blend mix and add modes, useful for effects like fire where you want the
flame to add but the smoke to mix. By default, this works with unshaded
materials using premultiplied textures. For shaded materials, use the
`PREMUL_ALPHA_FACTOR`{.docutils .literal} built-in so that lighting can
be modulated as well.

------------------------------------------------------------------------

enum **AlphaAntiAliasing**:
:ref:\`🔗\<enum_BaseMaterial3D_AlphaAntiAliasing\>\`

:ref:\`AlphaAntiAliasing\<enum_BaseMaterial3D_AlphaAntiAliasing\>\`
**ALPHA_ANTIALIASING_OFF** = `0`{.docutils .literal}

Disables Alpha AntiAliasing for the material.

:ref:\`AlphaAntiAliasing\<enum_BaseMaterial3D_AlphaAntiAliasing\>\`
**ALPHA_ANTIALIASING_ALPHA_TO_COVERAGE** = `1`{.docutils .literal}

Enables AlphaToCoverage. Alpha values in the material are passed to the
AntiAliasing sample mask.

:ref:\`AlphaAntiAliasing\<enum_BaseMaterial3D_AlphaAntiAliasing\>\`
**ALPHA_ANTIALIASING_ALPHA_TO_COVERAGE_AND_TO_ONE** = `2`{.docutils
.literal}

Enables AlphaToCoverage and forces all non-zero alpha values to
`1`{.docutils .literal}. Alpha values in the material are passed to the
AntiAliasing sample mask.

------------------------------------------------------------------------

enum **DepthDrawMode**: :ref:\`🔗\<enum_BaseMaterial3D_DepthDrawMode\>\`

:ref:\`DepthDrawMode\<enum_BaseMaterial3D_DepthDrawMode\>\`
**DEPTH_DRAW_OPAQUE_ONLY** = `0`{.docutils .literal}

Default depth draw mode. Depth is drawn only for opaque objects during
the opaque prepass (if any) and during the opaque pass.

:ref:\`DepthDrawMode\<enum_BaseMaterial3D_DepthDrawMode\>\`
**DEPTH_DRAW_ALWAYS** = `1`{.docutils .literal}

Objects will write to depth during the opaque and the transparent
passes. Transparent objects that are close to the camera may obscure
other transparent objects behind them.

**Note:** This does not influence whether transparent objects are
included in the depth prepass or not. For that, see
:ref:\`Transparency\<enum_BaseMaterial3D_Transparency\>\`.

:ref:\`DepthDrawMode\<enum_BaseMaterial3D_DepthDrawMode\>\`
**DEPTH_DRAW_DISABLED** = `2`{.docutils .literal}

Objects will not write their depth to the depth buffer, even during the
depth prepass (if enabled).

------------------------------------------------------------------------

enum **DepthTest**: :ref:\`🔗\<enum_BaseMaterial3D_DepthTest\>\`

:ref:\`DepthTest\<enum_BaseMaterial3D_DepthTest\>\`
**DEPTH_TEST_DEFAULT** = `0`{.docutils .literal}

Depth test will discard the pixel if it is behind other pixels.

:ref:\`DepthTest\<enum_BaseMaterial3D_DepthTest\>\`
**DEPTH_TEST_INVERTED** = `1`{.docutils .literal}

Depth test will discard the pixel if it is in front of other pixels.
Useful for stencil effects.

------------------------------------------------------------------------

enum **CullMode**: :ref:\`🔗\<enum_BaseMaterial3D_CullMode\>\`

:ref:\`CullMode\<enum_BaseMaterial3D_CullMode\>\` **CULL_BACK** =
`0`{.docutils .literal}

Default cull mode. The back of the object is culled when not visible.
Back face triangles will be culled when facing the camera. This results
in only the front side of triangles being drawn. For closed-surface
meshes, this means that only the exterior of the mesh will be visible.

:ref:\`CullMode\<enum_BaseMaterial3D_CullMode\>\` **CULL_FRONT** =
`1`{.docutils .literal}

Front face triangles will be culled when facing the camera. This results
in only the back side of triangles being drawn. For closed-surface
meshes, this means that the interior of the mesh will be drawn instead
of the exterior.

:ref:\`CullMode\<enum_BaseMaterial3D_CullMode\>\` **CULL_DISABLED** =
`2`{.docutils .literal}

No face culling is performed; both the front face and back face will be
visible.

------------------------------------------------------------------------

enum **Flags**: :ref:\`🔗\<enum_BaseMaterial3D_Flags\>\`

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\` **FLAG_DISABLE_DEPTH_TEST**
= `0`{.docutils .literal}

Disables the depth test, so this object is drawn on top of all others
drawn before it. This puts the object in the transparent draw pass where
it is sorted based on distance to camera. Objects drawn after it in the
draw order may cover it. This also disables writing to depth.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`
**FLAG_ALBEDO_FROM_VERTEX_COLOR** = `1`{.docutils .literal}

Set `ALBEDO`{.docutils .literal} to the per-vertex color specified in
the mesh.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\` **FLAG_SRGB_VERTEX_COLOR** =
`2`{.docutils .literal}

Vertex colors are considered to be stored in nonlinear sRGB encoding and
are converted to linear encoding during rendering. See also
:ref:\`vertex_color_is_srgb\<class_BaseMaterial3D_property_vertex_color_is_srgb\>\`.

**Note:** Only effective when using the Forward+ and Mobile rendering
methods.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\` **FLAG_USE_POINT_SIZE** =
`3`{.docutils .literal}

Uses point size to alter the size of primitive points. Also changes the
albedo texture lookup to use `POINT_COORD`{.docutils .literal} instead
of `UV`{.docutils .literal}.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\` **FLAG_FIXED_SIZE** =
`4`{.docutils .literal}

Object is scaled by depth so that it always appears the same size on
screen.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`
**FLAG_BILLBOARD_KEEP_SCALE** = `5`{.docutils .literal}

Shader will keep the scale set for the mesh. Otherwise the scale is lost
when billboarding. Only applies when
:ref:\`billboard_mode\<class_BaseMaterial3D_property_billboard_mode\>\`
is
:ref:\`BILLBOARD_ENABLED\<class_BaseMaterial3D_constant_BILLBOARD_ENABLED\>\`.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\` **FLAG_UV1_USE_TRIPLANAR** =
`6`{.docutils .literal}

Use triplanar texture lookup for all texture lookups that would normally
use `UV`{.docutils .literal}.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\` **FLAG_UV2_USE_TRIPLANAR** =
`7`{.docutils .literal}

Use triplanar texture lookup for all texture lookups that would normally
use `UV2`{.docutils .literal}.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`
**FLAG_UV1_USE_WORLD_TRIPLANAR** = `8`{.docutils .literal}

Use triplanar texture lookup for all texture lookups that would normally
use `UV`{.docutils .literal}.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`
**FLAG_UV2_USE_WORLD_TRIPLANAR** = `9`{.docutils .literal}

Use triplanar texture lookup for all texture lookups that would normally
use `UV2`{.docutils .literal}.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\` **FLAG_AO_ON_UV2** =
`10`{.docutils .literal}

Use `UV2`{.docutils .literal} coordinates to look up from the
:ref:\`ao_texture\<class_BaseMaterial3D_property_ao_texture\>\`.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\` **FLAG_EMISSION_ON_UV2** =
`11`{.docutils .literal}

Use `UV2`{.docutils .literal} coordinates to look up from the
:ref:\`emission_texture\<class_BaseMaterial3D_property_emission_texture\>\`.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`
**FLAG_ALBEDO_TEXTURE_FORCE_SRGB** = `12`{.docutils .literal}

Forces the shader to convert albedo from nonlinear sRGB encoding to
linear encoding. See also
:ref:\`albedo_texture_force_srgb\<class_BaseMaterial3D_property_albedo_texture_force_srgb\>\`.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`
**FLAG_DONT_RECEIVE_SHADOWS** = `13`{.docutils .literal}

Disables receiving shadows from other objects.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`
**FLAG_DISABLE_AMBIENT_LIGHT** = `14`{.docutils .literal}

Disables receiving ambient light.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`
**FLAG_USE_SHADOW_TO_OPACITY** = `15`{.docutils .literal}

Enables the shadow to opacity feature.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\` **FLAG_USE_TEXTURE_REPEAT**
= `16`{.docutils .literal}

Enables the texture to repeat when UV coordinates are outside the 0-1
range. If using one of the linear filtering modes, this can result in
artifacts at the edges of a texture when the sampler filters across the
edges of the texture.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\` **FLAG_INVERT_HEIGHTMAP** =
`17`{.docutils .literal}

Invert values read from a depth texture to convert them to height values
(heightmap).

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`
**FLAG_SUBSURFACE_MODE_SKIN** = `18`{.docutils .literal}

Enables the skin mode for subsurface scattering which is used to improve
the look of subsurface scattering when used for human skin.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`
**FLAG_PARTICLE_TRAILS_MODE** = `19`{.docutils .literal}

Enables parts of the shader required for
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\` trails to function. This
also requires using a mesh with appropriate skinning, such as
:ref:\`RibbonTrailMesh\<class_RibbonTrailMesh\>\` or
:ref:\`TubeTrailMesh\<class_TubeTrailMesh\>\`. Enabling this feature
outside of materials used in
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\` meshes will break
material rendering.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\` **FLAG_ALBEDO_TEXTURE_MSDF**
= `20`{.docutils .literal}

Enables multichannel signed distance field rendering shader.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\` **FLAG_DISABLE_FOG** =
`21`{.docutils .literal}

Disables receiving depth-based or volumetric fog.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`
**FLAG_DISABLE_SPECULAR_OCCLUSION** = `22`{.docutils .literal}

Disables specular occlusion.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\` **FLAG_USE_Z_CLIP_SCALE** =
`23`{.docutils .literal}

Enables using
:ref:\`z_clip_scale\<class_BaseMaterial3D_property_z_clip_scale\>\`.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\` **FLAG_USE_FOV_OVERRIDE** =
`24`{.docutils .literal}

Enables using
:ref:\`fov_override\<class_BaseMaterial3D_property_fov_override\>\`.

:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\` **FLAG_MAX** =
`25`{.docutils .literal}

Represents the size of the :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`
enum.

------------------------------------------------------------------------

enum **DiffuseMode**: :ref:\`🔗\<enum_BaseMaterial3D_DiffuseMode\>\`

:ref:\`DiffuseMode\<enum_BaseMaterial3D_DiffuseMode\>\`
**DIFFUSE_BURLEY** = `0`{.docutils .literal}

Default diffuse scattering algorithm.

:ref:\`DiffuseMode\<enum_BaseMaterial3D_DiffuseMode\>\`
**DIFFUSE_LAMBERT** = `1`{.docutils .literal}

Diffuse scattering ignores roughness.

:ref:\`DiffuseMode\<enum_BaseMaterial3D_DiffuseMode\>\`
**DIFFUSE_LAMBERT_WRAP** = `2`{.docutils .literal}

Extends Lambert to cover more than 90 degrees when roughness increases.

:ref:\`DiffuseMode\<enum_BaseMaterial3D_DiffuseMode\>\` **DIFFUSE_TOON**
= `3`{.docutils .literal}

Uses a hard cut for lighting, with smoothing affected by roughness.

------------------------------------------------------------------------

enum **SpecularMode**: :ref:\`🔗\<enum_BaseMaterial3D_SpecularMode\>\`

:ref:\`SpecularMode\<enum_BaseMaterial3D_SpecularMode\>\`
**SPECULAR_SCHLICK_GGX** = `0`{.docutils .literal}

Default specular blob.

**Note:** Forward+ uses multiscattering for more accurate reflections,
although the impact of multiscattering is more noticeable on rough
metallic surfaces than on smooth, non-metallic surfaces.

**Note:** Mobile and Compatibility don\'t perform multiscattering for
performance reasons. Instead, they perform single scattering, which
means rough metallic surfaces may look slightly darker than intended.

:ref:\`SpecularMode\<enum_BaseMaterial3D_SpecularMode\>\`
**SPECULAR_TOON** = `1`{.docutils .literal}

Toon blob which changes size based on roughness.

:ref:\`SpecularMode\<enum_BaseMaterial3D_SpecularMode\>\`
**SPECULAR_DISABLED** = `2`{.docutils .literal}

No specular blob. This is slightly faster to render than other specular
modes.

------------------------------------------------------------------------

enum **BillboardMode**: :ref:\`🔗\<enum_BaseMaterial3D_BillboardMode\>\`

:ref:\`BillboardMode\<enum_BaseMaterial3D_BillboardMode\>\`
**BILLBOARD_DISABLED** = `0`{.docutils .literal}

Billboard mode is disabled.

:ref:\`BillboardMode\<enum_BaseMaterial3D_BillboardMode\>\`
**BILLBOARD_ENABLED** = `1`{.docutils .literal}

The object\'s Z axis will always face the camera.

:ref:\`BillboardMode\<enum_BaseMaterial3D_BillboardMode\>\`
**BILLBOARD_FIXED_Y** = `2`{.docutils .literal}

The object\'s X axis will always face the camera.

:ref:\`BillboardMode\<enum_BaseMaterial3D_BillboardMode\>\`
**BILLBOARD_PARTICLES** = `3`{.docutils .literal}

Used for particle systems when assigned to
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\` and
:ref:\`CPUParticles3D\<class_CPUParticles3D\>\` nodes (flipbook
animation). Enables `particles_anim_*`{.docutils .literal} properties.

The
:ref:\`ParticleProcessMaterial.anim_speed_min\<class_ParticleProcessMaterial_property_anim_speed_min\>\`
or
:ref:\`CPUParticles3D.anim_speed_min\<class_CPUParticles3D_property_anim_speed_min\>\`
should also be set to a value bigger than zero for the animation to
play.

------------------------------------------------------------------------

enum **TextureChannel**:
:ref:\`🔗\<enum_BaseMaterial3D_TextureChannel\>\`

:ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`
**TEXTURE_CHANNEL_RED** = `0`{.docutils .literal}

Used to read from the red channel of a texture.

:ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`
**TEXTURE_CHANNEL_GREEN** = `1`{.docutils .literal}

Used to read from the green channel of a texture.

:ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`
**TEXTURE_CHANNEL_BLUE** = `2`{.docutils .literal}

Used to read from the blue channel of a texture.

:ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`
**TEXTURE_CHANNEL_ALPHA** = `3`{.docutils .literal}

Used to read from the alpha channel of a texture.

:ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`
**TEXTURE_CHANNEL_GRAYSCALE** = `4`{.docutils .literal}

Used to read from the linear (non-perceptual) average of the red, green
and blue channels of a texture.

------------------------------------------------------------------------

enum **EmissionOperator**:
:ref:\`🔗\<enum_BaseMaterial3D_EmissionOperator\>\`

:ref:\`EmissionOperator\<enum_BaseMaterial3D_EmissionOperator\>\`
**EMISSION_OP_ADD** = `0`{.docutils .literal}

Adds the emission color to the color from the emission texture.

:ref:\`EmissionOperator\<enum_BaseMaterial3D_EmissionOperator\>\`
**EMISSION_OP_MULTIPLY** = `1`{.docutils .literal}

Multiplies the emission color by the color from the emission texture.

------------------------------------------------------------------------

enum **DistanceFadeMode**:
:ref:\`🔗\<enum_BaseMaterial3D_DistanceFadeMode\>\`

:ref:\`DistanceFadeMode\<enum_BaseMaterial3D_DistanceFadeMode\>\`
**DISTANCE_FADE_DISABLED** = `0`{.docutils .literal}

Do not use distance fade.

:ref:\`DistanceFadeMode\<enum_BaseMaterial3D_DistanceFadeMode\>\`
**DISTANCE_FADE_PIXEL_ALPHA** = `1`{.docutils .literal}

Smoothly fades the object out based on each pixel\'s distance from the
camera using the alpha channel.

:ref:\`DistanceFadeMode\<enum_BaseMaterial3D_DistanceFadeMode\>\`
**DISTANCE_FADE_PIXEL_DITHER** = `2`{.docutils .literal}

Smoothly fades the object out based on each pixel\'s distance from the
camera using a dithering approach. Dithering discards pixels based on a
set pattern to smoothly fade without enabling transparency. On certain
hardware, this can be faster than
:ref:\`DISTANCE_FADE_PIXEL_ALPHA\<class_BaseMaterial3D_constant_DISTANCE_FADE_PIXEL_ALPHA\>\`.

:ref:\`DistanceFadeMode\<enum_BaseMaterial3D_DistanceFadeMode\>\`
**DISTANCE_FADE_OBJECT_DITHER** = `3`{.docutils .literal}

Smoothly fades the object out based on the object\'s distance from the
camera using a dithering approach. Dithering discards pixels based on a
set pattern to smoothly fade without enabling transparency. On certain
hardware, this can be faster than
:ref:\`DISTANCE_FADE_PIXEL_ALPHA\<class_BaseMaterial3D_constant_DISTANCE_FADE_PIXEL_ALPHA\>\`
and
:ref:\`DISTANCE_FADE_PIXEL_DITHER\<class_BaseMaterial3D_constant_DISTANCE_FADE_PIXEL_DITHER\>\`.

------------------------------------------------------------------------

enum **StencilMode**: :ref:\`🔗\<enum_BaseMaterial3D_StencilMode\>\`

:ref:\`StencilMode\<enum_BaseMaterial3D_StencilMode\>\`
**STENCIL_MODE_DISABLED** = `0`{.docutils .literal}

Disables stencil operations.

:ref:\`StencilMode\<enum_BaseMaterial3D_StencilMode\>\`
**STENCIL_MODE_OUTLINE** = `1`{.docutils .literal}

Stencil preset which applies an outline to the object.

**Note:** Requires a
:ref:\`Material.next_pass\<class_Material_property_next_pass\>\`
material which will be automatically applied. Any manual changes made to
:ref:\`Material.next_pass\<class_Material_property_next_pass\>\` will be
lost when the stencil properties are modified or the scene is reloaded.
To safely apply a
:ref:\`Material.next_pass\<class_Material_property_next_pass\>\`
material on a material that uses stencil presets, use
:ref:\`GeometryInstance3D.material_overlay\<class_GeometryInstance3D_property_material_overlay\>\`
instead.

:ref:\`StencilMode\<enum_BaseMaterial3D_StencilMode\>\`
**STENCIL_MODE_XRAY** = `2`{.docutils .literal}

Stencil preset which shows a silhouette of the object behind walls.

**Note:** Requires a
:ref:\`Material.next_pass\<class_Material_property_next_pass\>\`
material which will be automatically applied. Any manual changes made to
:ref:\`Material.next_pass\<class_Material_property_next_pass\>\` will be
lost when the stencil properties are modified or the scene is reloaded.
To safely apply a
:ref:\`Material.next_pass\<class_Material_property_next_pass\>\`
material on a material that uses stencil presets, use
:ref:\`GeometryInstance3D.material_overlay\<class_GeometryInstance3D_property_material_overlay\>\`
instead.

:ref:\`StencilMode\<enum_BaseMaterial3D_StencilMode\>\`
**STENCIL_MODE_CUSTOM** = `3`{.docutils .literal}

Enables stencil operations without a preset.

------------------------------------------------------------------------

enum **StencilFlags**: :ref:\`🔗\<enum_BaseMaterial3D_StencilFlags\>\`

:ref:\`StencilFlags\<enum_BaseMaterial3D_StencilFlags\>\`
**STENCIL_FLAG_READ** = `1`{.docutils .literal}

The material will only be rendered where it passes a stencil comparison
with existing stencil buffer values.

:ref:\`StencilFlags\<enum_BaseMaterial3D_StencilFlags\>\`
**STENCIL_FLAG_WRITE** = `2`{.docutils .literal}

The material will write the reference value to the stencil buffer where
it passes the depth test.

:ref:\`StencilFlags\<enum_BaseMaterial3D_StencilFlags\>\`
**STENCIL_FLAG_WRITE_DEPTH_FAIL** = `4`{.docutils .literal}

The material will write the reference value to the stencil buffer where
it fails the depth test.

------------------------------------------------------------------------

enum **StencilCompare**:
:ref:\`🔗\<enum_BaseMaterial3D_StencilCompare\>\`

:ref:\`StencilCompare\<enum_BaseMaterial3D_StencilCompare\>\`
**STENCIL_COMPARE_ALWAYS** = `0`{.docutils .literal}

Always passes the stencil test.

:ref:\`StencilCompare\<enum_BaseMaterial3D_StencilCompare\>\`
**STENCIL_COMPARE_LESS** = `1`{.docutils .literal}

Passes the stencil test when the reference value is less than the
existing stencil value.

:ref:\`StencilCompare\<enum_BaseMaterial3D_StencilCompare\>\`
**STENCIL_COMPARE_EQUAL** = `2`{.docutils .literal}

Passes the stencil test when the reference value is equal to the
existing stencil value.

:ref:\`StencilCompare\<enum_BaseMaterial3D_StencilCompare\>\`
**STENCIL_COMPARE_LESS_OR_EQUAL** = `3`{.docutils .literal}

Passes the stencil test when the reference value is less than or equal
to the existing stencil value.

:ref:\`StencilCompare\<enum_BaseMaterial3D_StencilCompare\>\`
**STENCIL_COMPARE_GREATER** = `4`{.docutils .literal}

Passes the stencil test when the reference value is greater than the
existing stencil value.

:ref:\`StencilCompare\<enum_BaseMaterial3D_StencilCompare\>\`
**STENCIL_COMPARE_NOT_EQUAL** = `5`{.docutils .literal}

Passes the stencil test when the reference value is not equal to the
existing stencil value.

:ref:\`StencilCompare\<enum_BaseMaterial3D_StencilCompare\>\`
**STENCIL_COMPARE_GREATER_OR_EQUAL** = `6`{.docutils .literal}

Passes the stencil test when the reference value is greater than or
equal to the existing stencil value.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Color\<class_Color\>\` **albedo_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_albedo_color\>\`

- \|void\| **set_albedo**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_albedo**()

The material\'s base color.

**Note:** If
:ref:\`detail_enabled\<class_BaseMaterial3D_property_detail_enabled\>\`
is `true`{.docutils .literal} and a
:ref:\`detail_albedo\<class_BaseMaterial3D_property_detail_albedo\>\`
texture is specified,
:ref:\`albedo_color\<class_BaseMaterial3D_property_albedo_color\>\` will
*not* modulate the detail texture. This can be used to color partial
areas of a material by not specifying an albedo texture and using a
transparent
:ref:\`detail_albedo\<class_BaseMaterial3D_property_detail_albedo\>\`
texture instead.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **albedo_texture**
:ref:\`🔗\<class_BaseMaterial3D_property_albedo_texture\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

Texture to multiply by
:ref:\`albedo_color\<class_BaseMaterial3D_property_albedo_color\>\`.
Used for basic texturing of objects.

If the texture appears unexpectedly too dark or too bright, check
:ref:\`albedo_texture_force_srgb\<class_BaseMaterial3D_property_albedo_texture_force_srgb\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **albedo_texture_force_srgb** =
`false`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_albedo_texture_force_srgb\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, forces a conversion of the
:ref:\`albedo_texture\<class_BaseMaterial3D_property_albedo_texture\>\`
from nonlinear sRGB encoding to linear encoding. See also
:ref:\`vertex_color_is_srgb\<class_BaseMaterial3D_property_vertex_color_is_srgb\>\`.

This should only be enabled when needed (typically when using a
:ref:\`ViewportTexture\<class_ViewportTexture\>\` as
:ref:\`albedo_texture\<class_BaseMaterial3D_property_albedo_texture\>\`).
If
:ref:\`albedo_texture_force_srgb\<class_BaseMaterial3D_property_albedo_texture_force_srgb\>\`
is `true`{.docutils .literal} when it shouldn\'t be, the texture will
appear to be too dark. If
:ref:\`albedo_texture_force_srgb\<class_BaseMaterial3D_property_albedo_texture_force_srgb\>\`
is `false`{.docutils .literal} when it shouldn\'t be, the texture will
appear to be too bright.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **albedo_texture_msdf** = `false`{.docutils
.literal}
:ref:\`🔗\<class_BaseMaterial3D_property_albedo_texture_msdf\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

Enables multichannel signed distance field rendering shader. Use
:ref:\`msdf_pixel_range\<class_BaseMaterial3D_property_msdf_pixel_range\>\`
and
:ref:\`msdf_outline_size\<class_BaseMaterial3D_property_msdf_outline_size\>\`
to configure MSDF parameters.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **alpha_antialiasing_edge**
:ref:\`🔗\<class_BaseMaterial3D_property_alpha_antialiasing_edge\>\`

- \|void\| **set_alpha_antialiasing_edge**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_alpha_antialiasing_edge**()

Threshold at which antialiasing will be applied on the alpha channel.

------------------------------------------------------------------------

:ref:\`AlphaAntiAliasing\<enum_BaseMaterial3D_AlphaAntiAliasing\>\`
**alpha_antialiasing_mode**
:ref:\`🔗\<class_BaseMaterial3D_property_alpha_antialiasing_mode\>\`

- \|void\| **set_alpha_antialiasing**(value:
  :ref:\`AlphaAntiAliasing\<enum_BaseMaterial3D_AlphaAntiAliasing\>\`)
- :ref:\`AlphaAntiAliasing\<enum_BaseMaterial3D_AlphaAntiAliasing\>\`
  **get_alpha_antialiasing**()

The type of alpha antialiasing to apply.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **alpha_hash_scale**
:ref:\`🔗\<class_BaseMaterial3D_property_alpha_hash_scale\>\`

- \|void\| **set_alpha_hash_scale**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_alpha_hash_scale**()

The hashing scale for Alpha Hash. Recommended values between
`0`{.docutils .literal} and `2`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **alpha_scissor_threshold**
:ref:\`🔗\<class_BaseMaterial3D_property_alpha_scissor_threshold\>\`

- \|void\| **set_alpha_scissor_threshold**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_alpha_scissor_threshold**()

Threshold at which the alpha scissor will discard values. Higher values
will result in more pixels being discarded. If the material becomes too
opaque at a distance, try increasing
:ref:\`alpha_scissor_threshold\<class_BaseMaterial3D_property_alpha_scissor_threshold\>\`.
If the material disappears at a distance, try decreasing
:ref:\`alpha_scissor_threshold\<class_BaseMaterial3D_property_alpha_scissor_threshold\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **anisotropy** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_anisotropy\>\`

- \|void\| **set_anisotropy**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_anisotropy**()

The strength of the anisotropy effect. This is multiplied by
:ref:\`anisotropy_flowmap\<class_BaseMaterial3D_property_anisotropy_flowmap\>\`\'s
alpha channel if a texture is defined there and the texture contains an
alpha channel.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **anisotropy_enabled** = `false`{.docutils
.literal}
:ref:\`🔗\<class_BaseMaterial3D_property_anisotropy_enabled\>\`

- \|void\| **set_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`) \|const\|

If `true`{.docutils .literal}, anisotropy is enabled. Anisotropy changes
the shape of the specular blob and aligns it to tangent space. This is
useful for brushed aluminum and hair reflections.

**Note:** Mesh tangents are needed for anisotropy to work. If the mesh
does not contain tangents, the anisotropy effect will appear broken.

**Note:** Material anisotropy should not to be confused with anisotropic
texture filtering, which can be enabled by setting
:ref:\`texture_filter\<class_BaseMaterial3D_property_texture_filter\>\`
to
:ref:\`TEXTURE_FILTER_LINEAR_WITH_MIPMAPS_ANISOTROPIC\<class_BaseMaterial3D_constant_TEXTURE_FILTER_LINEAR_WITH_MIPMAPS_ANISOTROPIC\>\`.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **anisotropy_flowmap**
:ref:\`🔗\<class_BaseMaterial3D_property_anisotropy_flowmap\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

Texture that offsets the tangent map for anisotropy calculations and
optionally controls the anisotropy effect (if an alpha channel is
present). The flowmap texture is expected to be a derivative map, with
the red channel representing distortion on the X axis and green channel
representing distortion on the Y axis. Values below 0.5 will result in
negative distortion, whereas values above 0.5 will result in positive
distortion.

If present, the texture\'s alpha channel will be used to multiply the
strength of the
:ref:\`anisotropy\<class_BaseMaterial3D_property_anisotropy\>\` effect.
Fully opaque pixels will keep the anisotropy effect\'s original strength
while fully transparent pixels will disable the anisotropy effect
entirely. The flowmap texture\'s blue channel is ignored.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **ao_enabled** = `false`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_ao_enabled\>\`

- \|void\| **set_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`) \|const\|

If `true`{.docutils .literal}, ambient occlusion is enabled. Ambient
occlusion darkens areas based on the
:ref:\`ao_texture\<class_BaseMaterial3D_property_ao_texture\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **ao_light_affect** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_ao_light_affect\>\`

- \|void\| **set_ao_light_affect**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_ao_light_affect**()

Amount that ambient occlusion affects lighting from lights. If
`0`{.docutils .literal}, ambient occlusion only affects ambient light.
If `1`{.docutils .literal}, ambient occlusion affects lights just as
much as it affects ambient light. This can be used to impact the
strength of the ambient occlusion effect, but typically looks
unrealistic.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **ao_on_uv2** = `false`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_ao_on_uv2\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, use `UV2`{.docutils .literal} coordinates
to look up from the
:ref:\`ao_texture\<class_BaseMaterial3D_property_ao_texture\>\`.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **ao_texture**
:ref:\`🔗\<class_BaseMaterial3D_property_ao_texture\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

Texture that defines the amount of ambient occlusion for a given point
on the object.

------------------------------------------------------------------------

:ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`
**ao_texture_channel** = `0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_ao_texture_channel\>\`

- \|void\| **set_ao_texture_channel**(value:
  :ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`)
- :ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`
  **get_ao_texture_channel**()

Specifies the channel of the
:ref:\`ao_texture\<class_BaseMaterial3D_property_ao_texture\>\` in which
the ambient occlusion information is stored. This is useful when you
store the information for multiple effects in a single texture. For
example if you stored metallic in the red channel, roughness in the
blue, and ambient occlusion in the green you could reduce the number of
textures you use.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **backlight** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_backlight\>\`

- \|void\| **set_backlight**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_backlight**()

The color used by the backlight effect. Represents the light passing
through an object.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **backlight_enabled** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_backlight_enabled\>\`

- \|void\| **set_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`) \|const\|

If `true`{.docutils .literal}, the backlight effect is enabled. See also
:ref:\`subsurf_scatter_transmittance_enabled\<class_BaseMaterial3D_property_subsurf_scatter_transmittance_enabled\>\`.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **backlight_texture**
:ref:\`🔗\<class_BaseMaterial3D_property_backlight_texture\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

Texture used to control the backlight effect per-pixel. Added to
:ref:\`backlight\<class_BaseMaterial3D_property_backlight\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **bent_normal_enabled** = `false`{.docutils
.literal}
:ref:\`🔗\<class_BaseMaterial3D_property_bent_normal_enabled\>\`

- \|void\| **set_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`) \|const\|

If `true`{.docutils .literal}, the bent normal map is enabled. This
allows for more accurate indirect lighting and specular occlusion.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **bent_normal_texture**
:ref:\`🔗\<class_BaseMaterial3D_property_bent_normal_texture\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

Texture that specifies the average direction of incoming ambient light
at a given pixel. The
:ref:\`bent_normal_texture\<class_BaseMaterial3D_property_bent_normal_texture\>\`
only uses the red and green channels; the blue and alpha channels are
ignored. The normal read from
:ref:\`bent_normal_texture\<class_BaseMaterial3D_property_bent_normal_texture\>\`
is oriented around the surface normal provided by the
:ref:\`Mesh\<class_Mesh\>\`.

**Note:** A bent normal map is different from a regular normal map. When
baking a bent normal map make sure to use **a cosine distribution** for
the bent normal map to work correctly.

**Note:** The mesh must have both normals and tangents defined in its
vertex data. Otherwise, the shading produced by the bent normal map will
not look correct. If creating geometry with
:ref:\`SurfaceTool\<class_SurfaceTool\>\`, you can use
:ref:\`SurfaceTool.generate_normals()\<class_SurfaceTool_method_generate_normals\>\`
and
:ref:\`SurfaceTool.generate_tangents()\<class_SurfaceTool_method_generate_tangents\>\`
to automatically generate normals and tangents respectively.

**Note:** Godot expects the bent normal map to use X+, Y+, and Z+
coordinates. See [this
page](http://wiki.polycount.com/wiki/Normal_Map_Technical_Details#Common_Swizzle_Coordinates){.reference
.external} for a comparison of normal map coordinates expected by
popular engines.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **billboard_keep_scale** = `false`{.docutils
.literal}
:ref:\`🔗\<class_BaseMaterial3D_property_billboard_keep_scale\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, the shader will keep the scale set for
the mesh. Otherwise, the scale is lost when billboarding. Only applies
when
:ref:\`billboard_mode\<class_BaseMaterial3D_property_billboard_mode\>\`
is not
:ref:\`BILLBOARD_DISABLED\<class_BaseMaterial3D_constant_BILLBOARD_DISABLED\>\`.

------------------------------------------------------------------------

:ref:\`BillboardMode\<enum_BaseMaterial3D_BillboardMode\>\`
**billboard_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_billboard_mode\>\`

- \|void\| **set_billboard_mode**(value:
  :ref:\`BillboardMode\<enum_BaseMaterial3D_BillboardMode\>\`)
- :ref:\`BillboardMode\<enum_BaseMaterial3D_BillboardMode\>\`
  **get_billboard_mode**()

Controls how the object faces the camera.

**Note:** Billboard mode is not suitable for VR because the left-right
vector of the camera is not horizontal when the screen is attached to
your head instead of on the table. See [GitHub issue
#41567](https://github.com/godotengine/godot/issues/41567){.reference
.external} for details.

------------------------------------------------------------------------

:ref:\`BlendMode\<enum_BaseMaterial3D_BlendMode\>\` **blend_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_blend_mode\>\`

- \|void\| **set_blend_mode**(value:
  :ref:\`BlendMode\<enum_BaseMaterial3D_BlendMode\>\`)
- :ref:\`BlendMode\<enum_BaseMaterial3D_BlendMode\>\`
  **get_blend_mode**()

The material\'s blend mode.

**Note:** Values other than `Mix`{.docutils .literal} force the object
into the transparent pipeline.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **clearcoat** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_clearcoat\>\`

- \|void\| **set_clearcoat**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_clearcoat**()

Sets the strength of the clearcoat effect. Setting to `0`{.docutils
.literal} looks the same as disabling the clearcoat effect.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **clearcoat_enabled** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_clearcoat_enabled\>\`

- \|void\| **set_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`) \|const\|

If `true`{.docutils .literal}, clearcoat rendering is enabled. Adds a
secondary transparent pass to the lighting calculation resulting in an
added specular blob. This makes materials appear as if they have a clear
layer on them that can be either glossy or rough.

**Note:** Clearcoat rendering is not visible if the material\'s
:ref:\`shading_mode\<class_BaseMaterial3D_property_shading_mode\>\` is
:ref:\`SHADING_MODE_UNSHADED\<class_BaseMaterial3D_constant_SHADING_MODE_UNSHADED\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **clearcoat_roughness** = `0.5`{.docutils
.literal}
:ref:\`🔗\<class_BaseMaterial3D_property_clearcoat_roughness\>\`

- \|void\| **set_clearcoat_roughness**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_clearcoat_roughness**()

Sets the roughness of the clearcoat pass. A higher value results in a
rougher clearcoat while a lower value results in a smoother clearcoat.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **clearcoat_texture**
:ref:\`🔗\<class_BaseMaterial3D_property_clearcoat_texture\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

Texture that defines the strength of the clearcoat effect and the
glossiness of the clearcoat. Strength is specified in the red channel
while glossiness is specified in the green channel.

------------------------------------------------------------------------

:ref:\`CullMode\<enum_BaseMaterial3D_CullMode\>\` **cull_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_cull_mode\>\`

- \|void\| **set_cull_mode**(value:
  :ref:\`CullMode\<enum_BaseMaterial3D_CullMode\>\`)
- :ref:\`CullMode\<enum_BaseMaterial3D_CullMode\>\` **get_cull_mode**()

Determines which side of the triangle to cull depending on whether the
triangle faces towards or away from the camera.

------------------------------------------------------------------------

:ref:\`DepthDrawMode\<enum_BaseMaterial3D_DepthDrawMode\>\`
**depth_draw_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_depth_draw_mode\>\`

- \|void\| **set_depth_draw_mode**(value:
  :ref:\`DepthDrawMode\<enum_BaseMaterial3D_DepthDrawMode\>\`)
- :ref:\`DepthDrawMode\<enum_BaseMaterial3D_DepthDrawMode\>\`
  **get_depth_draw_mode**()

Determines when depth rendering takes place. See also
:ref:\`transparency\<class_BaseMaterial3D_property_transparency\>\`.

------------------------------------------------------------------------

:ref:\`DepthTest\<enum_BaseMaterial3D_DepthTest\>\` **depth_test** =
`0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_depth_test\>\`

- \|void\| **set_depth_test**(value:
  :ref:\`DepthTest\<enum_BaseMaterial3D_DepthTest\>\`)
- :ref:\`DepthTest\<enum_BaseMaterial3D_DepthTest\>\`
  **get_depth_test**()

**Experimental:** May be affected by future rendering pipeline changes.

Determines which comparison operator is used when testing depth.

**Note:** Changing
:ref:\`depth_test\<class_BaseMaterial3D_property_depth_test\>\` to a
non-default value only has a visible effect when used on a transparent
material, or a material that has
:ref:\`depth_draw_mode\<class_BaseMaterial3D_property_depth_draw_mode\>\`
set to
:ref:\`DEPTH_DRAW_DISABLED\<class_BaseMaterial3D_constant_DEPTH_DRAW_DISABLED\>\`.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **detail_albedo**
:ref:\`🔗\<class_BaseMaterial3D_property_detail_albedo\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

Texture that specifies the color of the detail overlay.
:ref:\`detail_albedo\<class_BaseMaterial3D_property_detail_albedo\>\`\'s
alpha channel is used as a mask, even when the material is opaque. To
use a dedicated texture as a mask, see
:ref:\`detail_mask\<class_BaseMaterial3D_property_detail_mask\>\`.

**Note:**
:ref:\`detail_albedo\<class_BaseMaterial3D_property_detail_albedo\>\` is
*not* modulated by
:ref:\`albedo_color\<class_BaseMaterial3D_property_albedo_color\>\`.

------------------------------------------------------------------------

:ref:\`BlendMode\<enum_BaseMaterial3D_BlendMode\>\`
**detail_blend_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_detail_blend_mode\>\`

- \|void\| **set_detail_blend_mode**(value:
  :ref:\`BlendMode\<enum_BaseMaterial3D_BlendMode\>\`)
- :ref:\`BlendMode\<enum_BaseMaterial3D_BlendMode\>\`
  **get_detail_blend_mode**()

Specifies how the
:ref:\`detail_albedo\<class_BaseMaterial3D_property_detail_albedo\>\`
should blend with the current `ALBEDO`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **detail_enabled** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_detail_enabled\>\`

- \|void\| **set_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`) \|const\|

If `true`{.docutils .literal}, enables the detail overlay. Detail is a
second texture that gets mixed over the surface of the object based on
:ref:\`detail_mask\<class_BaseMaterial3D_property_detail_mask\>\` and
:ref:\`detail_albedo\<class_BaseMaterial3D_property_detail_albedo\>\`\'s
alpha channel. This can be used to add variation to objects, or to blend
between two different albedo/normal textures.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **detail_mask**
:ref:\`🔗\<class_BaseMaterial3D_property_detail_mask\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

Texture used to specify how the detail textures get blended with the
base textures.
:ref:\`detail_mask\<class_BaseMaterial3D_property_detail_mask\>\` can be
used together with
:ref:\`detail_albedo\<class_BaseMaterial3D_property_detail_albedo\>\`\'s
alpha channel (if any).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **detail_normal**
:ref:\`🔗\<class_BaseMaterial3D_property_detail_normal\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

Texture that specifies the per-pixel normal of the detail overlay. The
:ref:\`detail_normal\<class_BaseMaterial3D_property_detail_normal\>\`
texture only uses the red and green channels; the blue and alpha
channels are ignored. The normal read from
:ref:\`detail_normal\<class_BaseMaterial3D_property_detail_normal\>\` is
oriented around the surface normal provided by the
:ref:\`Mesh\<class_Mesh\>\`.

**Note:** Godot expects the normal map to use X+, Y+, and Z+
coordinates. See [this
page](http://wiki.polycount.com/wiki/Normal_Map_Technical_Details#Common_Swizzle_Coordinates){.reference
.external} for a comparison of normal map coordinates expected by
popular engines.

------------------------------------------------------------------------

:ref:\`DetailUV\<enum_BaseMaterial3D_DetailUV\>\` **detail_uv_layer** =
`0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_detail_uv_layer\>\`

- \|void\| **set_detail_uv**(value:
  :ref:\`DetailUV\<enum_BaseMaterial3D_DetailUV\>\`)
- :ref:\`DetailUV\<enum_BaseMaterial3D_DetailUV\>\` **get_detail_uv**()

Specifies whether to use `UV`{.docutils .literal} or `UV2`{.docutils
.literal} for the detail layer.

------------------------------------------------------------------------

:ref:\`DiffuseMode\<enum_BaseMaterial3D_DiffuseMode\>\` **diffuse_mode**
= `0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_diffuse_mode\>\`

- \|void\| **set_diffuse_mode**(value:
  :ref:\`DiffuseMode\<enum_BaseMaterial3D_DiffuseMode\>\`)
- :ref:\`DiffuseMode\<enum_BaseMaterial3D_DiffuseMode\>\`
  **get_diffuse_mode**()

The algorithm used for diffuse light scattering.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **disable_ambient_light** =
`false`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_disable_ambient_light\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, the object receives no ambient light.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **disable_fog** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_disable_fog\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, the object will not be affected by fog
(neither volumetric nor depth fog). This is useful for unshaded or
transparent materials (e.g. particles), which without this setting will
be affected even if fully transparent.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **disable_receive_shadows** =
`false`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_disable_receive_shadows\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, the object receives no shadow that would
otherwise be cast onto it.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **disable_specular_occlusion** =
`false`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_disable_specular_occlusion\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, disables specular occlusion even if
:ref:\`ProjectSettings.rendering/reflections/specular_occlusion/enabled\<class_ProjectSettings_property_rendering/reflections/specular_occlusion/enabled\>\`
is `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **distance_fade_max_distance** =
`10.0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_distance_fade_max_distance\>\`

- \|void\| **set_distance_fade_max_distance**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_distance_fade_max_distance**()

Distance at which the object appears fully opaque.

**Note:** If
:ref:\`distance_fade_max_distance\<class_BaseMaterial3D_property_distance_fade_max_distance\>\`
is less than
:ref:\`distance_fade_min_distance\<class_BaseMaterial3D_property_distance_fade_min_distance\>\`,
the behavior will be reversed. The object will start to fade away at
:ref:\`distance_fade_max_distance\<class_BaseMaterial3D_property_distance_fade_max_distance\>\`
and will fully disappear once it reaches
:ref:\`distance_fade_min_distance\<class_BaseMaterial3D_property_distance_fade_min_distance\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **distance_fade_min_distance** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_distance_fade_min_distance\>\`

- \|void\| **set_distance_fade_min_distance**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_distance_fade_min_distance**()

Distance at which the object starts to become visible. If the object is
less than this distance away, it will be invisible.

**Note:** If
:ref:\`distance_fade_min_distance\<class_BaseMaterial3D_property_distance_fade_min_distance\>\`
is greater than
:ref:\`distance_fade_max_distance\<class_BaseMaterial3D_property_distance_fade_max_distance\>\`,
the behavior will be reversed. The object will start to fade away at
:ref:\`distance_fade_max_distance\<class_BaseMaterial3D_property_distance_fade_max_distance\>\`
and will fully disappear once it reaches
:ref:\`distance_fade_min_distance\<class_BaseMaterial3D_property_distance_fade_min_distance\>\`.

------------------------------------------------------------------------

:ref:\`DistanceFadeMode\<enum_BaseMaterial3D_DistanceFadeMode\>\`
**distance_fade_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_distance_fade_mode\>\`

- \|void\| **set_distance_fade**(value:
  :ref:\`DistanceFadeMode\<enum_BaseMaterial3D_DistanceFadeMode\>\`)
- :ref:\`DistanceFadeMode\<enum_BaseMaterial3D_DistanceFadeMode\>\`
  **get_distance_fade**()

Specifies which type of fade to use. Can be any of the
:ref:\`DistanceFadeMode\<enum_BaseMaterial3D_DistanceFadeMode\>\`s.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **emission** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_emission\>\`

- \|void\| **set_emission**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_emission**()

The emitted light\'s color. See
:ref:\`emission_enabled\<class_BaseMaterial3D_property_emission_enabled\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **emission_enabled** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_emission_enabled\>\`

- \|void\| **set_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`) \|const\|

If `true`{.docutils .literal}, the body emits light. Emitting light
makes the object appear brighter. The object can also cast light on
other objects if a :ref:\`VoxelGI\<class_VoxelGI\>\`, SDFGI, or
:ref:\`LightmapGI\<class_LightmapGI\>\` is used and this object is used
in baked lighting.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **emission_energy_multiplier** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_emission_energy_multiplier\>\`

- \|void\| **set_emission_energy_multiplier**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_emission_energy_multiplier**()

Multiplier for emitted light. See
:ref:\`emission_enabled\<class_BaseMaterial3D_property_emission_enabled\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **emission_intensity**
:ref:\`🔗\<class_BaseMaterial3D_property_emission_intensity\>\`

- \|void\| **set_emission_intensity**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_emission_intensity**()

Luminance of emitted light, measured in nits (candela per square meter).
Only available when
:ref:\`ProjectSettings.rendering/lights_and_shadows/use_physical_light_units\<class_ProjectSettings_property_rendering/lights_and_shadows/use_physical_light_units\>\`
is enabled. The default is roughly equivalent to an indoor lightbulb.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **emission_on_uv2** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_emission_on_uv2\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

Use `UV2`{.docutils .literal} to read from the
:ref:\`emission_texture\<class_BaseMaterial3D_property_emission_texture\>\`.

------------------------------------------------------------------------

:ref:\`EmissionOperator\<enum_BaseMaterial3D_EmissionOperator\>\`
**emission_operator** = `0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_emission_operator\>\`

- \|void\| **set_emission_operator**(value:
  :ref:\`EmissionOperator\<enum_BaseMaterial3D_EmissionOperator\>\`)
- :ref:\`EmissionOperator\<enum_BaseMaterial3D_EmissionOperator\>\`
  **get_emission_operator**()

Sets how :ref:\`emission\<class_BaseMaterial3D_property_emission\>\`
interacts with
:ref:\`emission_texture\<class_BaseMaterial3D_property_emission_texture\>\`.
Can either add or multiply.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **emission_texture**
:ref:\`🔗\<class_BaseMaterial3D_property_emission_texture\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

Texture that specifies how much surface emits light at a given point.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **fixed_size** = `false`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_fixed_size\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, the object is rendered at the same size
regardless of distance. The object\'s size on screen is the same as if
the camera was `1.0`{.docutils .literal} units away from the object\'s
origin, regardless of the actual distance from the camera. The
:ref:\`Camera3D\<class_Camera3D\>\`\'s field of view (or
:ref:\`Camera3D.size\<class_Camera3D_property_size\>\` when in
orthogonal/frustum mode) still affects the size the object is drawn at.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **fov_override** = `75.0`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_fov_override\>\`

- \|void\| **set_fov_override**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_fov_override**()

Overrides the :ref:\`Camera3D\<class_Camera3D\>\`\'s field of view angle
(in degrees).

**Note:** This behaves as if the field of view is set on a
:ref:\`Camera3D\<class_Camera3D\>\` with
:ref:\`Camera3D.keep_aspect\<class_Camera3D_property_keep_aspect\>\` set
to :ref:\`Camera3D.KEEP_HEIGHT\<class_Camera3D_constant_KEEP_HEIGHT\>\`.
Additionally, it may not look correct on a non-perspective camera where
the field of view setting is ignored.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **grow** = `false`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_grow\>\`

- \|void\| **set_grow_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_grow_enabled**()

If `true`{.docutils .literal}, enables the vertex grow setting. This can
be used to create mesh-based outlines using a second material pass and
its :ref:\`cull_mode\<class_BaseMaterial3D_property_cull_mode\>\` set to
:ref:\`CULL_FRONT\<class_BaseMaterial3D_constant_CULL_FRONT\>\`. See
also :ref:\`grow_amount\<class_BaseMaterial3D_property_grow_amount\>\`.

**Note:** Vertex growth cannot create new vertices, which means that
visible gaps may occur in sharp corners. This can be alleviated by
designing the mesh to use smooth normals exclusively using [face
weighted
normals](http://wiki.polycount.com/wiki/Face_weighted_normals){.reference
.external} in the 3D authoring software. In this case, grow will be able
to join every outline together, just like in the original mesh.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **grow_amount** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_grow_amount\>\`

- \|void\| **set_grow**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_grow**()

Grows object vertices in the direction of their normals. Only effective
if :ref:\`grow\<class_BaseMaterial3D_property_grow\>\` is
`true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **heightmap_deep_parallax** =
`false`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_heightmap_deep_parallax\>\`

- \|void\| **set_heightmap_deep_parallax**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_heightmap_deep_parallax_enabled**()

If `true`{.docutils .literal}, uses parallax occlusion mapping to
represent depth in the material instead of simple offset mapping (see
:ref:\`heightmap_enabled\<class_BaseMaterial3D_property_heightmap_enabled\>\`).
This results in a more convincing depth effect, but is much more
expensive on the GPU. Only enable this on materials where it makes a
significant visual difference.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **heightmap_enabled** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_heightmap_enabled\>\`

- \|void\| **set_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`) \|const\|

If `true`{.docutils .literal}, height mapping is enabled (also called
\"parallax mapping\" or \"depth mapping\"). See also
:ref:\`normal_enabled\<class_BaseMaterial3D_property_normal_enabled\>\`.
Height mapping is a demanding feature on the GPU, so it should only be
used on materials where it makes a significant visual difference.

**Note:** Height mapping is not supported if triplanar mapping is used
on the same material. The value of
:ref:\`heightmap_enabled\<class_BaseMaterial3D_property_heightmap_enabled\>\`
will be ignored if
:ref:\`uv1_triplanar\<class_BaseMaterial3D_property_uv1_triplanar\>\` is
enabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **heightmap_flip_binormal** =
`false`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_heightmap_flip_binormal\>\`

- \|void\| **set_heightmap_deep_parallax_flip_binormal**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\`
  **get_heightmap_deep_parallax_flip_binormal**()

If `true`{.docutils .literal}, flips the mesh\'s binormal vectors when
interpreting the height map. If the heightmap effect looks strange when
the camera moves (even with a reasonable
:ref:\`heightmap_scale\<class_BaseMaterial3D_property_heightmap_scale\>\`),
try setting this to `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **heightmap_flip_tangent** =
`false`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_heightmap_flip_tangent\>\`

- \|void\| **set_heightmap_deep_parallax_flip_tangent**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\`
  **get_heightmap_deep_parallax_flip_tangent**()

If `true`{.docutils .literal}, flips the mesh\'s tangent vectors when
interpreting the height map. If the heightmap effect looks strange when
the camera moves (even with a reasonable
:ref:\`heightmap_scale\<class_BaseMaterial3D_property_heightmap_scale\>\`),
try setting this to `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **heightmap_flip_texture** =
`false`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_heightmap_flip_texture\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, interprets the height map texture as a
depth map, with brighter values appearing to be \"lower\" in altitude
compared to darker values.

This can be enabled for compatibility with some materials authored for
Godot 3.x. This is not necessary if the Invert import option was used to
invert the depth map in Godot 3.x, in which case
:ref:\`heightmap_flip_texture\<class_BaseMaterial3D_property_heightmap_flip_texture\>\`
should remain `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **heightmap_max_layers**
:ref:\`🔗\<class_BaseMaterial3D_property_heightmap_max_layers\>\`

- \|void\| **set_heightmap_deep_parallax_max_layers**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_heightmap_deep_parallax_max_layers**()

The number of layers to use for parallax occlusion mapping when the
camera is up close to the material. Higher values result in a more
convincing depth effect, especially in materials that have steep height
changes. Higher values have a significant cost on the GPU, so it should
only be increased on materials where it makes a significant visual
difference.

**Note:** Only effective if
:ref:\`heightmap_deep_parallax\<class_BaseMaterial3D_property_heightmap_deep_parallax\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **heightmap_min_layers**
:ref:\`🔗\<class_BaseMaterial3D_property_heightmap_min_layers\>\`

- \|void\| **set_heightmap_deep_parallax_min_layers**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_heightmap_deep_parallax_min_layers**()

The number of layers to use for parallax occlusion mapping when the
camera is far away from the material. Higher values result in a more
convincing depth effect, especially in materials that have steep height
changes. Higher values have a significant cost on the GPU, so it should
only be increased on materials where it makes a significant visual
difference.

**Note:** Only effective if
:ref:\`heightmap_deep_parallax\<class_BaseMaterial3D_property_heightmap_deep_parallax\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **heightmap_scale** = `5.0`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_heightmap_scale\>\`

- \|void\| **set_heightmap_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_heightmap_scale**()

The heightmap scale to use for the parallax effect (see
:ref:\`heightmap_enabled\<class_BaseMaterial3D_property_heightmap_enabled\>\`).
The default value is tuned so that the highest point (value = 255)
appears to be 5 cm higher than the lowest point (value = 0). Higher
values result in a deeper appearance, but may result in artifacts
appearing when looking at the material from oblique angles, especially
when the camera moves. Negative values can be used to invert the
parallax effect, but this is different from inverting the texture using
:ref:\`heightmap_flip_texture\<class_BaseMaterial3D_property_heightmap_flip_texture\>\`
as the material will also appear to be \"closer\" to the camera. In most
cases,
:ref:\`heightmap_scale\<class_BaseMaterial3D_property_heightmap_scale\>\`
should be kept to a positive value.

**Note:** If the height map effect looks strange regardless of this
value, try adjusting
:ref:\`heightmap_flip_binormal\<class_BaseMaterial3D_property_heightmap_flip_binormal\>\`
and
:ref:\`heightmap_flip_tangent\<class_BaseMaterial3D_property_heightmap_flip_tangent\>\`.
See also
:ref:\`heightmap_texture\<class_BaseMaterial3D_property_heightmap_texture\>\`
for recommendations on authoring heightmap textures, as the way the
heightmap texture is authored affects how
:ref:\`heightmap_scale\<class_BaseMaterial3D_property_heightmap_scale\>\`
behaves.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **heightmap_texture**
:ref:\`🔗\<class_BaseMaterial3D_property_heightmap_texture\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

The texture to use as a height map. See also
:ref:\`heightmap_enabled\<class_BaseMaterial3D_property_heightmap_enabled\>\`.

For best results, the texture should be normalized (with
:ref:\`heightmap_scale\<class_BaseMaterial3D_property_heightmap_scale\>\`
reduced to compensate). In [GIMP](https://gimp.org){.reference
.external}, this can be done using **Colors \> Auto \> Equalize**. If
the texture only uses a small part of its available range, the parallax
effect may look strange, especially when the camera moves.

**Note:** To reduce memory usage and improve loading times, you may be
able to use a lower-resolution heightmap texture as most heightmaps are
only comprised of low-frequency data.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **metallic** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_metallic\>\`

- \|void\| **set_metallic**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_metallic**()

A high value makes the material appear more like a metal. Non-metals use
their albedo as the diffuse color and add diffuse to the specular
reflection. With non-metals, the reflection appears on top of the albedo
color. Metals use their albedo as a multiplier to the specular
reflection and set the diffuse color to black resulting in a tinted
reflection. Materials work better when fully metal or fully non-metal,
values between `0`{.docutils .literal} and `1`{.docutils .literal}
should only be used for blending between metal and non-metal sections.
To alter the amount of reflection use
:ref:\`roughness\<class_BaseMaterial3D_property_roughness\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **metallic_specular** = `0.5`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_metallic_specular\>\`

- \|void\| **set_specular**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_specular**()

Adjusts the strength of specular reflections. Specular reflections are
composed of scene reflections and the specular lobe which is the bright
spot that is reflected from light sources. When set to `0.0`{.docutils
.literal}, no specular reflections will be visible. This differs from
the
:ref:\`SPECULAR_DISABLED\<class_BaseMaterial3D_constant_SPECULAR_DISABLED\>\`
:ref:\`SpecularMode\<enum_BaseMaterial3D_SpecularMode\>\` as
:ref:\`SPECULAR_DISABLED\<class_BaseMaterial3D_constant_SPECULAR_DISABLED\>\`
only applies to the specular lobe from the light source.

**Note:** Unlike
:ref:\`metallic\<class_BaseMaterial3D_property_metallic\>\`, this is not
energy-conserving, so it should be left at `0.5`{.docutils .literal} in
most cases. See also
:ref:\`roughness\<class_BaseMaterial3D_property_roughness\>\`.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **metallic_texture**
:ref:\`🔗\<class_BaseMaterial3D_property_metallic_texture\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

Texture used to specify metallic for an object. This is multiplied by
:ref:\`metallic\<class_BaseMaterial3D_property_metallic\>\`.

------------------------------------------------------------------------

:ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`
**metallic_texture_channel** = `0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_metallic_texture_channel\>\`

- \|void\| **set_metallic_texture_channel**(value:
  :ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`)
- :ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`
  **get_metallic_texture_channel**()

Specifies the channel of the
:ref:\`metallic_texture\<class_BaseMaterial3D_property_metallic_texture\>\`
in which the metallic information is stored. This is useful when you
store the information for multiple effects in a single texture. For
example if you stored metallic in the red channel, roughness in the
blue, and ambient occlusion in the green you could reduce the number of
textures you use.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **msdf_outline_size** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_msdf_outline_size\>\`

- \|void\| **set_msdf_outline_size**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_msdf_outline_size**()

The width of the shape outline.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **msdf_pixel_range** = `4.0`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_msdf_pixel_range\>\`

- \|void\| **set_msdf_pixel_range**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_msdf_pixel_range**()

The width of the range around the shape between the minimum and maximum
representable signed distance.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **no_depth_test** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_no_depth_test\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, depth testing is disabled and the object
will be drawn in render order.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **normal_enabled** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_normal_enabled\>\`

- \|void\| **set_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`) \|const\|

If `true`{.docutils .literal}, normal mapping is enabled. This has a
slight performance cost, especially on mobile GPUs.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **normal_scale** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_normal_scale\>\`

- \|void\| **set_normal_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_normal_scale**()

The strength of the normal map\'s effect.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **normal_texture**
:ref:\`🔗\<class_BaseMaterial3D_property_normal_texture\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

Texture used to specify the normal at a given pixel. The
:ref:\`normal_texture\<class_BaseMaterial3D_property_normal_texture\>\`
only uses the red and green channels; the blue and alpha channels are
ignored. The normal read from
:ref:\`normal_texture\<class_BaseMaterial3D_property_normal_texture\>\`
is oriented around the surface normal provided by the
:ref:\`Mesh\<class_Mesh\>\`.

**Note:** The mesh must have both normals and tangents defined in its
vertex data. Otherwise, the normal map won\'t render correctly and will
only appear to darken the whole surface. If creating geometry with
:ref:\`SurfaceTool\<class_SurfaceTool\>\`, you can use
:ref:\`SurfaceTool.generate_normals()\<class_SurfaceTool_method_generate_normals\>\`
and
:ref:\`SurfaceTool.generate_tangents()\<class_SurfaceTool_method_generate_tangents\>\`
to automatically generate normals and tangents respectively.

**Note:** Godot expects the normal map to use X+, Y+, and Z+
coordinates. See [this
page](http://wiki.polycount.com/wiki/Normal_Map_Technical_Details#Common_Swizzle_Coordinates){.reference
.external} for a comparison of normal map coordinates expected by
popular engines.

**Note:** If
:ref:\`detail_enabled\<class_BaseMaterial3D_property_detail_enabled\>\`
is `true`{.docutils .literal}, the
:ref:\`detail_albedo\<class_BaseMaterial3D_property_detail_albedo\>\`
texture is drawn *below* the
:ref:\`normal_texture\<class_BaseMaterial3D_property_normal_texture\>\`.
To display a normal map *above* the
:ref:\`detail_albedo\<class_BaseMaterial3D_property_detail_albedo\>\`
texture, use
:ref:\`detail_normal\<class_BaseMaterial3D_property_detail_normal\>\`
instead.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **orm_texture**
:ref:\`🔗\<class_BaseMaterial3D_property_orm_texture\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

The Occlusion/Roughness/Metallic texture to use. This is a more
efficient replacement of
:ref:\`ao_texture\<class_BaseMaterial3D_property_ao_texture\>\`,
:ref:\`roughness_texture\<class_BaseMaterial3D_property_roughness_texture\>\`
and
:ref:\`metallic_texture\<class_BaseMaterial3D_property_metallic_texture\>\`
in :ref:\`ORMMaterial3D\<class_ORMMaterial3D\>\`. Ambient occlusion is
stored in the red channel. Roughness map is stored in the green channel.
Metallic map is stored in the blue channel. The alpha channel is
ignored.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **particles_anim_h_frames**
:ref:\`🔗\<class_BaseMaterial3D_property_particles_anim_h_frames\>\`

- \|void\| **set_particles_anim_h_frames**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_particles_anim_h_frames**()

The number of horizontal frames in the particle sprite sheet. Only
enabled when using
:ref:\`BILLBOARD_PARTICLES\<class_BaseMaterial3D_constant_BILLBOARD_PARTICLES\>\`.
See
:ref:\`billboard_mode\<class_BaseMaterial3D_property_billboard_mode\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **particles_anim_loop**
:ref:\`🔗\<class_BaseMaterial3D_property_particles_anim_loop\>\`

- \|void\| **set_particles_anim_loop**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_particles_anim_loop**()

If `true`{.docutils .literal}, particle animations are looped. Only
enabled when using
:ref:\`BILLBOARD_PARTICLES\<class_BaseMaterial3D_constant_BILLBOARD_PARTICLES\>\`.
See
:ref:\`billboard_mode\<class_BaseMaterial3D_property_billboard_mode\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **particles_anim_v_frames**
:ref:\`🔗\<class_BaseMaterial3D_property_particles_anim_v_frames\>\`

- \|void\| **set_particles_anim_v_frames**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_particles_anim_v_frames**()

The number of vertical frames in the particle sprite sheet. Only enabled
when using
:ref:\`BILLBOARD_PARTICLES\<class_BaseMaterial3D_constant_BILLBOARD_PARTICLES\>\`.
See
:ref:\`billboard_mode\<class_BaseMaterial3D_property_billboard_mode\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **point_size** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_point_size\>\`

- \|void\| **set_point_size**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_point_size**()

The point size in pixels. See
:ref:\`use_point_size\<class_BaseMaterial3D_property_use_point_size\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **proximity_fade_distance** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_proximity_fade_distance\>\`

- \|void\| **set_proximity_fade_distance**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_proximity_fade_distance**()

Distance over which the fade effect takes place. The larger the distance
the longer it takes for an object to fade.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **proximity_fade_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_proximity_fade_enabled\>\`

- \|void\| **set_proximity_fade_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_proximity_fade_enabled**()

If `true`{.docutils .literal}, the proximity fade effect is enabled. The
proximity fade effect fades out each pixel based on its distance to
another object.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **refraction_enabled** = `false`{.docutils
.literal}
:ref:\`🔗\<class_BaseMaterial3D_property_refraction_enabled\>\`

- \|void\| **set_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`) \|const\|

If `true`{.docutils .literal}, the refraction effect is enabled.
Distorts transparency based on light from behind the object.

**Note:** Refraction is implemented using the screen texture. Only
opaque materials will appear in the refraction, since transparent
materials do not appear in the screen texture.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **refraction_scale** = `0.05`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_refraction_scale\>\`

- \|void\| **set_refraction**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_refraction**()

The strength of the refraction effect.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **refraction_texture**
:ref:\`🔗\<class_BaseMaterial3D_property_refraction_texture\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

Texture that controls the strength of the refraction per-pixel.
Multiplied by
:ref:\`refraction_scale\<class_BaseMaterial3D_property_refraction_scale\>\`.

------------------------------------------------------------------------

:ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`
**refraction_texture_channel** = `0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_refraction_texture_channel\>\`

- \|void\| **set_refraction_texture_channel**(value:
  :ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`)
- :ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`
  **get_refraction_texture_channel**()

Specifies the channel of the
:ref:\`refraction_texture\<class_BaseMaterial3D_property_refraction_texture\>\`
in which the refraction information is stored. This is useful when you
store the information for multiple effects in a single texture. For
example if you stored refraction in the red channel, roughness in the
blue, and ambient occlusion in the green you could reduce the number of
textures you use.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **rim** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_rim\>\`

- \|void\| **set_rim**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_rim**()

Sets the strength of the rim lighting effect.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **rim_enabled** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_rim_enabled\>\`

- \|void\| **set_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`) \|const\|

If `true`{.docutils .literal}, rim effect is enabled. Rim lighting
increases the brightness at glancing angles on an object.

**Note:** Rim lighting is not visible if the material\'s
:ref:\`shading_mode\<class_BaseMaterial3D_property_shading_mode\>\` is
:ref:\`SHADING_MODE_UNSHADED\<class_BaseMaterial3D_constant_SHADING_MODE_UNSHADED\>\`.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **rim_texture**
:ref:\`🔗\<class_BaseMaterial3D_property_rim_texture\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

Texture used to set the strength of the rim lighting effect per-pixel.
Multiplied by :ref:\`rim\<class_BaseMaterial3D_property_rim\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **rim_tint** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_rim_tint\>\`

- \|void\| **set_rim_tint**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_rim_tint**()

The amount of to blend light and albedo color when rendering rim effect.
If `0`{.docutils .literal} the light color is used, while `1`{.docutils
.literal} means albedo color is used. An intermediate value generally
works best.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **roughness** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_roughness\>\`

- \|void\| **set_roughness**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_roughness**()

Surface reflection. A value of `0`{.docutils .literal} represents a
perfect mirror while a value of `1`{.docutils .literal} completely blurs
the reflection. See also
:ref:\`metallic\<class_BaseMaterial3D_property_metallic\>\`.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **roughness_texture**
:ref:\`🔗\<class_BaseMaterial3D_property_roughness_texture\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

Texture used to control the roughness per-pixel. Multiplied by
:ref:\`roughness\<class_BaseMaterial3D_property_roughness\>\`.

------------------------------------------------------------------------

:ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`
**roughness_texture_channel** = `0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_roughness_texture_channel\>\`

- \|void\| **set_roughness_texture_channel**(value:
  :ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`)
- :ref:\`TextureChannel\<enum_BaseMaterial3D_TextureChannel\>\`
  **get_roughness_texture_channel**()

Specifies the channel of the
:ref:\`roughness_texture\<class_BaseMaterial3D_property_roughness_texture\>\`
in which the roughness information is stored. This is useful when you
store the information for multiple effects in a single texture. For
example if you stored metallic in the red channel, roughness in the
blue, and ambient occlusion in the green you could reduce the number of
textures you use.

------------------------------------------------------------------------

:ref:\`ShadingMode\<enum_BaseMaterial3D_ShadingMode\>\` **shading_mode**
= `1`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_shading_mode\>\`

- \|void\| **set_shading_mode**(value:
  :ref:\`ShadingMode\<enum_BaseMaterial3D_ShadingMode\>\`)
- :ref:\`ShadingMode\<enum_BaseMaterial3D_ShadingMode\>\`
  **get_shading_mode**()

Sets whether the shading takes place, per-pixel, per-vertex or unshaded.
Per-vertex lighting is faster, making it the best choice for mobile
applications, however it looks considerably worse than per-pixel.
Unshaded rendering is the fastest, but disables all interactions with
lights.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shadow_to_opacity** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_shadow_to_opacity\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, enables the \"shadow to opacity\" render
mode where lighting modifies the alpha so shadowed areas are opaque and
non-shadowed areas are transparent. Useful for overlaying shadows onto a
camera feed in AR.

------------------------------------------------------------------------

:ref:\`SpecularMode\<enum_BaseMaterial3D_SpecularMode\>\`
**specular_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_specular_mode\>\`

- \|void\| **set_specular_mode**(value:
  :ref:\`SpecularMode\<enum_BaseMaterial3D_SpecularMode\>\`)
- :ref:\`SpecularMode\<enum_BaseMaterial3D_SpecularMode\>\`
  **get_specular_mode**()

The method for rendering the specular blob.

**Note:**
:ref:\`specular_mode\<class_BaseMaterial3D_property_specular_mode\>\`
only applies to the specular blob. It does not affect specular
reflections from the sky, screen-space reflections,
:ref:\`VoxelGI\<class_VoxelGI\>\`, SDFGI or
:ref:\`ReflectionProbe\<class_ReflectionProbe\>\`s. To disable
reflections from these sources as well, set
:ref:\`metallic_specular\<class_BaseMaterial3D_property_metallic_specular\>\`
to `0.0`{.docutils .literal} instead.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **stencil_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_stencil_color\>\`

- \|void\| **set_stencil_effect_color**(value:
  :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_stencil_effect_color**()

**Experimental:** May be affected by future rendering pipeline changes.

The primary color of the stencil effect.

------------------------------------------------------------------------

:ref:\`StencilCompare\<enum_BaseMaterial3D_StencilCompare\>\`
**stencil_compare** = `0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_stencil_compare\>\`

- \|void\| **set_stencil_compare**(value:
  :ref:\`StencilCompare\<enum_BaseMaterial3D_StencilCompare\>\`)
- :ref:\`StencilCompare\<enum_BaseMaterial3D_StencilCompare\>\`
  **get_stencil_compare**()

**Experimental:** May be affected by future rendering pipeline changes.

The comparison operator to use for stencil masking operations.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **stencil_flags** = `0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_stencil_flags\>\`

- \|void\| **set_stencil_flags**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_stencil_flags**()

**Experimental:** May be affected by future rendering pipeline changes.

The flags dictating how the stencil operation behaves.

------------------------------------------------------------------------

:ref:\`StencilMode\<enum_BaseMaterial3D_StencilMode\>\` **stencil_mode**
= `0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_stencil_mode\>\`

- \|void\| **set_stencil_mode**(value:
  :ref:\`StencilMode\<enum_BaseMaterial3D_StencilMode\>\`)
- :ref:\`StencilMode\<enum_BaseMaterial3D_StencilMode\>\`
  **get_stencil_mode**()

**Experimental:** May be affected by future rendering pipeline changes.

The stencil effect mode.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **stencil_outline_thickness** =
`0.01`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_stencil_outline_thickness\>\`

- \|void\| **set_stencil_effect_outline_thickness**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\`
  **get_stencil_effect_outline_thickness**()

**Experimental:** May be affected by future rendering pipeline changes.

The outline thickness for
:ref:\`STENCIL_MODE_OUTLINE\<class_BaseMaterial3D_constant_STENCIL_MODE_OUTLINE\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **stencil_reference** = `1`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_stencil_reference\>\`

- \|void\| **set_stencil_reference**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_stencil_reference**()

**Experimental:** May be affected by future rendering pipeline changes.

The stencil reference value (0-255). Typically a power of 2.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **subsurf_scatter_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_subsurf_scatter_enabled\>\`

- \|void\| **set_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`) \|const\|

If `true`{.docutils .literal}, subsurface scattering is enabled.
Emulates light that penetrates an object\'s surface, is scattered, and
then emerges. Subsurface scattering quality is controlled by
:ref:\`ProjectSettings.rendering/environment/subsurface_scattering/subsurface_scattering_quality\<class_ProjectSettings_property_rendering/environment/subsurface_scattering/subsurface_scattering_quality\>\`.

**Note:** Subsurface scattering is not supported on viewports that have
a transparent background (where
:ref:\`Viewport.transparent_bg\<class_Viewport_property_transparent_bg\>\`
is `true`{.docutils .literal}).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **subsurf_scatter_skin_mode** =
`false`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_subsurf_scatter_skin_mode\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, subsurface scattering will use a special
mode optimized for the color and density of human skin, such as boosting
the intensity of the red channel in subsurface scattering.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **subsurf_scatter_strength** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_subsurf_scatter_strength\>\`

- \|void\| **set_subsurface_scattering_strength**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_subsurface_scattering_strength**()

The strength of the subsurface scattering effect. The depth of the
effect is also controlled by
:ref:\`ProjectSettings.rendering/environment/subsurface_scattering/subsurface_scattering_scale\<class_ProjectSettings_property_rendering/environment/subsurface_scattering/subsurface_scattering_scale\>\`,
which is set globally.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **subsurf_scatter_texture**
:ref:\`🔗\<class_BaseMaterial3D_property_subsurf_scatter_texture\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

Texture used to control the subsurface scattering strength. Stored in
the red texture channel. Multiplied by
:ref:\`subsurf_scatter_strength\<class_BaseMaterial3D_property_subsurf_scatter_strength\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **subsurf_scatter_transmittance_boost** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_subsurf_scatter_transmittance_boost\>\`

- \|void\| **set_transmittance_boost**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_transmittance_boost**()

The intensity of the subsurface scattering transmittance effect.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **subsurf_scatter_transmittance_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_subsurf_scatter_transmittance_color\>\`

- \|void\| **set_transmittance_color**(value:
  :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_transmittance_color**()

The color to multiply the subsurface scattering transmittance effect
with. Ignored if
:ref:\`subsurf_scatter_skin_mode\<class_BaseMaterial3D_property_subsurf_scatter_skin_mode\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **subsurf_scatter_transmittance_depth** =
`0.1`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_subsurf_scatter_transmittance_depth\>\`

- \|void\| **set_transmittance_depth**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_transmittance_depth**()

The depth of the subsurface scattering transmittance effect.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **subsurf_scatter_transmittance_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_subsurf_scatter_transmittance_enabled\>\`

- \|void\| **set_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_feature**(feature:
  :ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`) \|const\|

If `true`{.docutils .literal}, enables subsurface scattering
transmittance. Only effective if
:ref:\`subsurf_scatter_enabled\<class_BaseMaterial3D_property_subsurf_scatter_enabled\>\`
is `true`{.docutils .literal}. See also
:ref:\`backlight_enabled\<class_BaseMaterial3D_property_backlight_enabled\>\`.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\`
**subsurf_scatter_transmittance_texture**
:ref:\`🔗\<class_BaseMaterial3D_property_subsurf_scatter_transmittance_texture\>\`

- \|void\| **set_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
  :ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|

The texture to use for multiplying the intensity of the subsurface
scattering transmittance intensity. See also
:ref:\`subsurf_scatter_texture\<class_BaseMaterial3D_property_subsurf_scatter_texture\>\`.
Ignored if
:ref:\`subsurf_scatter_skin_mode\<class_BaseMaterial3D_property_subsurf_scatter_skin_mode\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`TextureFilter\<enum_BaseMaterial3D_TextureFilter\>\`
**texture_filter** = `3`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_texture_filter\>\`

- \|void\| **set_texture_filter**(value:
  :ref:\`TextureFilter\<enum_BaseMaterial3D_TextureFilter\>\`)
- :ref:\`TextureFilter\<enum_BaseMaterial3D_TextureFilter\>\`
  **get_texture_filter**()

Filter flags for the texture.

**Note:**
:ref:\`heightmap_texture\<class_BaseMaterial3D_property_heightmap_texture\>\`
is always sampled with linear filtering, even if nearest-neighbor
filtering is selected here. This is to ensure the heightmap effect looks
as intended. If you need sharper height transitions between pixels,
resize the heightmap texture in an image editor with nearest-neighbor
filtering.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **texture_repeat** = `true`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_texture_repeat\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, the texture repeats when exceeding the
texture\'s size. See
:ref:\`FLAG_USE_TEXTURE_REPEAT\<class_BaseMaterial3D_constant_FLAG_USE_TEXTURE_REPEAT\>\`.

------------------------------------------------------------------------

:ref:\`Transparency\<enum_BaseMaterial3D_Transparency\>\`
**transparency** = `0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_transparency\>\`

- \|void\| **set_transparency**(value:
  :ref:\`Transparency\<enum_BaseMaterial3D_Transparency\>\`)
- :ref:\`Transparency\<enum_BaseMaterial3D_Transparency\>\`
  **get_transparency**()

The material\'s transparency mode. Some transparency modes will disable
shadow casting. Any transparency mode other than
:ref:\`TRANSPARENCY_DISABLED\<class_BaseMaterial3D_constant_TRANSPARENCY_DISABLED\>\`
has a greater performance impact compared to opaque rendering. See also
:ref:\`blend_mode\<class_BaseMaterial3D_property_blend_mode\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_fov_override** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_use_fov_override\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal} use
:ref:\`fov_override\<class_BaseMaterial3D_property_fov_override\>\` to
override the :ref:\`Camera3D\<class_Camera3D\>\`\'s field of view angle.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_particle_trails** = `false`{.docutils
.literal}
:ref:\`🔗\<class_BaseMaterial3D_property_use_particle_trails\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, enables parts of the shader required for
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\` trails to function. This
also requires using a mesh with appropriate skinning, such as
:ref:\`RibbonTrailMesh\<class_RibbonTrailMesh\>\` or
:ref:\`TubeTrailMesh\<class_TubeTrailMesh\>\`. Enabling this feature
outside of materials used in
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\` meshes will break
material rendering.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_point_size** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_use_point_size\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, render point size can be changed.

**Note:** This is only effective for objects whose geometry is
point-based rather than triangle-based. See also
:ref:\`point_size\<class_BaseMaterial3D_property_point_size\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_z_clip_scale** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_use_z_clip_scale\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal} use
:ref:\`z_clip_scale\<class_BaseMaterial3D_property_z_clip_scale\>\` to
scale the object being rendered towards the camera to avoid clipping
into things like walls.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **uv1_offset** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_uv1_offset\>\`

- \|void\| **set_uv1_offset**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_uv1_offset**()

How much to offset the `UV`{.docutils .literal} coordinates. This amount
will be added to `UV`{.docutils .literal} in the vertex function. This
can be used to offset a texture. The Z component is used when
:ref:\`uv1_triplanar\<class_BaseMaterial3D_property_uv1_triplanar\>\` is
enabled, but it is not used anywhere else.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **uv1_scale** =
`Vector3(1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_uv1_scale\>\`

- \|void\| **set_uv1_scale**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_uv1_scale**()

How much to scale the `UV`{.docutils .literal} coordinates. This is
multiplied by `UV`{.docutils .literal} in the vertex function. The Z
component is used when
:ref:\`uv1_triplanar\<class_BaseMaterial3D_property_uv1_triplanar\>\` is
enabled, but it is not used anywhere else.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **uv1_triplanar** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_uv1_triplanar\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, instead of using `UV`{.docutils .literal}
textures will use a triplanar texture lookup to determine how to apply
textures. Triplanar uses the orientation of the object\'s surface to
blend between texture coordinates. It reads from the source texture 3
times, once for each axis and then blends between the results based on
how closely the pixel aligns with each axis. This is often used for
natural features to get a realistic blend of materials. Because
triplanar texturing requires many more texture reads per-pixel it is
much slower than normal UV texturing. Additionally, because it is
blending the texture between the three axes, it is unsuitable when you
are trying to achieve crisp texturing.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **uv1_triplanar_sharpness** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_uv1_triplanar_sharpness\>\`

- \|void\| **set_uv1_triplanar_blend_sharpness**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_uv1_triplanar_blend_sharpness**()

A lower number blends the texture more softly while a higher number
blends the texture more sharply.

**Note:**
:ref:\`uv1_triplanar_sharpness\<class_BaseMaterial3D_property_uv1_triplanar_sharpness\>\`
is clamped between `0.0`{.docutils .literal} and `150.0`{.docutils
.literal} (inclusive) as values outside that range can look broken
depending on the mesh.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **uv1_world_triplanar** = `false`{.docutils
.literal}
:ref:\`🔗\<class_BaseMaterial3D_property_uv1_world_triplanar\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, triplanar mapping for `UV`{.docutils
.literal} is calculated in world space rather than object local space.
See also
:ref:\`uv1_triplanar\<class_BaseMaterial3D_property_uv1_triplanar\>\`.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **uv2_offset** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_uv2_offset\>\`

- \|void\| **set_uv2_offset**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_uv2_offset**()

How much to offset the `UV2`{.docutils .literal} coordinates. This
amount will be added to `UV2`{.docutils .literal} in the vertex
function. This can be used to offset a texture. The Z component is used
when
:ref:\`uv2_triplanar\<class_BaseMaterial3D_property_uv2_triplanar\>\` is
enabled, but it is not used anywhere else.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **uv2_scale** =
`Vector3(1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_uv2_scale\>\`

- \|void\| **set_uv2_scale**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_uv2_scale**()

How much to scale the `UV2`{.docutils .literal} coordinates. This is
multiplied by `UV2`{.docutils .literal} in the vertex function. The Z
component is used when
:ref:\`uv2_triplanar\<class_BaseMaterial3D_property_uv2_triplanar\>\` is
enabled, but it is not used anywhere else.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **uv2_triplanar** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_uv2_triplanar\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, instead of using `UV2`{.docutils
.literal} textures will use a triplanar texture lookup to determine how
to apply textures. Triplanar uses the orientation of the object\'s
surface to blend between texture coordinates. It reads from the source
texture 3 times, once for each axis and then blends between the results
based on how closely the pixel aligns with each axis. This is often used
for natural features to get a realistic blend of materials. Because
triplanar texturing requires many more texture reads per-pixel it is
much slower than normal UV texturing. Additionally, because it is
blending the texture between the three axes, it is unsuitable when you
are trying to achieve crisp texturing.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **uv2_triplanar_sharpness** =
`1.0`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_uv2_triplanar_sharpness\>\`

- \|void\| **set_uv2_triplanar_blend_sharpness**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_uv2_triplanar_blend_sharpness**()

A lower number blends the texture more softly while a higher number
blends the texture more sharply.

**Note:**
:ref:\`uv2_triplanar_sharpness\<class_BaseMaterial3D_property_uv2_triplanar_sharpness\>\`
is clamped between `0.0`{.docutils .literal} and `150.0`{.docutils
.literal} (inclusive) as values outside that range can look broken
depending on the mesh.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **uv2_world_triplanar** = `false`{.docutils
.literal}
:ref:\`🔗\<class_BaseMaterial3D_property_uv2_world_triplanar\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, triplanar mapping for `UV2`{.docutils
.literal} is calculated in world space rather than object local space.
See also
:ref:\`uv2_triplanar\<class_BaseMaterial3D_property_uv2_triplanar\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **vertex_color_is_srgb** = `false`{.docutils
.literal}
:ref:\`🔗\<class_BaseMaterial3D_property_vertex_color_is_srgb\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, vertex colors are considered to be stored
in nonlinear sRGB encoding and are converted to linear encoding during
rendering. If `false`{.docutils .literal}, vertex colors are considered
to be stored in linear encoding and are rendered as-is. See also
:ref:\`albedo_texture_force_srgb\<class_BaseMaterial3D_property_albedo_texture_force_srgb\>\`.

**Note:** Only effective when using the Forward+ and Mobile rendering
methods, not Compatibility.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **vertex_color_use_as_albedo** =
`false`{.docutils .literal}
:ref:\`🔗\<class_BaseMaterial3D_property_vertex_color_use_as_albedo\>\`

- \|void\| **set_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flag**(flag:
  :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|

If `true`{.docutils .literal}, the vertex color is used as albedo color.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **z_clip_scale** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_BaseMaterial3D_property_z_clip_scale\>\`

- \|void\| **set_z_clip_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_z_clip_scale**()

Scales the object being rendered towards the camera to avoid clipping
into things like walls. This is intended to be used for objects that are
fixed with respect to the camera like player arms, tools, etc. Lighting
and shadows will continue to work correctly when this setting is
adjusted, but screen-space effects like SSAO and SSR may break with
lower scales. Therefore, try to keep this setting as close to
`1.0`{.docutils .literal} as possible.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **get_feature**(feature:
:ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`) \|const\|
:ref:\`🔗\<class_BaseMaterial3D_method_get_feature\>\`

Returns `true`{.docutils .literal} if the specified `feature`{.docutils
.literal} is enabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_flag**(flag:
:ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`) \|const\|
:ref:\`🔗\<class_BaseMaterial3D_method_get_flag\>\`

Returns `true`{.docutils .literal} if the specified `flag`{.docutils
.literal} is enabled.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_texture**(param:
:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`) \|const\|
:ref:\`🔗\<class_BaseMaterial3D_method_get_texture\>\`

Returns the :ref:\`Texture2D\<class_Texture2D\>\` associated with the
specified texture `param`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_feature**(feature:
:ref:\`Feature\<enum_BaseMaterial3D_Feature\>\`, enable:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_BaseMaterial3D_method_set_feature\>\`

If `enable`{.docutils .literal} is `true`{.docutils .literal}, enables
the specified `feature`{.docutils .literal}. Many features that are
available in **BaseMaterial3D** need to be enabled before use. This way,
the cost for using the feature is only incurred when specified. Features
can also be enabled by setting their corresponding property to
`true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_flag**(flag: :ref:\`Flags\<enum_BaseMaterial3D_Flags\>\`,
enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_BaseMaterial3D_method_set_flag\>\`

If `enable`{.docutils .literal} is `true`{.docutils .literal}, enables
the specified `flag`{.docutils .literal}. Flags are optional behavior
that can be turned on and off. Only one flag can be enabled at a time
with this function, the flag enumerators cannot be bit-masked together
to enable or disable multiple flags at once. Flags can also be enabled
by setting their corresponding property to `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_texture**(param:
:ref:\`TextureParam\<enum_BaseMaterial3D_TextureParam\>\`, texture:
:ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_BaseMaterial3D_method_set_texture\>\`

Sets the texture for the slot specified by `param`{.docutils .literal}.
:::
::::::::::
:::::::::::
