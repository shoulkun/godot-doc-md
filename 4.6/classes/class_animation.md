::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#animation .section}
[]{#class-animation}

# Animation

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Holds data that can be used to animate anything in the engine.

::: {#description .classref-introduction-group .section}
## Description

This resource holds data that can be used to animate anything in the
engine. Animations are divided into tracks and each track must be linked
to a node. The state of that node can be changed through time, by adding
timed keys (events) to the track.

Animations are just data containers, and must be added to nodes such as
an :ref:\`AnimationPlayer\<class_AnimationPlayer\>\` to be played back.
Animation tracks have different types, each with its own set of
dedicated methods. Check :ref:\`TrackType\<enum_Animation_TrackType\>\`
to see available types.

**Note:** For 3D position/rotation/scale, using the dedicated
:ref:\`TYPE_POSITION_3D\<class_Animation_constant_TYPE_POSITION_3D\>\`,
:ref:\`TYPE_ROTATION_3D\<class_Animation_constant_TYPE_ROTATION_3D\>\`
and :ref:\`TYPE_SCALE_3D\<class_Animation_constant_TYPE_SCALE_3D\>\`
track types instead of
:ref:\`TYPE_VALUE\<class_Animation_constant_TYPE_VALUE\>\` is
recommended for performance reasons.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Animation documentation index
  \<../tutorials/animation/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------- ------------------------------------------------------------------------ -----------------------------------
  :ref:\`bool\<class_bool\>\`                    :ref:\`capture_included\<class_Animation_property_capture_included\>\`   `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                  :ref:\`length\<class_Animation_property_length\>\`                       `1.0`{.docutils .literal}
  :ref:\`LoopMode\<enum_Animation_LoopMode\>\`   :ref:\`loop_mode\<class_Animation_property_loop_mode\>\`                 `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                  :ref:\`step\<class_Animation_property_step\>\`                           `0.033333335`{.docutils .literal}
  ---------------------------------------------- ------------------------------------------------------------------------ -----------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                         :ref:\`add_marker\<class_Animation_method_add_marker\>\`(name: :ref:\`StringName\<class_StringName\>\`, time: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                                        :ref:\`add_track\<class_Animation_method_add_track\>\`(type: :ref:\`TrackType\<enum_Animation_TrackType\>\`, at_position: :ref:\`int\<class_int\>\` = -1)
  :ref:\`StringName\<class_StringName\>\`                          :ref:\`animation_track_get_key_animation\<class_Animation_method_animation_track_get_key_animation\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`animation_track_insert_key\<class_Animation_method_animation_track_insert_key\>\`(track_idx: :ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`, animation: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                         :ref:\`animation_track_set_key_animation\<class_Animation_method_animation_track_set_key_animation\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`, animation: :ref:\`StringName\<class_StringName\>\`)
  :ref:\`float\<class_float\>\`                                    :ref:\`audio_track_get_key_end_offset\<class_Animation_method_audio_track_get_key_end_offset\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                    :ref:\`audio_track_get_key_start_offset\<class_Animation_method_audio_track_get_key_start_offset\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Resource\<class_Resource\>\`                              :ref:\`audio_track_get_key_stream\<class_Animation_method_audio_track_get_key_stream\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`audio_track_insert_key\<class_Animation_method_audio_track_insert_key\>\`(track_idx: :ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`, stream: :ref:\`Resource\<class_Resource\>\`, start_offset: :ref:\`float\<class_float\>\` = 0, end_offset: :ref:\`float\<class_float\>\` = 0)
  :ref:\`bool\<class_bool\>\`                                      :ref:\`audio_track_is_use_blend\<class_Animation_method_audio_track_is_use_blend\>\`(track_idx: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                         :ref:\`audio_track_set_key_end_offset\<class_Animation_method_audio_track_set_key_end_offset\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`, offset: :ref:\`float\<class_float\>\`)
  \|void\|                                                         :ref:\`audio_track_set_key_start_offset\<class_Animation_method_audio_track_set_key_start_offset\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`, offset: :ref:\`float\<class_float\>\`)
  \|void\|                                                         :ref:\`audio_track_set_key_stream\<class_Animation_method_audio_track_set_key_stream\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`, stream: :ref:\`Resource\<class_Resource\>\`)
  \|void\|                                                         :ref:\`audio_track_set_use_blend\<class_Animation_method_audio_track_set_use_blend\>\`(track_idx: :ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
  :ref:\`Vector2\<class_Vector2\>\`                                :ref:\`bezier_track_get_key_in_handle\<class_Animation_method_bezier_track_get_key_in_handle\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                :ref:\`bezier_track_get_key_out_handle\<class_Animation_method_bezier_track_get_key_out_handle\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                    :ref:\`bezier_track_get_key_value\<class_Animation_method_bezier_track_get_key_value\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`bezier_track_insert_key\<class_Animation_method_bezier_track_insert_key\>\`(track_idx: :ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`, value: :ref:\`float\<class_float\>\`, in_handle: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0), out_handle: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
  :ref:\`float\<class_float\>\`                                    :ref:\`bezier_track_interpolate\<class_Animation_method_bezier_track_interpolate\>\`(track_idx: :ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`) \|const\|
  \|void\|                                                         :ref:\`bezier_track_set_key_in_handle\<class_Animation_method_bezier_track_set_key_in_handle\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`, in_handle: :ref:\`Vector2\<class_Vector2\>\`, balanced_value_time_ratio: :ref:\`float\<class_float\>\` = 1.0)
  \|void\|                                                         :ref:\`bezier_track_set_key_out_handle\<class_Animation_method_bezier_track_set_key_out_handle\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`, out_handle: :ref:\`Vector2\<class_Vector2\>\`, balanced_value_time_ratio: :ref:\`float\<class_float\>\` = 1.0)
  \|void\|                                                         :ref:\`bezier_track_set_key_value\<class_Animation_method_bezier_track_set_key_value\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`, value: :ref:\`float\<class_float\>\`)
  :ref:\`int\<class_int\>\`                                        :ref:\`blend_shape_track_insert_key\<class_Animation_method_blend_shape_track_insert_key\>\`(track_idx: :ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`, amount: :ref:\`float\<class_float\>\`)
  :ref:\`float\<class_float\>\`                                    :ref:\`blend_shape_track_interpolate\<class_Animation_method_blend_shape_track_interpolate\>\`(track_idx: :ref:\`int\<class_int\>\`, time_sec: :ref:\`float\<class_float\>\`, backward: :ref:\`bool\<class_bool\>\` = false) \|const\|
  \|void\|                                                         :ref:\`clear\<class_Animation_method_clear\>\`()
  \|void\|                                                         :ref:\`compress\<class_Animation_method_compress\>\`(page_size: :ref:\`int\<class_int\>\` = 8192, fps: :ref:\`int\<class_int\>\` = 120, split_tolerance: :ref:\`float\<class_float\>\` = 4.0)
  \|void\|                                                         :ref:\`copy_track\<class_Animation_method_copy_track\>\`(track_idx: :ref:\`int\<class_int\>\`, to_animation: :ref:\`Animation\<class_Animation\>\`)
  :ref:\`int\<class_int\>\`                                        :ref:\`find_track\<class_Animation_method_find_track\>\`(path: :ref:\`NodePath\<class_NodePath\>\`, type: :ref:\`TrackType\<enum_Animation_TrackType\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                          :ref:\`get_marker_at_time\<class_Animation_method_get_marker_at_time\>\`(time: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Color\<class_Color\>\`                                    :ref:\`get_marker_color\<class_Animation_method_get_marker_color\>\`(name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`            :ref:\`get_marker_names\<class_Animation_method_get_marker_names\>\`() \|const\|
  :ref:\`float\<class_float\>\`                                    :ref:\`get_marker_time\<class_Animation_method_get_marker_time\>\`(name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                          :ref:\`get_next_marker\<class_Animation_method_get_next_marker\>\`(time: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                          :ref:\`get_prev_marker\<class_Animation_method_get_prev_marker\>\`(time: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`get_track_count\<class_Animation_method_get_track_count\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                      :ref:\`has_marker\<class_Animation_method_has_marker\>\`(name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                          :ref:\`method_track_get_name\<class_Animation_method_method_track_get_name\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`                                    :ref:\`method_track_get_params\<class_Animation_method_method_track_get_params\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                         :ref:\`optimize\<class_Animation_method_optimize\>\`(allowed_velocity_err: :ref:\`float\<class_float\>\` = 0.01, allowed_angular_err: :ref:\`float\<class_float\>\` = 0.01, precision: :ref:\`int\<class_int\>\` = 3)
  :ref:\`int\<class_int\>\`                                        :ref:\`position_track_insert_key\<class_Animation_method_position_track_insert_key\>\`(track_idx: :ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`, position: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`Vector3\<class_Vector3\>\`                                :ref:\`position_track_interpolate\<class_Animation_method_position_track_interpolate\>\`(track_idx: :ref:\`int\<class_int\>\`, time_sec: :ref:\`float\<class_float\>\`, backward: :ref:\`bool\<class_bool\>\` = false) \|const\|
  \|void\|                                                         :ref:\`remove_marker\<class_Animation_method_remove_marker\>\`(name: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                         :ref:\`remove_track\<class_Animation_method_remove_track\>\`(track_idx: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                        :ref:\`rotation_track_insert_key\<class_Animation_method_rotation_track_insert_key\>\`(track_idx: :ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`, rotation: :ref:\`Quaternion\<class_Quaternion\>\`)
  :ref:\`Quaternion\<class_Quaternion\>\`                          :ref:\`rotation_track_interpolate\<class_Animation_method_rotation_track_interpolate\>\`(track_idx: :ref:\`int\<class_int\>\`, time_sec: :ref:\`float\<class_float\>\`, backward: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`scale_track_insert_key\<class_Animation_method_scale_track_insert_key\>\`(track_idx: :ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`, scale: :ref:\`Vector3\<class_Vector3\>\`)
  :ref:\`Vector3\<class_Vector3\>\`                                :ref:\`scale_track_interpolate\<class_Animation_method_scale_track_interpolate\>\`(track_idx: :ref:\`int\<class_int\>\`, time_sec: :ref:\`float\<class_float\>\`, backward: :ref:\`bool\<class_bool\>\` = false) \|const\|
  \|void\|                                                         :ref:\`set_marker_color\<class_Animation_method_set_marker_color\>\`(name: :ref:\`StringName\<class_StringName\>\`, color: :ref:\`Color\<class_Color\>\`)
  :ref:\`int\<class_int\>\`                                        :ref:\`track_find_key\<class_Animation_method_track_find_key\>\`(track_idx: :ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`, find_mode: :ref:\`FindMode\<enum_Animation_FindMode\>\` = 0, limit: :ref:\`bool\<class_bool\>\` = false, backward: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`bool\<class_bool\>\`                                      :ref:\`track_get_interpolation_loop_wrap\<class_Animation_method_track_get_interpolation_loop_wrap\>\`(track_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`InterpolationType\<enum_Animation_InterpolationType\>\`   :ref:\`track_get_interpolation_type\<class_Animation_method_track_get_interpolation_type\>\`(track_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`track_get_key_count\<class_Animation_method_track_get_key_count\>\`(track_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                    :ref:\`track_get_key_time\<class_Animation_method_track_get_key_time\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                    :ref:\`track_get_key_transition\<class_Animation_method_track_get_key_transition\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                :ref:\`track_get_key_value\<class_Animation_method_track_get_key_value\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`NodePath\<class_NodePath\>\`                              :ref:\`track_get_path\<class_Animation_method_track_get_path\>\`(track_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`TrackType\<enum_Animation_TrackType\>\`                   :ref:\`track_get_type\<class_Animation_method_track_get_type\>\`(track_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                        :ref:\`track_insert_key\<class_Animation_method_track_insert_key\>\`(track_idx: :ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`, key: :ref:\`Variant\<class_Variant\>\`, transition: :ref:\`float\<class_float\>\` = 1)
  :ref:\`bool\<class_bool\>\`                                      :ref:\`track_is_compressed\<class_Animation_method_track_is_compressed\>\`(track_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                      :ref:\`track_is_enabled\<class_Animation_method_track_is_enabled\>\`(track_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                      :ref:\`track_is_imported\<class_Animation_method_track_is_imported\>\`(track_idx: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                         :ref:\`track_move_down\<class_Animation_method_track_move_down\>\`(track_idx: :ref:\`int\<class_int\>\`)
  \|void\|                                                         :ref:\`track_move_to\<class_Animation_method_track_move_to\>\`(track_idx: :ref:\`int\<class_int\>\`, to_idx: :ref:\`int\<class_int\>\`)
  \|void\|                                                         :ref:\`track_move_up\<class_Animation_method_track_move_up\>\`(track_idx: :ref:\`int\<class_int\>\`)
  \|void\|                                                         :ref:\`track_remove_key\<class_Animation_method_track_remove_key\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`)
  \|void\|                                                         :ref:\`track_remove_key_at_time\<class_Animation_method_track_remove_key_at_time\>\`(track_idx: :ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`)
  \|void\|                                                         :ref:\`track_set_enabled\<class_Animation_method_track_set_enabled\>\`(track_idx: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                         :ref:\`track_set_imported\<class_Animation_method_track_set_imported\>\`(track_idx: :ref:\`int\<class_int\>\`, imported: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                         :ref:\`track_set_interpolation_loop_wrap\<class_Animation_method_track_set_interpolation_loop_wrap\>\`(track_idx: :ref:\`int\<class_int\>\`, interpolation: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                         :ref:\`track_set_interpolation_type\<class_Animation_method_track_set_interpolation_type\>\`(track_idx: :ref:\`int\<class_int\>\`, interpolation: :ref:\`InterpolationType\<enum_Animation_InterpolationType\>\`)
  \|void\|                                                         :ref:\`track_set_key_time\<class_Animation_method_track_set_key_time\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`)
  \|void\|                                                         :ref:\`track_set_key_transition\<class_Animation_method_track_set_key_transition\>\`(track_idx: :ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`, transition: :ref:\`float\<class_float\>\`)
  \|void\|                                                         :ref:\`track_set_key_value\<class_Animation_method_track_set_key_value\>\`(track_idx: :ref:\`int\<class_int\>\`, key: :ref:\`int\<class_int\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                         :ref:\`track_set_path\<class_Animation_method_track_set_path\>\`(track_idx: :ref:\`int\<class_int\>\`, path: :ref:\`NodePath\<class_NodePath\>\`)
  \|void\|                                                         :ref:\`track_swap\<class_Animation_method_track_swap\>\`(track_idx: :ref:\`int\<class_int\>\`, with_idx: :ref:\`int\<class_int\>\`)
  :ref:\`UpdateMode\<enum_Animation_UpdateMode\>\`                 :ref:\`value_track_get_update_mode\<class_Animation_method_value_track_get_update_mode\>\`(track_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                :ref:\`value_track_interpolate\<class_Animation_method_value_track_interpolate\>\`(track_idx: :ref:\`int\<class_int\>\`, time_sec: :ref:\`float\<class_float\>\`, backward: :ref:\`bool\<class_bool\>\` = false) \|const\|
  \|void\|                                                         :ref:\`value_track_set_update_mode\<class_Animation_method_value_track_set_update_mode\>\`(track_idx: :ref:\`int\<class_int\>\`, mode: :ref:\`UpdateMode\<enum_Animation_UpdateMode\>\`)
  ---------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **TrackType**: :ref:\`🔗\<enum_Animation_TrackType\>\`

:ref:\`TrackType\<enum_Animation_TrackType\>\` **TYPE_VALUE** =
`0`{.docutils .literal}

Value tracks set values in node properties, but only those which can be
interpolated. For 3D position/rotation/scale, using the dedicated
:ref:\`TYPE_POSITION_3D\<class_Animation_constant_TYPE_POSITION_3D\>\`,
:ref:\`TYPE_ROTATION_3D\<class_Animation_constant_TYPE_ROTATION_3D\>\`
and :ref:\`TYPE_SCALE_3D\<class_Animation_constant_TYPE_SCALE_3D\>\`
track types instead of
:ref:\`TYPE_VALUE\<class_Animation_constant_TYPE_VALUE\>\` is
recommended for performance reasons.

:ref:\`TrackType\<enum_Animation_TrackType\>\` **TYPE_POSITION_3D** =
`1`{.docutils .literal}

3D position track (values are stored in
:ref:\`Vector3\<class_Vector3\>\`s).

:ref:\`TrackType\<enum_Animation_TrackType\>\` **TYPE_ROTATION_3D** =
`2`{.docutils .literal}

3D rotation track (values are stored in
:ref:\`Quaternion\<class_Quaternion\>\`s).

:ref:\`TrackType\<enum_Animation_TrackType\>\` **TYPE_SCALE_3D** =
`3`{.docutils .literal}

3D scale track (values are stored in
:ref:\`Vector3\<class_Vector3\>\`s).

:ref:\`TrackType\<enum_Animation_TrackType\>\` **TYPE_BLEND_SHAPE** =
`4`{.docutils .literal}

Blend shape track.

:ref:\`TrackType\<enum_Animation_TrackType\>\` **TYPE_METHOD** =
`5`{.docutils .literal}

Method tracks call functions with given arguments per key.

:ref:\`TrackType\<enum_Animation_TrackType\>\` **TYPE_BEZIER** =
`6`{.docutils .literal}

Bezier tracks are used to interpolate a value using custom curves. They
can also be used to animate sub-properties of vectors and colors (e.g.
alpha value of a :ref:\`Color\<class_Color\>\`).

:ref:\`TrackType\<enum_Animation_TrackType\>\` **TYPE_AUDIO** =
`7`{.docutils .literal}

Audio tracks are used to play an audio stream with either type of
:ref:\`AudioStreamPlayer\<class_AudioStreamPlayer\>\`. The stream can be
trimmed and previewed in the animation.

:ref:\`TrackType\<enum_Animation_TrackType\>\` **TYPE_ANIMATION** =
`8`{.docutils .literal}

Animation tracks play animations in other
:ref:\`AnimationPlayer\<class_AnimationPlayer\>\` nodes.

------------------------------------------------------------------------

enum **InterpolationType**:
:ref:\`🔗\<enum_Animation_InterpolationType\>\`

:ref:\`InterpolationType\<enum_Animation_InterpolationType\>\`
**INTERPOLATION_NEAREST** = `0`{.docutils .literal}

No interpolation (nearest value).

:ref:\`InterpolationType\<enum_Animation_InterpolationType\>\`
**INTERPOLATION_LINEAR** = `1`{.docutils .literal}

Linear interpolation.

:ref:\`InterpolationType\<enum_Animation_InterpolationType\>\`
**INTERPOLATION_CUBIC** = `2`{.docutils .literal}

Cubic interpolation. This looks smoother than linear interpolation, but
is more expensive to interpolate. Stick to
:ref:\`INTERPOLATION_LINEAR\<class_Animation_constant_INTERPOLATION_LINEAR\>\`
for complex 3D animations imported from external software, even if it
requires using a higher animation framerate in return.

:ref:\`InterpolationType\<enum_Animation_InterpolationType\>\`
**INTERPOLATION_LINEAR_ANGLE** = `3`{.docutils .literal}

Linear interpolation with shortest path rotation.

**Note:** The result value is always normalized and may not match the
key value.

:ref:\`InterpolationType\<enum_Animation_InterpolationType\>\`
**INTERPOLATION_CUBIC_ANGLE** = `4`{.docutils .literal}

Cubic interpolation with shortest path rotation.

**Note:** The result value is always normalized and may not match the
key value.

------------------------------------------------------------------------

enum **UpdateMode**: :ref:\`🔗\<enum_Animation_UpdateMode\>\`

:ref:\`UpdateMode\<enum_Animation_UpdateMode\>\` **UPDATE_CONTINUOUS** =
`0`{.docutils .literal}

Update between keyframes and hold the value.

:ref:\`UpdateMode\<enum_Animation_UpdateMode\>\` **UPDATE_DISCRETE** =
`1`{.docutils .literal}

Update at the keyframes.

:ref:\`UpdateMode\<enum_Animation_UpdateMode\>\` **UPDATE_CAPTURE** =
`2`{.docutils .literal}

Same as
:ref:\`UPDATE_CONTINUOUS\<class_Animation_constant_UPDATE_CONTINUOUS\>\`
but works as a flag to capture the value of the current object and
perform interpolation in some methods. See also
:ref:\`AnimationMixer.capture()\<class_AnimationMixer_method_capture\>\`,
:ref:\`AnimationPlayer.playback_auto_capture\<class_AnimationPlayer_property_playback_auto_capture\>\`,
and
:ref:\`AnimationPlayer.play_with_capture()\<class_AnimationPlayer_method_play_with_capture\>\`.

------------------------------------------------------------------------

enum **LoopMode**: :ref:\`🔗\<enum_Animation_LoopMode\>\`

:ref:\`LoopMode\<enum_Animation_LoopMode\>\` **LOOP_NONE** =
`0`{.docutils .literal}

At both ends of the animation, the animation will stop playing.

:ref:\`LoopMode\<enum_Animation_LoopMode\>\` **LOOP_LINEAR** =
`1`{.docutils .literal}

At both ends of the animation, the animation will be repeated without
changing the playback direction.

:ref:\`LoopMode\<enum_Animation_LoopMode\>\` **LOOP_PINGPONG** =
`2`{.docutils .literal}

Repeats playback and reverse playback at both ends of the animation.

------------------------------------------------------------------------

enum **LoopedFlag**: :ref:\`🔗\<enum_Animation_LoopedFlag\>\`

:ref:\`LoopedFlag\<enum_Animation_LoopedFlag\>\` **LOOPED_FLAG_NONE** =
`0`{.docutils .literal}

This flag indicates that the animation proceeds without any looping.

:ref:\`LoopedFlag\<enum_Animation_LoopedFlag\>\` **LOOPED_FLAG_END** =
`1`{.docutils .literal}

This flag indicates that the animation has reached the end of the
animation and just after loop processed.

:ref:\`LoopedFlag\<enum_Animation_LoopedFlag\>\` **LOOPED_FLAG_START** =
`2`{.docutils .literal}

This flag indicates that the animation has reached the start of the
animation and just after loop processed.

------------------------------------------------------------------------

enum **FindMode**: :ref:\`🔗\<enum_Animation_FindMode\>\`

:ref:\`FindMode\<enum_Animation_FindMode\>\` **FIND_MODE_NEAREST** =
`0`{.docutils .literal}

Finds the nearest time key.

:ref:\`FindMode\<enum_Animation_FindMode\>\` **FIND_MODE_APPROX** =
`1`{.docutils .literal}

Finds only the key with approximating the time.

:ref:\`FindMode\<enum_Animation_FindMode\>\` **FIND_MODE_EXACT** =
`2`{.docutils .literal}

Finds only the key with matching the time.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **capture_included** = `false`{.docutils
.literal} :ref:\`🔗\<class_Animation_property_capture_included\>\`

- :ref:\`bool\<class_bool\>\` **is_capture_included**()

Returns `true`{.docutils .literal} if the capture track is included.
This is a cached readonly value for performance.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **length** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_Animation_property_length\>\`

- \|void\| **set_length**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_length**()

The total length of the animation (in seconds).

**Note:** Length is not delimited by the last key, as this one may be
before or after the end to ensure correct interpolation and looping.

------------------------------------------------------------------------

:ref:\`LoopMode\<enum_Animation_LoopMode\>\` **loop_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_Animation_property_loop_mode\>\`

- \|void\| **set_loop_mode**(value:
  :ref:\`LoopMode\<enum_Animation_LoopMode\>\`)
- :ref:\`LoopMode\<enum_Animation_LoopMode\>\` **get_loop_mode**()

Determines the behavior of both ends of the animation timeline during
animation playback. This indicates whether and how the animation should
be restarted, and is also used to correctly interpolate animation
cycles.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **step** = `0.033333335`{.docutils
.literal} :ref:\`🔗\<class_Animation_property_step\>\`

- \|void\| **set_step**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_step**()

The animation step value.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_marker**(name: :ref:\`StringName\<class_StringName\>\`,
time: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Animation_method_add_marker\>\`

Adds a marker to this Animation.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **add_track**(type:
:ref:\`TrackType\<enum_Animation_TrackType\>\`, at_position:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_Animation_method_add_track\>\`

Adds a track to the Animation.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\`
**animation_track_get_key_animation**(track_idx:
:ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_animation_track_get_key_animation\>\`

Returns the animation name at the key identified by `key_idx`{.docutils
.literal}. The `track_idx`{.docutils .literal} must be the index of an
Animation Track.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **animation_track_insert_key**(track_idx:
:ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`,
animation: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_Animation_method_animation_track_insert_key\>\`

Inserts a key with value `animation`{.docutils .literal} at the given
`time`{.docutils .literal} (in seconds). The `track_idx`{.docutils
.literal} must be the index of an Animation Track.

------------------------------------------------------------------------

\|void\| **animation_track_set_key_animation**(track_idx:
:ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`,
animation: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_Animation_method_animation_track_set_key_animation\>\`

Sets the key identified by `key_idx`{.docutils .literal} to value
`animation`{.docutils .literal}. The `track_idx`{.docutils .literal}
must be the index of an Animation Track.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\`
**audio_track_get_key_end_offset**(track_idx: :ref:\`int\<class_int\>\`,
key_idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_audio_track_get_key_end_offset\>\`

Returns the end offset of the key identified by `key_idx`{.docutils
.literal}. The `track_idx`{.docutils .literal} must be the index of an
Audio Track.

End offset is the number of seconds cut off at the ending of the audio
stream.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\`
**audio_track_get_key_start_offset**(track_idx:
:ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_audio_track_get_key_start_offset\>\`

Returns the start offset of the key identified by `key_idx`{.docutils
.literal}. The `track_idx`{.docutils .literal} must be the index of an
Audio Track.

Start offset is the number of seconds cut off at the beginning of the
audio stream.

------------------------------------------------------------------------

:ref:\`Resource\<class_Resource\>\`
**audio_track_get_key_stream**(track_idx: :ref:\`int\<class_int\>\`,
key_idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_audio_track_get_key_stream\>\`

Returns the audio stream of the key identified by `key_idx`{.docutils
.literal}. The `track_idx`{.docutils .literal} must be the index of an
Audio Track.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **audio_track_insert_key**(track_idx:
:ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`, stream:
:ref:\`Resource\<class_Resource\>\`, start_offset:
:ref:\`float\<class_float\>\` = 0, end_offset:
:ref:\`float\<class_float\>\` = 0)
:ref:\`🔗\<class_Animation_method_audio_track_insert_key\>\`

Inserts an Audio Track key at the given `time`{.docutils .literal} in
seconds. The `track_idx`{.docutils .literal} must be the index of an
Audio Track.

`stream`{.docutils .literal} is the
:ref:\`AudioStream\<class_AudioStream\>\` resource to play.
`start_offset`{.docutils .literal} is the number of seconds cut off at
the beginning of the audio stream, while `end_offset`{.docutils
.literal} is at the ending.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **audio_track_is_use_blend**(track_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_audio_track_is_use_blend\>\`

Returns `true`{.docutils .literal} if the track at `track_idx`{.docutils
.literal} will be blended with other animations.

------------------------------------------------------------------------

\|void\| **audio_track_set_key_end_offset**(track_idx:
:ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`, offset:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Animation_method_audio_track_set_key_end_offset\>\`

Sets the end offset of the key identified by `key_idx`{.docutils
.literal} to value `offset`{.docutils .literal}. The
`track_idx`{.docutils .literal} must be the index of an Audio Track.

------------------------------------------------------------------------

\|void\| **audio_track_set_key_start_offset**(track_idx:
:ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`, offset:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Animation_method_audio_track_set_key_start_offset\>\`

Sets the start offset of the key identified by `key_idx`{.docutils
.literal} to value `offset`{.docutils .literal}. The
`track_idx`{.docutils .literal} must be the index of an Audio Track.

------------------------------------------------------------------------

\|void\| **audio_track_set_key_stream**(track_idx:
:ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`, stream:
:ref:\`Resource\<class_Resource\>\`)
:ref:\`🔗\<class_Animation_method_audio_track_set_key_stream\>\`

Sets the stream of the key identified by `key_idx`{.docutils .literal}
to value `stream`{.docutils .literal}. The `track_idx`{.docutils
.literal} must be the index of an Audio Track.

------------------------------------------------------------------------

\|void\| **audio_track_set_use_blend**(track_idx:
:ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Animation_method_audio_track_set_use_blend\>\`

Sets whether the track will be blended with other animations. If
`true`{.docutils .literal}, the audio playback volume changes depending
on the blend value.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**bezier_track_get_key_in_handle**(track_idx: :ref:\`int\<class_int\>\`,
key_idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_bezier_track_get_key_in_handle\>\`

Returns the in handle of the key identified by `key_idx`{.docutils
.literal}. The `track_idx`{.docutils .literal} must be the index of a
Bezier Track.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**bezier_track_get_key_out_handle**(track_idx:
:ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_bezier_track_get_key_out_handle\>\`

Returns the out handle of the key identified by `key_idx`{.docutils
.literal}. The `track_idx`{.docutils .literal} must be the index of a
Bezier Track.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **bezier_track_get_key_value**(track_idx:
:ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_bezier_track_get_key_value\>\`

Returns the value of the key identified by `key_idx`{.docutils
.literal}. The `track_idx`{.docutils .literal} must be the index of a
Bezier Track.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **bezier_track_insert_key**(track_idx:
:ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`, value:
:ref:\`float\<class_float\>\`, in_handle:
:ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0), out_handle:
:ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
:ref:\`🔗\<class_Animation_method_bezier_track_insert_key\>\`

Inserts a Bezier Track key at the given `time`{.docutils .literal} in
seconds. The `track_idx`{.docutils .literal} must be the index of a
Bezier Track.

`in_handle`{.docutils .literal} is the left-side weight of the added
Bezier curve point, `out_handle`{.docutils .literal} is the right-side
one, while `value`{.docutils .literal} is the actual value at this
point.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **bezier_track_interpolate**(track_idx:
:ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`)
\|const\| :ref:\`🔗\<class_Animation_method_bezier_track_interpolate\>\`

Returns the interpolated value at the given `time`{.docutils .literal}
(in seconds). The `track_idx`{.docutils .literal} must be the index of a
Bezier Track.

------------------------------------------------------------------------

\|void\| **bezier_track_set_key_in_handle**(track_idx:
:ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`,
in_handle: :ref:\`Vector2\<class_Vector2\>\`, balanced_value_time_ratio:
:ref:\`float\<class_float\>\` = 1.0)
:ref:\`🔗\<class_Animation_method_bezier_track_set_key_in_handle\>\`

Sets the in handle of the key identified by `key_idx`{.docutils
.literal} to value `in_handle`{.docutils .literal}. The
`track_idx`{.docutils .literal} must be the index of a Bezier Track.

------------------------------------------------------------------------

\|void\| **bezier_track_set_key_out_handle**(track_idx:
:ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`,
out_handle: :ref:\`Vector2\<class_Vector2\>\`,
balanced_value_time_ratio: :ref:\`float\<class_float\>\` = 1.0)
:ref:\`🔗\<class_Animation_method_bezier_track_set_key_out_handle\>\`

Sets the out handle of the key identified by `key_idx`{.docutils
.literal} to value `out_handle`{.docutils .literal}. The
`track_idx`{.docutils .literal} must be the index of a Bezier Track.

------------------------------------------------------------------------

\|void\| **bezier_track_set_key_value**(track_idx:
:ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`, value:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Animation_method_bezier_track_set_key_value\>\`

Sets the value of the key identified by `key_idx`{.docutils .literal} to
the given value. The `track_idx`{.docutils .literal} must be the index
of a Bezier Track.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **blend_shape_track_insert_key**(track_idx:
:ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`, amount:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Animation_method_blend_shape_track_insert_key\>\`

Inserts a key in a given blend shape track. Returns the key index.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\`
**blend_shape_track_interpolate**(track_idx: :ref:\`int\<class_int\>\`,
time_sec: :ref:\`float\<class_float\>\`, backward:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Animation_method_blend_shape_track_interpolate\>\`

Returns the interpolated blend shape value at the given time (in
seconds). The `track_idx`{.docutils .literal} must be the index of a
blend shape track.

------------------------------------------------------------------------

\|void\| **clear**() :ref:\`🔗\<class_Animation_method_clear\>\`

Clear the animation (clear all tracks and reset all).

------------------------------------------------------------------------

\|void\| **compress**(page_size: :ref:\`int\<class_int\>\` = 8192, fps:
:ref:\`int\<class_int\>\` = 120, split_tolerance:
:ref:\`float\<class_float\>\` = 4.0)
:ref:\`🔗\<class_Animation_method_compress\>\`

Compress the animation and all its tracks in-place. This will make
:ref:\`track_is_compressed()\<class_Animation_method_track_is_compressed\>\`
return `true`{.docutils .literal} once called on this **Animation**.
Compressed tracks require less memory to be played, and are designed to
be used for complex 3D animations (such as cutscenes) imported from
external 3D software. Compression is lossy, but the difference is
usually not noticeable in real world conditions.

**Note:** Compressed tracks have various limitations (such as not being
editable from the editor), so only use compressed animations if you
actually need them.

------------------------------------------------------------------------

\|void\| **copy_track**(track_idx: :ref:\`int\<class_int\>\`,
to_animation: :ref:\`Animation\<class_Animation\>\`)
:ref:\`🔗\<class_Animation_method_copy_track\>\`

Adds a new track to `to_animation`{.docutils .literal} that is a copy of
the given track from this animation.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **find_track**(path:
:ref:\`NodePath\<class_NodePath\>\`, type:
:ref:\`TrackType\<enum_Animation_TrackType\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_find_track\>\`

Returns the index of the specified track. If the track is not found,
return -1.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_marker_at_time**(time:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_get_marker_at_time\>\`

Returns the name of the marker located at the given time.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_marker_color**(name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_get_marker_color\>\`

Returns the given marker\'s color.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_marker_names**() \|const\|
:ref:\`🔗\<class_Animation_method_get_marker_names\>\`

Returns every marker in this Animation, sorted ascending by time.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_marker_time**(name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_get_marker_time\>\`

Returns the given marker\'s time.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_next_marker**(time:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_get_next_marker\>\`

Returns the closest marker that comes after the given time. If no such
marker exists, an empty string is returned.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_prev_marker**(time:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_get_prev_marker\>\`

Returns the closest marker that comes before the given time. If no such
marker exists, an empty string is returned.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_track_count**() \|const\|
:ref:\`🔗\<class_Animation_method_get_track_count\>\`

Returns the amount of tracks in the animation.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_marker**(name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_has_marker\>\`

Returns `true`{.docutils .literal} if this Animation contains a marker
with the given name.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\`
**method_track_get_name**(track_idx: :ref:\`int\<class_int\>\`, key_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_method_track_get_name\>\`

Returns the method name of a method track.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **method_track_get_params**(track_idx:
:ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_method_track_get_params\>\`

Returns the arguments values to be called on a method track for a given
key in a given track.

------------------------------------------------------------------------

\|void\| **optimize**(allowed_velocity_err:
:ref:\`float\<class_float\>\` = 0.01, allowed_angular_err:
:ref:\`float\<class_float\>\` = 0.01, precision:
:ref:\`int\<class_int\>\` = 3)
:ref:\`🔗\<class_Animation_method_optimize\>\`

Optimize the animation and all its tracks in-place. This will preserve
only as many keys as are necessary to keep the animation within the
specified bounds.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **position_track_insert_key**(track_idx:
:ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`,
position: :ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Animation_method_position_track_insert_key\>\`

Inserts a key in a given 3D position track. Returns the key index.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\`
**position_track_interpolate**(track_idx: :ref:\`int\<class_int\>\`,
time_sec: :ref:\`float\<class_float\>\`, backward:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Animation_method_position_track_interpolate\>\`

Returns the interpolated position value at the given time (in seconds).
The `track_idx`{.docutils .literal} must be the index of a 3D position
track.

------------------------------------------------------------------------

\|void\| **remove_marker**(name:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_Animation_method_remove_marker\>\`

Removes the marker with the given name from this Animation.

------------------------------------------------------------------------

\|void\| **remove_track**(track_idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Animation_method_remove_track\>\`

Removes a track by specifying the track index.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **rotation_track_insert_key**(track_idx:
:ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`,
rotation: :ref:\`Quaternion\<class_Quaternion\>\`)
:ref:\`🔗\<class_Animation_method_rotation_track_insert_key\>\`

Inserts a key in a given 3D rotation track. Returns the key index.

------------------------------------------------------------------------

:ref:\`Quaternion\<class_Quaternion\>\`
**rotation_track_interpolate**(track_idx: :ref:\`int\<class_int\>\`,
time_sec: :ref:\`float\<class_float\>\`, backward:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Animation_method_rotation_track_interpolate\>\`

Returns the interpolated rotation value at the given time (in seconds).
The `track_idx`{.docutils .literal} must be the index of a 3D rotation
track.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **scale_track_insert_key**(track_idx:
:ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`, scale:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_Animation_method_scale_track_insert_key\>\`

Inserts a key in a given 3D scale track. Returns the key index.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **scale_track_interpolate**(track_idx:
:ref:\`int\<class_int\>\`, time_sec: :ref:\`float\<class_float\>\`,
backward: :ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Animation_method_scale_track_interpolate\>\`

Returns the interpolated scale value at the given time (in seconds). The
`track_idx`{.docutils .literal} must be the index of a 3D scale track.

------------------------------------------------------------------------

\|void\| **set_marker_color**(name:
:ref:\`StringName\<class_StringName\>\`, color:
:ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_Animation_method_set_marker_color\>\`

Sets the given marker\'s color.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **track_find_key**(track_idx:
:ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`,
find_mode: :ref:\`FindMode\<enum_Animation_FindMode\>\` = 0, limit:
:ref:\`bool\<class_bool\>\` = false, backward:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Animation_method_track_find_key\>\`

Finds the key index by time in a given track. Optionally, only find it
if the approx/exact time is given.

If `limit`{.docutils .literal} is `true`{.docutils .literal}, it does
not return keys outside the animation range.

If `backward`{.docutils .literal} is `true`{.docutils .literal}, the
direction is reversed in methods that rely on one directional
processing.

For example, in case `find_mode`{.docutils .literal} is
:ref:\`FIND_MODE_NEAREST\<class_Animation_constant_FIND_MODE_NEAREST\>\`,
if there is no key in the current position just after seeked, the first
key found is retrieved by searching before the position, but if
`backward`{.docutils .literal} is `true`{.docutils .literal}, the first
key found is retrieved after the position.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**track_get_interpolation_loop_wrap**(track_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_track_get_interpolation_loop_wrap\>\`

Returns `true`{.docutils .literal} if the track at `track_idx`{.docutils
.literal} wraps the interpolation loop. New tracks wrap the
interpolation loop by default.

------------------------------------------------------------------------

:ref:\`InterpolationType\<enum_Animation_InterpolationType\>\`
**track_get_interpolation_type**(track_idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_Animation_method_track_get_interpolation_type\>\`

Returns the interpolation type of a given track.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **track_get_key_count**(track_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_track_get_key_count\>\`

Returns the number of keys in a given track.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **track_get_key_time**(track_idx:
:ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_track_get_key_time\>\`

Returns the time at which the key is located.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **track_get_key_transition**(track_idx:
:ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_track_get_key_transition\>\`

Returns the transition curve (easing) for a specific key (see the
built-in math function
:ref:\`@GlobalScope.ease()\<class_@GlobalScope_method_ease\>\`).

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **track_get_key_value**(track_idx:
:ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_track_get_key_value\>\`

Returns the value of a given key in a given track.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **track_get_path**(track_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_track_get_path\>\`

Gets the path of a track. For more information on the path format, see
:ref:\`track_set_path()\<class_Animation_method_track_set_path\>\`.

------------------------------------------------------------------------

:ref:\`TrackType\<enum_Animation_TrackType\>\`
**track_get_type**(track_idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_track_get_type\>\`

Gets the type of a track.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **track_insert_key**(track_idx:
:ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`, key:
:ref:\`Variant\<class_Variant\>\`, transition:
:ref:\`float\<class_float\>\` = 1)
:ref:\`🔗\<class_Animation_method_track_insert_key\>\`

Inserts a generic key in a given track. Returns the key index.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **track_is_compressed**(track_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_track_is_compressed\>\`

Returns `true`{.docutils .literal} if the track is compressed,
`false`{.docutils .literal} otherwise. See also
:ref:\`compress()\<class_Animation_method_compress\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **track_is_enabled**(track_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_track_is_enabled\>\`

Returns `true`{.docutils .literal} if the track at index
`track_idx`{.docutils .literal} is enabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **track_is_imported**(track_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Animation_method_track_is_imported\>\`

Returns `true`{.docutils .literal} if the given track is imported. Else,
return `false`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **track_move_down**(track_idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Animation_method_track_move_down\>\`

Moves a track down.

------------------------------------------------------------------------

\|void\| **track_move_to**(track_idx: :ref:\`int\<class_int\>\`, to_idx:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Animation_method_track_move_to\>\`

Changes the index position of track `track_idx`{.docutils .literal} to
the one defined in `to_idx`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **track_move_up**(track_idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Animation_method_track_move_up\>\`

Moves a track up.

------------------------------------------------------------------------

\|void\| **track_remove_key**(track_idx: :ref:\`int\<class_int\>\`,
key_idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Animation_method_track_remove_key\>\`

Removes a key by index in a given track.

------------------------------------------------------------------------

\|void\| **track_remove_key_at_time**(track_idx:
:ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Animation_method_track_remove_key_at_time\>\`

Removes a key at `time`{.docutils .literal} in a given track.

------------------------------------------------------------------------

\|void\| **track_set_enabled**(track_idx: :ref:\`int\<class_int\>\`,
enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Animation_method_track_set_enabled\>\`

Enables/disables the given track. Tracks are enabled by default.

------------------------------------------------------------------------

\|void\| **track_set_imported**(track_idx: :ref:\`int\<class_int\>\`,
imported: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Animation_method_track_set_imported\>\`

Sets the given track as imported or not.

------------------------------------------------------------------------

\|void\| **track_set_interpolation_loop_wrap**(track_idx:
:ref:\`int\<class_int\>\`, interpolation: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Animation_method_track_set_interpolation_loop_wrap\>\`

If `true`{.docutils .literal}, the track at `track_idx`{.docutils
.literal} wraps the interpolation loop.

------------------------------------------------------------------------

\|void\| **track_set_interpolation_type**(track_idx:
:ref:\`int\<class_int\>\`, interpolation:
:ref:\`InterpolationType\<enum_Animation_InterpolationType\>\`)
:ref:\`🔗\<class_Animation_method_track_set_interpolation_type\>\`

Sets the interpolation type of a given track.

------------------------------------------------------------------------

\|void\| **track_set_key_time**(track_idx: :ref:\`int\<class_int\>\`,
key_idx: :ref:\`int\<class_int\>\`, time: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Animation_method_track_set_key_time\>\`

Sets the time of an existing key.

------------------------------------------------------------------------

\|void\| **track_set_key_transition**(track_idx:
:ref:\`int\<class_int\>\`, key_idx: :ref:\`int\<class_int\>\`,
transition: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Animation_method_track_set_key_transition\>\`

Sets the transition curve (easing) for a specific key (see the built-in
math function
:ref:\`@GlobalScope.ease()\<class_@GlobalScope_method_ease\>\`).

------------------------------------------------------------------------

\|void\| **track_set_key_value**(track_idx: :ref:\`int\<class_int\>\`,
key: :ref:\`int\<class_int\>\`, value:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_Animation_method_track_set_key_value\>\`

Sets the value of an existing key.

------------------------------------------------------------------------

\|void\| **track_set_path**(track_idx: :ref:\`int\<class_int\>\`, path:
:ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_Animation_method_track_set_path\>\`

Sets the path of a track. Paths must be valid scene-tree paths to a node
and must be specified starting from the
:ref:\`AnimationMixer.root_node\<class_AnimationMixer_property_root_node\>\`
that will reproduce the animation. Tracks that control properties or
bones must append their name after the path, separated by
`":"`{.docutils .literal}.

For example, `"character/skeleton:ankle"`{.docutils .literal} or
`"character/mesh:transform/local"`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **track_swap**(track_idx: :ref:\`int\<class_int\>\`, with_idx:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Animation_method_track_swap\>\`

Swaps the track `track_idx`{.docutils .literal}\'s index position with
the track `with_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`UpdateMode\<enum_Animation_UpdateMode\>\`
**value_track_get_update_mode**(track_idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_Animation_method_value_track_get_update_mode\>\`

Returns the update mode of a value track.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **value_track_interpolate**(track_idx:
:ref:\`int\<class_int\>\`, time_sec: :ref:\`float\<class_float\>\`,
backward: :ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Animation_method_value_track_interpolate\>\`

Returns the interpolated value at the given time (in seconds). The
`track_idx`{.docutils .literal} must be the index of a value track.

A `backward`{.docutils .literal} mainly affects the direction of key
retrieval of the track with
:ref:\`UPDATE_DISCRETE\<class_Animation_constant_UPDATE_DISCRETE\>\`
converted by
:ref:\`AnimationMixer.ANIMATION_CALLBACK_MODE_DISCRETE_FORCE_CONTINUOUS\<class_AnimationMixer_constant_ANIMATION_CALLBACK_MODE_DISCRETE_FORCE_CONTINUOUS\>\`
to match the result with
:ref:\`track_find_key()\<class_Animation_method_track_find_key\>\`.

------------------------------------------------------------------------

\|void\| **value_track_set_update_mode**(track_idx:
:ref:\`int\<class_int\>\`, mode:
:ref:\`UpdateMode\<enum_Animation_UpdateMode\>\`)
:ref:\`🔗\<class_Animation_method_value_track_set_update_mode\>\`

Sets the update mode of a value track.
:::
::::::::::
:::::::::::
