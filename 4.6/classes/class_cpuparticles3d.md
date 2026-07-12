:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#cpuparticles3d .section}
[]{#class-cpuparticles3d}

# CPUParticles3D

**Inherits:** :ref:\`GeometryInstance3D\<class_GeometryInstance3D\>\`
**\<** :ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A CPU-based 3D particle emitter.

::: {#description .classref-introduction-group .section}
## Description

CPU-based 3D particle node used to create a variety of particle systems
and effects.

See also :ref:\`GPUParticles3D\<class_GPUParticles3D\>\`, which provides
the same functionality with hardware acceleration, but may not run on
older devices.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Particle systems (3D) \<../tutorials/3d/particles/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------- ------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                                     :ref:\`amount\<class_CPUParticles3D_property_amount\>\`                                           `8`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                 :ref:\`angle_curve\<class_CPUParticles3D_property_angle_curve\>\`                                  
  :ref:\`float\<class_float\>\`                                 :ref:\`angle_max\<class_CPUParticles3D_property_angle_max\>\`                                     `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`angle_min\<class_CPUParticles3D_property_angle_min\>\`                                     `0.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                 :ref:\`angular_velocity_curve\<class_CPUParticles3D_property_angular_velocity_curve\>\`            
  :ref:\`float\<class_float\>\`                                 :ref:\`angular_velocity_max\<class_CPUParticles3D_property_angular_velocity_max\>\`               `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`angular_velocity_min\<class_CPUParticles3D_property_angular_velocity_min\>\`               `0.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                 :ref:\`anim_offset_curve\<class_CPUParticles3D_property_anim_offset_curve\>\`                      
  :ref:\`float\<class_float\>\`                                 :ref:\`anim_offset_max\<class_CPUParticles3D_property_anim_offset_max\>\`                         `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`anim_offset_min\<class_CPUParticles3D_property_anim_offset_min\>\`                         `0.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                 :ref:\`anim_speed_curve\<class_CPUParticles3D_property_anim_speed_curve\>\`                        
  :ref:\`float\<class_float\>\`                                 :ref:\`anim_speed_max\<class_CPUParticles3D_property_anim_speed_max\>\`                           `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`anim_speed_min\<class_CPUParticles3D_property_anim_speed_min\>\`                           `0.0`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`                                 :ref:\`color\<class_CPUParticles3D_property_color\>\`                                             `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Gradient\<class_Gradient\>\`                           :ref:\`color_initial_ramp\<class_CPUParticles3D_property_color_initial_ramp\>\`                    
  :ref:\`Gradient\<class_Gradient\>\`                           :ref:\`color_ramp\<class_CPUParticles3D_property_color_ramp\>\`                                    
  :ref:\`Curve\<class_Curve\>\`                                 :ref:\`damping_curve\<class_CPUParticles3D_property_damping_curve\>\`                              
  :ref:\`float\<class_float\>\`                                 :ref:\`damping_max\<class_CPUParticles3D_property_damping_max\>\`                                 `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`damping_min\<class_CPUParticles3D_property_damping_min\>\`                                 `0.0`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                             :ref:\`direction\<class_CPUParticles3D_property_direction\>\`                                     `Vector3(1, 0, 0)`{.docutils .literal}
  :ref:\`DrawOrder\<enum_CPUParticles3D_DrawOrder\>\`           :ref:\`draw_order\<class_CPUParticles3D_property_draw_order\>\`                                   `0`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                             :ref:\`emission_box_extents\<class_CPUParticles3D_property_emission_box_extents\>\`                
  :ref:\`PackedColorArray\<class_PackedColorArray\>\`           :ref:\`emission_colors\<class_CPUParticles3D_property_emission_colors\>\`                         `PackedColorArray()`{.docutils .literal}
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`       :ref:\`emission_normals\<class_CPUParticles3D_property_emission_normals\>\`                        
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`       :ref:\`emission_points\<class_CPUParticles3D_property_emission_points\>\`                          
  :ref:\`Vector3\<class_Vector3\>\`                             :ref:\`emission_ring_axis\<class_CPUParticles3D_property_emission_ring_axis\>\`                    
  :ref:\`float\<class_float\>\`                                 :ref:\`emission_ring_cone_angle\<class_CPUParticles3D_property_emission_ring_cone_angle\>\`        
  :ref:\`float\<class_float\>\`                                 :ref:\`emission_ring_height\<class_CPUParticles3D_property_emission_ring_height\>\`                
  :ref:\`float\<class_float\>\`                                 :ref:\`emission_ring_inner_radius\<class_CPUParticles3D_property_emission_ring_inner_radius\>\`    
  :ref:\`float\<class_float\>\`                                 :ref:\`emission_ring_radius\<class_CPUParticles3D_property_emission_ring_radius\>\`                
  :ref:\`EmissionShape\<enum_CPUParticles3D_EmissionShape\>\`   :ref:\`emission_shape\<class_CPUParticles3D_property_emission_shape\>\`                           `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`emission_sphere_radius\<class_CPUParticles3D_property_emission_sphere_radius\>\`            
  :ref:\`bool\<class_bool\>\`                                   :ref:\`emitting\<class_CPUParticles3D_property_emitting\>\`                                       `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`explosiveness\<class_CPUParticles3D_property_explosiveness\>\`                             `0.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                     :ref:\`fixed_fps\<class_CPUParticles3D_property_fixed_fps\>\`                                     `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`flatness\<class_CPUParticles3D_property_flatness\>\`                                       `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                   :ref:\`fract_delta\<class_CPUParticles3D_property_fract_delta\>\`                                 `true`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                             :ref:\`gravity\<class_CPUParticles3D_property_gravity\>\`                                         `Vector3(0, `{.docutils .literal}[`-9.8,`{.docutils .literal}](.pre)` 0)`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                 :ref:\`hue_variation_curve\<class_CPUParticles3D_property_hue_variation_curve\>\`                  
  :ref:\`float\<class_float\>\`                                 :ref:\`hue_variation_max\<class_CPUParticles3D_property_hue_variation_max\>\`                     `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`hue_variation_min\<class_CPUParticles3D_property_hue_variation_min\>\`                     `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`initial_velocity_max\<class_CPUParticles3D_property_initial_velocity_max\>\`               `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`initial_velocity_min\<class_CPUParticles3D_property_initial_velocity_min\>\`               `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`lifetime\<class_CPUParticles3D_property_lifetime\>\`                                       `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`lifetime_randomness\<class_CPUParticles3D_property_lifetime_randomness\>\`                 `0.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                 :ref:\`linear_accel_curve\<class_CPUParticles3D_property_linear_accel_curve\>\`                    
  :ref:\`float\<class_float\>\`                                 :ref:\`linear_accel_max\<class_CPUParticles3D_property_linear_accel_max\>\`                       `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`linear_accel_min\<class_CPUParticles3D_property_linear_accel_min\>\`                       `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                   :ref:\`local_coords\<class_CPUParticles3D_property_local_coords\>\`                               `false`{.docutils .literal}
  :ref:\`Mesh\<class_Mesh\>\`                                   :ref:\`mesh\<class_CPUParticles3D_property_mesh\>\`                                                
  :ref:\`bool\<class_bool\>\`                                   :ref:\`one_shot\<class_CPUParticles3D_property_one_shot\>\`                                       `false`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                 :ref:\`orbit_velocity_curve\<class_CPUParticles3D_property_orbit_velocity_curve\>\`                
  :ref:\`float\<class_float\>\`                                 :ref:\`orbit_velocity_max\<class_CPUParticles3D_property_orbit_velocity_max\>\`                    
  :ref:\`float\<class_float\>\`                                 :ref:\`orbit_velocity_min\<class_CPUParticles3D_property_orbit_velocity_min\>\`                    
  :ref:\`bool\<class_bool\>\`                                   :ref:\`particle_flag_align_y\<class_CPUParticles3D_property_particle_flag_align_y\>\`             `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                   :ref:\`particle_flag_disable_z\<class_CPUParticles3D_property_particle_flag_disable_z\>\`         `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                   :ref:\`particle_flag_rotate_y\<class_CPUParticles3D_property_particle_flag_rotate_y\>\`           `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`preprocess\<class_CPUParticles3D_property_preprocess\>\`                                   `0.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                 :ref:\`radial_accel_curve\<class_CPUParticles3D_property_radial_accel_curve\>\`                    
  :ref:\`float\<class_float\>\`                                 :ref:\`radial_accel_max\<class_CPUParticles3D_property_radial_accel_max\>\`                       `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`radial_accel_min\<class_CPUParticles3D_property_radial_accel_min\>\`                       `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`randomness\<class_CPUParticles3D_property_randomness\>\`                                   `0.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                 :ref:\`scale_amount_curve\<class_CPUParticles3D_property_scale_amount_curve\>\`                    
  :ref:\`float\<class_float\>\`                                 :ref:\`scale_amount_max\<class_CPUParticles3D_property_scale_amount_max\>\`                       `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`scale_amount_min\<class_CPUParticles3D_property_scale_amount_min\>\`                       `1.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                 :ref:\`scale_curve_x\<class_CPUParticles3D_property_scale_curve_x\>\`                              
  :ref:\`Curve\<class_Curve\>\`                                 :ref:\`scale_curve_y\<class_CPUParticles3D_property_scale_curve_y\>\`                              
  :ref:\`Curve\<class_Curve\>\`                                 :ref:\`scale_curve_z\<class_CPUParticles3D_property_scale_curve_z\>\`                              
  :ref:\`int\<class_int\>\`                                     :ref:\`seed\<class_CPUParticles3D_property_seed\>\`                                               `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`speed_scale\<class_CPUParticles3D_property_speed_scale\>\`                                 `1.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                   :ref:\`split_scale\<class_CPUParticles3D_property_split_scale\>\`                                 `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`spread\<class_CPUParticles3D_property_spread\>\`                                           `45.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                 :ref:\`tangential_accel_curve\<class_CPUParticles3D_property_tangential_accel_curve\>\`            
  :ref:\`float\<class_float\>\`                                 :ref:\`tangential_accel_max\<class_CPUParticles3D_property_tangential_accel_max\>\`               `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`tangential_accel_min\<class_CPUParticles3D_property_tangential_accel_min\>\`               `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                   :ref:\`use_fixed_seed\<class_CPUParticles3D_property_use_fixed_seed\>\`                           `false`{.docutils .literal}
  :ref:\`AABB\<class_AABB\>\`                                   :ref:\`visibility_aabb\<class_CPUParticles3D_property_visibility_aabb\>\`                         `AABB(0, 0, 0, 0, 0, 0)`{.docutils .literal}
  ------------------------------------------------------------- ------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`AABB\<class_AABB\>\`     :ref:\`capture_aabb\<class_CPUParticles3D_method_capture_aabb\>\`() \|const\|
  \|void\|                        :ref:\`convert_from_particles\<class_CPUParticles3D_method_convert_from_particles\>\`(particles: :ref:\`Node\<class_Node\>\`)
  :ref:\`Curve\<class_Curve\>\`   :ref:\`get_param_curve\<class_CPUParticles3D_method_get_param_curve\>\`(param: :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|
  :ref:\`float\<class_float\>\`   :ref:\`get_param_max\<class_CPUParticles3D_method_get_param_max\>\`(param: :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|
  :ref:\`float\<class_float\>\`   :ref:\`get_param_min\<class_CPUParticles3D_method_get_param_min\>\`(param: :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`     :ref:\`get_particle_flag\<class_CPUParticles3D_method_get_particle_flag\>\`(particle_flag: :ref:\`ParticleFlags\<enum_CPUParticles3D_ParticleFlags\>\`) \|const\|
  \|void\|                        :ref:\`request_particles_process\<class_CPUParticles3D_method_request_particles_process\>\`(process_time: :ref:\`float\<class_float\>\`)
  \|void\|                        :ref:\`restart\<class_CPUParticles3D_method_restart\>\`(keep_seed: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                        :ref:\`set_param_curve\<class_CPUParticles3D_method_set_param_curve\>\`(param: :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, curve: :ref:\`Curve\<class_Curve\>\`)
  \|void\|                        :ref:\`set_param_max\<class_CPUParticles3D_method_set_param_max\>\`(param: :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value: :ref:\`float\<class_float\>\`)
  \|void\|                        :ref:\`set_param_min\<class_CPUParticles3D_method_set_param_min\>\`(param: :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value: :ref:\`float\<class_float\>\`)
  \|void\|                        :ref:\`set_particle_flag\<class_CPUParticles3D_method_set_particle_flag\>\`(particle_flag: :ref:\`ParticleFlags\<enum_CPUParticles3D_ParticleFlags\>\`, enable: :ref:\`bool\<class_bool\>\`)
  ------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**finished**() :ref:\`🔗\<class_CPUParticles3D_signal_finished\>\`

Emitted when all active particles have finished processing. When
:ref:\`one_shot\<class_CPUParticles3D_property_one_shot\>\` is disabled,
particles will process continuously, so this is never emitted.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **DrawOrder**: :ref:\`🔗\<enum_CPUParticles3D_DrawOrder\>\`

:ref:\`DrawOrder\<enum_CPUParticles3D_DrawOrder\>\` **DRAW_ORDER_INDEX**
= `0`{.docutils .literal}

Particles are drawn in the order emitted.

:ref:\`DrawOrder\<enum_CPUParticles3D_DrawOrder\>\`
**DRAW_ORDER_LIFETIME** = `1`{.docutils .literal}

Particles are drawn in order of remaining lifetime. In other words, the
particle with the highest lifetime is drawn at the front.

:ref:\`DrawOrder\<enum_CPUParticles3D_DrawOrder\>\`
**DRAW_ORDER_VIEW_DEPTH** = `2`{.docutils .literal}

Particles are drawn in order of depth.

------------------------------------------------------------------------

enum **Parameter**: :ref:\`🔗\<enum_CPUParticles3D_Parameter\>\`

:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`
**PARAM_INITIAL_LINEAR_VELOCITY** = `0`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles3D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles3D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles3D_method_set_param_curve\>\`
to set initial velocity properties.

:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`
**PARAM_ANGULAR_VELOCITY** = `1`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles3D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles3D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles3D_method_set_param_curve\>\`
to set angular velocity properties.

:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`
**PARAM_ORBIT_VELOCITY** = `2`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles3D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles3D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles3D_method_set_param_curve\>\`
to set orbital velocity properties.

:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`
**PARAM_LINEAR_ACCEL** = `3`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles3D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles3D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles3D_method_set_param_curve\>\`
to set linear acceleration properties.

:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`
**PARAM_RADIAL_ACCEL** = `4`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles3D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles3D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles3D_method_set_param_curve\>\`
to set radial acceleration properties.

:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`
**PARAM_TANGENTIAL_ACCEL** = `5`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles3D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles3D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles3D_method_set_param_curve\>\`
to set tangential acceleration properties.

:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\` **PARAM_DAMPING** =
`6`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles3D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles3D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles3D_method_set_param_curve\>\`
to set damping properties.

:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\` **PARAM_ANGLE** =
`7`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles3D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles3D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles3D_method_set_param_curve\>\`
to set angle properties.

:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\` **PARAM_SCALE** =
`8`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles3D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles3D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles3D_method_set_param_curve\>\`
to set scale properties.

:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`
**PARAM_HUE_VARIATION** = `9`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles3D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles3D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles3D_method_set_param_curve\>\`
to set hue variation properties.

:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\` **PARAM_ANIM_SPEED**
= `10`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles3D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles3D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles3D_method_set_param_curve\>\`
to set animation speed properties.

:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`
**PARAM_ANIM_OFFSET** = `11`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles3D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles3D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles3D_method_set_param_curve\>\`
to set animation offset properties.

:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\` **PARAM_MAX** =
`12`{.docutils .literal}

Represents the size of the
:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\` enum.

------------------------------------------------------------------------

enum **ParticleFlags**: :ref:\`🔗\<enum_CPUParticles3D_ParticleFlags\>\`

:ref:\`ParticleFlags\<enum_CPUParticles3D_ParticleFlags\>\`
**PARTICLE_FLAG_ALIGN_Y_TO_VELOCITY** = `0`{.docutils .literal}

Use with
:ref:\`set_particle_flag()\<class_CPUParticles3D_method_set_particle_flag\>\`
to set
:ref:\`particle_flag_align_y\<class_CPUParticles3D_property_particle_flag_align_y\>\`.

:ref:\`ParticleFlags\<enum_CPUParticles3D_ParticleFlags\>\`
**PARTICLE_FLAG_ROTATE_Y** = `1`{.docutils .literal}

Use with
:ref:\`set_particle_flag()\<class_CPUParticles3D_method_set_particle_flag\>\`
to set
:ref:\`particle_flag_rotate_y\<class_CPUParticles3D_property_particle_flag_rotate_y\>\`.

:ref:\`ParticleFlags\<enum_CPUParticles3D_ParticleFlags\>\`
**PARTICLE_FLAG_DISABLE_Z** = `2`{.docutils .literal}

Use with
:ref:\`set_particle_flag()\<class_CPUParticles3D_method_set_particle_flag\>\`
to set
:ref:\`particle_flag_disable_z\<class_CPUParticles3D_property_particle_flag_disable_z\>\`.

:ref:\`ParticleFlags\<enum_CPUParticles3D_ParticleFlags\>\`
**PARTICLE_FLAG_MAX** = `3`{.docutils .literal}

Represents the size of the
:ref:\`ParticleFlags\<enum_CPUParticles3D_ParticleFlags\>\` enum.

------------------------------------------------------------------------

enum **EmissionShape**: :ref:\`🔗\<enum_CPUParticles3D_EmissionShape\>\`

:ref:\`EmissionShape\<enum_CPUParticles3D_EmissionShape\>\`
**EMISSION_SHAPE_POINT** = `0`{.docutils .literal}

All particles will be emitted from a single point.

:ref:\`EmissionShape\<enum_CPUParticles3D_EmissionShape\>\`
**EMISSION_SHAPE_SPHERE** = `1`{.docutils .literal}

Particles will be emitted in the volume of a sphere.

:ref:\`EmissionShape\<enum_CPUParticles3D_EmissionShape\>\`
**EMISSION_SHAPE_SPHERE_SURFACE** = `2`{.docutils .literal}

Particles will be emitted on the surface of a sphere.

:ref:\`EmissionShape\<enum_CPUParticles3D_EmissionShape\>\`
**EMISSION_SHAPE_BOX** = `3`{.docutils .literal}

Particles will be emitted in the volume of a box.

:ref:\`EmissionShape\<enum_CPUParticles3D_EmissionShape\>\`
**EMISSION_SHAPE_POINTS** = `4`{.docutils .literal}

Particles will be emitted at a position chosen randomly among
:ref:\`emission_points\<class_CPUParticles3D_property_emission_points\>\`.
Particle color will be modulated by
:ref:\`emission_colors\<class_CPUParticles3D_property_emission_colors\>\`.

:ref:\`EmissionShape\<enum_CPUParticles3D_EmissionShape\>\`
**EMISSION_SHAPE_DIRECTED_POINTS** = `5`{.docutils .literal}

Particles will be emitted at a position chosen randomly among
:ref:\`emission_points\<class_CPUParticles3D_property_emission_points\>\`.
Particle velocity and rotation will be set based on
:ref:\`emission_normals\<class_CPUParticles3D_property_emission_normals\>\`.
Particle color will be modulated by
:ref:\`emission_colors\<class_CPUParticles3D_property_emission_colors\>\`.

:ref:\`EmissionShape\<enum_CPUParticles3D_EmissionShape\>\`
**EMISSION_SHAPE_RING** = `6`{.docutils .literal}

Particles will be emitted in a ring or cylinder.

:ref:\`EmissionShape\<enum_CPUParticles3D_EmissionShape\>\`
**EMISSION_SHAPE_MAX** = `7`{.docutils .literal}

Represents the size of the
:ref:\`EmissionShape\<enum_CPUParticles3D_EmissionShape\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **amount** = `8`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_amount\>\`

- \|void\| **set_amount**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_amount**()

Number of particles emitted in one emission cycle.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **angle_curve**
:ref:\`🔗\<class_CPUParticles3D_property_angle_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Each particle\'s rotation will be animated along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angle_max** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_angle_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Maximum angle.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angle_min** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_angle_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Minimum angle.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **angular_velocity_curve**
:ref:\`🔗\<class_CPUParticles3D_property_angular_velocity_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Each particle\'s angular velocity (rotation speed) will vary along this
:ref:\`Curve\<class_Curve\>\` over its lifetime. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_velocity_max** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_CPUParticles3D_property_angular_velocity_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Maximum initial angular velocity (rotation speed) applied to each
particle in *degrees* per second.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_velocity_min** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_CPUParticles3D_property_angular_velocity_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Minimum initial angular velocity (rotation speed) applied to each
particle in *degrees* per second.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **anim_offset_curve**
:ref:\`🔗\<class_CPUParticles3D_property_anim_offset_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Each particle\'s animation offset will vary along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **anim_offset_max** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_anim_offset_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Maximum animation offset.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **anim_offset_min** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_anim_offset_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Minimum animation offset.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **anim_speed_curve**
:ref:\`🔗\<class_CPUParticles3D_property_anim_speed_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Each particle\'s animation speed will vary along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **anim_speed_max** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_anim_speed_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Maximum particle animation speed.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **anim_speed_min** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_anim_speed_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Minimum particle animation speed.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **color** = `Color(1, 1, 1, 1)`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_color\>\`

- \|void\| **set_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_color**()

Each particle\'s initial color.

**Note:** :ref:\`color\<class_CPUParticles3D_property_color\>\`
multiplies the particle mesh\'s vertex colors. To have a visible effect
on a :ref:\`BaseMaterial3D\<class_BaseMaterial3D\>\`,
:ref:\`BaseMaterial3D.vertex_color_use_as_albedo\<class_BaseMaterial3D_property_vertex_color_use_as_albedo\>\`
*must* be `true`{.docutils .literal}. For a
:ref:\`ShaderMaterial\<class_ShaderMaterial\>\`,
`ALBEDO *= COLOR.rgb;`{.docutils .literal} must be inserted in the
shader\'s `fragment()`{.docutils .literal} function. Otherwise,
:ref:\`color\<class_CPUParticles3D_property_color\>\` will have no
visible effect.

------------------------------------------------------------------------

:ref:\`Gradient\<class_Gradient\>\` **color_initial_ramp**
:ref:\`🔗\<class_CPUParticles3D_property_color_initial_ramp\>\`

- \|void\| **set_color_initial_ramp**(value:
  :ref:\`Gradient\<class_Gradient\>\`)
- :ref:\`Gradient\<class_Gradient\>\` **get_color_initial_ramp**()

Each particle\'s initial color will vary along this
:ref:\`Gradient\<class_Gradient\>\` (multiplied with
:ref:\`color\<class_CPUParticles3D_property_color\>\`).

**Note:**
:ref:\`color_initial_ramp\<class_CPUParticles3D_property_color_initial_ramp\>\`
multiplies the particle mesh\'s vertex colors. To have a visible effect
on a :ref:\`BaseMaterial3D\<class_BaseMaterial3D\>\`,
:ref:\`BaseMaterial3D.vertex_color_use_as_albedo\<class_BaseMaterial3D_property_vertex_color_use_as_albedo\>\`
*must* be `true`{.docutils .literal}. For a
:ref:\`ShaderMaterial\<class_ShaderMaterial\>\`,
`ALBEDO *= COLOR.rgb;`{.docutils .literal} must be inserted in the
shader\'s `fragment()`{.docutils .literal} function. Otherwise,
:ref:\`color_initial_ramp\<class_CPUParticles3D_property_color_initial_ramp\>\`
will have no visible effect.

------------------------------------------------------------------------

:ref:\`Gradient\<class_Gradient\>\` **color_ramp**
:ref:\`🔗\<class_CPUParticles3D_property_color_ramp\>\`

- \|void\| **set_color_ramp**(value:
  :ref:\`Gradient\<class_Gradient\>\`)
- :ref:\`Gradient\<class_Gradient\>\` **get_color_ramp**()

Each particle\'s color will vary along this
:ref:\`Gradient\<class_Gradient\>\` over its lifetime (multiplied with
:ref:\`color\<class_CPUParticles3D_property_color\>\`).

**Note:**
:ref:\`color_ramp\<class_CPUParticles3D_property_color_ramp\>\`
multiplies the particle mesh\'s vertex colors. To have a visible effect
on a :ref:\`BaseMaterial3D\<class_BaseMaterial3D\>\`,
:ref:\`BaseMaterial3D.vertex_color_use_as_albedo\<class_BaseMaterial3D_property_vertex_color_use_as_albedo\>\`
*must* be `true`{.docutils .literal}. For a
:ref:\`ShaderMaterial\<class_ShaderMaterial\>\`,
`ALBEDO *= COLOR.rgb;`{.docutils .literal} must be inserted in the
shader\'s `fragment()`{.docutils .literal} function. Otherwise,
:ref:\`color_ramp\<class_CPUParticles3D_property_color_ramp\>\` will
have no visible effect.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **damping_curve**
:ref:\`🔗\<class_CPUParticles3D_property_damping_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Damping will vary along this :ref:\`Curve\<class_Curve\>\`. Should be a
unit :ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **damping_max** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_damping_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Maximum damping.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **damping_min** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_damping_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Minimum damping.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **direction** =
`Vector3(1, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_direction\>\`

- \|void\| **set_direction**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_direction**()

Unit vector specifying the particles\' emission direction.

------------------------------------------------------------------------

:ref:\`DrawOrder\<enum_CPUParticles3D_DrawOrder\>\` **draw_order** =
`0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_draw_order\>\`

- \|void\| **set_draw_order**(value:
  :ref:\`DrawOrder\<enum_CPUParticles3D_DrawOrder\>\`)
- :ref:\`DrawOrder\<enum_CPUParticles3D_DrawOrder\>\`
  **get_draw_order**()

Particle draw order.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **emission_box_extents**
:ref:\`🔗\<class_CPUParticles3D_property_emission_box_extents\>\`

- \|void\| **set_emission_box_extents**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_emission_box_extents**()

The rectangle\'s extents if
:ref:\`emission_shape\<class_CPUParticles3D_property_emission_shape\>\`
is set to
:ref:\`EMISSION_SHAPE_BOX\<class_CPUParticles3D_constant_EMISSION_SHAPE_BOX\>\`.

------------------------------------------------------------------------

:ref:\`PackedColorArray\<class_PackedColorArray\>\` **emission_colors**
= `PackedColorArray()`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_emission_colors\>\`

- \|void\| **set_emission_colors**(value:
  :ref:\`PackedColorArray\<class_PackedColorArray\>\`)
- :ref:\`PackedColorArray\<class_PackedColorArray\>\`
  **get_emission_colors**()

Sets the :ref:\`Color\<class_Color\>\`s to modulate particles by when
using
:ref:\`EMISSION_SHAPE_POINTS\<class_CPUParticles3D_constant_EMISSION_SHAPE_POINTS\>\`
or
:ref:\`EMISSION_SHAPE_DIRECTED_POINTS\<class_CPUParticles3D_constant_EMISSION_SHAPE_DIRECTED_POINTS\>\`.

**Note:**
:ref:\`emission_colors\<class_CPUParticles3D_property_emission_colors\>\`
multiplies the particle mesh\'s vertex colors. To have a visible effect
on a :ref:\`BaseMaterial3D\<class_BaseMaterial3D\>\`,
:ref:\`BaseMaterial3D.vertex_color_use_as_albedo\<class_BaseMaterial3D_property_vertex_color_use_as_albedo\>\`
*must* be `true`{.docutils .literal}. For a
:ref:\`ShaderMaterial\<class_ShaderMaterial\>\`,
`ALBEDO *= COLOR.rgb;`{.docutils .literal} must be inserted in the
shader\'s `fragment()`{.docutils .literal} function. Otherwise,
:ref:\`emission_colors\<class_CPUParticles3D_property_emission_colors\>\`
will have no visible effect.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedColorArray\<class_PackedColorArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**emission_normals**
:ref:\`🔗\<class_CPUParticles3D_property_emission_normals\>\`

- \|void\| **set_emission_normals**(value:
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`)
- :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
  **get_emission_normals**()

Sets the direction the particles will be emitted in when using
:ref:\`EMISSION_SHAPE_DIRECTED_POINTS\<class_CPUParticles3D_constant_EMISSION_SHAPE_DIRECTED_POINTS\>\`.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\` for more
details.

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**emission_points**
:ref:\`🔗\<class_CPUParticles3D_property_emission_points\>\`

- \|void\| **set_emission_points**(value:
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`)
- :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
  **get_emission_points**()

