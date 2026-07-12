:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#globalscope .section}
[]{#class-globalscope}

# \@GlobalScope

Global scope constants and functions.

:::: {#description .classref-introduction-group .section}
## Description

A list of global scope enumerated constants and built-in functions. This
is all that resides in the globals, constants regarding error codes,
keycodes, property hints, etc.

Singletons are also documented here, since they can be accessed from
anywhere.

For the entries that can only be accessed from scripts written in
GDScript, see :ref:\`@GDScript\<class_@GDScript\>\`.

::: {.admonition .note}
Note

There are notable differences when using this API with C#. See
:ref:\`doc_c_sharp_differences\` for more information.
:::
::::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Random number generation
  \<../tutorials/math/random_number_generation\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------------------- ----------------------------------------------------------------------------------------------
  :ref:\`AudioServer\<class_AudioServer\>\`                               :ref:\`AudioServer\<class_@GlobalScope_property_AudioServer\>\`
  :ref:\`CameraServer\<class_CameraServer\>\`                             :ref:\`CameraServer\<class_@GlobalScope_property_CameraServer\>\`
  :ref:\`ClassDB\<class_ClassDB\>\`                                       :ref:\`ClassDB\<class_@GlobalScope_property_ClassDB\>\`
  :ref:\`DisplayServer\<class_DisplayServer\>\`                           :ref:\`DisplayServer\<class_@GlobalScope_property_DisplayServer\>\`
  :ref:\`EditorInterface\<class_EditorInterface\>\`                       :ref:\`EditorInterface\<class_@GlobalScope_property_EditorInterface\>\`
  :ref:\`Engine\<class_Engine\>\`                                         :ref:\`Engine\<class_@GlobalScope_property_Engine\>\`
  :ref:\`EngineDebugger\<class_EngineDebugger\>\`                         :ref:\`EngineDebugger\<class_@GlobalScope_property_EngineDebugger\>\`
  :ref:\`GDExtensionManager\<class_GDExtensionManager\>\`                 :ref:\`GDExtensionManager\<class_@GlobalScope_property_GDExtensionManager\>\`
  :ref:\`Geometry2D\<class_Geometry2D\>\`                                 :ref:\`Geometry2D\<class_@GlobalScope_property_Geometry2D\>\`
  :ref:\`Geometry3D\<class_Geometry3D\>\`                                 :ref:\`Geometry3D\<class_@GlobalScope_property_Geometry3D\>\`
  :ref:\`IP\<class_IP\>\`                                                 :ref:\`IP\<class_@GlobalScope_property_IP\>\`
  :ref:\`Input\<class_Input\>\`                                           :ref:\`Input\<class_@GlobalScope_property_Input\>\`
  :ref:\`InputMap\<class_InputMap\>\`                                     :ref:\`InputMap\<class_@GlobalScope_property_InputMap\>\`
  :ref:\`JavaClassWrapper\<class_JavaClassWrapper\>\`                     :ref:\`JavaClassWrapper\<class_@GlobalScope_property_JavaClassWrapper\>\`
  :ref:\`JavaScriptBridge\<class_JavaScriptBridge\>\`                     :ref:\`JavaScriptBridge\<class_@GlobalScope_property_JavaScriptBridge\>\`
  :ref:\`Marshalls\<class_Marshalls\>\`                                   :ref:\`Marshalls\<class_@GlobalScope_property_Marshalls\>\`
  :ref:\`NativeMenu\<class_NativeMenu\>\`                                 :ref:\`NativeMenu\<class_@GlobalScope_property_NativeMenu\>\`
  :ref:\`NavigationMeshGenerator\<class_NavigationMeshGenerator\>\`       :ref:\`NavigationMeshGenerator\<class_@GlobalScope_property_NavigationMeshGenerator\>\`
  :ref:\`NavigationServer2D\<class_NavigationServer2D\>\`                 :ref:\`NavigationServer2D\<class_@GlobalScope_property_NavigationServer2D\>\`
  :ref:\`NavigationServer2DManager\<class_NavigationServer2DManager\>\`   :ref:\`NavigationServer2DManager\<class_@GlobalScope_property_NavigationServer2DManager\>\`
  :ref:\`NavigationServer3D\<class_NavigationServer3D\>\`                 :ref:\`NavigationServer3D\<class_@GlobalScope_property_NavigationServer3D\>\`
  :ref:\`NavigationServer3DManager\<class_NavigationServer3DManager\>\`   :ref:\`NavigationServer3DManager\<class_@GlobalScope_property_NavigationServer3DManager\>\`
  :ref:\`OS\<class_OS\>\`                                                 :ref:\`OS\<class_@GlobalScope_property_OS\>\`
  :ref:\`Performance\<class_Performance\>\`                               :ref:\`Performance\<class_@GlobalScope_property_Performance\>\`
  :ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\`                       :ref:\`PhysicsServer2D\<class_@GlobalScope_property_PhysicsServer2D\>\`
  :ref:\`PhysicsServer2DManager\<class_PhysicsServer2DManager\>\`         :ref:\`PhysicsServer2DManager\<class_@GlobalScope_property_PhysicsServer2DManager\>\`
  :ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\`                       :ref:\`PhysicsServer3D\<class_@GlobalScope_property_PhysicsServer3D\>\`
  :ref:\`PhysicsServer3DManager\<class_PhysicsServer3DManager\>\`         :ref:\`PhysicsServer3DManager\<class_@GlobalScope_property_PhysicsServer3DManager\>\`
  :ref:\`ProjectSettings\<class_ProjectSettings\>\`                       :ref:\`ProjectSettings\<class_@GlobalScope_property_ProjectSettings\>\`
  :ref:\`RenderingServer\<class_RenderingServer\>\`                       :ref:\`RenderingServer\<class_@GlobalScope_property_RenderingServer\>\`
  :ref:\`ResourceLoader\<class_ResourceLoader\>\`                         :ref:\`ResourceLoader\<class_@GlobalScope_property_ResourceLoader\>\`
  :ref:\`ResourceSaver\<class_ResourceSaver\>\`                           :ref:\`ResourceSaver\<class_@GlobalScope_property_ResourceSaver\>\`
  :ref:\`ResourceUID\<class_ResourceUID\>\`                               :ref:\`ResourceUID\<class_@GlobalScope_property_ResourceUID\>\`
  :ref:\`TextServerManager\<class_TextServerManager\>\`                   :ref:\`TextServerManager\<class_@GlobalScope_property_TextServerManager\>\`
  :ref:\`ThemeDB\<class_ThemeDB\>\`                                       :ref:\`ThemeDB\<class_@GlobalScope_property_ThemeDB\>\`
  :ref:\`Time\<class_Time\>\`                                             :ref:\`Time\<class_@GlobalScope_property_Time\>\`
  :ref:\`TranslationServer\<class_TranslationServer\>\`                   :ref:\`TranslationServer\<class_@GlobalScope_property_TranslationServer\>\`
  :ref:\`WorkerThreadPool\<class_WorkerThreadPool\>\`                     :ref:\`WorkerThreadPool\<class_@GlobalScope_property_WorkerThreadPool\>\`
  :ref:\`XRServer\<class_XRServer\>\`                                     :ref:\`XRServer\<class_@GlobalScope_property_XRServer\>\`
  ----------------------------------------------------------------------- ----------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Variant\<class_Variant\>\`                     :ref:\`abs\<class_@GlobalScope_method_abs\>\`(x: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`absf\<class_@GlobalScope_method_absf\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                             :ref:\`absi\<class_@GlobalScope_method_absi\>\`(x: :ref:\`int\<class_int\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`acos\<class_@GlobalScope_method_acos\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`acosh\<class_@GlobalScope_method_acosh\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`angle_difference\<class_@GlobalScope_method_angle_difference\>\`(from: :ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`asin\<class_@GlobalScope_method_asin\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`asinh\<class_@GlobalScope_method_asinh\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`atan\<class_@GlobalScope_method_atan\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`atan2\<class_@GlobalScope_method_atan2\>\`(y: :ref:\`float\<class_float\>\`, x: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`atanh\<class_@GlobalScope_method_atanh\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`bezier_derivative\<class_@GlobalScope_method_bezier_derivative\>\`(start: :ref:\`float\<class_float\>\`, control_1: :ref:\`float\<class_float\>\`, control_2: :ref:\`float\<class_float\>\`, end: :ref:\`float\<class_float\>\`, t: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`bezier_interpolate\<class_@GlobalScope_method_bezier_interpolate\>\`(start: :ref:\`float\<class_float\>\`, control_1: :ref:\`float\<class_float\>\`, control_2: :ref:\`float\<class_float\>\`, end: :ref:\`float\<class_float\>\`, t: :ref:\`float\<class_float\>\`)
  :ref:\`Variant\<class_Variant\>\`                     :ref:\`bytes_to_var\<class_@GlobalScope_method_bytes_to_var\>\`(bytes: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  :ref:\`Variant\<class_Variant\>\`                     :ref:\`bytes_to_var_with_objects\<class_@GlobalScope_method_bytes_to_var_with_objects\>\`(bytes: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
  :ref:\`Variant\<class_Variant\>\`                     :ref:\`ceil\<class_@GlobalScope_method_ceil\>\`(x: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`ceilf\<class_@GlobalScope_method_ceilf\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                             :ref:\`ceili\<class_@GlobalScope_method_ceili\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`Variant\<class_Variant\>\`                     :ref:\`clamp\<class_@GlobalScope_method_clamp\>\`(value: :ref:\`Variant\<class_Variant\>\`, min: :ref:\`Variant\<class_Variant\>\`, max: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`clampf\<class_@GlobalScope_method_clampf\>\`(value: :ref:\`float\<class_float\>\`, min: :ref:\`float\<class_float\>\`, max: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                             :ref:\`clampi\<class_@GlobalScope_method_clampi\>\`(value: :ref:\`int\<class_int\>\`, min: :ref:\`int\<class_int\>\`, max: :ref:\`int\<class_int\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`cos\<class_@GlobalScope_method_cos\>\`(angle_rad: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`cosh\<class_@GlobalScope_method_cosh\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`cubic_interpolate\<class_@GlobalScope_method_cubic_interpolate\>\`(from: :ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`, pre: :ref:\`float\<class_float\>\`, post: :ref:\`float\<class_float\>\`, weight: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`cubic_interpolate_angle\<class_@GlobalScope_method_cubic_interpolate_angle\>\`(from: :ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`, pre: :ref:\`float\<class_float\>\`, post: :ref:\`float\<class_float\>\`, weight: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`cubic_interpolate_angle_in_time\<class_@GlobalScope_method_cubic_interpolate_angle_in_time\>\`(from: :ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`, pre: :ref:\`float\<class_float\>\`, post: :ref:\`float\<class_float\>\`, weight: :ref:\`float\<class_float\>\`, to_t: :ref:\`float\<class_float\>\`, pre_t: :ref:\`float\<class_float\>\`, post_t: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`cubic_interpolate_in_time\<class_@GlobalScope_method_cubic_interpolate_in_time\>\`(from: :ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`, pre: :ref:\`float\<class_float\>\`, post: :ref:\`float\<class_float\>\`, weight: :ref:\`float\<class_float\>\`, to_t: :ref:\`float\<class_float\>\`, pre_t: :ref:\`float\<class_float\>\`, post_t: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`db_to_linear\<class_@GlobalScope_method_db_to_linear\>\`(db: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`deg_to_rad\<class_@GlobalScope_method_deg_to_rad\>\`(deg: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`ease\<class_@GlobalScope_method_ease\>\`(x: :ref:\`float\<class_float\>\`, curve: :ref:\`float\<class_float\>\`)
  :ref:\`String\<class_String\>\`                       :ref:\`error_string\<class_@GlobalScope_method_error_string\>\`(error: :ref:\`int\<class_int\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`exp\<class_@GlobalScope_method_exp\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`Variant\<class_Variant\>\`                     :ref:\`floor\<class_@GlobalScope_method_floor\>\`(x: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`floorf\<class_@GlobalScope_method_floorf\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                             :ref:\`floori\<class_@GlobalScope_method_floori\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`fmod\<class_@GlobalScope_method_fmod\>\`(x: :ref:\`float\<class_float\>\`, y: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`fposmod\<class_@GlobalScope_method_fposmod\>\`(x: :ref:\`float\<class_float\>\`, y: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                             :ref:\`hash\<class_@GlobalScope_method_hash\>\`(variable: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`Object\<class_Object\>\`                       :ref:\`instance_from_id\<class_@GlobalScope_method_instance_from_id\>\`(instance_id: :ref:\`int\<class_int\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`inverse_lerp\<class_@GlobalScope_method_inverse_lerp\>\`(from: :ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`, weight: :ref:\`float\<class_float\>\`)
  :ref:\`bool\<class_bool\>\`                           :ref:\`is_equal_approx\<class_@GlobalScope_method_is_equal_approx\>\`(a: :ref:\`float\<class_float\>\`, b: :ref:\`float\<class_float\>\`)
  :ref:\`bool\<class_bool\>\`                           :ref:\`is_finite\<class_@GlobalScope_method_is_finite\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`bool\<class_bool\>\`                           :ref:\`is_inf\<class_@GlobalScope_method_is_inf\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`bool\<class_bool\>\`                           :ref:\`is_instance_id_valid\<class_@GlobalScope_method_is_instance_id_valid\>\`(id: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`                           :ref:\`is_instance_valid\<class_@GlobalScope_method_is_instance_valid\>\`(instance: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`bool\<class_bool\>\`                           :ref:\`is_nan\<class_@GlobalScope_method_is_nan\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`bool\<class_bool\>\`                           :ref:\`is_same\<class_@GlobalScope_method_is_same\>\`(a: :ref:\`Variant\<class_Variant\>\`, b: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`bool\<class_bool\>\`                           :ref:\`is_zero_approx\<class_@GlobalScope_method_is_zero_approx\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`Variant\<class_Variant\>\`                     :ref:\`lerp\<class_@GlobalScope_method_lerp\>\`(from: :ref:\`Variant\<class_Variant\>\`, to: :ref:\`Variant\<class_Variant\>\`, weight: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`lerp_angle\<class_@GlobalScope_method_lerp_angle\>\`(from: :ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`, weight: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`lerpf\<class_@GlobalScope_method_lerpf\>\`(from: :ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`, weight: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`linear_to_db\<class_@GlobalScope_method_linear_to_db\>\`(lin: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`log\<class_@GlobalScope_method_log\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`Variant\<class_Variant\>\`                     :ref:\`max\<class_@GlobalScope_method_max\>\`(\...) \|vararg\|
  :ref:\`float\<class_float\>\`                         :ref:\`maxf\<class_@GlobalScope_method_maxf\>\`(a: :ref:\`float\<class_float\>\`, b: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                             :ref:\`maxi\<class_@GlobalScope_method_maxi\>\`(a: :ref:\`int\<class_int\>\`, b: :ref:\`int\<class_int\>\`)
  :ref:\`Variant\<class_Variant\>\`                     :ref:\`min\<class_@GlobalScope_method_min\>\`(\...) \|vararg\|
  :ref:\`float\<class_float\>\`                         :ref:\`minf\<class_@GlobalScope_method_minf\>\`(a: :ref:\`float\<class_float\>\`, b: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                             :ref:\`mini\<class_@GlobalScope_method_mini\>\`(a: :ref:\`int\<class_int\>\`, b: :ref:\`int\<class_int\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`move_toward\<class_@GlobalScope_method_move_toward\>\`(from: :ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`, delta: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                             :ref:\`nearest_po2\<class_@GlobalScope_method_nearest_po2\>\`(value: :ref:\`int\<class_int\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`pingpong\<class_@GlobalScope_method_pingpong\>\`(value: :ref:\`float\<class_float\>\`, length: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                             :ref:\`posmod\<class_@GlobalScope_method_posmod\>\`(x: :ref:\`int\<class_int\>\`, y: :ref:\`int\<class_int\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`pow\<class_@GlobalScope_method_pow\>\`(base: :ref:\`float\<class_float\>\`, exp: :ref:\`float\<class_float\>\`)
  \|void\|                                              :ref:\`print\<class_@GlobalScope_method_print\>\`(\...) \|vararg\|
  \|void\|                                              :ref:\`print_rich\<class_@GlobalScope_method_print_rich\>\`(\...) \|vararg\|
  \|void\|                                              :ref:\`print_verbose\<class_@GlobalScope_method_print_verbose\>\`(\...) \|vararg\|
  \|void\|                                              :ref:\`printerr\<class_@GlobalScope_method_printerr\>\`(\...) \|vararg\|
  \|void\|                                              :ref:\`printraw\<class_@GlobalScope_method_printraw\>\`(\...) \|vararg\|
  \|void\|                                              :ref:\`prints\<class_@GlobalScope_method_prints\>\`(\...) \|vararg\|
  \|void\|                                              :ref:\`printt\<class_@GlobalScope_method_printt\>\`(\...) \|vararg\|
  \|void\|                                              :ref:\`push_error\<class_@GlobalScope_method_push_error\>\`(\...) \|vararg\|
  \|void\|                                              :ref:\`push_warning\<class_@GlobalScope_method_push_warning\>\`(\...) \|vararg\|
  :ref:\`float\<class_float\>\`                         :ref:\`rad_to_deg\<class_@GlobalScope_method_rad_to_deg\>\`(rad: :ref:\`float\<class_float\>\`)
  :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`   :ref:\`rand_from_seed\<class_@GlobalScope_method_rand_from_seed\>\`(seed: :ref:\`int\<class_int\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`randf\<class_@GlobalScope_method_randf\>\`()
  :ref:\`float\<class_float\>\`                         :ref:\`randf_range\<class_@GlobalScope_method_randf_range\>\`(from: :ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`randfn\<class_@GlobalScope_method_randfn\>\`(mean: :ref:\`float\<class_float\>\`, deviation: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                             :ref:\`randi\<class_@GlobalScope_method_randi\>\`()
  :ref:\`int\<class_int\>\`                             :ref:\`randi_range\<class_@GlobalScope_method_randi_range\>\`(from: :ref:\`int\<class_int\>\`, to: :ref:\`int\<class_int\>\`)
  \|void\|                                              :ref:\`randomize\<class_@GlobalScope_method_randomize\>\`()
  :ref:\`float\<class_float\>\`                         :ref:\`remap\<class_@GlobalScope_method_remap\>\`(value: :ref:\`float\<class_float\>\`, istart: :ref:\`float\<class_float\>\`, istop: :ref:\`float\<class_float\>\`, ostart: :ref:\`float\<class_float\>\`, ostop: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                             :ref:\`rid_allocate_id\<class_@GlobalScope_method_rid_allocate_id\>\`()
  :ref:\`RID\<class_RID\>\`                             :ref:\`rid_from_int64\<class_@GlobalScope_method_rid_from_int64\>\`(base: :ref:\`int\<class_int\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`rotate_toward\<class_@GlobalScope_method_rotate_toward\>\`(from: :ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`, delta: :ref:\`float\<class_float\>\`)
  :ref:\`Variant\<class_Variant\>\`                     :ref:\`round\<class_@GlobalScope_method_round\>\`(x: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`roundf\<class_@GlobalScope_method_roundf\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                             :ref:\`roundi\<class_@GlobalScope_method_roundi\>\`(x: :ref:\`float\<class_float\>\`)
  \|void\|                                              :ref:\`seed\<class_@GlobalScope_method_seed\>\`(base: :ref:\`int\<class_int\>\`)
  :ref:\`Variant\<class_Variant\>\`                     :ref:\`sign\<class_@GlobalScope_method_sign\>\`(x: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`signf\<class_@GlobalScope_method_signf\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                             :ref:\`signi\<class_@GlobalScope_method_signi\>\`(x: :ref:\`int\<class_int\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`sin\<class_@GlobalScope_method_sin\>\`(angle_rad: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`sinh\<class_@GlobalScope_method_sinh\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`smoothstep\<class_@GlobalScope_method_smoothstep\>\`(from: :ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`, x: :ref:\`float\<class_float\>\`)
  :ref:\`Variant\<class_Variant\>\`                     :ref:\`snapped\<class_@GlobalScope_method_snapped\>\`(x: :ref:\`Variant\<class_Variant\>\`, step: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`snappedf\<class_@GlobalScope_method_snappedf\>\`(x: :ref:\`float\<class_float\>\`, step: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                             :ref:\`snappedi\<class_@GlobalScope_method_snappedi\>\`(x: :ref:\`float\<class_float\>\`, step: :ref:\`int\<class_int\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`sqrt\<class_@GlobalScope_method_sqrt\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                             :ref:\`step_decimals\<class_@GlobalScope_method_step_decimals\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`String\<class_String\>\`                       :ref:\`str\<class_@GlobalScope_method_str\>\`(\...) \|vararg\|
  :ref:\`Variant\<class_Variant\>\`                     :ref:\`str_to_var\<class_@GlobalScope_method_str_to_var\>\`(string: :ref:\`String\<class_String\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`tan\<class_@GlobalScope_method_tan\>\`(angle_rad: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`tanh\<class_@GlobalScope_method_tanh\>\`(x: :ref:\`float\<class_float\>\`)
  :ref:\`Variant\<class_Variant\>\`                     :ref:\`type_convert\<class_@GlobalScope_method_type_convert\>\`(variant: :ref:\`Variant\<class_Variant\>\`, type: :ref:\`int\<class_int\>\`)
  :ref:\`String\<class_String\>\`                       :ref:\`type_string\<class_@GlobalScope_method_type_string\>\`(type: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                             :ref:\`typeof\<class_@GlobalScope_method_typeof\>\`(variable: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`     :ref:\`var_to_bytes\<class_@GlobalScope_method_var_to_bytes\>\`(variable: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`     :ref:\`var_to_bytes_with_objects\<class_@GlobalScope_method_var_to_bytes_with_objects\>\`(variable: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`String\<class_String\>\`                       :ref:\`var_to_str\<class_@GlobalScope_method_var_to_str\>\`(variable: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`Variant\<class_Variant\>\`                     :ref:\`weakref\<class_@GlobalScope_method_weakref\>\`(obj: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`Variant\<class_Variant\>\`                     :ref:\`wrap\<class_@GlobalScope_method_wrap\>\`(value: :ref:\`Variant\<class_Variant\>\`, min: :ref:\`Variant\<class_Variant\>\`, max: :ref:\`Variant\<class_Variant\>\`)
  :ref:\`float\<class_float\>\`                         :ref:\`wrapf\<class_@GlobalScope_method_wrapf\>\`(value: :ref:\`float\<class_float\>\`, min: :ref:\`float\<class_float\>\`, max: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                             :ref:\`wrapi\<class_@GlobalScope_method_wrapi\>\`(value: :ref:\`int\<class_int\>\`, min: :ref:\`int\<class_int\>\`, max: :ref:\`int\<class_int\>\`)
  ----------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Side**: :ref:\`🔗\<enum_@GlobalScope_Side\>\`

:ref:\`Side\<enum_@GlobalScope_Side\>\` **SIDE_LEFT** = `0`{.docutils
.literal}

Left side, usually used for :ref:\`Control\<class_Control\>\` or
:ref:\`StyleBox\<class_StyleBox\>\`-derived classes.

:ref:\`Side\<enum_@GlobalScope_Side\>\` **SIDE_TOP** = `1`{.docutils
.literal}

Top side, usually used for :ref:\`Control\<class_Control\>\` or
:ref:\`StyleBox\<class_StyleBox\>\`-derived classes.

:ref:\`Side\<enum_@GlobalScope_Side\>\` **SIDE_RIGHT** = `2`{.docutils
.literal}

Right side, usually used for :ref:\`Control\<class_Control\>\` or
:ref:\`StyleBox\<class_StyleBox\>\`-derived classes.

:ref:\`Side\<enum_@GlobalScope_Side\>\` **SIDE_BOTTOM** = `3`{.docutils
.literal}

Bottom side, usually used for :ref:\`Control\<class_Control\>\` or
:ref:\`StyleBox\<class_StyleBox\>\`-derived classes.

------------------------------------------------------------------------

enum **Corner**: :ref:\`🔗\<enum_@GlobalScope_Corner\>\`

:ref:\`Corner\<enum_@GlobalScope_Corner\>\` **CORNER_TOP_LEFT** =
`0`{.docutils .literal}

Top-left corner.

:ref:\`Corner\<enum_@GlobalScope_Corner\>\` **CORNER_TOP_RIGHT** =
`1`{.docutils .literal}

Top-right corner.

:ref:\`Corner\<enum_@GlobalScope_Corner\>\` **CORNER_BOTTOM_RIGHT** =
`2`{.docutils .literal}

Bottom-right corner.

:ref:\`Corner\<enum_@GlobalScope_Corner\>\` **CORNER_BOTTOM_LEFT** =
`3`{.docutils .literal}

Bottom-left corner.

------------------------------------------------------------------------

enum **Orientation**: :ref:\`🔗\<enum_@GlobalScope_Orientation\>\`

:ref:\`Orientation\<enum_@GlobalScope_Orientation\>\` **VERTICAL** =
`1`{.docutils .literal}

General vertical alignment, usually used for
:ref:\`Separator\<class_Separator\>\`,
:ref:\`ScrollBar\<class_ScrollBar\>\`, :ref:\`Slider\<class_Slider\>\`,
etc.

:ref:\`Orientation\<enum_@GlobalScope_Orientation\>\` **HORIZONTAL** =
`0`{.docutils .literal}

General horizontal alignment, usually used for
:ref:\`Separator\<class_Separator\>\`,
:ref:\`ScrollBar\<class_ScrollBar\>\`, :ref:\`Slider\<class_Slider\>\`,
etc.

------------------------------------------------------------------------

enum **ClockDirection**:
:ref:\`🔗\<enum_@GlobalScope_ClockDirection\>\`

:ref:\`ClockDirection\<enum_@GlobalScope_ClockDirection\>\`
**CLOCKWISE** = `0`{.docutils .literal}

Clockwise rotation. Used by some methods (e.g.
:ref:\`Image.rotate_90()\<class_Image_method_rotate_90\>\`).

:ref:\`ClockDirection\<enum_@GlobalScope_ClockDirection\>\`
**COUNTERCLOCKWISE** = `1`{.docutils .literal}

Counter-clockwise rotation. Used by some methods (e.g.
:ref:\`Image.rotate_90()\<class_Image_method_rotate_90\>\`).

------------------------------------------------------------------------

enum **HorizontalAlignment**:
:ref:\`🔗\<enum_@GlobalScope_HorizontalAlignment\>\`

:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
**HORIZONTAL_ALIGNMENT_LEFT** = `0`{.docutils .literal}

Horizontal left alignment, usually for text-derived classes.

:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
**HORIZONTAL_ALIGNMENT_CENTER** = `1`{.docutils .literal}

Horizontal center alignment, usually for text-derived classes.

:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
**HORIZONTAL_ALIGNMENT_RIGHT** = `2`{.docutils .literal}

Horizontal right alignment, usually for text-derived classes.

:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
**HORIZONTAL_ALIGNMENT_FILL** = `3`{.docutils .literal}

Expand row to fit width, usually for text-derived classes.

------------------------------------------------------------------------

enum **VerticalAlignment**:
:ref:\`🔗\<enum_@GlobalScope_VerticalAlignment\>\`

:ref:\`VerticalAlignment\<enum_@GlobalScope_VerticalAlignment\>\`
**VERTICAL_ALIGNMENT_TOP** = `0`{.docutils .literal}

Vertical top alignment, usually for text-derived classes.

:ref:\`VerticalAlignment\<enum_@GlobalScope_VerticalAlignment\>\`
**VERTICAL_ALIGNMENT_CENTER** = `1`{.docutils .literal}

Vertical center alignment, usually for text-derived classes.

:ref:\`VerticalAlignment\<enum_@GlobalScope_VerticalAlignment\>\`
**VERTICAL_ALIGNMENT_BOTTOM** = `2`{.docutils .literal}

Vertical bottom alignment, usually for text-derived classes.

:ref:\`VerticalAlignment\<enum_@GlobalScope_VerticalAlignment\>\`
**VERTICAL_ALIGNMENT_FILL** = `3`{.docutils .literal}

Expand rows to fit height, usually for text-derived classes.

------------------------------------------------------------------------

enum **InlineAlignment**:
:ref:\`🔗\<enum_@GlobalScope_InlineAlignment\>\`

:ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\`
**INLINE_ALIGNMENT_TOP_TO** = `0`{.docutils .literal}

Aligns the top of the inline object (e.g. image, table) to the position
of the text specified by `INLINE_ALIGNMENT_TO_*`{.docutils .literal}
constant.

:ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\`
**INLINE_ALIGNMENT_CENTER_TO** = `1`{.docutils .literal}

Aligns the center of the inline object (e.g. image, table) to the
position of the text specified by `INLINE_ALIGNMENT_TO_*`{.docutils
.literal} constant.

:ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\`
**INLINE_ALIGNMENT_BASELINE_TO** = `3`{.docutils .literal}

Aligns the baseline (user defined) of the inline object (e.g. image,
table) to the position of the text specified by
`INLINE_ALIGNMENT_TO_*`{.docutils .literal} constant.

:ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\`
**INLINE_ALIGNMENT_BOTTOM_TO** = `2`{.docutils .literal}

Aligns the bottom of the inline object (e.g. image, table) to the
position of the text specified by `INLINE_ALIGNMENT_TO_*`{.docutils
.literal} constant.

:ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\`
**INLINE_ALIGNMENT_TO_TOP** = `0`{.docutils .literal}

Aligns the position of the inline object (e.g. image, table) specified
by `INLINE_ALIGNMENT_*_TO`{.docutils .literal} constant to the top of
the text.

:ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\`
**INLINE_ALIGNMENT_TO_CENTER** = `4`{.docutils .literal}

Aligns the position of the inline object (e.g. image, table) specified
by `INLINE_ALIGNMENT_*_TO`{.docutils .literal} constant to the center of
the text.

:ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\`
**INLINE_ALIGNMENT_TO_BASELINE** = `8`{.docutils .literal}

Aligns the position of the inline object (e.g. image, table) specified
by `INLINE_ALIGNMENT_*_TO`{.docutils .literal} constant to the baseline
of the text.

:ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\`
**INLINE_ALIGNMENT_TO_BOTTOM** = `12`{.docutils .literal}

Aligns inline object (e.g. image, table) to the bottom of the text.

:ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\`
**INLINE_ALIGNMENT_TOP** = `0`{.docutils .literal}

Aligns top of the inline object (e.g. image, table) to the top of the
text. Equivalent to
`INLINE_ALIGNMENT_TOP_TO | INLINE_ALIGNMENT_TO_TOP`{.docutils .literal}.

:ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\`
**INLINE_ALIGNMENT_CENTER** = `5`{.docutils .literal}

Aligns center of the inline object (e.g. image, table) to the center of
the text. Equivalent to
`INLINE_ALIGNMENT_CENTER_TO | INLINE_ALIGNMENT_TO_CENTER`{.docutils
.literal}.

:ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\`
**INLINE_ALIGNMENT_BOTTOM** = `14`{.docutils .literal}

Aligns bottom of the inline object (e.g. image, table) to the bottom of
the text. Equivalent to
`INLINE_ALIGNMENT_BOTTOM_TO | INLINE_ALIGNMENT_TO_BOTTOM`{.docutils
.literal}.

:ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\`
**INLINE_ALIGNMENT_IMAGE_MASK** = `3`{.docutils .literal}

A bit mask for `INLINE_ALIGNMENT_*_TO`{.docutils .literal} alignment
constants.

:ref:\`InlineAlignment\<enum_@GlobalScope_InlineAlignment\>\`
**INLINE_ALIGNMENT_TEXT_MASK** = `12`{.docutils .literal}

A bit mask for `INLINE_ALIGNMENT_TO_*`{.docutils .literal} alignment
constants.

------------------------------------------------------------------------

enum **EulerOrder**: :ref:\`🔗\<enum_@GlobalScope_EulerOrder\>\`

:ref:\`EulerOrder\<enum_@GlobalScope_EulerOrder\>\` **EULER_ORDER_XYZ**
= `0`{.docutils .literal}

Specifies that Euler angles should be in XYZ order. When composing, the
order is X, Y, Z. When decomposing, the order is reversed, first Z, then
Y, and X last.

:ref:\`EulerOrder\<enum_@GlobalScope_EulerOrder\>\` **EULER_ORDER_XZY**
= `1`{.docutils .literal}

Specifies that Euler angles should be in XZY order. When composing, the
order is X, Z, Y. When decomposing, the order is reversed, first Y, then
Z, and X last.

:ref:\`EulerOrder\<enum_@GlobalScope_EulerOrder\>\` **EULER_ORDER_YXZ**
= `2`{.docutils .literal}

Specifies that Euler angles should be in YXZ order. When composing, the
order is Y, X, Z. When decomposing, the order is reversed, first Z, then
X, and Y last.

:ref:\`EulerOrder\<enum_@GlobalScope_EulerOrder\>\` **EULER_ORDER_YZX**
= `3`{.docutils .literal}

Specifies that Euler angles should be in YZX order. When composing, the
order is Y, Z, X. When decomposing, the order is reversed, first X, then
Z, and Y last.

:ref:\`EulerOrder\<enum_@GlobalScope_EulerOrder\>\` **EULER_ORDER_ZXY**
= `4`{.docutils .literal}

Specifies that Euler angles should be in ZXY order. When composing, the
order is Z, X, Y. When decomposing, the order is reversed, first Y, then
X, and Z last.

:ref:\`EulerOrder\<enum_@GlobalScope_EulerOrder\>\` **EULER_ORDER_ZYX**
= `5`{.docutils .literal}

Specifies that Euler angles should be in ZYX order. When composing, the
order is Z, Y, X. When decomposing, the order is reversed, first X, then
Y, and Z last.

------------------------------------------------------------------------

enum **Key**: :ref:\`🔗\<enum_@GlobalScope_Key\>\`

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_NONE** = `0`{.docutils
.literal}

Enum value which doesn\'t correspond to any key. This is used to
initialize :ref:\`Key\<enum_@GlobalScope_Key\>\` properties with a
generic state.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_SPECIAL** =
`4194304`{.docutils .literal}

Keycodes with this bit applied are non-printable.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_ESCAPE** =
`4194305`{.docutils .literal}

Escape key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_TAB** = `4194306`{.docutils
.literal}

Tab key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_BACKTAB** =
`4194307`{.docutils .literal}

Shift + Tab key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_BACKSPACE** =
`4194308`{.docutils .literal}

Backspace key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_ENTER** =
`4194309`{.docutils .literal}

Return key (on the main keyboard).

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_KP_ENTER** =
`4194310`{.docutils .literal}

Enter key on the numeric keypad.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_INSERT** =
`4194311`{.docutils .literal}

Insert key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_DELETE** =
`4194312`{.docutils .literal}

Delete key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_PAUSE** =
`4194313`{.docutils .literal}

Pause key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_PRINT** =
`4194314`{.docutils .literal}

Print Screen key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_SYSREQ** =
`4194315`{.docutils .literal}

System Request key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_CLEAR** =
`4194316`{.docutils .literal}

Clear key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_HOME** =
`4194317`{.docutils .literal}

Home key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_END** = `4194318`{.docutils
.literal}

End key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LEFT** =
`4194319`{.docutils .literal}

Left arrow key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_UP** = `4194320`{.docutils
.literal}

Up arrow key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_RIGHT** =
`4194321`{.docutils .literal}

Right arrow key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_DOWN** =
`4194322`{.docutils .literal}

Down arrow key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_PAGEUP** =
`4194323`{.docutils .literal}

Page Up key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_PAGEDOWN** =
`4194324`{.docutils .literal}

Page Down key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_SHIFT** =
`4194325`{.docutils .literal}

Shift key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_CTRL** =
`4194326`{.docutils .literal}

Control key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_META** =
`4194327`{.docutils .literal}

Meta key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_ALT** = `4194328`{.docutils
.literal}

Alt key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_CAPSLOCK** =
`4194329`{.docutils .literal}

Caps Lock key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_NUMLOCK** =
`4194330`{.docutils .literal}

Num Lock key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_SCROLLLOCK** =
`4194331`{.docutils .literal}

Scroll Lock key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F1** = `4194332`{.docutils
.literal}

F1 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F2** = `4194333`{.docutils
.literal}

F2 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F3** = `4194334`{.docutils
.literal}

F3 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F4** = `4194335`{.docutils
.literal}

F4 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F5** = `4194336`{.docutils
.literal}

F5 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F6** = `4194337`{.docutils
.literal}

F6 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F7** = `4194338`{.docutils
.literal}

F7 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F8** = `4194339`{.docutils
.literal}

F8 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F9** = `4194340`{.docutils
.literal}

F9 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F10** = `4194341`{.docutils
.literal}

F10 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F11** = `4194342`{.docutils
.literal}

F11 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F12** = `4194343`{.docutils
.literal}

F12 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F13** = `4194344`{.docutils
.literal}

F13 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F14** = `4194345`{.docutils
.literal}

F14 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F15** = `4194346`{.docutils
.literal}

F15 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F16** = `4194347`{.docutils
.literal}

F16 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F17** = `4194348`{.docutils
.literal}

F17 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F18** = `4194349`{.docutils
.literal}

F18 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F19** = `4194350`{.docutils
.literal}

F19 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F20** = `4194351`{.docutils
.literal}

F20 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F21** = `4194352`{.docutils
.literal}

F21 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F22** = `4194353`{.docutils
.literal}

F22 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F23** = `4194354`{.docutils
.literal}

F23 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F24** = `4194355`{.docutils
.literal}

F24 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F25** = `4194356`{.docutils
.literal}

F25 key. Only supported on macOS and Linux due to a Windows limitation.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F26** = `4194357`{.docutils
.literal}

F26 key. Only supported on macOS and Linux due to a Windows limitation.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F27** = `4194358`{.docutils
.literal}

F27 key. Only supported on macOS and Linux due to a Windows limitation.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F28** = `4194359`{.docutils
.literal}

F28 key. Only supported on macOS and Linux due to a Windows limitation.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F29** = `4194360`{.docutils
.literal}

F29 key. Only supported on macOS and Linux due to a Windows limitation.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F30** = `4194361`{.docutils
.literal}

F30 key. Only supported on macOS and Linux due to a Windows limitation.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F31** = `4194362`{.docutils
.literal}

F31 key. Only supported on macOS and Linux due to a Windows limitation.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F32** = `4194363`{.docutils
.literal}

F32 key. Only supported on macOS and Linux due to a Windows limitation.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F33** = `4194364`{.docutils
.literal}

F33 key. Only supported on macOS and Linux due to a Windows limitation.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F34** = `4194365`{.docutils
.literal}

F34 key. Only supported on macOS and Linux due to a Windows limitation.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F35** = `4194366`{.docutils
.literal}

F35 key. Only supported on macOS and Linux due to a Windows limitation.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_KP_MULTIPLY** =
`4194433`{.docutils .literal}

Multiply (\*) key on the numeric keypad.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_KP_DIVIDE** =
`4194434`{.docutils .literal}

Divide (/) key on the numeric keypad.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_KP_SUBTRACT** =
`4194435`{.docutils .literal}

Subtract (-) key on the numeric keypad.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_KP_PERIOD** =
`4194436`{.docutils .literal}

Period (.) key on the numeric keypad.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_KP_ADD** =
`4194437`{.docutils .literal}

Add (+) key on the numeric keypad.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_KP_0** =
`4194438`{.docutils .literal}

Number 0 on the numeric keypad.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_KP_1** =
`4194439`{.docutils .literal}

Number 1 on the numeric keypad.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_KP_2** =
`4194440`{.docutils .literal}

Number 2 on the numeric keypad.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_KP_3** =
`4194441`{.docutils .literal}

Number 3 on the numeric keypad.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_KP_4** =
`4194442`{.docutils .literal}

Number 4 on the numeric keypad.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_KP_5** =
`4194443`{.docutils .literal}

Number 5 on the numeric keypad.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_KP_6** =
`4194444`{.docutils .literal}

Number 6 on the numeric keypad.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_KP_7** =
`4194445`{.docutils .literal}

Number 7 on the numeric keypad.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_KP_8** =
`4194446`{.docutils .literal}

Number 8 on the numeric keypad.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_KP_9** =
`4194447`{.docutils .literal}

Number 9 on the numeric keypad.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_MENU** =
`4194370`{.docutils .literal}

Context menu key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_HYPER** =
`4194371`{.docutils .literal}

Hyper key. (On Linux/X11 only).

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_HELP** =
`4194373`{.docutils .literal}

Help key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_BACK** =
`4194376`{.docutils .literal}

Back key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_FORWARD** =
`4194377`{.docutils .literal}

Forward key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_STOP** =
`4194378`{.docutils .literal}

Media stop key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_REFRESH** =
`4194379`{.docutils .literal}

Refresh key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_VOLUMEDOWN** =
`4194380`{.docutils .literal}

Volume down key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_VOLUMEMUTE** =
`4194381`{.docutils .literal}

Mute volume key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_VOLUMEUP** =
`4194382`{.docutils .literal}

Volume up key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_MEDIAPLAY** =
`4194388`{.docutils .literal}

Media play key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_MEDIASTOP** =
`4194389`{.docutils .literal}

Media stop key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_MEDIAPREVIOUS** =
`4194390`{.docutils .literal}

Previous song key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_MEDIANEXT** =
`4194391`{.docutils .literal}

Next song key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_MEDIARECORD** =
`4194392`{.docutils .literal}

Media record key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_HOMEPAGE** =
`4194393`{.docutils .literal}

Home page key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_FAVORITES** =
`4194394`{.docutils .literal}

Favorites key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_SEARCH** =
`4194395`{.docutils .literal}

Search key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_STANDBY** =
`4194396`{.docutils .literal}

Standby key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_OPENURL** =
`4194397`{.docutils .literal}

Open URL / Launch Browser key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCHMAIL** =
`4194398`{.docutils .literal}

Launch Mail key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCHMEDIA** =
`4194399`{.docutils .literal}

Launch Media key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCH0** =
`4194400`{.docutils .literal}

Launch Shortcut 0 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCH1** =
`4194401`{.docutils .literal}

Launch Shortcut 1 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCH2** =
`4194402`{.docutils .literal}

Launch Shortcut 2 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCH3** =
`4194403`{.docutils .literal}

Launch Shortcut 3 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCH4** =
`4194404`{.docutils .literal}

Launch Shortcut 4 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCH5** =
`4194405`{.docutils .literal}

Launch Shortcut 5 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCH6** =
`4194406`{.docutils .literal}

Launch Shortcut 6 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCH7** =
`4194407`{.docutils .literal}

Launch Shortcut 7 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCH8** =
`4194408`{.docutils .literal}

Launch Shortcut 8 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCH9** =
`4194409`{.docutils .literal}

Launch Shortcut 9 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCHA** =
`4194410`{.docutils .literal}

Launch Shortcut A key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCHB** =
`4194411`{.docutils .literal}

Launch Shortcut B key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCHC** =
`4194412`{.docutils .literal}

Launch Shortcut C key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCHD** =
`4194413`{.docutils .literal}

Launch Shortcut D key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCHE** =
`4194414`{.docutils .literal}

Launch Shortcut E key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LAUNCHF** =
`4194415`{.docutils .literal}

Launch Shortcut F key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_GLOBE** =
`4194416`{.docutils .literal}

\"Globe\" key on Mac / iPad keyboard.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_KEYBOARD** =
`4194417`{.docutils .literal}

\"On-screen keyboard\" key on iPad keyboard.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_JIS_EISU** =
`4194418`{.docutils .literal}

英数 key on Mac keyboard.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_JIS_KANA** =
`4194419`{.docutils .literal}

かな key on Mac keyboard.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_UNKNOWN** =
`8388607`{.docutils .literal}

Unknown key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_SPACE** = `32`{.docutils
.literal}

Space key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_EXCLAM** = `33`{.docutils
.literal}

Exclamation mark (`!`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_QUOTEDBL** = `34`{.docutils
.literal}

Double quotation mark (`"`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_NUMBERSIGN** =
`35`{.docutils .literal}

Number sign or *hash* (`#`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_DOLLAR** = `36`{.docutils
.literal}

Dollar sign (`$`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_PERCENT** = `37`{.docutils
.literal}

Percent sign (`%`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_AMPERSAND** =
`38`{.docutils .literal}

Ampersand (`&`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_APOSTROPHE** =
`39`{.docutils .literal}

Apostrophe (`'`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_PARENLEFT** =
`40`{.docutils .literal}

Left parenthesis (`(`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_PARENRIGHT** =
`41`{.docutils .literal}

Right parenthesis (\`\`)\`\`) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_ASTERISK** = `42`{.docutils
.literal}

Asterisk (`*`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_PLUS** = `43`{.docutils
.literal}

Plus (`+`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_COMMA** = `44`{.docutils
.literal}

Comma (`,`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_MINUS** = `45`{.docutils
.literal}

Minus (`-`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_PERIOD** = `46`{.docutils
.literal}

Period (`.`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_SLASH** = `47`{.docutils
.literal}

Slash (`/`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_0** = `48`{.docutils
.literal}

Number 0 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_1** = `49`{.docutils
.literal}

Number 1 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_2** = `50`{.docutils
.literal}

Number 2 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_3** = `51`{.docutils
.literal}

Number 3 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_4** = `52`{.docutils
.literal}

Number 4 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_5** = `53`{.docutils
.literal}

Number 5 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_6** = `54`{.docutils
.literal}

Number 6 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_7** = `55`{.docutils
.literal}

Number 7 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_8** = `56`{.docutils
.literal}

Number 8 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_9** = `57`{.docutils
.literal}

Number 9 key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_COLON** = `58`{.docutils
.literal}

Colon (`:`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_SEMICOLON** =
`59`{.docutils .literal}

Semicolon (`;`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_LESS** = `60`{.docutils
.literal}

Less-than sign (`<`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_EQUAL** = `61`{.docutils
.literal}

Equal sign (`=`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_GREATER** = `62`{.docutils
.literal}

Greater-than sign (`>`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_QUESTION** = `63`{.docutils
.literal}

Question mark (`?`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_AT** = `64`{.docutils
.literal}

At sign (`@`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_A** = `65`{.docutils
.literal}

A key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_B** = `66`{.docutils
.literal}

B key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_C** = `67`{.docutils
.literal}

C key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_D** = `68`{.docutils
.literal}

D key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_E** = `69`{.docutils
.literal}

E key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_F** = `70`{.docutils
.literal}

F key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_G** = `71`{.docutils
.literal}

G key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_H** = `72`{.docutils
.literal}

H key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_I** = `73`{.docutils
.literal}

I key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_J** = `74`{.docutils
.literal}

J key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_K** = `75`{.docutils
.literal}

K key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_L** = `76`{.docutils
.literal}

L key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_M** = `77`{.docutils
.literal}

M key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_N** = `78`{.docutils
.literal}

N key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_O** = `79`{.docutils
.literal}

O key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_P** = `80`{.docutils
.literal}

P key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_Q** = `81`{.docutils
.literal}

Q key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_R** = `82`{.docutils
.literal}

R key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_S** = `83`{.docutils
.literal}

S key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_T** = `84`{.docutils
.literal}

T key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_U** = `85`{.docutils
.literal}

U key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_V** = `86`{.docutils
.literal}

V key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_W** = `87`{.docutils
.literal}

W key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_X** = `88`{.docutils
.literal}

X key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_Y** = `89`{.docutils
.literal}

Y key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_Z** = `90`{.docutils
.literal}

Z key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_BRACKETLEFT** =
`91`{.docutils .literal}

Left bracket (`[lb]`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_BACKSLASH** =
`92`{.docutils .literal}

Backslash (`\`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_BRACKETRIGHT** =
`93`{.docutils .literal}

Right bracket (`[rb]`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_ASCIICIRCUM** =
`94`{.docutils .literal}

Caret (`^`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_UNDERSCORE** =
`95`{.docutils .literal}

Underscore (`_`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_QUOTELEFT** =
`96`{.docutils .literal}

Backtick (`` ` ``{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_BRACELEFT** =
`123`{.docutils .literal}

Left brace (`{`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_BAR** = `124`{.docutils
.literal}

Vertical bar or *pipe* (`|`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_BRACERIGHT** =
`125`{.docutils .literal}

Right brace (`}`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_ASCIITILDE** =
`126`{.docutils .literal}

Tilde (`~`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_YEN** = `165`{.docutils
.literal}

Yen symbol (`¥`{.docutils .literal}) key.

:ref:\`Key\<enum_@GlobalScope_Key\>\` **KEY_SECTION** = `167`{.docutils
.literal}

Section sign (`§`{.docutils .literal}) key.

------------------------------------------------------------------------

flags **KeyModifierMask**:
:ref:\`🔗\<enum_@GlobalScope_KeyModifierMask\>\`

:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`
**KEY_CODE_MASK** = `8388607`{.docutils .literal}

Key Code mask.

:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`
**KEY_MODIFIER_MASK** = `2130706432`{.docutils .literal}

Modifier key mask.

:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`
**KEY_MASK_CMD_OR_CTRL** = `16777216`{.docutils .literal}

Automatically remapped to
:ref:\`KEY_META\<class_@GlobalScope_constant_KEY_META\>\` on macOS and
:ref:\`KEY_CTRL\<class_@GlobalScope_constant_KEY_CTRL\>\` on other
platforms, this mask is never set in the actual events, and should be
used for key mapping only.

:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`
**KEY_MASK_SHIFT** = `33554432`{.docutils .literal}

Shift key mask.

:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`
**KEY_MASK_ALT** = `67108864`{.docutils .literal}

Alt or Option (on macOS) key mask.

:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`
**KEY_MASK_META** = `134217728`{.docutils .literal}

Command (on macOS) or Meta/Windows key mask.

:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`
**KEY_MASK_CTRL** = `268435456`{.docutils .literal}

Control key mask.

:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`
**KEY_MASK_KPAD** = `536870912`{.docutils .literal}

Keypad key mask.

:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`
**KEY_MASK_GROUP_SWITCH** = `1073741824`{.docutils .literal}

Group Switch key mask.

------------------------------------------------------------------------

enum **KeyLocation**: :ref:\`🔗\<enum_@GlobalScope_KeyLocation\>\`

:ref:\`KeyLocation\<enum_@GlobalScope_KeyLocation\>\`
**KEY_LOCATION_UNSPECIFIED** = `0`{.docutils .literal}

Used for keys which only appear once, or when a comparison doesn\'t need
to differentiate the `LEFT`{.docutils .literal} and `RIGHT`{.docutils
.literal} versions.

For example, when using
:ref:\`InputEvent.is_match()\<class_InputEvent_method_is_match\>\`, an
event which has
:ref:\`KEY_LOCATION_UNSPECIFIED\<class_@GlobalScope_constant_KEY_LOCATION_UNSPECIFIED\>\`
will match any :ref:\`KeyLocation\<enum_@GlobalScope_KeyLocation\>\` on
the passed event.

:ref:\`KeyLocation\<enum_@GlobalScope_KeyLocation\>\`
**KEY_LOCATION_LEFT** = `1`{.docutils .literal}

A key which is to the left of its twin.

:ref:\`KeyLocation\<enum_@GlobalScope_KeyLocation\>\`
**KEY_LOCATION_RIGHT** = `2`{.docutils .literal}

A key which is to the right of its twin.

------------------------------------------------------------------------

enum **MouseButton**: :ref:\`🔗\<enum_@GlobalScope_MouseButton\>\`

:ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\`
**MOUSE_BUTTON_NONE** = `0`{.docutils .literal}

Enum value which doesn\'t correspond to any mouse button. This is used
to initialize :ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\`
properties with a generic state.

:ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\`
**MOUSE_BUTTON_LEFT** = `1`{.docutils .literal}

Primary mouse button, usually assigned to the left button.

:ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\`
**MOUSE_BUTTON_RIGHT** = `2`{.docutils .literal}

Secondary mouse button, usually assigned to the right button.

:ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\`
**MOUSE_BUTTON_MIDDLE** = `3`{.docutils .literal}

Middle mouse button.

:ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\`
**MOUSE_BUTTON_WHEEL_UP** = `4`{.docutils .literal}

Mouse wheel scrolling up.

:ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\`
**MOUSE_BUTTON_WHEEL_DOWN** = `5`{.docutils .literal}

Mouse wheel scrolling down.

:ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\`
**MOUSE_BUTTON_WHEEL_LEFT** = `6`{.docutils .literal}

Mouse wheel left button (only present on some mice).

:ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\`
**MOUSE_BUTTON_WHEEL_RIGHT** = `7`{.docutils .literal}

Mouse wheel right button (only present on some mice).

:ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\`
**MOUSE_BUTTON_XBUTTON1** = `8`{.docutils .literal}

Extra mouse button 1. This is sometimes present, usually to the sides of
the mouse.

:ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\`
**MOUSE_BUTTON_XBUTTON2** = `9`{.docutils .literal}

Extra mouse button 2. This is sometimes present, usually to the sides of
the mouse.

------------------------------------------------------------------------

flags **MouseButtonMask**:
:ref:\`🔗\<enum_@GlobalScope_MouseButtonMask\>\`

:ref:\`MouseButtonMask\<enum_@GlobalScope_MouseButtonMask\>\`
**MOUSE_BUTTON_MASK_LEFT** = `1`{.docutils .literal}

Primary mouse button mask, usually for the left button.

:ref:\`MouseButtonMask\<enum_@GlobalScope_MouseButtonMask\>\`
**MOUSE_BUTTON_MASK_RIGHT** = `2`{.docutils .literal}

Secondary mouse button mask, usually for the right button.

:ref:\`MouseButtonMask\<enum_@GlobalScope_MouseButtonMask\>\`
**MOUSE_BUTTON_MASK_MIDDLE** = `4`{.docutils .literal}

Middle mouse button mask.

:ref:\`MouseButtonMask\<enum_@GlobalScope_MouseButtonMask\>\`
**MOUSE_BUTTON_MASK_MB_XBUTTON1** = `128`{.docutils .literal}

Extra mouse button 1 mask.

:ref:\`MouseButtonMask\<enum_@GlobalScope_MouseButtonMask\>\`
**MOUSE_BUTTON_MASK_MB_XBUTTON2** = `256`{.docutils .literal}

Extra mouse button 2 mask.

------------------------------------------------------------------------

enum **JoyButton**: :ref:\`🔗\<enum_@GlobalScope_JoyButton\>\`

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`
**JOY_BUTTON_INVALID** = [`-1`{.docutils .literal}](.pre)

An invalid game controller button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\` **JOY_BUTTON_A** =
`0`{.docutils .literal}

Game controller SDL button A. Corresponds to the bottom action button:
Sony Cross, Xbox A, Nintendo B.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\` **JOY_BUTTON_B** =
`1`{.docutils .literal}

Game controller SDL button B. Corresponds to the right action button:
Sony Circle, Xbox B, Nintendo A.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\` **JOY_BUTTON_X** =
`2`{.docutils .literal}

Game controller SDL button X. Corresponds to the left action button:
Sony Square, Xbox X, Nintendo Y.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\` **JOY_BUTTON_Y** =
`3`{.docutils .literal}

Game controller SDL button Y. Corresponds to the top action button: Sony
Triangle, Xbox Y, Nintendo X.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\` **JOY_BUTTON_BACK** =
`4`{.docutils .literal}

Game controller SDL back button. Corresponds to the Sony Select, Xbox
Back, Nintendo - button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\` **JOY_BUTTON_GUIDE**
= `5`{.docutils .literal}

Game controller SDL guide button. Corresponds to the Sony PS, Xbox Home
button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\` **JOY_BUTTON_START**
= `6`{.docutils .literal}

Game controller SDL start button. Corresponds to the Sony Options, Xbox
Menu, Nintendo + button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`
**JOY_BUTTON_LEFT_STICK** = `7`{.docutils .literal}

Game controller SDL left stick button. Corresponds to the Sony L3, Xbox
L/LS button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`
**JOY_BUTTON_RIGHT_STICK** = `8`{.docutils .literal}

Game controller SDL right stick button. Corresponds to the Sony R3, Xbox
R/RS button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`
**JOY_BUTTON_LEFT_SHOULDER** = `9`{.docutils .literal}

Game controller SDL left shoulder button. Corresponds to the Sony L1,
Xbox LB button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`
**JOY_BUTTON_RIGHT_SHOULDER** = `10`{.docutils .literal}

Game controller SDL right shoulder button. Corresponds to the Sony R1,
Xbox RB button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`
**JOY_BUTTON_DPAD_UP** = `11`{.docutils .literal}

Game controller D-pad up button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`
**JOY_BUTTON_DPAD_DOWN** = `12`{.docutils .literal}

Game controller D-pad down button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`
**JOY_BUTTON_DPAD_LEFT** = `13`{.docutils .literal}

Game controller D-pad left button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`
**JOY_BUTTON_DPAD_RIGHT** = `14`{.docutils .literal}

Game controller D-pad right button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\` **JOY_BUTTON_MISC1**
= `15`{.docutils .literal}

Game controller SDL miscellaneous button. Corresponds to Xbox share
button, PS5 microphone button, Nintendo Switch capture button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`
**JOY_BUTTON_PADDLE1** = `16`{.docutils .literal}

Game controller SDL paddle 1 button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`
**JOY_BUTTON_PADDLE2** = `17`{.docutils .literal}

Game controller SDL paddle 2 button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`
**JOY_BUTTON_PADDLE3** = `18`{.docutils .literal}

Game controller SDL paddle 3 button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`
**JOY_BUTTON_PADDLE4** = `19`{.docutils .literal}

Game controller SDL paddle 4 button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`
**JOY_BUTTON_TOUCHPAD** = `20`{.docutils .literal}

Game controller SDL touchpad button.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`
**JOY_BUTTON_SDL_MAX** = `21`{.docutils .literal}

The number of SDL game controller buttons.

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\` **JOY_BUTTON_MAX** =
`128`{.docutils .literal}

The maximum number of game controller buttons supported by the engine.
The actual limit may be lower on specific platforms:

- **Android:** Up to 36 buttons.
- **Linux:** Up to 80 buttons.
- **Windows** and **macOS:** Up to 128 buttons.

------------------------------------------------------------------------

enum **JoyAxis**: :ref:\`🔗\<enum_@GlobalScope_JoyAxis\>\`

:ref:\`JoyAxis\<enum_@GlobalScope_JoyAxis\>\` **JOY_AXIS_INVALID** =
[`-1`{.docutils .literal}](.pre)

An invalid game controller axis.

:ref:\`JoyAxis\<enum_@GlobalScope_JoyAxis\>\` **JOY_AXIS_LEFT_X** =
`0`{.docutils .literal}

Game controller left joystick x-axis.

:ref:\`JoyAxis\<enum_@GlobalScope_JoyAxis\>\` **JOY_AXIS_LEFT_Y** =
`1`{.docutils .literal}

Game controller left joystick y-axis.

:ref:\`JoyAxis\<enum_@GlobalScope_JoyAxis\>\` **JOY_AXIS_RIGHT_X** =
`2`{.docutils .literal}

Game controller right joystick x-axis.

:ref:\`JoyAxis\<enum_@GlobalScope_JoyAxis\>\` **JOY_AXIS_RIGHT_Y** =
`3`{.docutils .literal}

Game controller right joystick y-axis.

:ref:\`JoyAxis\<enum_@GlobalScope_JoyAxis\>\` **JOY_AXIS_TRIGGER_LEFT**
= `4`{.docutils .literal}

Game controller left trigger axis.

:ref:\`JoyAxis\<enum_@GlobalScope_JoyAxis\>\`
**JOY_AXIS_TRIGGER_RIGHT** = `5`{.docutils .literal}

Game controller right trigger axis.

:ref:\`JoyAxis\<enum_@GlobalScope_JoyAxis\>\` **JOY_AXIS_SDL_MAX** =
`6`{.docutils .literal}

The number of SDL game controller axes.

:ref:\`JoyAxis\<enum_@GlobalScope_JoyAxis\>\` **JOY_AXIS_MAX** =
`10`{.docutils .literal}

The maximum number of game controller axes: OpenVR supports up to 5
Joysticks making a total of 10 axes.

------------------------------------------------------------------------

enum **MIDIMessage**: :ref:\`🔗\<enum_@GlobalScope_MIDIMessage\>\`

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_NONE** = `0`{.docutils .literal}

Does not correspond to any MIDI message. This is the default value of
:ref:\`InputEventMIDI.message\<class_InputEventMIDI_property_message\>\`.

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_NOTE_OFF** = `8`{.docutils .literal}

MIDI message sent when a note is released.

**Note:** Not all MIDI devices send this message; some may send
:ref:\`MIDI_MESSAGE_NOTE_ON\<class_@GlobalScope_constant_MIDI_MESSAGE_NOTE_ON\>\`
with
:ref:\`InputEventMIDI.velocity\<class_InputEventMIDI_property_velocity\>\`
set to `0`{.docutils .literal}.

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_NOTE_ON** = `9`{.docutils .literal}

MIDI message sent when a note is pressed.

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_AFTERTOUCH** = `10`{.docutils .literal}

MIDI message sent to indicate a change in pressure while a note is being
pressed down, also called aftertouch.

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_CONTROL_CHANGE** = `11`{.docutils .literal}

MIDI message sent when a controller value changes. In a MIDI device, a
controller is any input that doesn\'t play notes. These may include
sliders for volume, balance, and panning, as well as switches and
pedals. See the [General MIDI
specification](https://en.wikipedia.org/wiki/General_MIDI#Controller_events){.reference
.external} for a small list.

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_PROGRAM_CHANGE** = `12`{.docutils .literal}

MIDI message sent when the MIDI device changes its current instrument
(also called *program* or *preset*).

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_CHANNEL_PRESSURE** = `13`{.docutils .literal}

MIDI message sent to indicate a change in pressure for the whole
channel. Some MIDI devices may send this instead of
:ref:\`MIDI_MESSAGE_AFTERTOUCH\<class_@GlobalScope_constant_MIDI_MESSAGE_AFTERTOUCH\>\`.

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_PITCH_BEND** = `14`{.docutils .literal}

MIDI message sent when the value of the pitch bender changes, usually a
wheel on the MIDI device.

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_SYSTEM_EXCLUSIVE** = `240`{.docutils .literal}

MIDI system exclusive (SysEx) message. This type of message is not
standardized and it\'s highly dependent on the MIDI device sending it.

**Note:** Getting this message\'s data from
:ref:\`InputEventMIDI\<class_InputEventMIDI\>\` is not implemented.

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_QUARTER_FRAME** = `241`{.docutils .literal}

MIDI message sent every quarter frame to keep connected MIDI devices
synchronized. Related to
:ref:\`MIDI_MESSAGE_TIMING_CLOCK\<class_@GlobalScope_constant_MIDI_MESSAGE_TIMING_CLOCK\>\`.

**Note:** Getting this message\'s data from
:ref:\`InputEventMIDI\<class_InputEventMIDI\>\` is not implemented.

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_SONG_POSITION_POINTER** = `242`{.docutils .literal}

MIDI message sent to jump onto a new position in the current sequence or
song.

**Note:** Getting this message\'s data from
:ref:\`InputEventMIDI\<class_InputEventMIDI\>\` is not implemented.

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_SONG_SELECT** = `243`{.docutils .literal}

MIDI message sent to select a sequence or song to play.

**Note:** Getting this message\'s data from
:ref:\`InputEventMIDI\<class_InputEventMIDI\>\` is not implemented.

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_TUNE_REQUEST** = `246`{.docutils .literal}

MIDI message sent to request a tuning calibration. Used on analog
synthesizers. Most modern MIDI devices do not need this message.

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_TIMING_CLOCK** = `248`{.docutils .literal}

MIDI message sent 24 times after
:ref:\`MIDI_MESSAGE_QUARTER_FRAME\<class_@GlobalScope_constant_MIDI_MESSAGE_QUARTER_FRAME\>\`,
to keep connected MIDI devices synchronized.

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_START** = `250`{.docutils .literal}

MIDI message sent to start the current sequence or song from the
beginning.

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_CONTINUE** = `251`{.docutils .literal}

MIDI message sent to resume from the point the current sequence or song
was paused.

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_STOP** = `252`{.docutils .literal}

MIDI message sent to pause the current sequence or song.

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_ACTIVE_SENSING** = `254`{.docutils .literal}

MIDI message sent repeatedly while the MIDI device is idle, to tell the
receiver that the connection is alive. Most MIDI devices do not send
this message.

:ref:\`MIDIMessage\<enum_@GlobalScope_MIDIMessage\>\`
**MIDI_MESSAGE_SYSTEM_RESET** = `255`{.docutils .literal}

MIDI message sent to reset a MIDI device to its default state, as if it
was just turned on. It should not be sent when the MIDI device is being
turned on.

------------------------------------------------------------------------

enum **Error**: :ref:\`🔗\<enum_@GlobalScope_Error\>\`

:ref:\`Error\<enum_@GlobalScope_Error\>\` **OK** = `0`{.docutils
.literal}

Methods that return :ref:\`Error\<enum_@GlobalScope_Error\>\` return
:ref:\`OK\<class_@GlobalScope_constant_OK\>\` when no error occurred.

Since :ref:\`OK\<class_@GlobalScope_constant_OK\>\` has value
`0`{.docutils .literal}, and all other error constants are positive
integers, it can also be used in boolean checks.

``` literal-block

var error = method_that_returns_error()
if error != OK:
    printerr("Failure!")

# Or, alternatively:
if error:
    printerr("Still failing!")
```

**Note:** Many functions do not return an error code, but will print
error messages to standard output.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **FAILED** = `1`{.docutils
.literal}

Generic error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_UNAVAILABLE** =
`2`{.docutils .literal}

Unavailable error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_UNCONFIGURED** =
`3`{.docutils .literal}

Unconfigured error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_UNAUTHORIZED** =
`4`{.docutils .literal}

Unauthorized error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_PARAMETER_RANGE_ERROR**
= `5`{.docutils .literal}

Parameter range error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_OUT_OF_MEMORY** =
`6`{.docutils .literal}

Out of memory (OOM) error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_FILE_NOT_FOUND** =
`7`{.docutils .literal}

File: Not found error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_FILE_BAD_DRIVE** =
`8`{.docutils .literal}

File: Bad drive error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_FILE_BAD_PATH** =
`9`{.docutils .literal}

File: Bad path error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_FILE_NO_PERMISSION** =
`10`{.docutils .literal}

File: No permission error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_FILE_ALREADY_IN_USE** =
`11`{.docutils .literal}

File: Already in use error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_FILE_CANT_OPEN** =
`12`{.docutils .literal}

File: Can\'t open error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_FILE_CANT_WRITE** =
`13`{.docutils .literal}

File: Can\'t write error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_FILE_CANT_READ** =
`14`{.docutils .literal}

File: Can\'t read error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_FILE_UNRECOGNIZED** =
`15`{.docutils .literal}

File: Unrecognized error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_FILE_CORRUPT** =
`16`{.docutils .literal}

File: Corrupt error.

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**ERR_FILE_MISSING_DEPENDENCIES** = `17`{.docutils .literal}

File: Missing dependencies error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_FILE_EOF** =
`18`{.docutils .literal}

File: End of file (EOF) error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_CANT_OPEN** =
`19`{.docutils .literal}

Can\'t open error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_CANT_CREATE** =
`20`{.docutils .literal}

Can\'t create error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_QUERY_FAILED** =
`21`{.docutils .literal}

Query failed error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_ALREADY_IN_USE** =
`22`{.docutils .literal}

Already in use error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_LOCKED** =
`23`{.docutils .literal}

Locked error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_TIMEOUT** =
`24`{.docutils .literal}

Timeout error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_CANT_CONNECT** =
`25`{.docutils .literal}

Can\'t connect error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_CANT_RESOLVE** =
`26`{.docutils .literal}

Can\'t resolve error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_CONNECTION_ERROR** =
`27`{.docutils .literal}

Connection error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_CANT_ACQUIRE_RESOURCE**
= `28`{.docutils .literal}

Can\'t acquire resource error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_CANT_FORK** =
`29`{.docutils .literal}

Can\'t fork process error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_INVALID_DATA** =
`30`{.docutils .literal}

Invalid data error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_INVALID_PARAMETER** =
`31`{.docutils .literal}

Invalid parameter error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_ALREADY_EXISTS** =
`32`{.docutils .literal}

Already exists error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_DOES_NOT_EXIST** =
`33`{.docutils .literal}

Does not exist error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_DATABASE_CANT_READ** =
`34`{.docutils .literal}

Database: Read error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_DATABASE_CANT_WRITE** =
`35`{.docutils .literal}

Database: Write error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_COMPILATION_FAILED** =
`36`{.docutils .literal}

Compilation failed error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_METHOD_NOT_FOUND** =
`37`{.docutils .literal}

Method not found error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_LINK_FAILED** =
`38`{.docutils .literal}

Linking failed error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_SCRIPT_FAILED** =
`39`{.docutils .literal}

Script failed error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_CYCLIC_LINK** =
`40`{.docutils .literal}

Cycling link (import cycle) error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_INVALID_DECLARATION** =
`41`{.docutils .literal}

Invalid declaration error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_DUPLICATE_SYMBOL** =
`42`{.docutils .literal}

Duplicate symbol error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_PARSE_ERROR** =
`43`{.docutils .literal}

Parse error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_BUSY** = `44`{.docutils
.literal}

Busy error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_SKIP** = `45`{.docutils
.literal}

Skip error.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_HELP** = `46`{.docutils
.literal}

Help error. Used internally when passing [`--version`{.docutils
.literal}](.pre) or [`--help`{.docutils .literal}](.pre) as executable
options.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_BUG** = `47`{.docutils
.literal}

Bug error, caused by an implementation issue in the method.

**Note:** If a built-in method returns this code, please open an issue
on [the GitHub Issue
Tracker](https://github.com/godotengine/godot/issues){.reference
.external}.

:ref:\`Error\<enum_@GlobalScope_Error\>\` **ERR_PRINTER_ON_FIRE** =
`48`{.docutils .literal}

Printer on fire error (This is an easter egg, no built-in methods return
this error code).

------------------------------------------------------------------------

enum **PropertyHint**: :ref:\`🔗\<enum_@GlobalScope_PropertyHint\>\`

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_NONE** = `0`{.docutils .literal}

The property has no hint for the editor.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_RANGE** = `1`{.docutils .literal}

Hints that an :ref:\`int\<class_int\>\` or :ref:\`float\<class_float\>\`
property should be within a range specified via the hint string
`"min,max"`{.docutils .literal} or `"min,max,step"`{.docutils .literal}.
The hint string can optionally include `"or_greater"`{.docutils
.literal} and/or `"or_less"`{.docutils .literal} to allow manual input
going respectively above the max or below the min values.

**Example:** [`"-360,360,1,or_greater,or_less"`{.docutils
.literal}](.pre).

Additionally, other keywords can be included: `"exp"`{.docutils
.literal} for exponential range editing,
`"radians_as_degrees"`{.docutils .literal} for editing radian angles in
degrees (the range values are also in degrees), `"degrees"`{.docutils
.literal} to hint at an angle, `"prefer_slider"`{.docutils .literal} to
show the slider for integers, `"hide_control"`{.docutils .literal} to
hide the slider or up-down arrows, and `"suffix:px/s"`{.docutils
.literal} to display a suffix indicating the value\'s unit (e.g.
`px/s`{.docutils .literal} for pixels per second).

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_ENUM** = `2`{.docutils .literal}

Hints that an :ref:\`int\<class_int\>\`,
:ref:\`String\<class_String\>\`, or
:ref:\`StringName\<class_StringName\>\` property is an enumerated value
to pick in a list specified via a hint string.

The hint string is a comma separated list of names such as
`"Hello,Something,Else"`{.docutils .literal}. Whitespace is **not**
removed from either end of a name. For integer properties, the first
name in the list has value 0, the next 1, and so on. Explicit values can
also be specified by appending `:integer`{.docutils .literal} to the
name, e.g. `"Zero,One,Three:3,Four,Six:6"`{.docutils .literal}.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_ENUM_SUGGESTION** = `3`{.docutils .literal}

Hints that a :ref:\`String\<class_String\>\` or
:ref:\`StringName\<class_StringName\>\` property can be an enumerated
value to pick in a list specified via a hint string such as
`"Hello,Something,Else"`{.docutils .literal}. See
:ref:\`PROPERTY_HINT_ENUM\<class_@GlobalScope_constant_PROPERTY_HINT_ENUM\>\`
for details.

Unlike
:ref:\`PROPERTY_HINT_ENUM\<class_@GlobalScope_constant_PROPERTY_HINT_ENUM\>\`,
a property with this hint still accepts arbitrary values and can be
empty. The list of values serves to suggest possible values.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_EXP_EASING** = `4`{.docutils .literal}

Hints that a :ref:\`float\<class_float\>\` property should be edited via
an exponential easing function. The hint string can include
`"attenuation"`{.docutils .literal} to flip the curve horizontally
and/or `"positive_only"`{.docutils .literal} to exclude in/out easing
and limit values to be greater than or equal to zero.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_LINK** = `5`{.docutils .literal}

Hints that a vector property should allow its components to be linked.
For example, this allows :ref:\`Vector2.x\<class_Vector2_property_x\>\`
and :ref:\`Vector2.y\<class_Vector2_property_y\>\` to be edited
together.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_FLAGS** = `6`{.docutils .literal}

Hints that an :ref:\`int\<class_int\>\` property is a bitmask with named
bit flags.

The hint string is a comma separated list of names such as
`"Bit0,Bit1,Bit2,Bit3"`{.docutils .literal}. Whitespace is **not**
removed from either end of a name. The first name in the list has value
1, the next 2, then 4, 8, 16 and so on. Explicit values can also be
specified by appending `:integer`{.docutils .literal} to the name, e.g.
`"A:4,B:8,C:16"`{.docutils .literal}. You can also combine several flags
(`"A:4,B:8,AB:12,C:16"`{.docutils .literal}).

**Note:** A flag value must be at least `1`{.docutils .literal} and at
most `2 ** 32 - 1`{.docutils .literal}.

**Note:** Unlike
:ref:\`PROPERTY_HINT_ENUM\<class_@GlobalScope_constant_PROPERTY_HINT_ENUM\>\`,
the previous explicit value is not taken into account. For the hint
`"A:16,B,C"`{.docutils .literal}, A is 16, B is 2, C is 4.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_LAYERS_2D_RENDER** = `7`{.docutils .literal}

Hints that an :ref:\`int\<class_int\>\` property is a bitmask using the
optionally named 2D render layers.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_LAYERS_2D_PHYSICS** = `8`{.docutils .literal}

Hints that an :ref:\`int\<class_int\>\` property is a bitmask using the
optionally named 2D physics layers.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_LAYERS_2D_NAVIGATION** = `9`{.docutils .literal}

Hints that an :ref:\`int\<class_int\>\` property is a bitmask using the
optionally named 2D navigation layers.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_LAYERS_3D_RENDER** = `10`{.docutils .literal}

Hints that an :ref:\`int\<class_int\>\` property is a bitmask using the
optionally named 3D render layers.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_LAYERS_3D_PHYSICS** = `11`{.docutils .literal}

Hints that an :ref:\`int\<class_int\>\` property is a bitmask using the
optionally named 3D physics layers.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_LAYERS_3D_NAVIGATION** = `12`{.docutils .literal}

Hints that an :ref:\`int\<class_int\>\` property is a bitmask using the
optionally named 3D navigation layers.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_LAYERS_AVOIDANCE** = `37`{.docutils .literal}

Hints that an integer property is a bitmask using the optionally named
avoidance layers.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_FILE** = `13`{.docutils .literal}

Hints that a :ref:\`String\<class_String\>\` property is a path to a
file. Editing it will show a file dialog for picking the path. The hint
string can be a set of filters with wildcards like
[`"*.png,*.jpg"`{.docutils .literal}](.pre). By default the file will be
stored as UID whenever available. You can use
:ref:\`ResourceUID\<class_ResourceUID\>\` methods to convert it back to
path. For storing a raw path, use
:ref:\`PROPERTY_HINT_FILE_PATH\<class_@GlobalScope_constant_PROPERTY_HINT_FILE_PATH\>\`.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_DIR** = `14`{.docutils .literal}

Hints that a :ref:\`String\<class_String\>\` property is a path to a
directory. Editing it will show a file dialog for picking the path.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_GLOBAL_FILE** = `15`{.docutils .literal}

Hints that a :ref:\`String\<class_String\>\` property is an absolute
path to a file outside the project folder. Editing it will show a file
dialog for picking the path. The hint string can be a set of filters
with wildcards, like [`"*.png,*.jpg"`{.docutils .literal}](.pre).

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_GLOBAL_DIR** = `16`{.docutils .literal}

Hints that a :ref:\`String\<class_String\>\` property is an absolute
path to a directory outside the project folder. Editing it will show a
file dialog for picking the path.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_RESOURCE_TYPE** = `17`{.docutils .literal}

Hints that a property is an instance of a
:ref:\`Resource\<class_Resource\>\`-derived type, optionally specified
via the hint string (e.g. `"Texture2D"`{.docutils .literal}). Editing it
will show a popup menu of valid resource types to instantiate.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_MULTILINE_TEXT** = `18`{.docutils .literal}

Hints that a :ref:\`String\<class_String\>\` property is text with line
breaks. Editing it will show a text input field where line breaks can be
typed.

The hint string can be set to `"monospace"`{.docutils .literal} to force
the input field to use a monospaced font.

If the hint string `"no_wrap"`{.docutils .literal} is set, the input
field will not wrap lines at boundaries, instead resorting to making the
area scrollable.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_EXPRESSION** = `19`{.docutils .literal}

Hints that a :ref:\`String\<class_String\>\` property is an
:ref:\`Expression\<class_Expression\>\`.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_PLACEHOLDER_TEXT** = `20`{.docutils .literal}

Hints that a :ref:\`String\<class_String\>\` property should show a
placeholder text on its input field, if empty. The hint string is the
placeholder text to use.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_COLOR_NO_ALPHA** = `21`{.docutils .literal}

Hints that a :ref:\`Color\<class_Color\>\` property should be edited
without affecting its transparency
(:ref:\`Color.a\<class_Color_property_a\>\` is not editable).

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_OBJECT_ID** = `22`{.docutils .literal}

Hints that the property\'s value is an object encoded as object ID, with
its type specified in the hint string. Used by the debugger.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_TYPE_STRING** = `23`{.docutils .literal}

If a property is :ref:\`String\<class_String\>\`, hints that the
property represents a particular type (class). This allows to select a
type from the create dialog. The property will store the selected type
as a string.

If a property is :ref:\`Array\<class_Array\>\`, hints the editor how to
show elements. The `hint_string`{.docutils .literal} must encode nested
types using `":"`{.docutils .literal} and `"/"`{.docutils .literal}.

If a property is :ref:\`Dictionary\<class_Dictionary\>\`, hints the
editor how to show elements. The `hint_string`{.docutils .literal} is
the same as :ref:\`Array\<class_Array\>\`, with a `";"`{.docutils
.literal} separating the key and value.

**Examples:**

**Note:** The trailing colon is required for properly detecting built-in
types.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_NODE_PATH_TO_EDITED_NODE** = `24`{.docutils .literal}

**Deprecated:** This hint is not used by the engine.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_OBJECT_TOO_BIG** = `25`{.docutils .literal}

Hints that an object is too big to be sent via the debugger.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_NODE_PATH_VALID_TYPES** = `26`{.docutils .literal}

Hints that the hint string specifies valid node types for property of
type :ref:\`NodePath\<class_NodePath\>\`.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_SAVE_FILE** = `27`{.docutils .literal}

Hints that a :ref:\`String\<class_String\>\` property is a path to a
file. Editing it will show a file dialog for picking the path for the
file to be saved at. The dialog has access to the project\'s directory.
The hint string can be a set of filters with wildcards like
[`"*.png,*.jpg"`{.docutils .literal}](.pre). See also
:ref:\`FileDialog.filters\<class_FileDialog_property_filters\>\`.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_GLOBAL_SAVE_FILE** = `28`{.docutils .literal}

Hints that a :ref:\`String\<class_String\>\` property is a path to a
file. Editing it will show a file dialog for picking the path for the
file to be saved at. The dialog has access to the entire filesystem. The
hint string can be a set of filters with wildcards like
[`"*.png,*.jpg"`{.docutils .literal}](.pre). See also
:ref:\`FileDialog.filters\<class_FileDialog_property_filters\>\`.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_INT_IS_OBJECTID** = `29`{.docutils .literal}

**Deprecated:** This hint is not used by the engine.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_INT_IS_POINTER** = `30`{.docutils .literal}

Hints that an :ref:\`int\<class_int\>\` property is a pointer. Used by
GDExtension.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_ARRAY_TYPE** = `31`{.docutils .literal}

Hints that a property is an :ref:\`Array\<class_Array\>\` with the
stored type specified in the hint string. The hint string contains the
type of the array (e.g. `"String"`{.docutils .literal}).

Use the hint string format from
:ref:\`PROPERTY_HINT_TYPE_STRING\<class_@GlobalScope_constant_PROPERTY_HINT_TYPE_STRING\>\`
for more control over the stored type.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_DICTIONARY_TYPE** = `38`{.docutils .literal}

Hints that a property is a :ref:\`Dictionary\<class_Dictionary\>\` with
the stored types specified in the hint string. The hint string contains
the key and value types separated by a semicolon (e.g.
`"int;String"`{.docutils .literal}).

Use the hint string format from
:ref:\`PROPERTY_HINT_TYPE_STRING\<class_@GlobalScope_constant_PROPERTY_HINT_TYPE_STRING\>\`
for more control over the stored types.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_LOCALE_ID** = `32`{.docutils .literal}

Hints that a string property is a locale code. Editing it will show a
locale dialog for picking language and country.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_LOCALIZABLE_STRING** = `33`{.docutils .literal}

Hints that a dictionary property is string translation map. Dictionary
keys are locale codes and, values are translated strings.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_NODE_TYPE** = `34`{.docutils .literal}

Hints that a property is an instance of a
:ref:\`Node\<class_Node\>\`-derived type, optionally specified via the
hint string (e.g. `"Node2D"`{.docutils .literal}). Editing it will show
a dialog for picking a node from the scene.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_HIDE_QUATERNION_EDIT** = `35`{.docutils .literal}

Hints that a quaternion property should disable the temporary euler
editor.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_PASSWORD** = `36`{.docutils .literal}

Hints that a string property is a password, and every character is
replaced with the secret character.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_TOOL_BUTTON** = `39`{.docutils .literal}

Hints that a :ref:\`Callable\<class_Callable\>\` property should be
displayed as a clickable button. When the button is pressed, the
callable is called. The hint string specifies the button text and
optionally an icon from the `"EditorIcons"`{.docutils .literal} theme
type.

``` {.code .text .literal-block}

"Click me!" - A button with the text "Click me!" and the default "Callable" icon.
"Click me!,ColorRect" - A button with the text "Click me!" and the "ColorRect" icon.
```

**Note:** A :ref:\`Callable\<class_Callable\>\` cannot be properly
serialized and stored in a file, so it is recommended to use
:ref:\`PROPERTY_USAGE_EDITOR\<class_@GlobalScope_constant_PROPERTY_USAGE_EDITOR\>\`
instead of
:ref:\`PROPERTY_USAGE_DEFAULT\<class_@GlobalScope_constant_PROPERTY_USAGE_DEFAULT\>\`.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_ONESHOT** = `40`{.docutils .literal}

Hints that a property will be changed on its own after setting, such as
:ref:\`AudioStreamPlayer.playing\<class_AudioStreamPlayer_property_playing\>\`
or
:ref:\`GPUParticles3D.emitting\<class_GPUParticles3D_property_emitting\>\`.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_GROUP_ENABLE** = `42`{.docutils .literal}

Hints that a boolean property will enable the feature associated with
the group that it occurs in. The property will be displayed as a
checkbox on the group header. Only works within a group or subgroup.

By default, disabling the property hides all properties in the group.
Use the optional hint string `"checkbox_only"`{.docutils .literal} to
disable this behavior.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_INPUT_NAME** = `43`{.docutils .literal}

Hints that a :ref:\`String\<class_String\>\` or
:ref:\`StringName\<class_StringName\>\` property is the name of an input
action. This allows the selection of any action name from the Input Map
in the Project Settings. The hint string may contain two options
separated by commas:

- If it contains `"show_builtin"`{.docutils .literal}, built-in input
  actions are included in the selection.
- If it contains `"loose_mode"`{.docutils .literal}, loose mode is
  enabled. This allows inserting any action name even if it\'s not
  present in the input map.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_FILE_PATH** = `44`{.docutils .literal}

Like
:ref:\`PROPERTY_HINT_FILE\<class_@GlobalScope_constant_PROPERTY_HINT_FILE\>\`,
but the property is stored as a raw path, not UID. That means the
reference will be broken if you move the file. Consider using
:ref:\`PROPERTY_HINT_FILE\<class_@GlobalScope_constant_PROPERTY_HINT_FILE\>\`
when possible.

:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\`
**PROPERTY_HINT_MAX** = `45`{.docutils .literal}

Represents the size of the
:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\` enum.

------------------------------------------------------------------------

flags **PropertyUsageFlags**:
:ref:\`🔗\<enum_@GlobalScope_PropertyUsageFlags\>\`

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_NONE** = `0`{.docutils .literal}

The property is not stored, and does not display in the editor. This is
the default for non-exported properties.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_STORAGE** = `2`{.docutils .literal}

The property is serialized and saved in the scene file (default for
exported properties).

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_EDITOR** = `4`{.docutils .literal}

The property is shown in the
:ref:\`EditorInspector\<class_EditorInspector\>\` (default for exported
properties).

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_INTERNAL** = `8`{.docutils .literal}

The property is excluded from the class reference.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_CHECKABLE** = `16`{.docutils .literal}

The property can be checked in the
:ref:\`EditorInspector\<class_EditorInspector\>\`.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_CHECKED** = `32`{.docutils .literal}

The property is checked in the
:ref:\`EditorInspector\<class_EditorInspector\>\`.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_GROUP** = `64`{.docutils .literal}

Used to group properties together in the editor. See
:ref:\`EditorInspector\<class_EditorInspector\>\`.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_CATEGORY** = `128`{.docutils .literal}

Used to categorize properties together in the editor.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_SUBGROUP** = `256`{.docutils .literal}

Used to group properties together in the editor in a subgroup (under a
group). See :ref:\`EditorInspector\<class_EditorInspector\>\`.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_CLASS_IS_BITFIELD** = `512`{.docutils .literal}

The property is a bitfield, i.e. it contains multiple flags represented
as bits.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_NO_INSTANCE_STATE** = `1024`{.docutils .literal}

The property does not save its state in
:ref:\`PackedScene\<class_PackedScene\>\`.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_RESTART_IF_CHANGED** = `2048`{.docutils .literal}

Editing the property prompts the user for restarting the editor.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_SCRIPT_VARIABLE** = `4096`{.docutils .literal}

The property is a script variable.
:ref:\`PROPERTY_USAGE_SCRIPT_VARIABLE\<class_@GlobalScope_constant_PROPERTY_USAGE_SCRIPT_VARIABLE\>\`
can be used to distinguish between exported script variables from
built-in variables (which don\'t have this usage flag). By default,
:ref:\`PROPERTY_USAGE_SCRIPT_VARIABLE\<class_@GlobalScope_constant_PROPERTY_USAGE_SCRIPT_VARIABLE\>\`
is **not** applied to variables that are created by overriding
:ref:\`Object._get_property_list()\<class_Object_private_method__get_property_list\>\`
in a script.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_STORE_IF_NULL** = `8192`{.docutils .literal}

The property value of type :ref:\`Object\<class_Object\>\` will be
stored even if its value is `null`{.docutils .literal}.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_UPDATE_ALL_IF_MODIFIED** = `16384`{.docutils .literal}

If this property is modified, all inspector fields will be refreshed.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_SCRIPT_DEFAULT_VALUE** = `32768`{.docutils .literal}

**Deprecated:** This flag is not used by the engine.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_CLASS_IS_ENUM** = `65536`{.docutils .literal}

The property is a variable of enum type, i.e. it only takes named
integer constants from its associated enumeration.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_NIL_IS_VARIANT** = `131072`{.docutils .literal}

If property has `nil`{.docutils .literal} as default value, its type
will be :ref:\`Variant\<class_Variant\>\`.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_ARRAY** = `262144`{.docutils .literal}

The property is the element count of a property array, i.e. a list of
groups of related properties. Properties defined with this usage also
need a specific `class_name`{.docutils .literal} field in the form of
`label,prefix`{.docutils .literal}. The field may also include
additional comma-separated options:

- `page_size=N`{.docutils .literal}: Overrides
  :ref:\`EditorSettings.interface/inspector/max_array_dictionary_items_per_page\<class_EditorSettings_property_interface/inspector/max_array_dictionary_items_per_page\>\`
  for this array.
- `add_button_text=text`{.docutils .literal}: The text displayed by the
  \"Add Element\" button.
- `static`{.docutils .literal}: The elements can\'t be re-arranged.
- `const`{.docutils .literal}: New elements can\'t be added.
- `numbered`{.docutils .literal}: An index will appear next to each
  element.
- `unfoldable`{.docutils .literal}: The array can\'t be folded.
- `swap_method=method_name`{.docutils .literal}: The method that will be
  called when two elements switch places. The method should take 2
  :ref:\`int\<class_int\>\` parameters, which will be indices of the
  elements being swapped.

Note that making a full-fledged property array requires boilerplate code
involving
:ref:\`Object._get_property_list()\<class_Object_private_method__get_property_list\>\`.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_ALWAYS_DUPLICATE** = `524288`{.docutils .literal}

When duplicating a resource with
:ref:\`Resource.duplicate()\<class_Resource_method_duplicate\>\`, and
this flag is set on a property of that resource, the property should
always be duplicated, regardless of the `subresources`{.docutils
.literal} bool parameter.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_NEVER_DUPLICATE** = `1048576`{.docutils .literal}

When duplicating a resource with
:ref:\`Resource.duplicate()\<class_Resource_method_duplicate\>\`, and
this flag is set on a property of that resource, the property should
never be duplicated, regardless of the `subresources`{.docutils
.literal} bool parameter.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_HIGH_END_GFX** = `2097152`{.docutils .literal}

The property is only shown in the editor if modern renderers are
supported (the Compatibility rendering method is excluded).

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_NODE_PATH_FROM_SCENE_ROOT** = `4194304`{.docutils
.literal}

The :ref:\`NodePath\<class_NodePath\>\` property will always be relative
to the scene\'s root. Mostly useful for local resources.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_RESOURCE_NOT_PERSISTENT** = `8388608`{.docutils
.literal}

Use when a resource is created on the fly, i.e. the getter will always
return a different instance.
:ref:\`ResourceSaver\<class_ResourceSaver\>\` needs this information to
properly save such resources.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_KEYING_INCREMENTS** = `16777216`{.docutils .literal}

Inserting an animation key frame of this property will automatically
increment the value, allowing to easily keyframe multiple values in a
row.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_DEFERRED_SET_RESOURCE** = `33554432`{.docutils
.literal}

**Deprecated:** This flag is not used by the engine.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_EDITOR_INSTANTIATE_OBJECT** = `67108864`{.docutils
.literal}

When this property is a :ref:\`Resource\<class_Resource\>\` and base
object is a :ref:\`Node\<class_Node\>\`, a resource instance will be
automatically created whenever the node is created in the editor.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_EDITOR_BASIC_SETTING** = `134217728`{.docutils
.literal}

The property is considered a basic setting and will appear even when
advanced mode is disabled. Used for project settings.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_READ_ONLY** = `268435456`{.docutils .literal}

The property is read-only in the
:ref:\`EditorInspector\<class_EditorInspector\>\`.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_SECRET** = `536870912`{.docutils .literal}

An export preset property with this flag contains confidential
information and is stored separately from the rest of the export preset
configuration.

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_DEFAULT** = `6`{.docutils .literal}

Default usage (storage and editor).

:ref:\`PropertyUsageFlags\<enum_@GlobalScope_PropertyUsageFlags\>\`
**PROPERTY_USAGE_NO_EDITOR** = `2`{.docutils .literal}

Default usage but without showing the property in the editor (storage).

------------------------------------------------------------------------

flags **MethodFlags**: :ref:\`🔗\<enum_@GlobalScope_MethodFlags\>\`

:ref:\`MethodFlags\<enum_@GlobalScope_MethodFlags\>\`
**METHOD_FLAG_NORMAL** = `1`{.docutils .literal}

Flag for a normal method.

:ref:\`MethodFlags\<enum_@GlobalScope_MethodFlags\>\`
**METHOD_FLAG_EDITOR** = `2`{.docutils .literal}

Flag for an editor method.

:ref:\`MethodFlags\<enum_@GlobalScope_MethodFlags\>\`
**METHOD_FLAG_CONST** = `4`{.docutils .literal}

Flag for a constant method.

:ref:\`MethodFlags\<enum_@GlobalScope_MethodFlags\>\`
**METHOD_FLAG_VIRTUAL** = `8`{.docutils .literal}

Flag for a virtual method.

:ref:\`MethodFlags\<enum_@GlobalScope_MethodFlags\>\`
**METHOD_FLAG_VARARG** = `16`{.docutils .literal}

Flag for a method with a variable number of arguments.

:ref:\`MethodFlags\<enum_@GlobalScope_MethodFlags\>\`
**METHOD_FLAG_STATIC** = `32`{.docutils .literal}

Flag for a static method.

:ref:\`MethodFlags\<enum_@GlobalScope_MethodFlags\>\`
**METHOD_FLAG_OBJECT_CORE** = `64`{.docutils .literal}

Used internally. Allows to not dump core virtual methods (such as
:ref:\`Object._notification()\<class_Object_private_method__notification\>\`)
to the JSON API.

:ref:\`MethodFlags\<enum_@GlobalScope_MethodFlags\>\`
**METHOD_FLAG_VIRTUAL_REQUIRED** = `128`{.docutils .literal}

Flag for a virtual method that is required. In GDScript, this flag is
set for abstract functions.

:ref:\`MethodFlags\<enum_@GlobalScope_MethodFlags\>\`
**METHOD_FLAGS_DEFAULT** = `1`{.docutils .literal}

Default method flags (normal).

------------------------------------------------------------------------

enum **Variant.Type**: :ref:\`🔗\<enum_@GlobalScope_Variant.Type\>\`

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` **TYPE_NIL** =
`0`{.docutils .literal}

Variable is `null`{.docutils .literal}.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` **TYPE_BOOL** =
`1`{.docutils .literal}

Variable is of type :ref:\`bool\<class_bool\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` **TYPE_INT** =
`2`{.docutils .literal}

Variable is of type :ref:\`int\<class_int\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` **TYPE_FLOAT**
= `3`{.docutils .literal}

Variable is of type :ref:\`float\<class_float\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` **TYPE_STRING**
= `4`{.docutils .literal}

Variable is of type :ref:\`String\<class_String\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_VECTOR2** = `5`{.docutils .literal}

Variable is of type :ref:\`Vector2\<class_Vector2\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_VECTOR2I** = `6`{.docutils .literal}

Variable is of type :ref:\`Vector2i\<class_Vector2i\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` **TYPE_RECT2**
= `7`{.docutils .literal}

Variable is of type :ref:\`Rect2\<class_Rect2\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` **TYPE_RECT2I**
= `8`{.docutils .literal}

Variable is of type :ref:\`Rect2i\<class_Rect2i\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_VECTOR3** = `9`{.docutils .literal}

Variable is of type :ref:\`Vector3\<class_Vector3\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_VECTOR3I** = `10`{.docutils .literal}

Variable is of type :ref:\`Vector3i\<class_Vector3i\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_TRANSFORM2D** = `11`{.docutils .literal}

Variable is of type :ref:\`Transform2D\<class_Transform2D\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_VECTOR4** = `12`{.docutils .literal}

Variable is of type :ref:\`Vector4\<class_Vector4\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_VECTOR4I** = `13`{.docutils .literal}

Variable is of type :ref:\`Vector4i\<class_Vector4i\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` **TYPE_PLANE**
= `14`{.docutils .literal}

Variable is of type :ref:\`Plane\<class_Plane\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_QUATERNION** = `15`{.docutils .literal}

Variable is of type :ref:\`Quaternion\<class_Quaternion\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` **TYPE_AABB** =
`16`{.docutils .literal}

Variable is of type :ref:\`AABB\<class_AABB\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` **TYPE_BASIS**
= `17`{.docutils .literal}

Variable is of type :ref:\`Basis\<class_Basis\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_TRANSFORM3D** = `18`{.docutils .literal}

Variable is of type :ref:\`Transform3D\<class_Transform3D\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_PROJECTION** = `19`{.docutils .literal}

Variable is of type :ref:\`Projection\<class_Projection\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` **TYPE_COLOR**
= `20`{.docutils .literal}

Variable is of type :ref:\`Color\<class_Color\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_STRING_NAME** = `21`{.docutils .literal}

Variable is of type :ref:\`StringName\<class_StringName\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_NODE_PATH** = `22`{.docutils .literal}

Variable is of type :ref:\`NodePath\<class_NodePath\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` **TYPE_RID** =
`23`{.docutils .literal}

Variable is of type :ref:\`RID\<class_RID\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` **TYPE_OBJECT**
= `24`{.docutils .literal}

Variable is of type :ref:\`Object\<class_Object\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_CALLABLE** = `25`{.docutils .literal}

Variable is of type :ref:\`Callable\<class_Callable\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` **TYPE_SIGNAL**
= `26`{.docutils .literal}

Variable is of type :ref:\`Signal\<class_Signal\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_DICTIONARY** = `27`{.docutils .literal}

Variable is of type :ref:\`Dictionary\<class_Dictionary\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` **TYPE_ARRAY**
= `28`{.docutils .literal}

Variable is of type :ref:\`Array\<class_Array\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_PACKED_BYTE_ARRAY** = `29`{.docutils .literal}

Variable is of type :ref:\`PackedByteArray\<class_PackedByteArray\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_PACKED_INT32_ARRAY** = `30`{.docutils .literal}

Variable is of type :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_PACKED_INT64_ARRAY** = `31`{.docutils .literal}

Variable is of type :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_PACKED_FLOAT32_ARRAY** = `32`{.docutils .literal}

Variable is of type
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_PACKED_FLOAT64_ARRAY** = `33`{.docutils .literal}

Variable is of type
:ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_PACKED_STRING_ARRAY** = `34`{.docutils .literal}

Variable is of type
:ref:\`PackedStringArray\<class_PackedStringArray\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_PACKED_VECTOR2_ARRAY** = `35`{.docutils .literal}

Variable is of type
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_PACKED_VECTOR3_ARRAY** = `36`{.docutils .literal}

Variable is of type
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_PACKED_COLOR_ARRAY** = `37`{.docutils .literal}

Variable is of type :ref:\`PackedColorArray\<class_PackedColorArray\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
**TYPE_PACKED_VECTOR4_ARRAY** = `38`{.docutils .literal}

Variable is of type
:ref:\`PackedVector4Array\<class_PackedVector4Array\>\`.

:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` **TYPE_MAX** =
`39`{.docutils .literal}

Represents the size of the
:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` enum.

------------------------------------------------------------------------

enum **Variant.Operator**:
:ref:\`🔗\<enum_@GlobalScope_Variant.Operator\>\`

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_EQUAL** = `0`{.docutils .literal}

Equality operator (`==`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_NOT_EQUAL** = `1`{.docutils .literal}

Inequality operator (`!=`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_LESS** = `2`{.docutils .literal}

Less than operator (`<`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_LESS_EQUAL** = `3`{.docutils .literal}

Less than or equal operator (`<=`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_GREATER** = `4`{.docutils .literal}

Greater than operator (`>`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_GREATER_EQUAL** = `5`{.docutils .literal}

Greater than or equal operator (`>=`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_ADD** = `6`{.docutils .literal}

Addition operator (`+`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_SUBTRACT** = `7`{.docutils .literal}

Subtraction operator (`-`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_MULTIPLY** = `8`{.docutils .literal}

Multiplication operator (`*`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_DIVIDE** = `9`{.docutils .literal}

Division operator (`/`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_NEGATE** = `10`{.docutils .literal}

Unary negation operator (`-`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_POSITIVE** = `11`{.docutils .literal}

Unary plus operator (`+`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_MODULE** = `12`{.docutils .literal}

Remainder/modulo operator (`%`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_POWER** = `13`{.docutils .literal}

Power operator (`**`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_SHIFT_LEFT** = `14`{.docutils .literal}

Left shift operator (`<<`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_SHIFT_RIGHT** = `15`{.docutils .literal}

Right shift operator (`>>`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_BIT_AND** = `16`{.docutils .literal}

Bitwise AND operator (`&`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_BIT_OR** = `17`{.docutils .literal}

Bitwise OR operator (`|`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_BIT_XOR** = `18`{.docutils .literal}

Bitwise XOR operator (`^`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_BIT_NEGATE** = `19`{.docutils .literal}

Bitwise NOT operator (`~`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_AND** = `20`{.docutils .literal}

Logical AND operator (`and`{.docutils .literal} or `&&`{.docutils
.literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_OR** = `21`{.docutils .literal}

Logical OR operator (`or`{.docutils .literal} or `||`{.docutils
.literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_XOR** = `22`{.docutils .literal}

Logical XOR operator (not implemented in GDScript).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_NOT** = `23`{.docutils .literal}

Logical NOT operator (`not`{.docutils .literal} or `!`{.docutils
.literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_IN** = `24`{.docutils .literal}

Logical IN operator (`in`{.docutils .literal}).

:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\`
**OP_MAX** = `25`{.docutils .literal}

Represents the size of the
:ref:\`Variant.Operator\<enum_@GlobalScope_Variant.Operator\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`AudioServer\<class_AudioServer\>\` **AudioServer**
:ref:\`🔗\<class_@GlobalScope_property_AudioServer\>\`

The :ref:\`AudioServer\<class_AudioServer\>\` singleton.

------------------------------------------------------------------------

:ref:\`CameraServer\<class_CameraServer\>\` **CameraServer**
:ref:\`🔗\<class_@GlobalScope_property_CameraServer\>\`

The :ref:\`CameraServer\<class_CameraServer\>\` singleton.

------------------------------------------------------------------------

:ref:\`ClassDB\<class_ClassDB\>\` **ClassDB**
:ref:\`🔗\<class_@GlobalScope_property_ClassDB\>\`

The :ref:\`ClassDB\<class_ClassDB\>\` singleton.

------------------------------------------------------------------------

:ref:\`DisplayServer\<class_DisplayServer\>\` **DisplayServer**
:ref:\`🔗\<class_@GlobalScope_property_DisplayServer\>\`

The :ref:\`DisplayServer\<class_DisplayServer\>\` singleton.

------------------------------------------------------------------------

:ref:\`EditorInterface\<class_EditorInterface\>\` **EditorInterface**
:ref:\`🔗\<class_@GlobalScope_property_EditorInterface\>\`

The :ref:\`EditorInterface\<class_EditorInterface\>\` singleton.

**Note:** Only available in editor builds.

------------------------------------------------------------------------

:ref:\`Engine\<class_Engine\>\` **Engine**
:ref:\`🔗\<class_@GlobalScope_property_Engine\>\`

The :ref:\`Engine\<class_Engine\>\` singleton.

------------------------------------------------------------------------

:ref:\`EngineDebugger\<class_EngineDebugger\>\` **EngineDebugger**
:ref:\`🔗\<class_@GlobalScope_property_EngineDebugger\>\`

The :ref:\`EngineDebugger\<class_EngineDebugger\>\` singleton.

------------------------------------------------------------------------

:ref:\`GDExtensionManager\<class_GDExtensionManager\>\`
**GDExtensionManager**
:ref:\`🔗\<class_@GlobalScope_property_GDExtensionManager\>\`

The :ref:\`GDExtensionManager\<class_GDExtensionManager\>\` singleton.

------------------------------------------------------------------------

:ref:\`Geometry2D\<class_Geometry2D\>\` **Geometry2D**
:ref:\`🔗\<class_@GlobalScope_property_Geometry2D\>\`

The :ref:\`Geometry2D\<class_Geometry2D\>\` singleton.

------------------------------------------------------------------------

:ref:\`Geometry3D\<class_Geometry3D\>\` **Geometry3D**
:ref:\`🔗\<class_@GlobalScope_property_Geometry3D\>\`

The :ref:\`Geometry3D\<class_Geometry3D\>\` singleton.

------------------------------------------------------------------------

:ref:\`IP\<class_IP\>\` **IP**
:ref:\`🔗\<class_@GlobalScope_property_IP\>\`

The :ref:\`IP\<class_IP\>\` singleton.

------------------------------------------------------------------------

:ref:\`Input\<class_Input\>\` **Input**
:ref:\`🔗\<class_@GlobalScope_property_Input\>\`

The :ref:\`Input\<class_Input\>\` singleton.

------------------------------------------------------------------------

:ref:\`InputMap\<class_InputMap\>\` **InputMap**
:ref:\`🔗\<class_@GlobalScope_property_InputMap\>\`

The :ref:\`InputMap\<class_InputMap\>\` singleton.

------------------------------------------------------------------------

:ref:\`JavaClassWrapper\<class_JavaClassWrapper\>\` **JavaClassWrapper**
:ref:\`🔗\<class_@GlobalScope_property_JavaClassWrapper\>\`

The :ref:\`JavaClassWrapper\<class_JavaClassWrapper\>\` singleton.

**Note:** Only implemented on Android.

------------------------------------------------------------------------

:ref:\`JavaScriptBridge\<class_JavaScriptBridge\>\` **JavaScriptBridge**
:ref:\`🔗\<class_@GlobalScope_property_JavaScriptBridge\>\`

The :ref:\`JavaScriptBridge\<class_JavaScriptBridge\>\` singleton.

**Note:** Only implemented on the Web platform.

------------------------------------------------------------------------

:ref:\`Marshalls\<class_Marshalls\>\` **Marshalls**
:ref:\`🔗\<class_@GlobalScope_property_Marshalls\>\`

The :ref:\`Marshalls\<class_Marshalls\>\` singleton.

------------------------------------------------------------------------

:ref:\`NativeMenu\<class_NativeMenu\>\` **NativeMenu**
:ref:\`🔗\<class_@GlobalScope_property_NativeMenu\>\`

The :ref:\`NativeMenu\<class_NativeMenu\>\` singleton.

**Note:** Only implemented on macOS.

------------------------------------------------------------------------

:ref:\`NavigationMeshGenerator\<class_NavigationMeshGenerator\>\`
**NavigationMeshGenerator**
:ref:\`🔗\<class_@GlobalScope_property_NavigationMeshGenerator\>\`

The :ref:\`NavigationMeshGenerator\<class_NavigationMeshGenerator\>\`
singleton.

------------------------------------------------------------------------

:ref:\`NavigationServer2D\<class_NavigationServer2D\>\`
**NavigationServer2D**
:ref:\`🔗\<class_@GlobalScope_property_NavigationServer2D\>\`

The :ref:\`NavigationServer2D\<class_NavigationServer2D\>\` singleton.

------------------------------------------------------------------------

:ref:\`NavigationServer2DManager\<class_NavigationServer2DManager\>\`
**NavigationServer2DManager**
:ref:\`🔗\<class_@GlobalScope_property_NavigationServer2DManager\>\`

The
:ref:\`NavigationServer2DManager\<class_NavigationServer2DManager\>\`
singleton.

------------------------------------------------------------------------

:ref:\`NavigationServer3D\<class_NavigationServer3D\>\`
**NavigationServer3D**
:ref:\`🔗\<class_@GlobalScope_property_NavigationServer3D\>\`

The :ref:\`NavigationServer3D\<class_NavigationServer3D\>\` singleton.

------------------------------------------------------------------------

:ref:\`NavigationServer3DManager\<class_NavigationServer3DManager\>\`
**NavigationServer3DManager**
:ref:\`🔗\<class_@GlobalScope_property_NavigationServer3DManager\>\`

The
:ref:\`NavigationServer3DManager\<class_NavigationServer3DManager\>\`
singleton.

------------------------------------------------------------------------

:ref:\`OS\<class_OS\>\` **OS**
:ref:\`🔗\<class_@GlobalScope_property_OS\>\`

The :ref:\`OS\<class_OS\>\` singleton.

------------------------------------------------------------------------

:ref:\`Performance\<class_Performance\>\` **Performance**
:ref:\`🔗\<class_@GlobalScope_property_Performance\>\`

The :ref:\`Performance\<class_Performance\>\` singleton.

------------------------------------------------------------------------

:ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\` **PhysicsServer2D**
:ref:\`🔗\<class_@GlobalScope_property_PhysicsServer2D\>\`

The :ref:\`PhysicsServer2D\<class_PhysicsServer2D\>\` singleton.

------------------------------------------------------------------------

:ref:\`PhysicsServer2DManager\<class_PhysicsServer2DManager\>\`
**PhysicsServer2DManager**
:ref:\`🔗\<class_@GlobalScope_property_PhysicsServer2DManager\>\`

The :ref:\`PhysicsServer2DManager\<class_PhysicsServer2DManager\>\`
singleton.

------------------------------------------------------------------------

:ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\` **PhysicsServer3D**
:ref:\`🔗\<class_@GlobalScope_property_PhysicsServer3D\>\`

The :ref:\`PhysicsServer3D\<class_PhysicsServer3D\>\` singleton.

------------------------------------------------------------------------

:ref:\`PhysicsServer3DManager\<class_PhysicsServer3DManager\>\`
**PhysicsServer3DManager**
:ref:\`🔗\<class_@GlobalScope_property_PhysicsServer3DManager\>\`

The :ref:\`PhysicsServer3DManager\<class_PhysicsServer3DManager\>\`
singleton.

------------------------------------------------------------------------

:ref:\`ProjectSettings\<class_ProjectSettings\>\` **ProjectSettings**
:ref:\`🔗\<class_@GlobalScope_property_ProjectSettings\>\`

The :ref:\`ProjectSettings\<class_ProjectSettings\>\` singleton.

------------------------------------------------------------------------

:ref:\`RenderingServer\<class_RenderingServer\>\` **RenderingServer**
:ref:\`🔗\<class_@GlobalScope_property_RenderingServer\>\`

The :ref:\`RenderingServer\<class_RenderingServer\>\` singleton.

------------------------------------------------------------------------

:ref:\`ResourceLoader\<class_ResourceLoader\>\` **ResourceLoader**
:ref:\`🔗\<class_@GlobalScope_property_ResourceLoader\>\`

The :ref:\`ResourceLoader\<class_ResourceLoader\>\` singleton.

------------------------------------------------------------------------

:ref:\`ResourceSaver\<class_ResourceSaver\>\` **ResourceSaver**
:ref:\`🔗\<class_@GlobalScope_property_ResourceSaver\>\`

The :ref:\`ResourceSaver\<class_ResourceSaver\>\` singleton.

------------------------------------------------------------------------

:ref:\`ResourceUID\<class_ResourceUID\>\` **ResourceUID**
:ref:\`🔗\<class_@GlobalScope_property_ResourceUID\>\`

The :ref:\`ResourceUID\<class_ResourceUID\>\` singleton.

------------------------------------------------------------------------

:ref:\`TextServerManager\<class_TextServerManager\>\`
**TextServerManager**
:ref:\`🔗\<class_@GlobalScope_property_TextServerManager\>\`

The :ref:\`TextServerManager\<class_TextServerManager\>\` singleton.

------------------------------------------------------------------------

:ref:\`ThemeDB\<class_ThemeDB\>\` **ThemeDB**
:ref:\`🔗\<class_@GlobalScope_property_ThemeDB\>\`

The :ref:\`ThemeDB\<class_ThemeDB\>\` singleton.

------------------------------------------------------------------------

:ref:\`Time\<class_Time\>\` **Time**
:ref:\`🔗\<class_@GlobalScope_property_Time\>\`

The :ref:\`Time\<class_Time\>\` singleton.

------------------------------------------------------------------------

:ref:\`TranslationServer\<class_TranslationServer\>\`
**TranslationServer**
:ref:\`🔗\<class_@GlobalScope_property_TranslationServer\>\`

The :ref:\`TranslationServer\<class_TranslationServer\>\` singleton.

------------------------------------------------------------------------

:ref:\`WorkerThreadPool\<class_WorkerThreadPool\>\` **WorkerThreadPool**
:ref:\`🔗\<class_@GlobalScope_property_WorkerThreadPool\>\`

The :ref:\`WorkerThreadPool\<class_WorkerThreadPool\>\` singleton.

------------------------------------------------------------------------

:ref:\`XRServer\<class_XRServer\>\` **XRServer**
:ref:\`🔗\<class_@GlobalScope_property_XRServer\>\`

The :ref:\`XRServer\<class_XRServer\>\` singleton.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Variant\<class_Variant\>\` **abs**(x:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_@GlobalScope_method_abs\>\`

Returns the absolute value of a :ref:\`Variant\<class_Variant\>\`
parameter `x`{.docutils .literal} (i.e. non-negative value). Supported
types: :ref:\`int\<class_int\>\`, :ref:\`float\<class_float\>\`,
:ref:\`Vector2\<class_Vector2\>\`, :ref:\`Vector2i\<class_Vector2i\>\`,
:ref:\`Vector3\<class_Vector3\>\`, :ref:\`Vector3i\<class_Vector3i\>\`,
:ref:\`Vector4\<class_Vector4\>\`, :ref:\`Vector4i\<class_Vector4i\>\`.

``` literal-block

var a = abs(-1)
# a is 1

var b = abs(-1.2)
# b is 1.2

var c = abs(Vector2(-3.5, -4))
# c is (3.5, 4)

var d = abs(Vector2i(-5, -6))
# d is (5, 6)

var e = abs(Vector3(-7, 8.5, -3.8))
# e is (7, 8.5, 3.8)

var f = abs(Vector3i(-7, -8, -9))
# f is (7, 8, 9)
```

**Note:** For better type safety, use
:ref:\`absf()\<class_@GlobalScope_method_absf\>\`,
:ref:\`absi()\<class_@GlobalScope_method_absi\>\`,
:ref:\`Vector2.abs()\<class_Vector2_method_abs\>\`,
:ref:\`Vector2i.abs()\<class_Vector2i_method_abs\>\`,
:ref:\`Vector3.abs()\<class_Vector3_method_abs\>\`,
:ref:\`Vector3i.abs()\<class_Vector3i_method_abs\>\`,
:ref:\`Vector4.abs()\<class_Vector4_method_abs\>\`, or
:ref:\`Vector4i.abs()\<class_Vector4i_method_abs\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **absf**(x: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_absf\>\`

Returns the absolute value of float parameter `x`{.docutils .literal}
(i.e. positive value).

``` literal-block

# a is 1.2
var a = absf(-1.2)
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **absi**(x: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_absi\>\`

Returns the absolute value of int parameter `x`{.docutils .literal}
(i.e. positive value).

``` literal-block

# a is 1
var a = absi(-1)
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **acos**(x: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_acos\>\`

Returns the arc cosine of `x`{.docutils .literal} in radians. Use to get
the angle of cosine `x`{.docutils .literal}. `x`{.docutils .literal}
will be clamped between [`-1.0`{.docutils .literal}](.pre) and
`1.0`{.docutils .literal} (inclusive), in order to prevent
:ref:\`acos()\<class_@GlobalScope_method_acos\>\` from returning
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\`.

``` literal-block

# c is 0.523599 or 30 degrees if converted with rad_to_deg(c)
var c = acos(0.866025)
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **acosh**(x:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_acosh\>\`

Returns the hyperbolic arc (also called inverse) cosine of `x`{.docutils
.literal}, returning a value in radians. Use it to get the angle from an
angle\'s cosine in hyperbolic space if `x`{.docutils .literal} is larger
or equal to 1. For values of `x`{.docutils .literal} lower than 1, it
will return 0, in order to prevent
:ref:\`acosh()\<class_@GlobalScope_method_acosh\>\` from returning
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\`.

``` literal-block

var a = acosh(2) # Returns 1.31695789692482
cosh(a) # Returns 2

var b = acosh(-1) # Returns 0
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **angle_difference**(from:
:ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_angle_difference\>\`

Returns the difference between the two angles (in radians), in the range
of [`[-PI,`{.docutils .literal}](.pre)` +PI]`{.docutils .literal}. When
`from`{.docutils .literal} and `to`{.docutils .literal} are opposite,
returns [`-PI`{.docutils .literal}](.pre) if `from`{.docutils .literal}
is smaller than `to`{.docutils .literal}, or `PI`{.docutils .literal}
otherwise.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **asin**(x: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_asin\>\`

Returns the arc sine of `x`{.docutils .literal} in radians. Use to get
the angle of sine `x`{.docutils .literal}. `x`{.docutils .literal} will
be clamped between [`-1.0`{.docutils .literal}](.pre) and
`1.0`{.docutils .literal} (inclusive), in order to prevent
:ref:\`asin()\<class_@GlobalScope_method_asin\>\` from returning
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\`.

``` literal-block

# s is 0.523599 or 30 degrees if converted with rad_to_deg(s)
var s = asin(0.5)
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **asinh**(x:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_asinh\>\`

Returns the hyperbolic arc (also called inverse) sine of `x`{.docutils
.literal}, returning a value in radians. Use it to get the angle from an
angle\'s sine in hyperbolic space.

``` literal-block

var a = asinh(0.9) # Returns 0.8088669356527824
sinh(a) # Returns 0.9
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **atan**(x: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_atan\>\`

Returns the arc tangent of `x`{.docutils .literal} in radians. Use it to
get the angle from an angle\'s tangent in trigonometry.

The method cannot know in which quadrant the angle should fall. See
:ref:\`atan2()\<class_@GlobalScope_method_atan2\>\` if you have both
`y`{.docutils .literal} and `x`{.docutils .literal}.

``` literal-block

var a = atan(0.5) # a is 0.463648
```

If `x`{.docutils .literal} is between [`-PI`{.docutils
.literal}](.pre)` / 2`{.docutils .literal} and `PI / 2`{.docutils
.literal} (inclusive), `atan(tan(x))`{.docutils .literal} is equal to
`x`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **atan2**(y:
:ref:\`float\<class_float\>\`, x: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_atan2\>\`

Returns the arc tangent of `y/x`{.docutils .literal} in radians. Use to
get the angle of tangent `y/x`{.docutils .literal}. To compute the
value, the method takes into account the sign of both arguments in order
to determine the quadrant.

Important note: The Y coordinate comes first, by convention.

``` literal-block

var a = atan2(0, -1) # a is 3.141593
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **atanh**(x:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_atanh\>\`

Returns the hyperbolic arc (also called inverse) tangent of
`x`{.docutils .literal}, returning a value in radians. Use it to get the
angle from an angle\'s tangent in hyperbolic space if `x`{.docutils
.literal} is between -1 and 1 (non-inclusive).

In mathematics, the inverse hyperbolic tangent is only defined for -1 \<
`x`{.docutils .literal} \< 1 in the real set, so values equal or lower
to -1 for `x`{.docutils .literal} return negative
:ref:\`@GDScript.INF\<class_@GDScript_constant_INF\>\` and values equal
or higher than 1 return positive
:ref:\`@GDScript.INF\<class_@GDScript_constant_INF\>\` in order to
prevent :ref:\`atanh()\<class_@GlobalScope_method_atanh\>\` from
returning :ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\`.

``` literal-block

var a = atanh(0.9) # Returns 1.47221948958322
tanh(a) # Returns 0.9

var b = atanh(-2) # Returns -inf
tanh(b) # Returns -1
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **bezier_derivative**(start:
:ref:\`float\<class_float\>\`, control_1: :ref:\`float\<class_float\>\`,
control_2: :ref:\`float\<class_float\>\`, end:
:ref:\`float\<class_float\>\`, t: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_bezier_derivative\>\`

Returns the derivative at the given `t`{.docutils .literal} on a
one-dimensional [Bézier
curve](https://en.wikipedia.org/wiki/B%C3%A9zier_curve){.reference
.external} defined by the given `control_1`{.docutils .literal},
`control_2`{.docutils .literal}, and `end`{.docutils .literal} points.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **bezier_interpolate**(start:
:ref:\`float\<class_float\>\`, control_1: :ref:\`float\<class_float\>\`,
control_2: :ref:\`float\<class_float\>\`, end:
:ref:\`float\<class_float\>\`, t: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_bezier_interpolate\>\`

Returns the point at the given `t`{.docutils .literal} on a
one-dimensional [Bézier
curve](https://en.wikipedia.org/wiki/B%C3%A9zier_curve){.reference
.external} defined by the given `control_1`{.docutils .literal},
`control_2`{.docutils .literal}, and `end`{.docutils .literal} points.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **bytes_to_var**(bytes:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_@GlobalScope_method_bytes_to_var\>\`

Decodes a byte array back to a :ref:\`Variant\<class_Variant\>\` value,
without decoding objects.

**Note:** If you need object deserialization, see
:ref:\`bytes_to_var_with_objects()\<class_@GlobalScope_method_bytes_to_var_with_objects\>\`.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **bytes_to_var_with_objects**(bytes:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`)
:ref:\`🔗\<class_@GlobalScope_method_bytes_to_var_with_objects\>\`

Decodes a byte array back to a :ref:\`Variant\<class_Variant\>\` value.
Decoding objects is allowed.

**Warning:** Deserialized object can contain code which gets executed.
Do not use this option if the serialized object comes from untrusted
sources to avoid potential security threats (remote code execution).

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **ceil**(x:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_@GlobalScope_method_ceil\>\`

Rounds `x`{.docutils .literal} upward (towards positive infinity),
returning the smallest whole number that is not less than `x`{.docutils
.literal}. Supported types: :ref:\`int\<class_int\>\`,
:ref:\`float\<class_float\>\`, :ref:\`Vector2\<class_Vector2\>\`,
:ref:\`Vector2i\<class_Vector2i\>\`, :ref:\`Vector3\<class_Vector3\>\`,
:ref:\`Vector3i\<class_Vector3i\>\`, :ref:\`Vector4\<class_Vector4\>\`,
:ref:\`Vector4i\<class_Vector4i\>\`.

``` literal-block

var i = ceil(1.45) # i is 2.0
i = ceil(1.001)    # i is 2.0
```

See also :ref:\`floor()\<class_@GlobalScope_method_floor\>\`,
:ref:\`round()\<class_@GlobalScope_method_round\>\`, and
:ref:\`snapped()\<class_@GlobalScope_method_snapped\>\`.

**Note:** For better type safety, use
:ref:\`ceilf()\<class_@GlobalScope_method_ceilf\>\`,
:ref:\`ceili()\<class_@GlobalScope_method_ceili\>\`,
:ref:\`Vector2.ceil()\<class_Vector2_method_ceil\>\`,
:ref:\`Vector3.ceil()\<class_Vector3_method_ceil\>\`, or
:ref:\`Vector4.ceil()\<class_Vector4_method_ceil\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **ceilf**(x:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_ceilf\>\`

Rounds `x`{.docutils .literal} upward (towards positive infinity),
returning the smallest whole number that is not less than `x`{.docutils
.literal}.

A type-safe version of
:ref:\`ceil()\<class_@GlobalScope_method_ceil\>\`, returning a
:ref:\`float\<class_float\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **ceili**(x: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_ceili\>\`

Rounds `x`{.docutils .literal} upward (towards positive infinity),
returning the smallest whole number that is not less than `x`{.docutils
.literal}.

A type-safe version of
:ref:\`ceil()\<class_@GlobalScope_method_ceil\>\`, returning an
:ref:\`int\<class_int\>\`.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **clamp**(value:
:ref:\`Variant\<class_Variant\>\`, min:
:ref:\`Variant\<class_Variant\>\`, max:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_@GlobalScope_method_clamp\>\`

Clamps the `value`{.docutils .literal}, returning a
:ref:\`Variant\<class_Variant\>\` not less than `min`{.docutils
.literal} and not more than `max`{.docutils .literal}. Any values that
can be compared with the less than and greater than operators will work.

``` literal-block

var a = clamp(-10, -1, 5)
# a is -1

var b = clamp(8.1, 0.9, 5.5)
# b is 5.5
```

**Note:** For better type safety, use
:ref:\`clampf()\<class_@GlobalScope_method_clampf\>\`,
:ref:\`clampi()\<class_@GlobalScope_method_clampi\>\`,
:ref:\`Vector2.clamp()\<class_Vector2_method_clamp\>\`,
:ref:\`Vector2i.clamp()\<class_Vector2i_method_clamp\>\`,
:ref:\`Vector3.clamp()\<class_Vector3_method_clamp\>\`,
:ref:\`Vector3i.clamp()\<class_Vector3i_method_clamp\>\`,
:ref:\`Vector4.clamp()\<class_Vector4_method_clamp\>\`,
:ref:\`Vector4i.clamp()\<class_Vector4i_method_clamp\>\`, or
:ref:\`Color.clamp()\<class_Color_method_clamp\>\` (not currently
supported by this method).

**Note:** When using this on vectors it will *not* perform
component-wise clamping, and will pick `min`{.docutils .literal} if
`value < min`{.docutils .literal} or `max`{.docutils .literal} if
`value > max`{.docutils .literal}. To perform component-wise clamping
use the methods listed above.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **clampf**(value:
:ref:\`float\<class_float\>\`, min: :ref:\`float\<class_float\>\`, max:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_clampf\>\`

Clamps the `value`{.docutils .literal}, returning a
:ref:\`float\<class_float\>\` not less than `min`{.docutils .literal}
and not more than `max`{.docutils .literal}.

``` literal-block

var speed = 42.1
var a = clampf(speed, 1.0, 20.5) # a is 20.5

speed = -10.0
var b = clampf(speed, -1.0, 1.0) # b is -1.0
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **clampi**(value: :ref:\`int\<class_int\>\`,
min: :ref:\`int\<class_int\>\`, max: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_clampi\>\`

Clamps the `value`{.docutils .literal}, returning an
:ref:\`int\<class_int\>\` not less than `min`{.docutils .literal} and
not more than `max`{.docutils .literal}.

``` literal-block

var speed = 42
var a = clampi(speed, 1, 20) # a is 20

speed = -10
var b = clampi(speed, -1, 1) # b is -1
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **cos**(angle_rad:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_cos\>\`

Returns the cosine of angle `angle_rad`{.docutils .literal} in radians.

``` literal-block

cos(PI * 2)         # Returns 1.0
cos(PI)             # Returns -1.0
cos(deg_to_rad(90)) # Returns 0.0
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **cosh**(x: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_cosh\>\`

Returns the hyperbolic cosine of `x`{.docutils .literal} in radians.

``` literal-block

print(cosh(1)) # Prints 1.543081
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **cubic_interpolate**(from:
:ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`, pre:
:ref:\`float\<class_float\>\`, post: :ref:\`float\<class_float\>\`,
weight: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_cubic_interpolate\>\`

Cubic interpolates between two values by the factor defined in
`weight`{.docutils .literal} with `pre`{.docutils .literal} and
`post`{.docutils .literal} values.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **cubic_interpolate_angle**(from:
:ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`, pre:
:ref:\`float\<class_float\>\`, post: :ref:\`float\<class_float\>\`,
weight: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_cubic_interpolate_angle\>\`

Cubic interpolates between two rotation values with shortest path by the
factor defined in `weight`{.docutils .literal} with `pre`{.docutils
.literal} and `post`{.docutils .literal} values. See also
:ref:\`lerp_angle()\<class_@GlobalScope_method_lerp_angle\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **cubic_interpolate_angle_in_time**(from:
:ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`, pre:
:ref:\`float\<class_float\>\`, post: :ref:\`float\<class_float\>\`,
weight: :ref:\`float\<class_float\>\`, to_t:
:ref:\`float\<class_float\>\`, pre_t: :ref:\`float\<class_float\>\`,
post_t: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_cubic_interpolate_angle_in_time\>\`

Cubic interpolates between two rotation values with shortest path by the
factor defined in `weight`{.docutils .literal} with `pre`{.docutils
.literal} and `post`{.docutils .literal} values. See also
:ref:\`lerp_angle()\<class_@GlobalScope_method_lerp_angle\>\`.

It can perform smoother interpolation than
:ref:\`cubic_interpolate()\<class_@GlobalScope_method_cubic_interpolate\>\`
by the time values.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **cubic_interpolate_in_time**(from:
:ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`, pre:
:ref:\`float\<class_float\>\`, post: :ref:\`float\<class_float\>\`,
weight: :ref:\`float\<class_float\>\`, to_t:
:ref:\`float\<class_float\>\`, pre_t: :ref:\`float\<class_float\>\`,
post_t: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_cubic_interpolate_in_time\>\`

Cubic interpolates between two values by the factor defined in
`weight`{.docutils .literal} with `pre`{.docutils .literal} and
`post`{.docutils .literal} values.

It can perform smoother interpolation than
:ref:\`cubic_interpolate()\<class_@GlobalScope_method_cubic_interpolate\>\`
by the time values.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **db_to_linear**(db:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_db_to_linear\>\`

Converts from decibels to linear energy (audio).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **deg_to_rad**(deg:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_deg_to_rad\>\`

Converts an angle expressed in degrees to radians.

``` literal-block

var r = deg_to_rad(180) # r is 3.141593
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **ease**(x: :ref:\`float\<class_float\>\`,
curve: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_ease\>\`

Returns an \"eased\" value of `x`{.docutils .literal} based on an easing
function defined with `curve`{.docutils .literal}. This easing function
is based on an exponent. The `curve`{.docutils .literal} can be any
floating-point number, with specific values leading to the following
behaviors:

``` {.code .text .literal-block}

- Lower than -1.0 (exclusive): Ease in-out
- -1.0: Linear
- Between -1.0 and 0.0 (exclusive): Ease out-in
- 0.0: Constant
- Between 0.0 to 1.0 (exclusive): Ease out
- 1.0: Linear
- Greater than 1.0 (exclusive): Ease in
```

[ease() curve values
cheatsheet](https://raw.githubusercontent.com/godotengine/godot-docs/master/img/ease_cheatsheet.png){.reference
.external}

See also :ref:\`smoothstep()\<class_@GlobalScope_method_smoothstep\>\`.
If you need to perform more advanced transitions, use
:ref:\`Tween.interpolate_value()\<class_Tween_method_interpolate_value\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **error_string**(error:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_error_string\>\`

Returns a human-readable name for the given
:ref:\`Error\<enum_@GlobalScope_Error\>\` code.

``` literal-block

print(OK)                              # Prints 0
print(error_string(OK))                # Prints "OK"
print(error_string(ERR_BUSY))          # Prints "Busy"
print(error_string(ERR_OUT_OF_MEMORY)) # Prints "Out of memory"
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **exp**(x: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_exp\>\`

The natural exponential function. It raises the mathematical constant
*e* to the power of `x`{.docutils .literal} and returns it.

*e* has an approximate value of 2.71828, and can be obtained with
`exp(1)`{.docutils .literal}.

For exponents to other bases use the method
:ref:\`pow()\<class_@GlobalScope_method_pow\>\`.

``` literal-block

var a = exp(2) # Approximately 7.39
```

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **floor**(x:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_@GlobalScope_method_floor\>\`

Rounds `x`{.docutils .literal} downward (towards negative infinity),
returning the largest whole number that is not more than `x`{.docutils
.literal}. Supported types: :ref:\`int\<class_int\>\`,
:ref:\`float\<class_float\>\`, :ref:\`Vector2\<class_Vector2\>\`,
:ref:\`Vector2i\<class_Vector2i\>\`, :ref:\`Vector3\<class_Vector3\>\`,
:ref:\`Vector3i\<class_Vector3i\>\`, :ref:\`Vector4\<class_Vector4\>\`,
:ref:\`Vector4i\<class_Vector4i\>\`.

``` literal-block

var a = floor(2.99) # a is 2.0
a = floor(-2.99)    # a is -3.0
```

See also :ref:\`ceil()\<class_@GlobalScope_method_ceil\>\`,
:ref:\`round()\<class_@GlobalScope_method_round\>\`, and
:ref:\`snapped()\<class_@GlobalScope_method_snapped\>\`.

**Note:** For better type safety, use
:ref:\`floorf()\<class_@GlobalScope_method_floorf\>\`,
:ref:\`floori()\<class_@GlobalScope_method_floori\>\`,
:ref:\`Vector2.floor()\<class_Vector2_method_floor\>\`,
:ref:\`Vector3.floor()\<class_Vector3_method_floor\>\`, or
:ref:\`Vector4.floor()\<class_Vector4_method_floor\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **floorf**(x:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_floorf\>\`

Rounds `x`{.docutils .literal} downward (towards negative infinity),
returning the largest whole number that is not more than `x`{.docutils
.literal}.

A type-safe version of
:ref:\`floor()\<class_@GlobalScope_method_floor\>\`, returning a
:ref:\`float\<class_float\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **floori**(x: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_floori\>\`

Rounds `x`{.docutils .literal} downward (towards negative infinity),
returning the largest whole number that is not more than `x`{.docutils
.literal}.

A type-safe version of
:ref:\`floor()\<class_@GlobalScope_method_floor\>\`, returning an
:ref:\`int\<class_int\>\`.

**Note:** This function is *not* the same as `int(x)`{.docutils
.literal}, which rounds towards 0.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **fmod**(x: :ref:\`float\<class_float\>\`,
y: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_fmod\>\`

Returns the floating-point remainder of `x`{.docutils .literal} divided
by `y`{.docutils .literal}, keeping the sign of `x`{.docutils .literal}.

``` literal-block

var remainder = fmod(7, 5.5) # remainder is 1.5
```

For the integer remainder operation, use the `%`{.docutils .literal}
operator.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **fposmod**(x:
:ref:\`float\<class_float\>\`, y: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_fposmod\>\`

Returns the floating-point modulus of `x`{.docutils .literal} divided by
`y`{.docutils .literal}, wrapping equally in positive and negative.

``` literal-block

print(" (x)  (fmod(x, 1.5))   (fposmod(x, 1.5))")
for i in 7:
    var x = i * 0.5 - 1.5
    print("%4.1f           %4.1f  | %4.1f" % [x, fmod(x, 1.5), fposmod(x, 1.5)])
```

Prints:

``` {.code .text .literal-block}

 (x)  (fmod(x, 1.5))   (fposmod(x, 1.5))
-1.5           -0.0  |  0.0
-1.0           -1.0  |  0.5
-0.5           -0.5  |  1.0
 0.0            0.0  |  0.0
 0.5            0.5  |  0.5
 1.0            1.0  |  1.0
 1.5            0.0  |  0.0
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **hash**(variable:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_@GlobalScope_method_hash\>\`

Returns the integer hash of the passed `variable`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Object\<class_Object\>\` **instance_from_id**(instance_id:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_instance_from_id\>\`

Returns the :ref:\`Object\<class_Object\>\` that corresponds to
`instance_id`{.docutils .literal}. All Objects have a unique instance
ID. See also
:ref:\`Object.get_instance_id()\<class_Object_method_get_instance_id\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **inverse_lerp**(from:
:ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`,
weight: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_inverse_lerp\>\`

Returns an interpolation or extrapolation factor considering the range
specified in `from`{.docutils .literal} and `to`{.docutils .literal},
and the interpolated value specified in `weight`{.docutils .literal}.
The returned value will be between `0.0`{.docutils .literal} and
`1.0`{.docutils .literal} if `weight`{.docutils .literal} is between
`from`{.docutils .literal} and `to`{.docutils .literal} (inclusive). If
`weight`{.docutils .literal} is located outside this range, then an
extrapolation factor will be returned (return value lower than
`0.0`{.docutils .literal} or greater than `1.0`{.docutils .literal}).
Use :ref:\`clamp()\<class_@GlobalScope_method_clamp\>\` on the result
of :ref:\`inverse_lerp()\<class_@GlobalScope_method_inverse_lerp\>\` if
this is not desired.

``` literal-block

# The interpolation ratio in the `lerp()` call below is 0.75.
var middle = lerp(20, 30, 0.75)
# middle is now 27.5.

# Now, we pretend to have forgotten the original ratio and want to get it back.
var ratio = inverse_lerp(20, 30, 27.5)
# ratio is now 0.75.
```

See also :ref:\`lerp()\<class_@GlobalScope_method_lerp\>\`, which
performs the reverse of this operation, and
:ref:\`remap()\<class_@GlobalScope_method_remap\>\` to map a continuous
series of values to another.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_equal_approx**(a:
:ref:\`float\<class_float\>\`, b: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_is_equal_approx\>\`

Returns `true`{.docutils .literal} if `a`{.docutils .literal} and
`b`{.docutils .literal} are approximately equal to each other.

Here, \"approximately equal\" means that `a`{.docutils .literal} and
`b`{.docutils .literal} are within a small internal epsilon of each
other, which scales with the magnitude of the numbers.

Infinity values of the same sign are considered equal.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_finite**(x:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_is_finite\>\`

Returns whether `x`{.docutils .literal} is a finite value, i.e. it is
not :ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\`, positive
infinity, or negative infinity. See also
:ref:\`is_inf()\<class_@GlobalScope_method_is_inf\>\` and
:ref:\`is_nan()\<class_@GlobalScope_method_is_nan\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_inf**(x: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_is_inf\>\`

Returns `true`{.docutils .literal} if `x`{.docutils .literal} is either
positive infinity or negative infinity. See also
:ref:\`is_finite()\<class_@GlobalScope_method_is_finite\>\` and
:ref:\`is_nan()\<class_@GlobalScope_method_is_nan\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_instance_id_valid**(id:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_is_instance_id_valid\>\`

Returns `true`{.docutils .literal} if the Object that corresponds to
`id`{.docutils .literal} is a valid object (e.g. has not been deleted
from memory). All Objects have a unique instance ID.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_instance_valid**(instance:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_@GlobalScope_method_is_instance_valid\>\`

Returns `true`{.docutils .literal} if `instance`{.docutils .literal} is
a valid Object (e.g. has not been deleted from memory).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_nan**(x: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_is_nan\>\`

Returns `true`{.docutils .literal} if `x`{.docutils .literal} is a NaN
(\"Not a Number\" or invalid) value. This method is needed as
:ref:\`@GDScript.NAN\<class_@GDScript_constant_NAN\>\` is not equal to
itself, which means `x == NAN`{.docutils .literal} can\'t be used to
check whether a value is a NaN.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_same**(a:
:ref:\`Variant\<class_Variant\>\`, b: :ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_@GlobalScope_method_is_same\>\`

Returns `true`{.docutils .literal}, for value types, if `a`{.docutils
.literal} and `b`{.docutils .literal} share the same value. Returns
`true`{.docutils .literal}, for reference types, if the references of
`a`{.docutils .literal} and `b`{.docutils .literal} are the same.

``` literal-block

# Vector2 is a value type
var vec2_a = Vector2(0, 0)
var vec2_b = Vector2(0, 0)
var vec2_c = Vector2(1, 1)
is_same(vec2_a, vec2_a)  # true
is_same(vec2_a, vec2_b)  # true
is_same(vec2_a, vec2_c)  # false

# Array is a reference type
var arr_a = []
var arr_b = []
is_same(arr_a, arr_a)  # true
is_same(arr_a, arr_b)  # false
```

These are :ref:\`Variant\<class_Variant\>\` value types:
`null`{.docutils .literal}, :ref:\`bool\<class_bool\>\`,
:ref:\`int\<class_int\>\`, :ref:\`float\<class_float\>\`,
:ref:\`String\<class_String\>\`,
:ref:\`StringName\<class_StringName\>\`,
:ref:\`Vector2\<class_Vector2\>\`, :ref:\`Vector2i\<class_Vector2i\>\`,
:ref:\`Vector3\<class_Vector3\>\`, :ref:\`Vector3i\<class_Vector3i\>\`,
:ref:\`Vector4\<class_Vector4\>\`, :ref:\`Vector4i\<class_Vector4i\>\`,
:ref:\`Rect2\<class_Rect2\>\`, :ref:\`Rect2i\<class_Rect2i\>\`,
:ref:\`Transform2D\<class_Transform2D\>\`,
:ref:\`Transform3D\<class_Transform3D\>\`,
:ref:\`Plane\<class_Plane\>\`, :ref:\`Quaternion\<class_Quaternion\>\`,
:ref:\`AABB\<class_AABB\>\`, :ref:\`Basis\<class_Basis\>\`,
:ref:\`Projection\<class_Projection\>\`, :ref:\`Color\<class_Color\>\`,
:ref:\`NodePath\<class_NodePath\>\`, :ref:\`RID\<class_RID\>\`,
:ref:\`Callable\<class_Callable\>\` and :ref:\`Signal\<class_Signal\>\`.

These are :ref:\`Variant\<class_Variant\>\` reference types:
:ref:\`Object\<class_Object\>\`,
:ref:\`Dictionary\<class_Dictionary\>\`, :ref:\`Array\<class_Array\>\`,
:ref:\`PackedByteArray\<class_PackedByteArray\>\`,
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`,
:ref:\`PackedInt64Array\<class_PackedInt64Array\>\`,
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\`,
:ref:\`PackedFloat64Array\<class_PackedFloat64Array\>\`,
:ref:\`PackedStringArray\<class_PackedStringArray\>\`,
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`,
:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`,
:ref:\`PackedVector4Array\<class_PackedVector4Array\>\`, and
:ref:\`PackedColorArray\<class_PackedColorArray\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_zero_approx**(x:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_is_zero_approx\>\`

Returns `true`{.docutils .literal} if `x`{.docutils .literal} is zero or
almost zero. The comparison is done using a tolerance calculation with a
small internal epsilon.

This function is faster than using
:ref:\`is_equal_approx()\<class_@GlobalScope_method_is_equal_approx\>\`
with one value as zero.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **lerp**(from:
:ref:\`Variant\<class_Variant\>\`, to:
:ref:\`Variant\<class_Variant\>\`, weight:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_@GlobalScope_method_lerp\>\`

Linearly interpolates between two values by the factor defined in
`weight`{.docutils .literal}. To perform interpolation,
`weight`{.docutils .literal} should be between `0.0`{.docutils .literal}
and `1.0`{.docutils .literal} (inclusive). However, values outside this
range are allowed and can be used to perform *extrapolation*. If this is
not desired, use :ref:\`clampf()\<class_@GlobalScope_method_clampf\>\`
to limit `weight`{.docutils .literal}.

Both `from`{.docutils .literal} and `to`{.docutils .literal} must be the
same type. Supported types: :ref:\`int\<class_int\>\`,
:ref:\`float\<class_float\>\`, :ref:\`Vector2\<class_Vector2\>\`,
:ref:\`Vector3\<class_Vector3\>\`, :ref:\`Vector4\<class_Vector4\>\`,
:ref:\`Color\<class_Color\>\`, :ref:\`Quaternion\<class_Quaternion\>\`,
:ref:\`Basis\<class_Basis\>\`,
:ref:\`Transform2D\<class_Transform2D\>\`,
:ref:\`Transform3D\<class_Transform3D\>\`.

``` literal-block

lerp(0, 4, 0.75) # Returns 3.0
```

See also
:ref:\`inverse_lerp()\<class_@GlobalScope_method_inverse_lerp\>\` which
performs the reverse of this operation. To perform eased interpolation
with :ref:\`lerp()\<class_@GlobalScope_method_lerp\>\`, combine it with
:ref:\`ease()\<class_@GlobalScope_method_ease\>\` or
:ref:\`smoothstep()\<class_@GlobalScope_method_smoothstep\>\`. See also
:ref:\`remap()\<class_@GlobalScope_method_remap\>\` to map a continuous
series of values to another.

**Note:** For better type safety, use
:ref:\`lerpf()\<class_@GlobalScope_method_lerpf\>\`,
:ref:\`Vector2.lerp()\<class_Vector2_method_lerp\>\`,
:ref:\`Vector3.lerp()\<class_Vector3_method_lerp\>\`,
:ref:\`Vector4.lerp()\<class_Vector4_method_lerp\>\`,
:ref:\`Color.lerp()\<class_Color_method_lerp\>\`,
:ref:\`Quaternion.slerp()\<class_Quaternion_method_slerp\>\`,
:ref:\`Basis.slerp()\<class_Basis_method_slerp\>\`,
:ref:\`Transform2D.interpolate_with()\<class_Transform2D_method_interpolate_with\>\`,
or
:ref:\`Transform3D.interpolate_with()\<class_Transform3D_method_interpolate_with\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **lerp_angle**(from:
:ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`,
weight: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_lerp_angle\>\`

Linearly interpolates between two angles (in radians) by a
`weight`{.docutils .literal} value between 0.0 and 1.0.

Similar to :ref:\`lerp()\<class_@GlobalScope_method_lerp\>\`, but
interpolates correctly when the angles wrap around
:ref:\`@GDScript.TAU\<class_@GDScript_constant_TAU\>\`. To perform
eased interpolation with
:ref:\`lerp_angle()\<class_@GlobalScope_method_lerp_angle\>\`, combine
it with :ref:\`ease()\<class_@GlobalScope_method_ease\>\` or
:ref:\`smoothstep()\<class_@GlobalScope_method_smoothstep\>\`.

``` literal-block

extends Sprite
var elapsed = 0.0
func _process(delta):
    var min_angle = deg_to_rad(0.0)
    var max_angle = deg_to_rad(90.0)
    rotation = lerp_angle(min_angle, max_angle, elapsed)
    elapsed += delta
```

**Note:** This function lerps through the shortest path between
`from`{.docutils .literal} and `to`{.docutils .literal}. However, when
these two angles are approximately `PI + k * TAU`{.docutils .literal}
apart for any integer `k`{.docutils .literal}, it\'s not obvious which
way they lerp due to floating-point precision errors. For example,
`lerp_angle(0, PI, weight)`{.docutils .literal} lerps counter-clockwise,
while `lerp_angle(0, PI + 5 * TAU, weight)`{.docutils .literal} lerps
clockwise.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **lerpf**(from:
:ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`,
weight: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_lerpf\>\`

Linearly interpolates between two values by the factor defined in
`weight`{.docutils .literal}. To perform interpolation,
`weight`{.docutils .literal} should be between `0.0`{.docutils .literal}
and `1.0`{.docutils .literal} (inclusive). However, values outside this
range are allowed and can be used to perform *extrapolation*. If this is
not desired, use :ref:\`clampf()\<class_@GlobalScope_method_clampf\>\`
on the result of this function.

``` literal-block

lerpf(0, 4, 0.75) # Returns 3.0
```

See also
:ref:\`inverse_lerp()\<class_@GlobalScope_method_inverse_lerp\>\` which
performs the reverse of this operation. To perform eased interpolation
with :ref:\`lerp()\<class_@GlobalScope_method_lerp\>\`, combine it with
:ref:\`ease()\<class_@GlobalScope_method_ease\>\` or
:ref:\`smoothstep()\<class_@GlobalScope_method_smoothstep\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **linear_to_db**(lin:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_linear_to_db\>\`

Converts from linear energy to decibels (audio). Since volume is not
normally linear, this can be used to implement volume sliders that
behave as expected.

**Example:** Change the Master bus\'s volume through a
:ref:\`Slider\<class_Slider\>\` node, which ranges from `0.0`{.docutils
.literal} to `1.0`{.docutils .literal}:

``` literal-block

AudioServer.set_bus_volume_db(AudioServer.get_bus_index("Master"), linear_to_db($Slider.value))
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **log**(x: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_log\>\`

Returns the [natural
logarithm](https://en.wikipedia.org/wiki/Natural_logarithm){.reference
.external} of `x`{.docutils .literal} (base
[\[i\]e\[/i\]](https://en.wikipedia.org/wiki/E_(mathematical_constant)){.reference
.external}, with *e* being approximately 2.71828). This is the amount of
time needed to reach a certain level of continuous growth.

**Note:** This is not the same as the \"log\" function on most
calculators, which uses a base 10 logarithm. To use base 10 logarithm,
use `log(x) / log(10)`{.docutils .literal}.

``` literal-block

log(10) # Returns 2.302585
```

**Note:** The logarithm of `0`{.docutils .literal} returns
[`-inf`{.docutils .literal}](.pre), while negative values return
[`-nan`{.docutils .literal}](.pre).

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **max**(\...) \|vararg\|
:ref:\`🔗\<class_@GlobalScope_method_max\>\`

Returns the maximum of the given numeric values. This function can take
any number of arguments.

``` literal-block

max(1, 7, 3, -6, 5) # Returns 7
```

**Note:** When using this on vectors it will *not* perform
component-wise maximum, and will pick the largest value when compared
using `x < y`{.docutils .literal}. To perform component-wise maximum,
use :ref:\`Vector2.max()\<class_Vector2_method_max\>\`,
:ref:\`Vector2i.max()\<class_Vector2i_method_max\>\`,
:ref:\`Vector3.max()\<class_Vector3_method_max\>\`,
:ref:\`Vector3i.max()\<class_Vector3i_method_max\>\`,
:ref:\`Vector4.max()\<class_Vector4_method_max\>\`, and
:ref:\`Vector4i.max()\<class_Vector4i_method_max\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **maxf**(a: :ref:\`float\<class_float\>\`,
b: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_maxf\>\`

Returns the maximum of two :ref:\`float\<class_float\>\` values.

``` literal-block

maxf(3.6, 24)   # Returns 24.0
maxf(-3.99, -4) # Returns -3.99
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **maxi**(a: :ref:\`int\<class_int\>\`, b:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_maxi\>\`

Returns the maximum of two :ref:\`int\<class_int\>\` values.

``` literal-block

maxi(1, 2)   # Returns 2
maxi(-3, -4) # Returns -3
```

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **min**(\...) \|vararg\|
:ref:\`🔗\<class_@GlobalScope_method_min\>\`

Returns the minimum of the given numeric values. This function can take
any number of arguments.

``` literal-block

min(1, 7, 3, -6, 5) # Returns -6
```

**Note:** When using this on vectors it will *not* perform
component-wise minimum, and will pick the smallest value when compared
using `x < y`{.docutils .literal}. To perform component-wise minimum,
use :ref:\`Vector2.min()\<class_Vector2_method_min\>\`,
:ref:\`Vector2i.min()\<class_Vector2i_method_min\>\`,
:ref:\`Vector3.min()\<class_Vector3_method_min\>\`,
:ref:\`Vector3i.min()\<class_Vector3i_method_min\>\`,
:ref:\`Vector4.min()\<class_Vector4_method_min\>\`, and
:ref:\`Vector4i.min()\<class_Vector4i_method_min\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **minf**(a: :ref:\`float\<class_float\>\`,
b: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_minf\>\`

Returns the minimum of two :ref:\`float\<class_float\>\` values.

``` literal-block

minf(3.6, 24)   # Returns 3.6
minf(-3.99, -4) # Returns -4.0
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **mini**(a: :ref:\`int\<class_int\>\`, b:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_mini\>\`

Returns the minimum of two :ref:\`int\<class_int\>\` values.

``` literal-block

mini(1, 2)   # Returns 1
mini(-3, -4) # Returns -4
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **move_toward**(from:
:ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`, delta:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_move_toward\>\`

Moves `from`{.docutils .literal} toward `to`{.docutils .literal} by the
`delta`{.docutils .literal} amount. Will not go past `to`{.docutils
.literal}.

Use a negative `delta`{.docutils .literal} value to move away.

``` literal-block

move_toward(5, 10, 4)    # Returns 9
move_toward(10, 5, 4)    # Returns 6
move_toward(5, 10, 9)    # Returns 10
move_toward(10, 5, -1.5) # Returns 11.5
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **nearest_po2**(value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_nearest_po2\>\`

Returns the smallest integer power of 2 that is greater than or equal to
`value`{.docutils .literal}.

``` literal-block

nearest_po2(3) # Returns 4
nearest_po2(4) # Returns 4
nearest_po2(5) # Returns 8

nearest_po2(0)  # Returns 0 (this may not be expected)
nearest_po2(-1) # Returns 0 (this may not be expected)
```

**Warning:** Due to its implementation, this method returns
`0`{.docutils .literal} rather than `1`{.docutils .literal} for values
less than or equal to `0`{.docutils .literal}, with an exception for
`value`{.docutils .literal} being the smallest negative 64-bit integer
([`-9223372036854775808`{.docutils .literal}](.pre)) in which case the
`value`{.docutils .literal} is returned unchanged.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **pingpong**(value:
:ref:\`float\<class_float\>\`, length: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_pingpong\>\`

Wraps `value`{.docutils .literal} between `0`{.docutils .literal} and
the `length`{.docutils .literal}. If the limit is reached, the next
value the function returns is decreased to the `0`{.docutils .literal}
side or increased to the `length`{.docutils .literal} side (like a
triangle wave). If `length`{.docutils .literal} is less than zero, it
becomes positive.

``` literal-block

pingpong(-3.0, 3.0) # Returns 3.0
pingpong(-2.0, 3.0) # Returns 2.0
pingpong(-1.0, 3.0) # Returns 1.0
pingpong(0.0, 3.0)  # Returns 0.0
pingpong(1.0, 3.0)  # Returns 1.0
pingpong(2.0, 3.0)  # Returns 2.0
pingpong(3.0, 3.0)  # Returns 3.0
pingpong(4.0, 3.0)  # Returns 2.0
pingpong(5.0, 3.0)  # Returns 1.0
pingpong(6.0, 3.0)  # Returns 0.0
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **posmod**(x: :ref:\`int\<class_int\>\`, y:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_posmod\>\`

Returns the integer modulus of `x`{.docutils .literal} divided by
`y`{.docutils .literal} that wraps equally in positive and negative.

``` literal-block

print("#(i)  (i % 3)   (posmod(i, 3))")
for i in range(-3, 4):
    print("%2d       %2d  | %2d" % [i, i % 3, posmod(i, 3)])
```

Prints:

``` {.code .text .literal-block}

(i)  (i % 3)   (posmod(i, 3))
-3        0  |  0
-2       -2  |  1
-1       -1  |  2
 0        0  |  0
 1        1  |  1
 2        2  |  2
 3        0  |  0
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **pow**(base:
:ref:\`float\<class_float\>\`, exp: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_pow\>\`

Returns the result of `base`{.docutils .literal} raised to the power of
`exp`{.docutils .literal}.

In GDScript, this is the equivalent of the `**`{.docutils .literal}
operator.

``` literal-block

pow(2, 5)   # Returns 32.0
pow(4, 1.5) # Returns 8.0
```

------------------------------------------------------------------------

\|void\| **print**(\...) \|vararg\|
:ref:\`🔗\<class_@GlobalScope_method_print\>\`

Converts one or more arguments of any type to string in the best way
possible and prints them to the console.

**Note:** Consider using
:ref:\`push_error()\<class_@GlobalScope_method_push_error\>\` and
:ref:\`push_warning()\<class_@GlobalScope_method_push_warning\>\` to
print error and warning messages instead of
:ref:\`print()\<class_@GlobalScope_method_print\>\` or
:ref:\`print_rich()\<class_@GlobalScope_method_print_rich\>\`. This
distinguishes them from print messages used for debugging purposes,
while also displaying a stack trace when an error or warning is printed.
See also
:ref:\`Engine.print_to_stdout\<class_Engine_property_print_to_stdout\>\`
and
:ref:\`ProjectSettings.application/run/disable_stdout\<class_ProjectSettings_property_application/run/disable_stdout\>\`.

------------------------------------------------------------------------

\|void\| **print_rich**(\...) \|vararg\|
:ref:\`🔗\<class_@GlobalScope_method_print_rich\>\`

Converts one or more arguments of any type to string in the best way
possible and prints them to the console.

The following BBCode tags are supported: `b`{.docutils .literal},
`i`{.docutils .literal}, `u`{.docutils .literal}, `s`{.docutils
.literal}, `indent`{.docutils .literal}, `code`{.docutils .literal},
`url`{.docutils .literal}, `center`{.docutils .literal},
`right`{.docutils .literal}, `color`{.docutils .literal},
`bgcolor`{.docutils .literal}, `fgcolor`{.docutils .literal}.

URL tags only support URLs wrapped by a URL tag, not URLs with a
different title.

When printing to standard output, the supported subset of BBCode is
converted to ANSI escape codes for the terminal emulator to display.
Support for ANSI escape codes varies across terminal emulators,
especially for italic and strikethrough. In standard output,
`code`{.docutils .literal} is represented with faint text but without
any font change. Unsupported tags are left as-is in standard output.

**Note:** Consider using
:ref:\`push_error()\<class_@GlobalScope_method_push_error\>\` and
:ref:\`push_warning()\<class_@GlobalScope_method_push_warning\>\` to
print error and warning messages instead of
:ref:\`print()\<class_@GlobalScope_method_print\>\` or
:ref:\`print_rich()\<class_@GlobalScope_method_print_rich\>\`. This
distinguishes them from print messages used for debugging purposes,
while also displaying a stack trace when an error or warning is printed.

**Note:** Output displayed in the editor supports clickable
[`[url=address]text[/url]`{.docutils .literal}]{.pre} tags. The
`[url]`{.docutils .literal} tag\'s `address`{.docutils .literal} value
is handled by :ref:\`OS.shell_open()\<class_OS_method_shell_open\>\`
when clicked.

------------------------------------------------------------------------

\|void\| **print_verbose**(\...) \|vararg\|
:ref:\`🔗\<class_@GlobalScope_method_print_verbose\>\`

If verbose mode is enabled
(:ref:\`OS.is_stdout_verbose()\<class_OS_method_is_stdout_verbose\>\`
returning `true`{.docutils .literal}), converts one or more arguments of
any type to string in the best way possible and prints them to the
console.

------------------------------------------------------------------------

\|void\| **printerr**(\...) \|vararg\|
:ref:\`🔗\<class_@GlobalScope_method_printerr\>\`

Prints one or more arguments to strings in the best way possible to
standard error line.

------------------------------------------------------------------------

\|void\| **printraw**(\...) \|vararg\|
:ref:\`🔗\<class_@GlobalScope_method_printraw\>\`

Prints one or more arguments to strings in the best way possible to the
OS terminal. Unlike
:ref:\`print()\<class_@GlobalScope_method_print\>\`, no newline is
automatically added at the end.

**Note:** The OS terminal is *not* the same as the editor\'s Output
dock. The output sent to the OS terminal can be seen when running Godot
from a terminal. On Windows, this requires using the
`console.exe`{.docutils .literal} executable.

------------------------------------------------------------------------

\|void\| **prints**(\...) \|vararg\|
:ref:\`🔗\<class_@GlobalScope_method_prints\>\`

Prints one or more arguments to the console with a space between each
argument.

------------------------------------------------------------------------

\|void\| **printt**(\...) \|vararg\|
:ref:\`🔗\<class_@GlobalScope_method_printt\>\`

Prints one or more arguments to the console with a tab between each
argument.

------------------------------------------------------------------------

\|void\| **push_error**(\...) \|vararg\|
:ref:\`🔗\<class_@GlobalScope_method_push_error\>\`

Pushes an error message to Godot\'s built-in debugger and to the OS
terminal.

**Note:** This function does not pause project execution. To print an
error message and pause project execution in debug builds, use
`assert(false, "test error")`{.docutils .literal} instead.

------------------------------------------------------------------------

\|void\| **push_warning**(\...) \|vararg\|
:ref:\`🔗\<class_@GlobalScope_method_push_warning\>\`

Pushes a warning message to Godot\'s built-in debugger and to the OS
terminal.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **rad_to_deg**(rad:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_rad_to_deg\>\`

Converts an angle expressed in radians to degrees.

``` literal-block

rad_to_deg(0.523599) # Returns 30
rad_to_deg(PI)       # Returns 180
rad_to_deg(PI * 2)   # Returns 360
```

------------------------------------------------------------------------

:ref:\`PackedInt64Array\<class_PackedInt64Array\>\`
**rand_from_seed**(seed: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_rand_from_seed\>\`

Given a `seed`{.docutils .literal}, returns a
:ref:\`PackedInt64Array\<class_PackedInt64Array\>\` of size
`2`{.docutils .literal}, where its first element is the randomized
:ref:\`int\<class_int\>\` value, and the second element is the same as
`seed`{.docutils .literal}. Passing the same `seed`{.docutils .literal}
consistently returns the same array.

**Note:** \"Seed\" here refers to the internal state of the pseudo
random number generator, currently implemented as a 64 bit integer.

``` literal-block

var a = rand_from_seed(4)

print(a[0]) # Prints 2879024997
print(a[1]) # Prints 4
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **randf**()
:ref:\`🔗\<class_@GlobalScope_method_randf\>\`

Returns a random floating-point value between `0.0`{.docutils .literal}
and `1.0`{.docutils .literal} (inclusive).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **randf_range**(from:
:ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_randf_range\>\`

Returns a random floating-point value between `from`{.docutils .literal}
and `to`{.docutils .literal} (inclusive).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **randfn**(mean:
:ref:\`float\<class_float\>\`, deviation: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_randfn\>\`

Returns a
[normally-distributed](https://en.wikipedia.org/wiki/Normal_distribution){.reference
.external}, pseudo-random floating-point value from the specified
`mean`{.docutils .literal} and a standard `deviation`{.docutils
.literal}. This is also known as a Gaussian distribution.

**Note:** This method uses the [Box-Muller
transform](https://en.wikipedia.org/wiki/Box%E2%80%93Muller_transform){.reference
.external} algorithm.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **randi**()
:ref:\`🔗\<class_@GlobalScope_method_randi\>\`

Returns a random unsigned 32-bit integer. Use remainder to obtain a
random value in the interval `[0, N - 1]`{.docutils .literal} (where N
is smaller than 2\^32).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **randi_range**(from:
:ref:\`int\<class_int\>\`, to: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_randi_range\>\`

Returns a random signed 32-bit integer between `from`{.docutils
.literal} and `to`{.docutils .literal} (inclusive). If `to`{.docutils
.literal} is lesser than `from`{.docutils .literal}, they are swapped.

------------------------------------------------------------------------

\|void\| **randomize**()
:ref:\`🔗\<class_@GlobalScope_method_randomize\>\`

Randomizes the seed (or the internal state) of the random number
generator. The current implementation uses a number based on the
device\'s time.

**Note:** This function is called automatically when the project is run.
If you need to fix the seed to have consistent, reproducible results,
use :ref:\`seed()\<class_@GlobalScope_method_seed\>\` to initialize the
random number generator.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **remap**(value:
:ref:\`float\<class_float\>\`, istart: :ref:\`float\<class_float\>\`,
istop: :ref:\`float\<class_float\>\`, ostart:
:ref:\`float\<class_float\>\`, ostop: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_remap\>\`

Maps a `value`{.docutils .literal} from range
`[istart, istop]`{.docutils .literal} to `[ostart, ostop]`{.docutils
.literal}. See also :ref:\`lerp()\<class_@GlobalScope_method_lerp\>\`
and :ref:\`inverse_lerp()\<class_@GlobalScope_method_inverse_lerp\>\`.
If `value`{.docutils .literal} is outside `[istart, istop]`{.docutils
.literal}, then the resulting value will also be outside
`[ostart, ostop]`{.docutils .literal}. If this is not desired, use
:ref:\`clamp()\<class_@GlobalScope_method_clamp\>\` on the result of
this function.

``` literal-block

remap(75, 0, 100, -1, 1) # Returns 0.5
```

For complex use cases where multiple ranges are needed, consider using
:ref:\`Curve\<class_Curve\>\` or :ref:\`Gradient\<class_Gradient\>\`
instead.

**Note:** If `istart == istop`{.docutils .literal}, the return value is
undefined (most likely NaN, INF, or -INF).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **rid_allocate_id**()
:ref:\`🔗\<class_@GlobalScope_method_rid_allocate_id\>\`

Allocates a unique ID which can be used by the implementation to
construct an RID. This is used mainly from native extensions to
implement servers.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **rid_from_int64**(base:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_rid_from_int64\>\`

Creates an RID from a `base`{.docutils .literal}. This is used mainly
from native extensions to build servers.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **rotate_toward**(from:
:ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`, delta:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_rotate_toward\>\`

Rotates `from`{.docutils .literal} toward `to`{.docutils .literal} by
the `delta`{.docutils .literal} amount. Will not go past `to`{.docutils
.literal}.

Similar to
:ref:\`move_toward()\<class_@GlobalScope_method_move_toward\>\`, but
interpolates correctly when the angles wrap around
:ref:\`@GDScript.TAU\<class_@GDScript_constant_TAU\>\`.

If `delta`{.docutils .literal} is negative, this function will rotate
away from `to`{.docutils .literal}, toward the opposite angle, and will
not go past the opposite angle.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **round**(x:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_@GlobalScope_method_round\>\`

Rounds `x`{.docutils .literal} to the nearest whole number, with halfway
cases rounded away from 0. Supported types: :ref:\`int\<class_int\>\`,
:ref:\`float\<class_float\>\`, :ref:\`Vector2\<class_Vector2\>\`,
:ref:\`Vector2i\<class_Vector2i\>\`, :ref:\`Vector3\<class_Vector3\>\`,
:ref:\`Vector3i\<class_Vector3i\>\`, :ref:\`Vector4\<class_Vector4\>\`,
:ref:\`Vector4i\<class_Vector4i\>\`.

``` literal-block

round(2.4) # Returns 2
round(2.5) # Returns 3
round(2.6) # Returns 3
```

See also :ref:\`floor()\<class_@GlobalScope_method_floor\>\`,
:ref:\`ceil()\<class_@GlobalScope_method_ceil\>\`, and
:ref:\`snapped()\<class_@GlobalScope_method_snapped\>\`.

**Note:** For better type safety, use
:ref:\`roundf()\<class_@GlobalScope_method_roundf\>\`,
:ref:\`roundi()\<class_@GlobalScope_method_roundi\>\`,
:ref:\`Vector2.round()\<class_Vector2_method_round\>\`,
:ref:\`Vector3.round()\<class_Vector3_method_round\>\`, or
:ref:\`Vector4.round()\<class_Vector4_method_round\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **roundf**(x:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_roundf\>\`

Rounds `x`{.docutils .literal} to the nearest whole number, with halfway
cases rounded away from 0.

A type-safe version of
:ref:\`round()\<class_@GlobalScope_method_round\>\`, returning a
:ref:\`float\<class_float\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **roundi**(x: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_roundi\>\`

Rounds `x`{.docutils .literal} to the nearest whole number, with halfway
cases rounded away from 0.

A type-safe version of
:ref:\`round()\<class_@GlobalScope_method_round\>\`, returning an
:ref:\`int\<class_int\>\`.

------------------------------------------------------------------------

\|void\| **seed**(base: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_seed\>\`

Sets the seed for the random number generator to `base`{.docutils
.literal}. Setting the seed manually can ensure consistent, repeatable
results for most random functions.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **sign**(x:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_@GlobalScope_method_sign\>\`

Returns the same type of :ref:\`Variant\<class_Variant\>\` as
`x`{.docutils .literal}, with [`-1`{.docutils .literal}](.pre) for
negative values, `1`{.docutils .literal} for positive values, and
`0`{.docutils .literal} for zeros. For `nan`{.docutils .literal} values
it returns 0.

Supported types: :ref:\`int\<class_int\>\`,
:ref:\`float\<class_float\>\`, :ref:\`Vector2\<class_Vector2\>\`,
:ref:\`Vector2i\<class_Vector2i\>\`, :ref:\`Vector3\<class_Vector3\>\`,
:ref:\`Vector3i\<class_Vector3i\>\`, :ref:\`Vector4\<class_Vector4\>\`,
:ref:\`Vector4i\<class_Vector4i\>\`.

``` literal-block

sign(-6.0) # Returns -1
sign(0.0)  # Returns 0
sign(6.0)  # Returns 1
sign(NAN)  # Returns 0

sign(Vector3(-6.0, 0.0, 6.0)) # Returns (-1, 0, 1)
```

**Note:** For better type safety, use
:ref:\`signf()\<class_@GlobalScope_method_signf\>\`,
:ref:\`signi()\<class_@GlobalScope_method_signi\>\`,
:ref:\`Vector2.sign()\<class_Vector2_method_sign\>\`,
:ref:\`Vector2i.sign()\<class_Vector2i_method_sign\>\`,
:ref:\`Vector3.sign()\<class_Vector3_method_sign\>\`,
:ref:\`Vector3i.sign()\<class_Vector3i_method_sign\>\`,
:ref:\`Vector4.sign()\<class_Vector4_method_sign\>\`, or
:ref:\`Vector4i.sign()\<class_Vector4i_method_sign\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **signf**(x:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_signf\>\`

Returns [`-1.0`{.docutils .literal}](.pre) if `x`{.docutils .literal} is
negative, `1.0`{.docutils .literal} if `x`{.docutils .literal} is
positive, and `0.0`{.docutils .literal} if `x`{.docutils .literal} is
zero. For `nan`{.docutils .literal} values of `x`{.docutils .literal} it
returns 0.0.

``` literal-block

signf(-6.5) # Returns -1.0
signf(0.0)  # Returns 0.0
signf(6.5)  # Returns 1.0
signf(NAN)  # Returns 0.0
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **signi**(x: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_signi\>\`

Returns [`-1`{.docutils .literal}](.pre) if `x`{.docutils .literal} is
negative, `1`{.docutils .literal} if `x`{.docutils .literal} is
positive, and `0`{.docutils .literal} if `x`{.docutils .literal} is
zero.

``` literal-block

signi(-6) # Returns -1
signi(0)  # Returns 0
signi(6)  # Returns 1
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **sin**(angle_rad:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_sin\>\`

Returns the sine of angle `angle_rad`{.docutils .literal} in radians.

``` literal-block

sin(0.523599)       # Returns 0.5
sin(deg_to_rad(90)) # Returns 1.0
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **sinh**(x: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_sinh\>\`

Returns the hyperbolic sine of `x`{.docutils .literal}.

``` literal-block

var a = log(2.0) # Returns 0.693147
sinh(a) # Returns 0.75
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **smoothstep**(from:
:ref:\`float\<class_float\>\`, to: :ref:\`float\<class_float\>\`, x:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_smoothstep\>\`

Returns a smooth cubic Hermite interpolation between `0`{.docutils
.literal} and `1`{.docutils .literal}.

For positive ranges (when `from <= to`{.docutils .literal}) the return
value is `0`{.docutils .literal} when `x <= from`{.docutils .literal},
and `1`{.docutils .literal} when `x >= to`{.docutils .literal}. If
`x`{.docutils .literal} lies between `from`{.docutils .literal} and
`to`{.docutils .literal}, the return value follows an S-shaped curve
that smoothly transitions from `0`{.docutils .literal} to `1`{.docutils
.literal}.

For negative ranges (when `from > to`{.docutils .literal}) the function
is mirrored and returns `1`{.docutils .literal} when `x <= to`{.docutils
.literal} and `0`{.docutils .literal} when `x >= from`{.docutils
.literal}.

This S-shaped curve is the cubic Hermite interpolator, given by
`f(y) = 3*y^2 - 2*y^3`{.docutils .literal} where `y = `{.docutils
.literal}[`(x-from)`{.docutils .literal}](.pre)` / `{.docutils
.literal}[`(to-from)`{.docutils .literal}](.pre).

``` literal-block

smoothstep(0, 2, -5.0) # Returns 0.0
smoothstep(0, 2, 0.5) # Returns 0.15625
smoothstep(0, 2, 1.0) # Returns 0.5
smoothstep(0, 2, 2.0) # Returns 1.0
```

Compared to :ref:\`ease()\<class_@GlobalScope_method_ease\>\` with a
curve value of [`-1.6521`{.docutils .literal}](.pre),
:ref:\`smoothstep()\<class_@GlobalScope_method_smoothstep\>\` returns
the smoothest possible curve with no sudden changes in the derivative.
If you need to perform more advanced transitions, use
:ref:\`Tween\<class_Tween\>\` or
:ref:\`AnimationPlayer\<class_AnimationPlayer\>\`.

[Comparison between smoothstep() and ease(x, -1.6521) return
values](https://raw.githubusercontent.com/godotengine/godot-docs/master/img/smoothstep_ease_comparison.png){.reference
.external}

[Smoothstep() return values with positive, zero, and negative
ranges](https://raw.githubusercontent.com/godotengine/godot-docs/master/img/smoothstep_range.webp){.reference
.external}

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **snapped**(x:
:ref:\`Variant\<class_Variant\>\`, step:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_@GlobalScope_method_snapped\>\`

Returns the multiple of `step`{.docutils .literal} that is the closest
to `x`{.docutils .literal}. This can also be used to round a
floating-point number to an arbitrary number of decimals.

The returned value is the same type of :ref:\`Variant\<class_Variant\>\`
as `step`{.docutils .literal}. Supported types:
:ref:\`int\<class_int\>\`, :ref:\`float\<class_float\>\`,
:ref:\`Vector2\<class_Vector2\>\`, :ref:\`Vector2i\<class_Vector2i\>\`,
:ref:\`Vector3\<class_Vector3\>\`, :ref:\`Vector3i\<class_Vector3i\>\`,
:ref:\`Vector4\<class_Vector4\>\`, :ref:\`Vector4i\<class_Vector4i\>\`.

``` literal-block

snapped(100, 32)  # Returns 96
snapped(3.14159, 0.01)  # Returns 3.14

snapped(Vector2(34, 70), Vector2(8, 8))  # Returns (32, 72)
```

See also :ref:\`ceil()\<class_@GlobalScope_method_ceil\>\`,
:ref:\`floor()\<class_@GlobalScope_method_floor\>\`, and
:ref:\`round()\<class_@GlobalScope_method_round\>\`.

**Note:** For better type safety, use
:ref:\`snappedf()\<class_@GlobalScope_method_snappedf\>\`,
:ref:\`snappedi()\<class_@GlobalScope_method_snappedi\>\`,
:ref:\`Vector2.snapped()\<class_Vector2_method_snapped\>\`,
:ref:\`Vector2i.snapped()\<class_Vector2i_method_snapped\>\`,
:ref:\`Vector3.snapped()\<class_Vector3_method_snapped\>\`,
:ref:\`Vector3i.snapped()\<class_Vector3i_method_snapped\>\`,
:ref:\`Vector4.snapped()\<class_Vector4_method_snapped\>\`, or
:ref:\`Vector4i.snapped()\<class_Vector4i_method_snapped\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **snappedf**(x:
:ref:\`float\<class_float\>\`, step: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_snappedf\>\`

Returns the multiple of `step`{.docutils .literal} that is the closest
to `x`{.docutils .literal}. This can also be used to round a
floating-point number to an arbitrary number of decimals.

A type-safe version of
:ref:\`snapped()\<class_@GlobalScope_method_snapped\>\`, returning a
:ref:\`float\<class_float\>\`.

``` literal-block

snappedf(32.0, 2.5)  # Returns 32.5
snappedf(3.14159, 0.01)  # Returns 3.14
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **snappedi**(x: :ref:\`float\<class_float\>\`,
step: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_snappedi\>\`

Returns the multiple of `step`{.docutils .literal} that is the closest
to `x`{.docutils .literal}.

A type-safe version of
:ref:\`snapped()\<class_@GlobalScope_method_snapped\>\`, returning an
:ref:\`int\<class_int\>\`.

``` literal-block

snappedi(53, 16)  # Returns 48
snappedi(4096, 100)  # Returns 4100
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **sqrt**(x: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_sqrt\>\`

Returns the square root of `x`{.docutils .literal}, where `x`{.docutils
.literal} is a non-negative number.

``` literal-block

sqrt(9)     # Returns 3
sqrt(10.24) # Returns 3.2
sqrt(-1)    # Returns NaN
```

**Note:** Negative values of `x`{.docutils .literal} return NaN (\"Not a
Number\"). In C#, if you need negative inputs, use
`System.Numerics.Complex`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **step_decimals**(x:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_step_decimals\>\`

Returns the position of the first non-zero digit, after the decimal
point. Note that the maximum return value is 10, which is a design
decision in the implementation.

``` literal-block

var n = step_decimals(5)       # n is 0
n = step_decimals(1.0005)      # n is 4
n = step_decimals(0.000000005) # n is 9
```

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **str**(\...) \|vararg\|
:ref:\`🔗\<class_@GlobalScope_method_str\>\`

Converts one or more arguments of any :ref:\`Variant\<class_Variant\>\`
type to a :ref:\`String\<class_String\>\` in the best way possible.

``` literal-block

var a = [10, 20, 30]
var b = str(a)
print(len(a)) # Prints 3 (the number of elements in the array).
print(len(b)) # Prints 12 (the length of the string "[10, 20, 30]").
```

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **str_to_var**(string:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_@GlobalScope_method_str_to_var\>\`

Converts a formatted `string`{.docutils .literal} that was returned by
:ref:\`var_to_str()\<class_@GlobalScope_method_var_to_str\>\` to the
original :ref:\`Variant\<class_Variant\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **tan**(angle_rad:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_tan\>\`

Returns the tangent of angle `angle_rad`{.docutils .literal} in radians.

``` literal-block

tan(deg_to_rad(45)) # Returns 1
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **tanh**(x: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_tanh\>\`

Returns the hyperbolic tangent of `x`{.docutils .literal}.

``` literal-block

var a = log(2.0) # Returns 0.693147
tanh(a)          # Returns 0.6
```

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **type_convert**(variant:
:ref:\`Variant\<class_Variant\>\`, type: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_type_convert\>\`

Converts the given `variant`{.docutils .literal} to the given
`type`{.docutils .literal}, using the
:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` values. This
method is generous with how it handles types, it can automatically
convert between array types, convert numeric
:ref:\`String\<class_String\>\`s to :ref:\`int\<class_int\>\`, and
converting most things to :ref:\`String\<class_String\>\`.

If the type conversion cannot be done, this method will return the
default value for that type, for example converting
:ref:\`Rect2\<class_Rect2\>\` to :ref:\`Vector2\<class_Vector2\>\` will
always return :ref:\`Vector2.ZERO\<class_Vector2_constant_ZERO\>\`. This
method will never show error messages as long as `type`{.docutils
.literal} is a valid Variant type.

The returned value is a :ref:\`Variant\<class_Variant\>\`, but the data
inside and its type will be the same as the requested type.

``` literal-block

type_convert("Hi!", TYPE_INT) # Returns 0
type_convert("123", TYPE_INT) # Returns 123
type_convert(123.4, TYPE_INT) # Returns 123
type_convert(5, TYPE_VECTOR2) # Returns (0, 0)
type_convert("Hi!", TYPE_NIL) # Returns null
```

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **type_string**(type:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_type_string\>\`

Returns a human-readable name of the given `type`{.docutils .literal},
using the :ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
values.

``` literal-block

print(TYPE_INT) # Prints 2
print(type_string(TYPE_INT)) # Prints "int"
print(type_string(TYPE_STRING)) # Prints "String"
```

See also :ref:\`typeof()\<class_@GlobalScope_method_typeof\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **typeof**(variable:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_@GlobalScope_method_typeof\>\`

Returns the internal type of the given `variable`{.docutils .literal},
using the :ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`
values.

``` literal-block

var json = JSON.new()
json.parse('["a", "b", "c"]')
var result = json.get_data()
if typeof(result) == TYPE_ARRAY:
    print(result[0]) # Prints "a"
else:
    print("Unexpected result!")
```

See also
:ref:\`type_string()\<class_@GlobalScope_method_type_string\>\`.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**var_to_bytes**(variable: :ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_@GlobalScope_method_var_to_bytes\>\`

Encodes a :ref:\`Variant\<class_Variant\>\` value to a byte array,
without encoding objects. Deserialization can be done with
:ref:\`bytes_to_var()\<class_@GlobalScope_method_bytes_to_var\>\`.

**Note:** If you need object serialization, see
:ref:\`var_to_bytes_with_objects()\<class_@GlobalScope_method_var_to_bytes_with_objects\>\`.

**Note:** Encoding :ref:\`Callable\<class_Callable\>\` is not supported
and will result in an empty value, regardless of the data.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**var_to_bytes_with_objects**(variable:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_@GlobalScope_method_var_to_bytes_with_objects\>\`

Encodes a :ref:\`Variant\<class_Variant\>\` value to a byte array.
Encoding objects is allowed (and can potentially include executable
code). Deserialization can be done with
:ref:\`bytes_to_var_with_objects()\<class_@GlobalScope_method_bytes_to_var_with_objects\>\`.

**Note:** Encoding :ref:\`Callable\<class_Callable\>\` is not supported
and will result in an empty value, regardless of the data.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **var_to_str**(variable:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_@GlobalScope_method_var_to_str\>\`

Converts a :ref:\`Variant\<class_Variant\>\` `variable`{.docutils
.literal} to a formatted :ref:\`String\<class_String\>\` that can then
be parsed using
:ref:\`str_to_var()\<class_@GlobalScope_method_str_to_var\>\`.

Prints:

``` {.code .text .literal-block}

{
    "a": 1,
    "b": 2
}
```

**Note:** Converting :ref:\`Signal\<class_Signal\>\` or
:ref:\`Callable\<class_Callable\>\` is not supported and will result in
an empty value for these types, regardless of their data.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **weakref**(obj:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_@GlobalScope_method_weakref\>\`

Returns a :ref:\`WeakRef\<class_WeakRef\>\` instance holding a weak
reference to `obj`{.docutils .literal}. Returns an empty
:ref:\`WeakRef\<class_WeakRef\>\` instance if `obj`{.docutils .literal}
is `null`{.docutils .literal}. Prints an error and returns
`null`{.docutils .literal} if `obj`{.docutils .literal} is neither
:ref:\`Object\<class_Object\>\`-derived nor `null`{.docutils .literal}.

A weak reference to an object is not enough to keep the object alive:
when the only remaining references to a referent are weak references,
garbage collection is free to destroy the referent and reuse its memory
for something else. However, until the object is actually destroyed the
weak reference may return the object even if there are no strong
references to it.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **wrap**(value:
:ref:\`Variant\<class_Variant\>\`, min:
:ref:\`Variant\<class_Variant\>\`, max:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_@GlobalScope_method_wrap\>\`

Wraps the :ref:\`Variant\<class_Variant\>\` `value`{.docutils .literal}
between `min`{.docutils .literal} and `max`{.docutils .literal}.
`min`{.docutils .literal} is *inclusive* while `max`{.docutils .literal}
is *exclusive*. This can be used for creating loop-like behavior or
infinite surfaces.

Variant types :ref:\`int\<class_int\>\` and
:ref:\`float\<class_float\>\` are supported. If any of the arguments is
:ref:\`float\<class_float\>\`, this function returns a
:ref:\`float\<class_float\>\`, otherwise it returns an
:ref:\`int\<class_int\>\`.

``` literal-block

var a = wrap(4, 5, 10)
# a is 9 (int)

var a = wrap(7, 5, 10)
# a is 7 (int)

var a = wrap(10.5, 5, 10)
# a is 5.5 (float)
```

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **wrapf**(value:
:ref:\`float\<class_float\>\`, min: :ref:\`float\<class_float\>\`, max:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_@GlobalScope_method_wrapf\>\`

Wraps the float `value`{.docutils .literal} between `min`{.docutils
.literal} and `max`{.docutils .literal}. `min`{.docutils .literal} is
*inclusive* while `max`{.docutils .literal} is *exclusive*. This can be
used for creating loop-like behavior or infinite surfaces.

``` literal-block

# Infinite loop between 5.0 and 9.9
value = wrapf(value + 0.1, 5.0, 10.0)
```

``` literal-block

# Infinite rotation (in radians)
angle = wrapf(angle + 0.1, 0.0, TAU)
```

``` literal-block

# Infinite rotation (in radians)
angle = wrapf(angle + 0.1, -PI, PI)
```

**Note:** If `min`{.docutils .literal} is `0`{.docutils .literal}, this
is equivalent to
:ref:\`fposmod()\<class_@GlobalScope_method_fposmod\>\`, so prefer
using that instead. :ref:\`wrapf()\<class_@GlobalScope_method_wrapf\>\`
is more flexible than using the
:ref:\`fposmod()\<class_@GlobalScope_method_fposmod\>\` approach by
giving the user control over the minimum value.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **wrapi**(value: :ref:\`int\<class_int\>\`,
min: :ref:\`int\<class_int\>\`, max: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_@GlobalScope_method_wrapi\>\`

Wraps the integer `value`{.docutils .literal} between `min`{.docutils
.literal} and `max`{.docutils .literal}. `min`{.docutils .literal} is
*inclusive* while `max`{.docutils .literal} is *exclusive*. This can be
used for creating loop-like behavior or infinite surfaces.

``` literal-block

# Infinite loop between 5 and 9
frame = wrapi(frame + 1, 5, 10)
```

``` literal-block

# result is -2
var result = wrapi(-6, -5, -1)
```
:::
:::::::::::
::::::::::::
