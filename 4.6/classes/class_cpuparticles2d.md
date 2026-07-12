:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#cpuparticles2d .section}
[]{#class-cpuparticles2d}

# CPUParticles2D

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A CPU-based 2D particle emitter.

::: {#description .classref-introduction-group .section}
## Description

CPU-based 2D particle node used to create a variety of particle systems
and effects.

See also :ref:\`GPUParticles2D\<class_GPUParticles2D\>\`, which provides
the same functionality with hardware acceleration, but may not run on
older devices.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Particle systems (2D) \<../tutorials/2d/particle_systems_2d\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                                                 :ref:\`amount\<class_CPUParticles2D_property_amount\>\`                                           `8`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                             :ref:\`angle_curve\<class_CPUParticles2D_property_angle_curve\>\`                                  
  :ref:\`float\<class_float\>\`                                             :ref:\`angle_max\<class_CPUParticles2D_property_angle_max\>\`                                     `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`angle_min\<class_CPUParticles2D_property_angle_min\>\`                                     `0.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                             :ref:\`angular_velocity_curve\<class_CPUParticles2D_property_angular_velocity_curve\>\`            
  :ref:\`float\<class_float\>\`                                             :ref:\`angular_velocity_max\<class_CPUParticles2D_property_angular_velocity_max\>\`               `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`angular_velocity_min\<class_CPUParticles2D_property_angular_velocity_min\>\`               `0.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                             :ref:\`anim_offset_curve\<class_CPUParticles2D_property_anim_offset_curve\>\`                      
  :ref:\`float\<class_float\>\`                                             :ref:\`anim_offset_max\<class_CPUParticles2D_property_anim_offset_max\>\`                         `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`anim_offset_min\<class_CPUParticles2D_property_anim_offset_min\>\`                         `0.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                             :ref:\`anim_speed_curve\<class_CPUParticles2D_property_anim_speed_curve\>\`                        
  :ref:\`float\<class_float\>\`                                             :ref:\`anim_speed_max\<class_CPUParticles2D_property_anim_speed_max\>\`                           `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`anim_speed_min\<class_CPUParticles2D_property_anim_speed_min\>\`                           `0.0`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`                                             :ref:\`color\<class_CPUParticles2D_property_color\>\`                                             `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Gradient\<class_Gradient\>\`                                       :ref:\`color_initial_ramp\<class_CPUParticles2D_property_color_initial_ramp\>\`                    
  :ref:\`Gradient\<class_Gradient\>\`                                       :ref:\`color_ramp\<class_CPUParticles2D_property_color_ramp\>\`                                    
  :ref:\`Curve\<class_Curve\>\`                                             :ref:\`damping_curve\<class_CPUParticles2D_property_damping_curve\>\`                              
  :ref:\`float\<class_float\>\`                                             :ref:\`damping_max\<class_CPUParticles2D_property_damping_max\>\`                                 `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`damping_min\<class_CPUParticles2D_property_damping_min\>\`                                 `0.0`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                         :ref:\`direction\<class_CPUParticles2D_property_direction\>\`                                     `Vector2(1, 0)`{.docutils .literal}
  :ref:\`DrawOrder\<enum_CPUParticles2D_DrawOrder\>\`                       :ref:\`draw_order\<class_CPUParticles2D_property_draw_order\>\`                                   `0`{.docutils .literal}
  :ref:\`PackedColorArray\<class_PackedColorArray\>\`                       :ref:\`emission_colors\<class_CPUParticles2D_property_emission_colors\>\`                          
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`                   :ref:\`emission_normals\<class_CPUParticles2D_property_emission_normals\>\`                        
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`                   :ref:\`emission_points\<class_CPUParticles2D_property_emission_points\>\`                          
  :ref:\`Vector2\<class_Vector2\>\`                                         :ref:\`emission_rect_extents\<class_CPUParticles2D_property_emission_rect_extents\>\`              
  :ref:\`float\<class_float\>\`                                             :ref:\`emission_ring_inner_radius\<class_CPUParticles2D_property_emission_ring_inner_radius\>\`    
  :ref:\`float\<class_float\>\`                                             :ref:\`emission_ring_radius\<class_CPUParticles2D_property_emission_ring_radius\>\`                
  :ref:\`EmissionShape\<enum_CPUParticles2D_EmissionShape\>\`               :ref:\`emission_shape\<class_CPUParticles2D_property_emission_shape\>\`                           `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`emission_sphere_radius\<class_CPUParticles2D_property_emission_sphere_radius\>\`            
  :ref:\`bool\<class_bool\>\`                                               :ref:\`emitting\<class_CPUParticles2D_property_emitting\>\`                                       `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`explosiveness\<class_CPUParticles2D_property_explosiveness\>\`                             `0.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                 :ref:\`fixed_fps\<class_CPUParticles2D_property_fixed_fps\>\`                                     `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                               :ref:\`fract_delta\<class_CPUParticles2D_property_fract_delta\>\`                                 `true`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                         :ref:\`gravity\<class_CPUParticles2D_property_gravity\>\`                                         `Vector2(0, 980)`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                             :ref:\`hue_variation_curve\<class_CPUParticles2D_property_hue_variation_curve\>\`                  
  :ref:\`float\<class_float\>\`                                             :ref:\`hue_variation_max\<class_CPUParticles2D_property_hue_variation_max\>\`                     `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`hue_variation_min\<class_CPUParticles2D_property_hue_variation_min\>\`                     `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`initial_velocity_max\<class_CPUParticles2D_property_initial_velocity_max\>\`               `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`initial_velocity_min\<class_CPUParticles2D_property_initial_velocity_min\>\`               `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`lifetime\<class_CPUParticles2D_property_lifetime\>\`                                       `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`lifetime_randomness\<class_CPUParticles2D_property_lifetime_randomness\>\`                 `0.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                             :ref:\`linear_accel_curve\<class_CPUParticles2D_property_linear_accel_curve\>\`                    
  :ref:\`float\<class_float\>\`                                             :ref:\`linear_accel_max\<class_CPUParticles2D_property_linear_accel_max\>\`                       `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`linear_accel_min\<class_CPUParticles2D_property_linear_accel_min\>\`                       `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                               :ref:\`local_coords\<class_CPUParticles2D_property_local_coords\>\`                               `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                               :ref:\`one_shot\<class_CPUParticles2D_property_one_shot\>\`                                       `false`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                             :ref:\`orbit_velocity_curve\<class_CPUParticles2D_property_orbit_velocity_curve\>\`                
  :ref:\`float\<class_float\>\`                                             :ref:\`orbit_velocity_max\<class_CPUParticles2D_property_orbit_velocity_max\>\`                   `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`orbit_velocity_min\<class_CPUParticles2D_property_orbit_velocity_min\>\`                   `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                               :ref:\`particle_flag_align_y\<class_CPUParticles2D_property_particle_flag_align_y\>\`             `false`{.docutils .literal}
  :ref:\`PhysicsInterpolationMode\<enum_Node_PhysicsInterpolationMode\>\`   physics_interpolation_mode                                                                        `2`{.docutils .literal} (overrides :ref:\`Node\<class_Node_property_physics_interpolation_mode\>\`)
  :ref:\`float\<class_float\>\`                                             :ref:\`preprocess\<class_CPUParticles2D_property_preprocess\>\`                                   `0.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                             :ref:\`radial_accel_curve\<class_CPUParticles2D_property_radial_accel_curve\>\`                    
  :ref:\`float\<class_float\>\`                                             :ref:\`radial_accel_max\<class_CPUParticles2D_property_radial_accel_max\>\`                       `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`radial_accel_min\<class_CPUParticles2D_property_radial_accel_min\>\`                       `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`randomness\<class_CPUParticles2D_property_randomness\>\`                                   `0.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                             :ref:\`scale_amount_curve\<class_CPUParticles2D_property_scale_amount_curve\>\`                    
  :ref:\`float\<class_float\>\`                                             :ref:\`scale_amount_max\<class_CPUParticles2D_property_scale_amount_max\>\`                       `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`scale_amount_min\<class_CPUParticles2D_property_scale_amount_min\>\`                       `1.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                             :ref:\`scale_curve_x\<class_CPUParticles2D_property_scale_curve_x\>\`                              
  :ref:\`Curve\<class_Curve\>\`                                             :ref:\`scale_curve_y\<class_CPUParticles2D_property_scale_curve_y\>\`                              
  :ref:\`int\<class_int\>\`                                                 :ref:\`seed\<class_CPUParticles2D_property_seed\>\`                                               `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`speed_scale\<class_CPUParticles2D_property_speed_scale\>\`                                 `1.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                               :ref:\`split_scale\<class_CPUParticles2D_property_split_scale\>\`                                 `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`spread\<class_CPUParticles2D_property_spread\>\`                                           `45.0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                             :ref:\`tangential_accel_curve\<class_CPUParticles2D_property_tangential_accel_curve\>\`            
  :ref:\`float\<class_float\>\`                                             :ref:\`tangential_accel_max\<class_CPUParticles2D_property_tangential_accel_max\>\`               `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                             :ref:\`tangential_accel_min\<class_CPUParticles2D_property_tangential_accel_min\>\`               `0.0`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                     :ref:\`texture\<class_CPUParticles2D_property_texture\>\`                                          
  :ref:\`bool\<class_bool\>\`                                               :ref:\`use_fixed_seed\<class_CPUParticles2D_property_use_fixed_seed\>\`                           `false`{.docutils .literal}
  ------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                        :ref:\`convert_from_particles\<class_CPUParticles2D_method_convert_from_particles\>\`(particles: :ref:\`Node\<class_Node\>\`)
  :ref:\`Curve\<class_Curve\>\`   :ref:\`get_param_curve\<class_CPUParticles2D_method_get_param_curve\>\`(param: :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|
  :ref:\`float\<class_float\>\`   :ref:\`get_param_max\<class_CPUParticles2D_method_get_param_max\>\`(param: :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|
  :ref:\`float\<class_float\>\`   :ref:\`get_param_min\<class_CPUParticles2D_method_get_param_min\>\`(param: :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`     :ref:\`get_particle_flag\<class_CPUParticles2D_method_get_particle_flag\>\`(particle_flag: :ref:\`ParticleFlags\<enum_CPUParticles2D_ParticleFlags\>\`) \|const\|
  \|void\|                        :ref:\`request_particles_process\<class_CPUParticles2D_method_request_particles_process\>\`(process_time: :ref:\`float\<class_float\>\`)
  \|void\|                        :ref:\`restart\<class_CPUParticles2D_method_restart\>\`(keep_seed: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                        :ref:\`set_param_curve\<class_CPUParticles2D_method_set_param_curve\>\`(param: :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, curve: :ref:\`Curve\<class_Curve\>\`)
  \|void\|                        :ref:\`set_param_max\<class_CPUParticles2D_method_set_param_max\>\`(param: :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value: :ref:\`float\<class_float\>\`)
  \|void\|                        :ref:\`set_param_min\<class_CPUParticles2D_method_set_param_min\>\`(param: :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value: :ref:\`float\<class_float\>\`)
  \|void\|                        :ref:\`set_particle_flag\<class_CPUParticles2D_method_set_particle_flag\>\`(particle_flag: :ref:\`ParticleFlags\<enum_CPUParticles2D_ParticleFlags\>\`, enable: :ref:\`bool\<class_bool\>\`)
  ------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**finished**() :ref:\`🔗\<class_CPUParticles2D_signal_finished\>\`

Emitted when all active particles have finished processing. When
:ref:\`one_shot\<class_CPUParticles2D_property_one_shot\>\` is disabled,
particles will process continuously, so this is never emitted.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **DrawOrder**: :ref:\`🔗\<enum_CPUParticles2D_DrawOrder\>\`

:ref:\`DrawOrder\<enum_CPUParticles2D_DrawOrder\>\` **DRAW_ORDER_INDEX**
= `0`{.docutils .literal}

Particles are drawn in the order emitted.

:ref:\`DrawOrder\<enum_CPUParticles2D_DrawOrder\>\`
**DRAW_ORDER_LIFETIME** = `1`{.docutils .literal}

Particles are drawn in order of remaining lifetime. In other words, the
particle with the highest lifetime is drawn at the front.

------------------------------------------------------------------------

enum **Parameter**: :ref:\`🔗\<enum_CPUParticles2D_Parameter\>\`

:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`
**PARAM_INITIAL_LINEAR_VELOCITY** = `0`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles2D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles2D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles2D_method_set_param_curve\>\`
to set initial velocity properties.

:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`
**PARAM_ANGULAR_VELOCITY** = `1`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles2D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles2D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles2D_method_set_param_curve\>\`
to set angular velocity properties.

:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`
**PARAM_ORBIT_VELOCITY** = `2`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles2D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles2D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles2D_method_set_param_curve\>\`
to set orbital velocity properties.

:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`
**PARAM_LINEAR_ACCEL** = `3`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles2D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles2D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles2D_method_set_param_curve\>\`
to set linear acceleration properties.

:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`
**PARAM_RADIAL_ACCEL** = `4`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles2D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles2D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles2D_method_set_param_curve\>\`
to set radial acceleration properties.

:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`
**PARAM_TANGENTIAL_ACCEL** = `5`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles2D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles2D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles2D_method_set_param_curve\>\`
to set tangential acceleration properties.

:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\` **PARAM_DAMPING** =
`6`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles2D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles2D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles2D_method_set_param_curve\>\`
to set damping properties.

:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\` **PARAM_ANGLE** =
`7`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles2D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles2D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles2D_method_set_param_curve\>\`
to set angle properties.

:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\` **PARAM_SCALE** =
`8`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles2D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles2D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles2D_method_set_param_curve\>\`
to set scale properties.

:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`
**PARAM_HUE_VARIATION** = `9`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles2D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles2D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles2D_method_set_param_curve\>\`
to set hue variation properties.

:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\` **PARAM_ANIM_SPEED**
= `10`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles2D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles2D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles2D_method_set_param_curve\>\`
to set animation speed properties.

:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`
**PARAM_ANIM_OFFSET** = `11`{.docutils .literal}

Use with
:ref:\`set_param_min()\<class_CPUParticles2D_method_set_param_min\>\`,
:ref:\`set_param_max()\<class_CPUParticles2D_method_set_param_max\>\`,
and
:ref:\`set_param_curve()\<class_CPUParticles2D_method_set_param_curve\>\`
to set animation offset properties.

:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\` **PARAM_MAX** =
`12`{.docutils .literal}

Represents the size of the
:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\` enum.

------------------------------------------------------------------------

enum **ParticleFlags**: :ref:\`🔗\<enum_CPUParticles2D_ParticleFlags\>\`

:ref:\`ParticleFlags\<enum_CPUParticles2D_ParticleFlags\>\`
**PARTICLE_FLAG_ALIGN_Y_TO_VELOCITY** = `0`{.docutils .literal}

Use with
:ref:\`set_particle_flag()\<class_CPUParticles2D_method_set_particle_flag\>\`
to set
:ref:\`particle_flag_align_y\<class_CPUParticles2D_property_particle_flag_align_y\>\`.

:ref:\`ParticleFlags\<enum_CPUParticles2D_ParticleFlags\>\`
**PARTICLE_FLAG_ROTATE_Y** = `1`{.docutils .literal}

Present for consistency with 3D particle nodes, not used in 2D.

:ref:\`ParticleFlags\<enum_CPUParticles2D_ParticleFlags\>\`
**PARTICLE_FLAG_DISABLE_Z** = `2`{.docutils .literal}

Present for consistency with 3D particle nodes, not used in 2D.

:ref:\`ParticleFlags\<enum_CPUParticles2D_ParticleFlags\>\`
**PARTICLE_FLAG_MAX** = `3`{.docutils .literal}

Represents the size of the
:ref:\`ParticleFlags\<enum_CPUParticles2D_ParticleFlags\>\` enum.

------------------------------------------------------------------------

enum **EmissionShape**: :ref:\`🔗\<enum_CPUParticles2D_EmissionShape\>\`

:ref:\`EmissionShape\<enum_CPUParticles2D_EmissionShape\>\`
**EMISSION_SHAPE_POINT** = `0`{.docutils .literal}

All particles will be emitted from a single point.

:ref:\`EmissionShape\<enum_CPUParticles2D_EmissionShape\>\`
**EMISSION_SHAPE_SPHERE** = `1`{.docutils .literal}

Particles will be emitted in the volume of a sphere flattened to two
dimensions.

:ref:\`EmissionShape\<enum_CPUParticles2D_EmissionShape\>\`
**EMISSION_SHAPE_SPHERE_SURFACE** = `2`{.docutils .literal}

Particles will be emitted on the surface of a sphere flattened to two
dimensions.

:ref:\`EmissionShape\<enum_CPUParticles2D_EmissionShape\>\`
**EMISSION_SHAPE_RECTANGLE** = `3`{.docutils .literal}

Particles will be emitted in the area of a rectangle.

:ref:\`EmissionShape\<enum_CPUParticles2D_EmissionShape\>\`
**EMISSION_SHAPE_POINTS** = `4`{.docutils .literal}

Particles will be emitted at a position chosen randomly among
:ref:\`emission_points\<class_CPUParticles2D_property_emission_points\>\`.
Particle color will be modulated by
:ref:\`emission_colors\<class_CPUParticles2D_property_emission_colors\>\`.

:ref:\`EmissionShape\<enum_CPUParticles2D_EmissionShape\>\`
**EMISSION_SHAPE_DIRECTED_POINTS** = `5`{.docutils .literal}

Particles will be emitted at a position chosen randomly among
:ref:\`emission_points\<class_CPUParticles2D_property_emission_points\>\`.
Particle velocity and rotation will be set based on
:ref:\`emission_normals\<class_CPUParticles2D_property_emission_normals\>\`.
Particle color will be modulated by
:ref:\`emission_colors\<class_CPUParticles2D_property_emission_colors\>\`.

:ref:\`EmissionShape\<enum_CPUParticles2D_EmissionShape\>\`
**EMISSION_SHAPE_RING** = `6`{.docutils .literal}

Particles will be emitted in the area of a ring parameterized by its
outer and inner radius.

:ref:\`EmissionShape\<enum_CPUParticles2D_EmissionShape\>\`
**EMISSION_SHAPE_MAX** = `7`{.docutils .literal}

Represents the size of the
:ref:\`EmissionShape\<enum_CPUParticles2D_EmissionShape\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **amount** = `8`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles2D_property_amount\>\`

- \|void\| **set_amount**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_amount**()

Number of particles emitted in one emission cycle.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **angle_curve**
:ref:\`🔗\<class_CPUParticles2D_property_angle_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Each particle\'s rotation will be animated along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angle_max** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles2D_property_angle_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Maximum initial rotation applied to each particle, in degrees.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angle_min** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles2D_property_angle_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Minimum equivalent of
:ref:\`angle_max\<class_CPUParticles2D_property_angle_max\>\`.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **angular_velocity_curve**
:ref:\`🔗\<class_CPUParticles2D_property_angular_velocity_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Each particle\'s angular velocity will vary along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_velocity_max** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_CPUParticles2D_property_angular_velocity_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Maximum initial angular velocity (rotation speed) applied to each
particle in *degrees* per second.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angular_velocity_min** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_CPUParticles2D_property_angular_velocity_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Minimum equivalent of
:ref:\`angular_velocity_max\<class_CPUParticles2D_property_angular_velocity_max\>\`.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **anim_offset_curve**
:ref:\`🔗\<class_CPUParticles2D_property_anim_offset_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Each particle\'s animation offset will vary along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **anim_offset_max** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_anim_offset_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Maximum animation offset that corresponds to frame index in the texture.
`0`{.docutils .literal} is the first frame, `1`{.docutils .literal} is
the last one. See
:ref:\`CanvasItemMaterial.particles_animation\<class_CanvasItemMaterial_property_particles_animation\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **anim_offset_min** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_anim_offset_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Minimum equivalent of
:ref:\`anim_offset_max\<class_CPUParticles2D_property_anim_offset_max\>\`.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **anim_speed_curve**
:ref:\`🔗\<class_CPUParticles2D_property_anim_speed_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Each particle\'s animation speed will vary along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **anim_speed_max** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_anim_speed_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Maximum particle animation speed. Animation speed of `1`{.docutils
.literal} means that the particles will make full `0`{.docutils
.literal} to `1`{.docutils .literal} offset cycle during lifetime,
`2`{.docutils .literal} means `2`{.docutils .literal} cycles etc.

With animation speed greater than `1`{.docutils .literal}, remember to
enable
:ref:\`CanvasItemMaterial.particles_anim_loop\<class_CanvasItemMaterial_property_particles_anim_loop\>\`
property if you want the animation to repeat.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **anim_speed_min** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_anim_speed_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Minimum equivalent of
:ref:\`anim_speed_max\<class_CPUParticles2D_property_anim_speed_max\>\`.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **color** = `Color(1, 1, 1, 1)`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_color\>\`

- \|void\| **set_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_color**()

Each particle\'s initial color. If
:ref:\`texture\<class_CPUParticles2D_property_texture\>\` is defined, it
will be multiplied by this color.

------------------------------------------------------------------------

:ref:\`Gradient\<class_Gradient\>\` **color_initial_ramp**
:ref:\`🔗\<class_CPUParticles2D_property_color_initial_ramp\>\`

- \|void\| **set_color_initial_ramp**(value:
  :ref:\`Gradient\<class_Gradient\>\`)
- :ref:\`Gradient\<class_Gradient\>\` **get_color_initial_ramp**()

Each particle\'s initial color will vary along this
:ref:\`Gradient\<class_Gradient\>\` (multiplied with
:ref:\`color\<class_CPUParticles2D_property_color\>\`).

------------------------------------------------------------------------

:ref:\`Gradient\<class_Gradient\>\` **color_ramp**
:ref:\`🔗\<class_CPUParticles2D_property_color_ramp\>\`

- \|void\| **set_color_ramp**(value:
  :ref:\`Gradient\<class_Gradient\>\`)
- :ref:\`Gradient\<class_Gradient\>\` **get_color_ramp**()

Each particle\'s color will vary along this
:ref:\`Gradient\<class_Gradient\>\` over its lifetime (multiplied with
:ref:\`color\<class_CPUParticles2D_property_color\>\`).

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **damping_curve**
:ref:\`🔗\<class_CPUParticles2D_property_damping_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Damping will vary along this :ref:\`Curve\<class_Curve\>\`. Should be a
unit :ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **damping_max** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_damping_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

The maximum rate at which particles lose velocity. For example value of
`100`{.docutils .literal} means that the particle will go from
`100`{.docutils .literal} velocity to `0`{.docutils .literal} in
`1`{.docutils .literal} second.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **damping_min** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_damping_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Minimum equivalent of
:ref:\`damping_max\<class_CPUParticles2D_property_damping_max\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **direction** =
`Vector2(1, 0)`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles2D_property_direction\>\`

- \|void\| **set_direction**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_direction**()

Unit vector specifying the particles\' emission direction.

------------------------------------------------------------------------

:ref:\`DrawOrder\<enum_CPUParticles2D_DrawOrder\>\` **draw_order** =
`0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles2D_property_draw_order\>\`

- \|void\| **set_draw_order**(value:
  :ref:\`DrawOrder\<enum_CPUParticles2D_DrawOrder\>\`)
- :ref:\`DrawOrder\<enum_CPUParticles2D_DrawOrder\>\`
  **get_draw_order**()

Particle draw order.

------------------------------------------------------------------------

:ref:\`PackedColorArray\<class_PackedColorArray\>\` **emission_colors**
:ref:\`🔗\<class_CPUParticles2D_property_emission_colors\>\`

- \|void\| **set_emission_colors**(value:
  :ref:\`PackedColorArray\<class_PackedColorArray\>\`)
- :ref:\`PackedColorArray\<class_PackedColorArray\>\`
  **get_emission_colors**()

Sets the :ref:\`Color\<class_Color\>\`s to modulate particles by when
using
:ref:\`EMISSION_SHAPE_POINTS\<class_CPUParticles2D_constant_EMISSION_SHAPE_POINTS\>\`
or
:ref:\`EMISSION_SHAPE_DIRECTED_POINTS\<class_CPUParticles2D_constant_EMISSION_SHAPE_DIRECTED_POINTS\>\`.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedColorArray\<class_PackedColorArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**emission_normals**
:ref:\`🔗\<class_CPUParticles2D_property_emission_normals\>\`

- \|void\| **set_emission_normals**(value:
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
- :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
  **get_emission_normals**()

Sets the direction the particles will be emitted in when using
:ref:\`EMISSION_SHAPE_DIRECTED_POINTS\<class_CPUParticles2D_constant_EMISSION_SHAPE_DIRECTED_POINTS\>\`.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` for more
details.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**emission_points**
:ref:\`🔗\<class_CPUParticles2D_property_emission_points\>\`

- \|void\| **set_emission_points**(value:
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
- :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
  **get_emission_points**()

Sets the initial positions to spawn particles when using
:ref:\`EMISSION_SHAPE_POINTS\<class_CPUParticles2D_constant_EMISSION_SHAPE_POINTS\>\`
or
:ref:\`EMISSION_SHAPE_DIRECTED_POINTS\<class_CPUParticles2D_constant_EMISSION_SHAPE_DIRECTED_POINTS\>\`.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` for more
details.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **emission_rect_extents**
:ref:\`🔗\<class_CPUParticles2D_property_emission_rect_extents\>\`

- \|void\| **set_emission_rect_extents**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_emission_rect_extents**()

The rectangle\'s extents if
:ref:\`emission_shape\<class_CPUParticles2D_property_emission_shape\>\`
is set to
:ref:\`EMISSION_SHAPE_RECTANGLE\<class_CPUParticles2D_constant_EMISSION_SHAPE_RECTANGLE\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **emission_ring_inner_radius**
:ref:\`🔗\<class_CPUParticles2D_property_emission_ring_inner_radius\>\`

- \|void\| **set_emission_ring_inner_radius**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_emission_ring_inner_radius**()

The ring\'s inner radius if
:ref:\`emission_shape\<class_CPUParticles2D_property_emission_shape\>\`
is set to
:ref:\`EMISSION_SHAPE_RING\<class_CPUParticles2D_constant_EMISSION_SHAPE_RING\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **emission_ring_radius**
:ref:\`🔗\<class_CPUParticles2D_property_emission_ring_radius\>\`

- \|void\| **set_emission_ring_radius**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_emission_ring_radius**()

The ring\'s outer radius if
:ref:\`emission_shape\<class_CPUParticles2D_property_emission_shape\>\`
is set to
:ref:\`EMISSION_SHAPE_RING\<class_CPUParticles2D_constant_EMISSION_SHAPE_RING\>\`.

------------------------------------------------------------------------

:ref:\`EmissionShape\<enum_CPUParticles2D_EmissionShape\>\`
**emission_shape** = `0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles2D_property_emission_shape\>\`

- \|void\| **set_emission_shape**(value:
  :ref:\`EmissionShape\<enum_CPUParticles2D_EmissionShape\>\`)
- :ref:\`EmissionShape\<enum_CPUParticles2D_EmissionShape\>\`
  **get_emission_shape**()

Particles will be emitted inside this region.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **emission_sphere_radius**
:ref:\`🔗\<class_CPUParticles2D_property_emission_sphere_radius\>\`

- \|void\| **set_emission_sphere_radius**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_emission_sphere_radius**()

The sphere\'s radius if
:ref:\`emission_shape\<class_CPUParticles2D_property_emission_shape\>\`
is set to
:ref:\`EMISSION_SHAPE_SPHERE\<class_CPUParticles2D_constant_EMISSION_SHAPE_SPHERE\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **emitting** = `true`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles2D_property_emitting\>\`

- \|void\| **set_emitting**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_emitting**()

If `true`{.docutils .literal}, particles are being emitted.
:ref:\`emitting\<class_CPUParticles2D_property_emitting\>\` can be used
to start and stop particles from emitting. However, if
:ref:\`one_shot\<class_CPUParticles2D_property_one_shot\>\` is
`true`{.docutils .literal} setting
:ref:\`emitting\<class_CPUParticles2D_property_emitting\>\` to
`true`{.docutils .literal} will not restart the emission cycle until
after all active particles finish processing. You can use the
:ref:\`finished\<class_CPUParticles2D_signal_finished\>\` signal to be
notified once all active particles finish processing.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **explosiveness** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_explosiveness\>\`

- \|void\| **set_explosiveness_ratio**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_explosiveness_ratio**()

How rapidly particles in an emission cycle are emitted. If greater than
`0`{.docutils .literal}, there will be a gap in emissions before the
next cycle begins.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **fixed_fps** = `0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles2D_property_fixed_fps\>\`

- \|void\| **set_fixed_fps**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_fixed_fps**()

The particle system\'s frame rate is fixed to a value. For example,
changing the value to 2 will make the particles render at 2 frames per
second. Note this does not slow down the simulation of the particle
system itself.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **fract_delta** = `true`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles2D_property_fract_delta\>\`

- \|void\| **set_fractional_delta**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_fractional_delta**()

If `true`{.docutils .literal}, results in fractional delta calculation
which has a smoother particles display effect.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **gravity** =
`Vector2(0, 980)`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles2D_property_gravity\>\`

- \|void\| **set_gravity**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_gravity**()

Gravity applied to every particle.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **hue_variation_curve**
:ref:\`🔗\<class_CPUParticles2D_property_hue_variation_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Each particle\'s hue will vary along this :ref:\`Curve\<class_Curve\>\`.
Should be a unit :ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **hue_variation_max** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_hue_variation_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Maximum initial hue variation applied to each particle. It will shift
the particle color\'s hue.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **hue_variation_min** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_hue_variation_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Minimum equivalent of
:ref:\`hue_variation_max\<class_CPUParticles2D_property_hue_variation_max\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **initial_velocity_max** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_CPUParticles2D_property_initial_velocity_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Maximum initial velocity magnitude for each particle. Direction comes
from :ref:\`direction\<class_CPUParticles2D_property_direction\>\` and
:ref:\`spread\<class_CPUParticles2D_property_spread\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **initial_velocity_min** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_CPUParticles2D_property_initial_velocity_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Minimum equivalent of
:ref:\`initial_velocity_max\<class_CPUParticles2D_property_initial_velocity_max\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **lifetime** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles2D_property_lifetime\>\`

- \|void\| **set_lifetime**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_lifetime**()

Amount of time each particle will exist.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **lifetime_randomness** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_CPUParticles2D_property_lifetime_randomness\>\`

- \|void\| **set_lifetime_randomness**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_lifetime_randomness**()

Particle lifetime randomness ratio.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **linear_accel_curve**
:ref:\`🔗\<class_CPUParticles2D_property_linear_accel_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Each particle\'s linear acceleration will vary along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_accel_max** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_linear_accel_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Maximum linear acceleration applied to each particle in the direction of
motion.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_accel_min** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_linear_accel_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Minimum equivalent of
:ref:\`linear_accel_max\<class_CPUParticles2D_property_linear_accel_max\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **local_coords** = `false`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_local_coords\>\`

- \|void\| **set_use_local_coordinates**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_use_local_coordinates**()

If `true`{.docutils .literal}, particles use the parent node\'s
coordinate space (known as local coordinates). This will cause particles
to move and rotate along the **CPUParticles2D** node (and its parents)
when it is moved or rotated. If `false`{.docutils .literal}, particles
use global coordinates; they will not move or rotate along the
**CPUParticles2D** node (and its parents) when it is moved or rotated.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **one_shot** = `false`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles2D_property_one_shot\>\`

- \|void\| **set_one_shot**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_one_shot**()

If `true`{.docutils .literal}, only one emission cycle occurs. If set
`true`{.docutils .literal} during a cycle, emission will stop at the
cycle\'s end.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **orbit_velocity_curve**
:ref:\`🔗\<class_CPUParticles2D_property_orbit_velocity_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Each particle\'s orbital velocity will vary along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **orbit_velocity_max** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_CPUParticles2D_property_orbit_velocity_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Maximum orbital velocity applied to each particle. Makes the particles
circle around origin. Specified in number of full rotations around
origin per second.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **orbit_velocity_min** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_CPUParticles2D_property_orbit_velocity_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Minimum equivalent of
:ref:\`orbit_velocity_max\<class_CPUParticles2D_property_orbit_velocity_max\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **particle_flag_align_y** =
`false`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles2D_property_particle_flag_align_y\>\`

- \|void\| **set_particle_flag**(particle_flag:
  :ref:\`ParticleFlags\<enum_CPUParticles2D_ParticleFlags\>\`, enable:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_particle_flag**(particle_flag:
  :ref:\`ParticleFlags\<enum_CPUParticles2D_ParticleFlags\>\`) \|const\|

Align Y axis of particle with the direction of its velocity.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **preprocess** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles2D_property_preprocess\>\`

- \|void\| **set_pre_process_time**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_pre_process_time**()

Particle system starts as if it had already run for this many seconds.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **radial_accel_curve**
:ref:\`🔗\<class_CPUParticles2D_property_radial_accel_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Each particle\'s radial acceleration will vary along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radial_accel_max** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_radial_accel_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Maximum radial acceleration applied to each particle. Makes particle
accelerate away from the origin or towards it if negative.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **radial_accel_min** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_radial_accel_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Minimum equivalent of
:ref:\`radial_accel_max\<class_CPUParticles2D_property_radial_accel_max\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **randomness** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles2D_property_randomness\>\`

- \|void\| **set_randomness_ratio**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_randomness_ratio**()

Emission lifetime randomness ratio.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **scale_amount_curve**
:ref:\`🔗\<class_CPUParticles2D_property_scale_amount_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Each particle\'s scale will vary along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **scale_amount_max** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_scale_amount_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Maximum initial scale applied to each particle.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **scale_amount_min** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_scale_amount_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Minimum equivalent of
:ref:\`scale_amount_max\<class_CPUParticles2D_property_scale_amount_max\>\`.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **scale_curve_x**
:ref:\`🔗\<class_CPUParticles2D_property_scale_curve_x\>\`

- \|void\| **set_scale_curve_x**(value: :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_scale_curve_x**()

Each particle\'s horizontal scale will vary along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

:ref:\`split_scale\<class_CPUParticles2D_property_split_scale\>\` must
be enabled.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **scale_curve_y**
:ref:\`🔗\<class_CPUParticles2D_property_scale_curve_y\>\`

- \|void\| **set_scale_curve_y**(value: :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_scale_curve_y**()

Each particle\'s vertical scale will vary along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

:ref:\`split_scale\<class_CPUParticles2D_property_split_scale\>\` must
be enabled.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **seed** = `0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles2D_property_seed\>\`

- \|void\| **set_seed**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_seed**()

Sets the random seed used by the particle system. Only effective if
:ref:\`use_fixed_seed\<class_CPUParticles2D_property_use_fixed_seed\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **speed_scale** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_speed_scale\>\`

- \|void\| **set_speed_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_speed_scale**()

Particle system\'s running speed scaling ratio. A value of `0`{.docutils
.literal} can be used to pause the particles.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **split_scale** = `false`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_split_scale\>\`

- \|void\| **set_split_scale**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_split_scale**()

If `true`{.docutils .literal}, the scale curve will be split into x and
y components. See
:ref:\`scale_curve_x\<class_CPUParticles2D_property_scale_curve_x\>\`
and
:ref:\`scale_curve_y\<class_CPUParticles2D_property_scale_curve_y\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **spread** = `45.0`{.docutils .literal}
:ref:\`🔗\<class_CPUParticles2D_property_spread\>\`

- \|void\| **set_spread**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_spread**()

Each particle\'s initial direction range from `+spread`{.docutils
.literal} to [`-spread`{.docutils .literal}](.pre) degrees.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **tangential_accel_curve**
:ref:\`🔗\<class_CPUParticles2D_property_tangential_accel_curve\>\`

- \|void\| **set_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, curve:
  :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Each particle\'s tangential acceleration will vary along this
:ref:\`Curve\<class_Curve\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **tangential_accel_max** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_CPUParticles2D_property_tangential_accel_max\>\`

- \|void\| **set_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_max**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Maximum tangential acceleration applied to each particle. Tangential
acceleration is perpendicular to the particle\'s velocity giving the
particles a swirling motion.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **tangential_accel_min** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_CPUParticles2D_property_tangential_accel_min\>\`

- \|void\| **set_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_param_min**(param:
  :ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|

Minimum equivalent of
:ref:\`tangential_accel_max\<class_CPUParticles2D_property_tangential_accel_max\>\`.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture**
:ref:\`🔗\<class_CPUParticles2D_property_texture\>\`

- \|void\| **set_texture**(value: :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**()

Particle texture. If `null`{.docutils .literal}, particles will be
squares.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_fixed_seed** = `false`{.docutils
.literal} :ref:\`🔗\<class_CPUParticles2D_property_use_fixed_seed\>\`

- \|void\| **set_use_fixed_seed**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_use_fixed_seed**()

If `true`{.docutils .literal}, particles will use the same seed for
every simulation using the seed defined in
:ref:\`seed\<class_CPUParticles2D_property_seed\>\`. This is useful for
situations where the visual outcome should be consistent across replays,
for example when using Movie Maker mode.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **convert_from_particles**(particles:
:ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_CPUParticles2D_method_convert_from_particles\>\`

Sets this node\'s properties to match a given
:ref:\`GPUParticles2D\<class_GPUParticles2D\>\` node with an assigned
:ref:\`ParticleProcessMaterial\<class_ParticleProcessMaterial\>\`.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **get_param_curve**(param:
:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|
:ref:\`🔗\<class_CPUParticles2D_method_get_param_curve\>\`

Returns the :ref:\`Curve\<class_Curve\>\` of the parameter specified by
:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_param_max**(param:
:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|
:ref:\`🔗\<class_CPUParticles2D_method_get_param_max\>\`

Returns the maximum value range for the given parameter.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_param_min**(param:
:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`) \|const\|
:ref:\`🔗\<class_CPUParticles2D_method_get_param_min\>\`

Returns the minimum value range for the given parameter.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_particle_flag**(particle_flag:
:ref:\`ParticleFlags\<enum_CPUParticles2D_ParticleFlags\>\`) \|const\|
:ref:\`🔗\<class_CPUParticles2D_method_get_particle_flag\>\`

Returns the enabled state of the given particle flag.

------------------------------------------------------------------------

\|void\| **request_particles_process**(process_time:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_CPUParticles2D_method_request_particles_process\>\`

Requests the particles to process for extra process time during a single
frame.

Useful for particle playback, if used in combination with
:ref:\`use_fixed_seed\<class_CPUParticles2D_property_use_fixed_seed\>\`
or by calling :ref:\`restart()\<class_CPUParticles2D_method_restart\>\`
with parameter `keep_seed`{.docutils .literal} set to `true`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **restart**(keep_seed: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_CPUParticles2D_method_restart\>\`

Restarts the particle emitter.

If `keep_seed`{.docutils .literal} is `true`{.docutils .literal}, the
current random seed will be preserved. Useful for seeking and playback.

------------------------------------------------------------------------

\|void\| **set_param_curve**(param:
:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, curve:
:ref:\`Curve\<class_Curve\>\`)
:ref:\`🔗\<class_CPUParticles2D_method_set_param_curve\>\`

Sets the :ref:\`Curve\<class_Curve\>\` of the parameter specified by
:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

\|void\| **set_param_max**(param:
:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_CPUParticles2D_method_set_param_max\>\`

Sets the maximum value for the given parameter.

------------------------------------------------------------------------

\|void\| **set_param_min**(param:
:ref:\`Parameter\<enum_CPUParticles2D_Parameter\>\`, value:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_CPUParticles2D_method_set_param_min\>\`

Sets the minimum value for the given parameter.

------------------------------------------------------------------------

\|void\| **set_particle_flag**(particle_flag:
:ref:\`ParticleFlags\<enum_CPUParticles2D_ParticleFlags\>\`, enable:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_CPUParticles2D_method_set_particle_flag\>\`

Enables or disables the given particle flag.
:::
:::::::::::
::::::::::::