Sets the initial positions to spawn particles when using
:ref:\`EMISSION_SHAPE_POINTS\<class_CPUParticles3D_constant_EMISSION_SHAPE_POINTS\>\`
or
:ref:\`EMISSION_SHAPE_DIRECTED_POINTS\<class_CPUParticles3D_constant_EMISSION_SHAPE_DIRECTED_POINTS\>\`.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\` for more
details.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **emission_ring_axis**
:ref:\`🔗\<class_CPUParticles3D_property_emission_ring_axis\>\`

- \|void\| **set_emission_ring_axis**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_emission_ring_axis**()

The axis of the ring when using the emitter
:ref:\`EMISSION_SHAPE_RING\<class_CPUParticles3D_constant_EMISSION_SHAPE_RING\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **emission_ring_cone_angle**
:ref:\`🔗\<class_CPUParticles3D_property_emission_ring_cone_angle\>\`

- \|void\| **set_emission_ring_cone_angle**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_emission_ring_cone_angle**()

The angle of the cone when using the emitter
:ref:\`EMISSION_SHAPE_RING\<class_CPUParticles3D_constant_EMISSION_SHAPE_RING\>\`.
The default angle of 90 degrees results in a ring, while an angle of 0
degrees results in a cone. Intermediate values will result in a ring
where one end is larger than the other.

**Note:** Depending on
:ref:\`emission_ring_height\<class_CPUParticles3D_property_emission_ring_height\>\`,
the angle may be clamped if the ring\'s end is reached to form a perfect
cone.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **emission_ring_height**
:ref:\`🔗\<class_CPUParticles3D_property_emission_ring_height\>\`

- \|void\| **set_emission_ring_height**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_emission_ring_height**()

The height of the ring when using the emitter
:ref:\`EMISSION_SHAPE_RING\<class_CPUParticles3D_constant_EMISSION_SHAPE_RING\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **emission_ring_inner_radius**
:ref:\`🔗\<class_CPUParticles3D_property_emission_ring_inner_radius\>\`

- \|void\| **set_emission_ring_inner_radius**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_emission_ring_inner_radius**()

The inner radius of the ring when using the emitter
:ref:\`EMISSION_SHAPE_RING\<class_CPUParticles3D_constant_EMISSION_SHAPE_RING\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **emission_ring_radius**
:ref:\`🔗\<class_CPUParticles3D_property_emission_ring_radius\>\`

- \|void\| **set_emission_ring_radius**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_emission_ring_radius**()

The radius of the ring when using the emitter
:ref:\`EMISSION_SHAPE_RING\<class_CPUParticles3D_constant_EMISSION_SHAPE_RING\>\`.

------------------------------------------------------------------------

:ref:\`EmissionShape\<enum_CPUParticles3D_EmissionShape\>\`
**emission_shape** = `0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_emission_shape\>\`

- \|void\| **set_emission_shape**(value:
  :ref:\`EmissionShape\<enum_CPUParticles3D_EmissionShape\>\`)
- :ref:\`EmissionShape\<enum_CPUParticles3D_EmissionShape\>\`
  **get_emission_shape**()

Particles will be emitted inside this region.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **emission_sphere_radius**
:ref:\`🔗\<class_CPUParticles3D_property_emission_sphere_radius\>\`

- \|void\| **set_emission_sphere_radius**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_emission_sphere_radius**()

The sphere\'s radius if
:ref:\`EmissionShape\<enum_CPUParticles3D_EmissionShape\>\` is set to
:ref:\`EMISSION_SHAPE_SPHERE\<class_CPUParticles3D_constant_EMISSION_SHAPE_SPHERE\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **emitting** = `true`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_emitting\>\`

- \|void\| **set_emitting**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_emitting**()

If `true`{.docutils .literal}, particles are being emitted.
:ref:\`emitting\<class_CPUParticles3D_property_emitting\>\` can be used
to start and stop particles from emitting. However, if
:ref:\`one_shot\<class_CPUParticles3D_property_one_shot\>\` is
`true`{.docutils .literal} setting
:ref:\`emitting\<class_CPUParticles3D_property_emitting\>\` to
`true`{.docutils .literal} will not restart the emission cycle until
after all active particles finish processing. You can use the
:ref:\`finished\<class_CPUParticles3D_signal_finished\>\` signal to be
notified once all active particles finish processing.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **explosiveness** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_explosiveness\>\`

- \|void\| **set_explosiveness_ratio**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_explosiveness_ratio**()

How rapidly particles in an emission cycle are emitted. If greater than
`0`{.docutils .literal}, there will be a gap in emissions before the
next cycle begins.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **fixed_fps** = `0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_fixed_fps\>\`

- \|void\| **set_fixed_fps**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_fixed_fps**()

The particle system\'s frame rate is fixed to a value. For example,
changing the value to 2 will make the particles render at 2 frames per
second. Note this does not slow down the particle system itself.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **flatness** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_flatness\>\`

- \|void\| **set_flatness**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_flatness**()

Amount of :ref:\`spread\<class_CPUParticles3D_property_spread\>\` in Y/Z
plane. A value of `1`{.docutils .literal} restricts particles to X/Z
plane.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **fract_delta** = `true`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_fract_delta\>\`

- \|void\| **set_fractional_delta**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_fractional_delta**()

If `true`{.docutils .literal}, results in fractional delta calculation
which has a smoother particles display effect.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **gravity** = `Vector3(0, `{.docutils
.literal}[`-9.8,`{.docutils .literal}](.pre)` 0)`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_gravity\>\`

- \|void\| **set_gravity**(value: :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_gravity**()

Gravity applied to every particle.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **hue_variation_curve**
:ref:\`🔗\<class_CPUParticles3D_property_hue_variation_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Each particle\'s hue will vary along this :ref:\`Curve\<class_Curve\>\`.
Should be a unit :ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **hue_variation_max** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_hue_variation_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Maximum hue variation.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **hue_variation_min** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_hue_variation_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Minimum hue variation.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **initial_velocity_max** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_CPUParticles3D_property_initial_velocity_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Maximum value of the initial velocity.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **initial_velocity_min** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_CPUParticles3D_property_initial_velocity_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Minimum value of the initial velocity.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **lifetime** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_lifetime\>\`

- \|void\| **set_lifetime**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_lifetime**()

Amount of time each particle will exist.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **lifetime_randomness** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_CPUParticles3D_property_lifetime_randomness\>\`

- \|void\| **set_lifetime_randomness**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_lifetime_randomness**()

Particle lifetime randomness ratio.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **linear_accel_curve**
:ref:\`🔗\<class_CPUParticles3D_property_linear_accel_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Each particle\'s linear acceleration will vary along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_accel_max** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_linear_accel_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Maximum linear acceleration.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_accel_min** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_linear_accel_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Minimum linear acceleration.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **local_coords** = `false`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_local_coords\>\`

- \|void\| **set_use_local_coordinates**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_use_local_coordinates**()

If `true`{.docutils .literal}, particles use the parent node\'s
coordinate space (known as local coordinates). This will cause particles
to move and rotate along the **CPUParticles3D** node (and its parents)
when it is moved or rotated. If `false`{.docutils .literal}, particles
use global coordinates; they will not move or rotate along the
**CPUParticles3D** node (and its parents) when it is moved or rotated.

------------------------------------------------------------------------

:ref:\`Mesh\<class_Mesh\>\` **mesh**
:ref:\`🔗\<class_CPUParticles3D_property_mesh\>\`

- \|void\| **set_mesh**(value: :ref:\`Mesh\<class_Mesh\>\`)
- :ref:\`Mesh\<class_Mesh\>\` **get_mesh**()

The :ref:\`Mesh\<class_Mesh\>\` used for each particle. If
`null`{.docutils .literal}, particles will be spheres.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **one_shot** = `false`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_one_shot\>\`

- \|void\| **set_one_shot**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_one_shot**()

If `true`{.docutils .literal}, only one emission cycle occurs. If set
`true`{.docutils .literal} during a cycle, emission will stop at the
cycle\'s end.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **orbit_velocity_curve**
:ref:\`🔗\<class_CPUParticles3D_property_orbit_velocity_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Each particle\'s orbital velocity will vary along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **orbit_velocity_max**
:ref:\`🔗\<class_CPUParticles3D_property_orbit_velocity_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Maximum orbit velocity.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **orbit_velocity_min**
:ref:\`🔗\<class_CPUParticles3D_property_orbit_velocity_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Minimum orbit velocity.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **particle_flag_align_y** =
`false`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_particle_flag_align_y\>\`

- \|void\| **set_particle_flag**(particle_flag:
  :ref:\`ParticleFlags\<enum_CPUParticles3D_ParticleFlags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_particle_flag**(particle_flag:
  :ref:\`ParticleFlags\<enum_CPUParticles3D_ParticleFlags\>\`) \|const\|

Align Y axis of particle with the direction of its velocity.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **particle_flag_disable_z** =
`false`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_particle_flag_disable_z\>\`

- \|void\| **set_particle_flag**(particle_flag:
  :ref:\`ParticleFlags\<enum_CPUParticles3D_ParticleFlags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_particle_flag**(particle_flag:
  :ref:\`ParticleFlags\<enum_CPUParticles3D_ParticleFlags\>\`) \|const\|

If `true`{.docutils .literal}, particles will not move on the Z axis.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **particle_flag_rotate_y** =
`false`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_particle_flag_rotate_y\>\`

- \|void\| **set_particle_flag**(particle_flag:
  :ref:\`ParticleFlags\<enum_CPUParticles3D_ParticleFlags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_particle_flag**(particle_flag:
  :ref:\`ParticleFlags\<enum_CPUParticles3D_ParticleFlags\>\`) \|const\|

If `true`{.docutils .literal}, particles rotate around Y axis by
:ref:\`angle_min\<class_CPUParticles3D_property_angle_min\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **preprocess** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_preprocess\>\`

- \|void\| **set_pre_process_time**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_pre_process_time**()

Particle system starts as if it had already run for this many seconds.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **radial_accel_curve**
:ref:\`🔗\<class_CPUParticles3D_property_radial_accel_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Each particle\'s radial acceleration will vary along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radial_accel_max** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_radial_accel_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Maximum radial acceleration.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radial_accel_min** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_radial_accel_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Minimum radial acceleration.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **randomness** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_randomness\>\`

- \|void\| **set_randomness_ratio**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_randomness_ratio**()

Emission lifetime randomness ratio.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **scale_amount_curve**
:ref:\`🔗\<class_CPUParticles3D_property_scale_amount_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Each particle\'s scale will vary along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **scale_amount_max** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_scale_amount_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Maximum scale.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **scale_amount_min** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_scale_amount_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Minimum scale.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **scale_curve_x**
:ref:\`🔗\<class_CPUParticles3D_property_scale_curve_x\>\`

- \|void\| **set_scale_curve_x**(value: :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_scale_curve_x**()

Curve for the scale over life, along the x axis.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **scale_curve_y**
:ref:\`🔗\<class_CPUParticles3D_property_scale_curve_y\>\`

- \|void\| **set_scale_curve_y**(value: :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_scale_curve_y**()

Curve for the scale over life, along the y axis.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **scale_curve_z**
:ref:\`🔗\<class_CPUParticles3D_property_scale_curve_z\>\`

- \|void\| **set_scale_curve_z**(value: :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_scale_curve_z**()

Curve for the scale over life, along the z axis.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **seed** = `0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_seed\>\`

- \|void\| **set_seed**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_seed**()

Sets the random seed used by the particle system. Only effective if
:ref:\`use_fixed_seed\<class_CPUParticles3D_property_use_fixed_seed\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **speed_scale** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_speed_scale\>\`

- \|void\| **set_speed_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_speed_scale**()

Particle system\'s running speed scaling ratio. A value of `0`{.docutils
.literal} can be used to pause the particles.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **split_scale** = `false`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_split_scale\>\`

- \|void\| **set_split_scale**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_split_scale**()

If set to `true`{.docutils .literal}, three different scale curves can
be specified, one per scale axis.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **spread** = `45.0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_spread\>\`

- \|void\| **set_spread**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_spread**()

Each particle\'s initial direction range from `+spread`{.docutils
.literal} to [`-spread`{.docutils .literal}](.pre) degrees. Applied to
X/Z plane and Y/Z planes.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **tangential_accel_curve**
:ref:\`🔗\<class_CPUParticles3D_property_tangential_accel_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Each particle\'s tangential acceleration will vary along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **tangential_accel_max** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_CPUParticles3D_property_tangential_accel_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Maximum tangent acceleration.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **tangential_accel_min** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_CPUParticles3D_property_tangential_accel_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|

Minimum tangent acceleration.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_fixed_seed** = `false`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles3D_property_use_fixed_seed\>\`

- \|void\| **set_use_fixed_seed**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_use_fixed_seed**()

If `true`{.docutils .literal}, particles will use the same seed for
every simulation using the seed defined in
:ref:\`seed\<class_CPUParticles3D_property_seed\>\`. This is useful for
situations where the visual outcome should be consistent across replays,
for example when using Movie Maker mode.

------------------------------------------------------------------------

:ref:\`AABB\<class_AABB\>\` **visibility_aabb** =
`AABB(0, 0, 0, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles3D_property_visibility_aabb\>\`

- \|void\| **set_visibility_aabb**(value: :ref:\`AABB\<class_AABB\>\`)
- :ref:\`AABB\<class_AABB\>\` **get_visibility_aabb**()

The :ref:\`AABB\<class_AABB\>\` that determines the node\'s region which
needs to be visible on screen for the particle system to be active.

Grow the box if particles suddenly appear/disappear when the node
enters/exits the screen. The :ref:\`AABB\<class_AABB\>\` can be grown
via code or with the **Particles → Generate AABB** editor tool.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`AABB\<class_AABB\>\` **capture_aabb**() \|const\|
:ref:\`🔗\<class_CPUParticles3D_method_capture_aabb\>\`

Returns the axis-aligned bounding box that contains all the particles
that are active in the current frame.

------------------------------------------------------------------------

\|void\| **convert_from_particles**(particles:
:ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_CPUParticles3D_method_convert_from_particles\>\`

Sets this node\'s properties to match a given
:ref:\`GPUParticles3D\<class_GPUParticles3D\>\` node with an assigned
:ref:\`ParticleProcessMaterial\<class_ParticleProcessMaterial\>\`.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|
:ref:\`🔗\<class_CPUParticles3D_method_get_param_curve\>\`

Returns the :ref:\`Curve\<class_Curve\>\` of the parameter specified by
:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_param_max**(param:
:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|
:ref:\`🔗\<class_CPUParticles3D_method_get_param_max\>\`

Returns the maximum value range for the given parameter.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_param_min**(param:
:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`) \|const\|
:ref:\`🔗\<class_CPUParticles3D_method_get_param_min\>\`

Returns the minimum value range for the given parameter.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_particle_flag**(particle_flag:
:ref:\`ParticleFlags\<enum_CPUParticles3D_ParticleFlags\>\`) \|const\|
:ref:\`🔗\<class_CPUParticles3D_method_get_particle_flag\>\`

Returns the enabled state of the given particle flag.

------------------------------------------------------------------------

\|void\| **request_particles_process**(process_time:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_CPUParticles3D_method_request_particles_process\>\`

Requests the particles to process for extra process time during a single
frame.

Useful for particle playback, if used in combination with
:ref:\`use_fixed_seed\<class_CPUParticles3D_property_use_fixed_seed\>\`
or by calling :ref:\`restart()\<class_CPUParticles3D_method_restart\>\`
with parameter `keep_seed`{.docutils .literal} set to `true`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **restart**(keep_seed: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_CPUParticles3D_method_restart\>\`

Restarts the particle emitter.

If `keep_seed`{.docutils .literal} is `true`{.docutils .literal}, the
current random seed will be preserved. Useful for seeking and playback.

------------------------------------------------------------------------

\|void\| **set_param_curve**(param:
:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, curve:
:ref:\`Curve\<class_Curve\>\`)
:ref:\`🔗\<class_CPUParticles3D_method_set_param_curve\>\`

Sets the :ref:\`Curve\<class_Curve\>\` of the parameter specified by
:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

\|void\| **set_param_max**(param:
:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_CPUParticles3D_method_set_param_max\>\`

Sets the maximum value for the given parameter.

------------------------------------------------------------------------

\|void\| **set_param_min**(param:
:ref:\`Parameter\<enum_CPUParticles3D_Parameter\>\`, value:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_CPUParticles3D_method_set_param_min\>\`

Sets the minimum value for the given parameter.

------------------------------------------------------------------------

\|void\| **set_particle_flag**(particle_flag:
:ref:\`ParticleFlags\<enum_CPUParticles3D_ParticleFlags\>\`, enable:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_CPUParticles3D_method_set_particle_flag\>\`

Enables or disables the given particle flag.
:::
:::::::::::
::::::::::::
