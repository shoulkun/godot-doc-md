:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#animationplayer .section}
[]{#class-animationplayer}

# AnimationPlayer

**Inherits:** :ref:\`AnimationMixer\<class_AnimationMixer\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A node used for animation playback.

::: {#description .classref-introduction-group .section}
## Description

An animation player is used for general-purpose playback of animations.
It contains a dictionary of
:ref:\`AnimationLibrary\<class_AnimationLibrary\>\` resources and custom
blend times between animation transitions.

Some methods and properties use a single key to reference an animation
directly. These keys are formatted as the key for the library, followed
by a forward slash, then the key for the animation within the library,
for example `"movement/run"`{.docutils .literal}. If the library\'s key
is an empty string (known as the default library), the forward slash is
omitted, being the same key used by the library.

**AnimationPlayer** is better-suited than :ref:\`Tween\<class_Tween\>\`
for more complex animations, for example ones with non-trivial timings.
It can also be used over :ref:\`Tween\<class_Tween\>\` if the animation
track editor is more convenient than doing it in code.

Updating the target properties of animations occurs at the process
frame.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`2D Sprite animation \<../tutorials/2d/2d_sprite_animation\>\`
- :doc:\`Animation documentation index
  \<../tutorials/animation/index\>\`
- [Third Person Shooter (TPS)
  Demo](https://godotengine.org/asset-library/asset/2710){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------ ------------------------------------
  :ref:\`StringName\<class_StringName\>\`                :ref:\`assigned_animation\<class_AnimationPlayer_property_assigned_animation\>\`                                          
  :ref:\`StringName\<class_StringName\>\`                :ref:\`autoplay\<class_AnimationPlayer_property_autoplay\>\`                                                             `&""`{.docutils .literal}
  :ref:\`StringName\<class_StringName\>\`                :ref:\`current_animation\<class_AnimationPlayer_property_current_animation\>\`                                           `&""`{.docutils .literal}
  :ref:\`float\<class_float\>\`                          :ref:\`current_animation_length\<class_AnimationPlayer_property_current_animation_length\>\`                              
  :ref:\`float\<class_float\>\`                          :ref:\`current_animation_position\<class_AnimationPlayer_property_current_animation_position\>\`                          
  :ref:\`bool\<class_bool\>\`                            :ref:\`movie_quit_on_finish\<class_AnimationPlayer_property_movie_quit_on_finish\>\`                                     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                            :ref:\`playback_auto_capture\<class_AnimationPlayer_property_playback_auto_capture\>\`                                   `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`                          :ref:\`playback_auto_capture_duration\<class_AnimationPlayer_property_playback_auto_capture_duration\>\`                 [`-1.0`{.docutils .literal}](.pre)
  :ref:\`EaseType\<enum_Tween_EaseType\>\`               :ref:\`playback_auto_capture_ease_type\<class_AnimationPlayer_property_playback_auto_capture_ease_type\>\`               `0`{.docutils .literal}
  :ref:\`TransitionType\<enum_Tween_TransitionType\>\`   :ref:\`playback_auto_capture_transition_type\<class_AnimationPlayer_property_playback_auto_capture_transition_type\>\`   `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                          :ref:\`playback_default_blend_time\<class_AnimationPlayer_property_playback_default_blend_time\>\`                       `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                          :ref:\`speed_scale\<class_AnimationPlayer_property_speed_scale\>\`                                                       `1.0`{.docutils .literal}
  ------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------ ------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`StringName\<class_StringName\>\`                                              :ref:\`animation_get_next\<class_AnimationPlayer_method_animation_get_next\>\`(animation_from: :ref:\`StringName\<class_StringName\>\`) \|const\|
  \|void\|                                                                             :ref:\`animation_set_next\<class_AnimationPlayer_method_animation_set_next\>\`(animation_from: :ref:\`StringName\<class_StringName\>\`, animation_to: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                                             :ref:\`clear_queue\<class_AnimationPlayer_method_clear_queue\>\`()
  :ref:\`float\<class_float\>\`                                                        :ref:\`get_blend_time\<class_AnimationPlayer_method_get_blend_time\>\`(animation_from: :ref:\`StringName\<class_StringName\>\`, animation_to: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`AnimationMethodCallMode\<enum_AnimationPlayer_AnimationMethodCallMode\>\`     :ref:\`get_method_call_mode\<class_AnimationPlayer_method_get_method_call_mode\>\`() \|const\|
  :ref:\`float\<class_float\>\`                                                        :ref:\`get_playing_speed\<class_AnimationPlayer_method_get_playing_speed\>\`() \|const\|
  :ref:\`AnimationProcessCallback\<enum_AnimationPlayer_AnimationProcessCallback\>\`   :ref:\`get_process_callback\<class_AnimationPlayer_method_get_process_callback\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]             :ref:\`get_queue\<class_AnimationPlayer_method_get_queue\>\`()
  :ref:\`NodePath\<class_NodePath\>\`                                                  :ref:\`get_root\<class_AnimationPlayer_method_get_root\>\`() \|const\|
  :ref:\`float\<class_float\>\`                                                        :ref:\`get_section_end_time\<class_AnimationPlayer_method_get_section_end_time\>\`() \|const\|
  :ref:\`float\<class_float\>\`                                                        :ref:\`get_section_start_time\<class_AnimationPlayer_method_get_section_start_time\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                          :ref:\`has_section\<class_AnimationPlayer_method_has_section\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                          :ref:\`is_animation_active\<class_AnimationPlayer_method_is_animation_active\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                          :ref:\`is_playing\<class_AnimationPlayer_method_is_playing\>\`() \|const\|
  \|void\|                                                                             :ref:\`pause\<class_AnimationPlayer_method_pause\>\`()
  \|void\|                                                                             :ref:\`play\<class_AnimationPlayer_method_play\>\`(name: :ref:\`StringName\<class_StringName\>\` = &\"\", custom_blend: :ref:\`float\<class_float\>\` = -1, custom_speed: :ref:\`float\<class_float\>\` = 1.0, from_end: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                                             :ref:\`play_backwards\<class_AnimationPlayer_method_play_backwards\>\`(name: :ref:\`StringName\<class_StringName\>\` = &\"\", custom_blend: :ref:\`float\<class_float\>\` = -1)
  \|void\|                                                                             :ref:\`play_section\<class_AnimationPlayer_method_play_section\>\`(name: :ref:\`StringName\<class_StringName\>\` = &\"\", start_time: :ref:\`float\<class_float\>\` = -1, end_time: :ref:\`float\<class_float\>\` = -1, custom_blend: :ref:\`float\<class_float\>\` = -1, custom_speed: :ref:\`float\<class_float\>\` = 1.0, from_end: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                                             :ref:\`play_section_backwards\<class_AnimationPlayer_method_play_section_backwards\>\`(name: :ref:\`StringName\<class_StringName\>\` = &\"\", start_time: :ref:\`float\<class_float\>\` = -1, end_time: :ref:\`float\<class_float\>\` = -1, custom_blend: :ref:\`float\<class_float\>\` = -1)
  \|void\|                                                                             :ref:\`play_section_with_markers\<class_AnimationPlayer_method_play_section_with_markers\>\`(name: :ref:\`StringName\<class_StringName\>\` = &\"\", start_marker: :ref:\`StringName\<class_StringName\>\` = &\"\", end_marker: :ref:\`StringName\<class_StringName\>\` = &\"\", custom_blend: :ref:\`float\<class_float\>\` = -1, custom_speed: :ref:\`float\<class_float\>\` = 1.0, from_end: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                                             :ref:\`play_section_with_markers_backwards\<class_AnimationPlayer_method_play_section_with_markers_backwards\>\`(name: :ref:\`StringName\<class_StringName\>\` = &\"\", start_marker: :ref:\`StringName\<class_StringName\>\` = &\"\", end_marker: :ref:\`StringName\<class_StringName\>\` = &\"\", custom_blend: :ref:\`float\<class_float\>\` = -1)
  \|void\|                                                                             :ref:\`play_with_capture\<class_AnimationPlayer_method_play_with_capture\>\`(name: :ref:\`StringName\<class_StringName\>\` = &\"\", duration: :ref:\`float\<class_float\>\` = -1.0, custom_blend: :ref:\`float\<class_float\>\` = -1, custom_speed: :ref:\`float\<class_float\>\` = 1.0, from_end: :ref:\`bool\<class_bool\>\` = false, trans_type: :ref:\`TransitionType\<enum_Tween_TransitionType\>\` = 0, ease_type: :ref:\`EaseType\<enum_Tween_EaseType\>\` = 0)
  \|void\|                                                                             :ref:\`queue\<class_AnimationPlayer_method_queue\>\`(name: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                                             :ref:\`reset_section\<class_AnimationPlayer_method_reset_section\>\`()
  \|void\|                                                                             :ref:\`seek\<class_AnimationPlayer_method_seek\>\`(seconds: :ref:\`float\<class_float\>\`, update: :ref:\`bool\<class_bool\>\` = false, update_only: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                                             :ref:\`set_blend_time\<class_AnimationPlayer_method_set_blend_time\>\`(animation_from: :ref:\`StringName\<class_StringName\>\`, animation_to: :ref:\`StringName\<class_StringName\>\`, sec: :ref:\`float\<class_float\>\`)
  \|void\|                                                                             :ref:\`set_method_call_mode\<class_AnimationPlayer_method_set_method_call_mode\>\`(mode: :ref:\`AnimationMethodCallMode\<enum_AnimationPlayer_AnimationMethodCallMode\>\`)
  \|void\|                                                                             :ref:\`set_process_callback\<class_AnimationPlayer_method_set_process_callback\>\`(mode: :ref:\`AnimationProcessCallback\<enum_AnimationPlayer_AnimationProcessCallback\>\`)
  \|void\|                                                                             :ref:\`set_root\<class_AnimationPlayer_method_set_root\>\`(path: :ref:\`NodePath\<class_NodePath\>\`)
  \|void\|                                                                             :ref:\`set_section\<class_AnimationPlayer_method_set_section\>\`(start_time: :ref:\`float\<class_float\>\` = -1, end_time: :ref:\`float\<class_float\>\` = -1)
  \|void\|                                                                             :ref:\`set_section_with_markers\<class_AnimationPlayer_method_set_section_with_markers\>\`(start_marker: :ref:\`StringName\<class_StringName\>\` = &\"\", end_marker: :ref:\`StringName\<class_StringName\>\` = &\"\")
  \|void\|                                                                             :ref:\`stop\<class_AnimationPlayer_method_stop\>\`(keep_state: :ref:\`bool\<class_bool\>\` = false)
  ------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**animation_changed**(old_name: :ref:\`StringName\<class_StringName\>\`,
new_name: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_AnimationPlayer_signal_animation_changed\>\`

Emitted when a queued animation plays after the previous animation
finished. See also
:ref:\`queue()\<class_AnimationPlayer_method_queue\>\`.

**Note:** The signal is not emitted when the animation is changed via
:ref:\`play()\<class_AnimationPlayer_method_play\>\` or by an
:ref:\`AnimationTree\<class_AnimationTree\>\`.

------------------------------------------------------------------------

**current_animation_changed**(name:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_AnimationPlayer_signal_current_animation_changed\>\`

Emitted when
:ref:\`current_animation\<class_AnimationPlayer_property_current_animation\>\`
changes.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **AnimationProcessCallback**:
:ref:\`🔗\<enum_AnimationPlayer_AnimationProcessCallback\>\`

:ref:\`AnimationProcessCallback\<enum_AnimationPlayer_AnimationProcessCallback\>\`
**ANIMATION_PROCESS_PHYSICS** = `0`{.docutils .literal}

**Deprecated:** See
:ref:\`AnimationMixer.ANIMATION_CALLBACK_MODE_PROCESS_PHYSICS\<class_AnimationMixer_constant_ANIMATION_CALLBACK_MODE_PROCESS_PHYSICS\>\`.

:ref:\`AnimationProcessCallback\<enum_AnimationPlayer_AnimationProcessCallback\>\`
**ANIMATION_PROCESS_IDLE** = `1`{.docutils .literal}

**Deprecated:** See
:ref:\`AnimationMixer.ANIMATION_CALLBACK_MODE_PROCESS_IDLE\<class_AnimationMixer_constant_ANIMATION_CALLBACK_MODE_PROCESS_IDLE\>\`.

:ref:\`AnimationProcessCallback\<enum_AnimationPlayer_AnimationProcessCallback\>\`
**ANIMATION_PROCESS_MANUAL** = `2`{.docutils .literal}

**Deprecated:** See
:ref:\`AnimationMixer.ANIMATION_CALLBACK_MODE_PROCESS_MANUAL\<class_AnimationMixer_constant_ANIMATION_CALLBACK_MODE_PROCESS_MANUAL\>\`.

------------------------------------------------------------------------

enum **AnimationMethodCallMode**:
:ref:\`🔗\<enum_AnimationPlayer_AnimationMethodCallMode\>\`

:ref:\`AnimationMethodCallMode\<enum_AnimationPlayer_AnimationMethodCallMode\>\`
**ANIMATION_METHOD_CALL_DEFERRED** = `0`{.docutils .literal}

**Deprecated:** See
:ref:\`AnimationMixer.ANIMATION_CALLBACK_MODE_METHOD_DEFERRED\<class_AnimationMixer_constant_ANIMATION_CALLBACK_MODE_METHOD_DEFERRED\>\`.

:ref:\`AnimationMethodCallMode\<enum_AnimationPlayer_AnimationMethodCallMode\>\`
**ANIMATION_METHOD_CALL_IMMEDIATE** = `1`{.docutils .literal}

**Deprecated:** See
:ref:\`AnimationMixer.ANIMATION_CALLBACK_MODE_METHOD_IMMEDIATE\<class_AnimationMixer_constant_ANIMATION_CALLBACK_MODE_METHOD_IMMEDIATE\>\`.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`StringName\<class_StringName\>\` **assigned_animation**
:ref:\`🔗\<class_AnimationPlayer_property_assigned_animation\>\`

- \|void\| **set_assigned_animation**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_assigned_animation**()

If playing, the current animation\'s key, otherwise, the animation last
played. When set, this changes the animation, but will not play it
unless already playing. See also
:ref:\`current_animation\<class_AnimationPlayer_property_current_animation\>\`.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **autoplay** = `&""`{.docutils
.literal} :ref:\`🔗\<class_AnimationPlayer_property_autoplay\>\`

- \|void\| **set_autoplay**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_autoplay**()

The key of the animation to play when the scene loads.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **current_animation** =
`&""`{.docutils .literal}
:ref:\`🔗\<class_AnimationPlayer_property_current_animation\>\`

- \|void\| **set_current_animation**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_current_animation**()

The key of the currently playing animation. If no animation is playing,
the property\'s value is an empty string. Changing this value does not
restart the animation. See
:ref:\`play()\<class_AnimationPlayer_method_play\>\` for more
information on playing animations.

**Note:** While this property appears in the Inspector, it\'s not meant
to be edited, and it\'s not saved in the scene. This property is mainly
used to get the currently playing animation, and internally for
animation playback tracks. For more information, see
:ref:\`Animation\<class_Animation\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **current_animation_length**
:ref:\`🔗\<class_AnimationPlayer_property_current_animation_length\>\`

- :ref:\`float\<class_float\>\` **get_current_animation_length**()

The length (in seconds) of the currently playing animation.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **current_animation_position**
:ref:\`🔗\<class_AnimationPlayer_property_current_animation_position\>\`

- :ref:\`float\<class_float\>\` **get_current_animation_position**()

The position (in seconds) of the currently playing animation.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **movie_quit_on_finish** = `false`{.docutils
.literal}
:ref:\`🔗\<class_AnimationPlayer_property_movie_quit_on_finish\>\`

- \|void\| **set_movie_quit_on_finish_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_movie_quit_on_finish_enabled**()

If `true`{.docutils .literal} and the engine is running in Movie Maker
mode (see :ref:\`MovieWriter\<class_MovieWriter\>\`), exits the engine
with :ref:\`SceneTree.quit()\<class_SceneTree_method_quit\>\` as soon as
an animation is done playing in this **AnimationPlayer**. A message is
printed when the engine quits for this reason.

**Note:** This obeys the same logic as the
:ref:\`AnimationMixer.animation_finished\<class_AnimationMixer_signal_animation_finished\>\`
signal, so it will not quit the engine if the animation is set to be
looping.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **playback_auto_capture** = `true`{.docutils
.literal}
:ref:\`🔗\<class_AnimationPlayer_property_playback_auto_capture\>\`

- \|void\| **set_auto_capture**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_auto_capture**()

If `true`{.docutils .literal}, performs
:ref:\`AnimationMixer.capture()\<class_AnimationMixer_method_capture\>\`
before playback automatically. This means just
:ref:\`play_with_capture()\<class_AnimationPlayer_method_play_with_capture\>\`
is executed with default arguments instead of
:ref:\`play()\<class_AnimationPlayer_method_play\>\`.

**Note:** Capture interpolation is only performed if the animation
contains a capture track. See also
:ref:\`Animation.UPDATE_CAPTURE\<class_Animation_constant_UPDATE_CAPTURE\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **playback_auto_capture_duration** =
[`-1.0`{.docutils .literal}](.pre)
:ref:\`🔗\<class_AnimationPlayer_property_playback_auto_capture_duration\>\`

- \|void\| **set_auto_capture_duration**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_auto_capture_duration**()

See also
:ref:\`play_with_capture()\<class_AnimationPlayer_method_play_with_capture\>\`
and
:ref:\`AnimationMixer.capture()\<class_AnimationMixer_method_capture\>\`.

If
:ref:\`playback_auto_capture_duration\<class_AnimationPlayer_property_playback_auto_capture_duration\>\`
is negative value, the duration is set to the interval between the
current position and the first key.

------------------------------------------------------------------------

:ref:\`EaseType\<enum_Tween_EaseType\>\`
**playback_auto_capture_ease_type** = `0`{.docutils .literal}
:ref:\`🔗\<class_AnimationPlayer_property_playback_auto_capture_ease_type\>\`

- \|void\| **set_auto_capture_ease_type**(value:
  :ref:\`EaseType\<enum_Tween_EaseType\>\`)
- :ref:\`EaseType\<enum_Tween_EaseType\>\`
  **get_auto_capture_ease_type**()

The ease type of the capture interpolation. See also
:ref:\`EaseType\<enum_Tween_EaseType\>\`.

------------------------------------------------------------------------

:ref:\`TransitionType\<enum_Tween_TransitionType\>\`
**playback_auto_capture_transition_type** = `0`{.docutils .literal}
:ref:\`🔗\<class_AnimationPlayer_property_playback_auto_capture_transition_type\>\`

- \|void\| **set_auto_capture_transition_type**(value:
  :ref:\`TransitionType\<enum_Tween_TransitionType\>\`)
- :ref:\`TransitionType\<enum_Tween_TransitionType\>\`
  **get_auto_capture_transition_type**()

The transition type of the capture interpolation. See also
:ref:\`TransitionType\<enum_Tween_TransitionType\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **playback_default_blend_time** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_AnimationPlayer_property_playback_default_blend_time\>\`

- \|void\| **set_default_blend_time**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_default_blend_time**()

The default time in which to blend animations. Ranges from 0 to 4096
with 0.01 precision.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **speed_scale** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_AnimationPlayer_property_speed_scale\>\`

- \|void\| **set_speed_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_speed_scale**()

The speed scaling ratio. For example, if this value is `1`{.docutils
.literal}, then the animation plays at normal speed. If it\'s
`0.5`{.docutils .literal}, then it plays at half speed. If it\'s
`2`{.docutils .literal}, then it plays at double speed.

If set to a negative value, the animation is played in reverse. If set
to `0`{.docutils .literal}, the animation will not advance.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`StringName\<class_StringName\>\`
**animation_get_next**(animation_from:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_AnimationPlayer_method_animation_get_next\>\`

Returns the key of the animation which is queued to play after the
`animation_from`{.docutils .literal} animation.

------------------------------------------------------------------------

\|void\| **animation_set_next**(animation_from:
:ref:\`StringName\<class_StringName\>\`, animation_to:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_AnimationPlayer_method_animation_set_next\>\`

Triggers the `animation_to`{.docutils .literal} animation when the
`animation_from`{.docutils .literal} animation completes.

------------------------------------------------------------------------

\|void\| **clear_queue**()
:ref:\`🔗\<class_AnimationPlayer_method_clear_queue\>\`

Clears all queued, unplayed animations.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_blend_time**(animation_from:
:ref:\`StringName\<class_StringName\>\`, animation_to:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_AnimationPlayer_method_get_blend_time\>\`

Returns the blend time (in seconds) between two animations, referenced
by their keys.

------------------------------------------------------------------------

:ref:\`AnimationMethodCallMode\<enum_AnimationPlayer_AnimationMethodCallMode\>\`
**get_method_call_mode**() \|const\|
:ref:\`🔗\<class_AnimationPlayer_method_get_method_call_mode\>\`

**Deprecated:** Use
:ref:\`AnimationMixer.callback_mode_method\<class_AnimationMixer_property_callback_mode_method\>\`
instead.

Returns the call mode used for \"Call Method\" tracks.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_playing_speed**() \|const\|
:ref:\`🔗\<class_AnimationPlayer_method_get_playing_speed\>\`

Returns the actual playing speed of current animation or `0`{.docutils
.literal} if not playing. This speed is the
:ref:\`speed_scale\<class_AnimationPlayer_property_speed_scale\>\`
property multiplied by `custom_speed`{.docutils .literal} argument
specified when calling the
:ref:\`play()\<class_AnimationPlayer_method_play\>\` method.

Returns a negative value if the current animation is playing backwards.

------------------------------------------------------------------------

:ref:\`AnimationProcessCallback\<enum_AnimationPlayer_AnimationProcessCallback\>\`
**get_process_callback**() \|const\|
:ref:\`🔗\<class_AnimationPlayer_method_get_process_callback\>\`

**Deprecated:** Use
:ref:\`AnimationMixer.callback_mode_process\<class_AnimationMixer_property_callback_mode_process\>\`
instead.

Returns the process notification in which to update animations.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]
**get_queue**() :ref:\`🔗\<class_AnimationPlayer_method_get_queue\>\`

Returns a list of the animation keys that are currently queued to play.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **get_root**() \|const\|
:ref:\`🔗\<class_AnimationPlayer_method_get_root\>\`

**Deprecated:** Use
:ref:\`AnimationMixer.root_node\<class_AnimationMixer_property_root_node\>\`
instead.

Returns the node which node path references will travel from.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_section_end_time**() \|const\|
:ref:\`🔗\<class_AnimationPlayer_method_get_section_end_time\>\`

Returns the end time of the section currently being played.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_section_start_time**() \|const\|
:ref:\`🔗\<class_AnimationPlayer_method_get_section_start_time\>\`

Returns the start time of the section currently being played.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_section**() \|const\|
:ref:\`🔗\<class_AnimationPlayer_method_has_section\>\`

Returns `true`{.docutils .literal} if an animation is currently playing
with a section.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_animation_active**() \|const\|
:ref:\`🔗\<class_AnimationPlayer_method_is_animation_active\>\`

Returns `true`{.docutils .literal} if the an animation is currently
active. An animation is active if it was played by calling
:ref:\`play()\<class_AnimationPlayer_method_play\>\` and was not
finished yet, or was stopped by calling
:ref:\`stop()\<class_AnimationPlayer_method_stop\>\`.

This can be used to check whether an animation is currently paused or
stopped.

``` literal-block

var is_paused = not is_playing() and is_animation_active()
var is_stopped = not is_playing() and not is_animation_active()
```

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_playing**() \|const\|
:ref:\`🔗\<class_AnimationPlayer_method_is_playing\>\`

Returns `true`{.docutils .literal} if an animation is currently playing
(even if
:ref:\`speed_scale\<class_AnimationPlayer_property_speed_scale\>\`
and/or `custom_speed`{.docutils .literal} are `0`{.docutils .literal}).

------------------------------------------------------------------------

\|void\| **pause**() :ref:\`🔗\<class_AnimationPlayer_method_pause\>\`

Pauses the currently playing animation. The
:ref:\`current_animation_position\<class_AnimationPlayer_property_current_animation_position\>\`
will be kept and calling
:ref:\`play()\<class_AnimationPlayer_method_play\>\` or
:ref:\`play_backwards()\<class_AnimationPlayer_method_play_backwards\>\`
without arguments or with the same animation name as
:ref:\`assigned_animation\<class_AnimationPlayer_property_assigned_animation\>\`
will resume the animation.

See also :ref:\`stop()\<class_AnimationPlayer_method_stop\>\`.

------------------------------------------------------------------------

\|void\| **play**(name: :ref:\`StringName\<class_StringName\>\` = &\"\",
custom_blend: :ref:\`float\<class_float\>\` = -1, custom_speed:
:ref:\`float\<class_float\>\` = 1.0, from_end:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_AnimationPlayer_method_play\>\`

Plays the animation with key `name`{.docutils .literal}. Custom blend
times and speed can be set.

The `from_end`{.docutils .literal} option only affects when switching to
a new animation track, or if the same track but at the start or end. It
does not affect resuming playback that was paused in the middle of an
animation. If `custom_speed`{.docutils .literal} is negative and
`from_end`{.docutils .literal} is `true`{.docutils .literal}, the
animation will play backwards (which is equivalent to calling
:ref:\`play_backwards()\<class_AnimationPlayer_method_play_backwards\>\`).

The **AnimationPlayer** keeps track of its current or last played
animation with
:ref:\`assigned_animation\<class_AnimationPlayer_property_assigned_animation\>\`.
If this method is called with that same animation `name`{.docutils
.literal}, or with no `name`{.docutils .literal} parameter, the assigned
animation will resume playing if it was paused.

**Note:** The animation will be updated the next time the
**AnimationPlayer** is processed. If other variables are updated at the
same time this is called, they may be updated too early. To perform the
update immediately, call `advance(0)`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **play_backwards**(name:
:ref:\`StringName\<class_StringName\>\` = &\"\", custom_blend:
:ref:\`float\<class_float\>\` = -1)
:ref:\`🔗\<class_AnimationPlayer_method_play_backwards\>\`

Plays the animation with key `name`{.docutils .literal} in reverse.

This method is a shorthand for
:ref:\`play()\<class_AnimationPlayer_method_play\>\` with
`custom_speed = `{.docutils .literal}[`-1.0`{.docutils .literal}](.pre)
and `from_end = true`{.docutils .literal}, so see its description for
more information.

------------------------------------------------------------------------

\|void\| **play_section**(name: :ref:\`StringName\<class_StringName\>\`
= &\"\", start_time: :ref:\`float\<class_float\>\` = -1, end_time:
:ref:\`float\<class_float\>\` = -1, custom_blend:
:ref:\`float\<class_float\>\` = -1, custom_speed:
:ref:\`float\<class_float\>\` = 1.0, from_end:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_AnimationPlayer_method_play_section\>\`

Plays the animation with key `name`{.docutils .literal} and the section
starting from `start_time`{.docutils .literal} and ending on
`end_time`{.docutils .literal}. See also
:ref:\`play()\<class_AnimationPlayer_method_play\>\`.

Setting `start_time`{.docutils .literal} to a value outside the range of
the animation means the start of the animation will be used instead, and
setting `end_time`{.docutils .literal} to a value outside the range of
the animation means the end of the animation will be used instead.
`start_time`{.docutils .literal} cannot be equal to `end_time`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **play_section_backwards**(name:
:ref:\`StringName\<class_StringName\>\` = &\"\", start_time:
:ref:\`float\<class_float\>\` = -1, end_time:
:ref:\`float\<class_float\>\` = -1, custom_blend:
:ref:\`float\<class_float\>\` = -1)
:ref:\`🔗\<class_AnimationPlayer_method_play_section_backwards\>\`

Plays the animation with key `name`{.docutils .literal} and the section
starting from `start_time`{.docutils .literal} and ending on
`end_time`{.docutils .literal} in reverse.

This method is a shorthand for
:ref:\`play_section()\<class_AnimationPlayer_method_play_section\>\`
with `custom_speed = `{.docutils .literal}[`-1.0`{.docutils
.literal}](.pre) and `from_end = true`{.docutils .literal}, see its
description for more information.

------------------------------------------------------------------------

\|void\| **play_section_with_markers**(name:
:ref:\`StringName\<class_StringName\>\` = &\"\", start_marker:
:ref:\`StringName\<class_StringName\>\` = &\"\", end_marker:
:ref:\`StringName\<class_StringName\>\` = &\"\", custom_blend:
:ref:\`float\<class_float\>\` = -1, custom_speed:
:ref:\`float\<class_float\>\` = 1.0, from_end:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_AnimationPlayer_method_play_section_with_markers\>\`

Plays the animation with key `name`{.docutils .literal} and the section
starting from `start_marker`{.docutils .literal} and ending on
`end_marker`{.docutils .literal}.

If the start marker is empty, the section starts from the beginning of
the animation. If the end marker is empty, the section ends on the end
of the animation. See also
:ref:\`play()\<class_AnimationPlayer_method_play\>\`.

------------------------------------------------------------------------

\|void\| **play_section_with_markers_backwards**(name:
:ref:\`StringName\<class_StringName\>\` = &\"\", start_marker:
:ref:\`StringName\<class_StringName\>\` = &\"\", end_marker:
:ref:\`StringName\<class_StringName\>\` = &\"\", custom_blend:
:ref:\`float\<class_float\>\` = -1)
:ref:\`🔗\<class_AnimationPlayer_method_play_section_with_markers_backwards\>\`

Plays the animation with key `name`{.docutils .literal} and the section
starting from `start_marker`{.docutils .literal} and ending on
`end_marker`{.docutils .literal} in reverse.

This method is a shorthand for
:ref:\`play_section_with_markers()\<class_AnimationPlayer_method_play_section_with_markers\>\`
with `custom_speed = `{.docutils .literal}[`-1.0`{.docutils
.literal}](.pre) and `from_end = true`{.docutils .literal}, see its
description for more information.

------------------------------------------------------------------------

\|void\| **play_with_capture**(name:
:ref:\`StringName\<class_StringName\>\` = &\"\", duration:
:ref:\`float\<class_float\>\` = -1.0, custom_blend:
:ref:\`float\<class_float\>\` = -1, custom_speed:
:ref:\`float\<class_float\>\` = 1.0, from_end:
:ref:\`bool\<class_bool\>\` = false, trans_type:
:ref:\`TransitionType\<enum_Tween_TransitionType\>\` = 0, ease_type:
:ref:\`EaseType\<enum_Tween_EaseType\>\` = 0)
:ref:\`🔗\<class_AnimationPlayer_method_play_with_capture\>\`

See also
:ref:\`AnimationMixer.capture()\<class_AnimationMixer_method_capture\>\`.

You can use this method to use more detailed options for capture than
those performed by
:ref:\`playback_auto_capture\<class_AnimationPlayer_property_playback_auto_capture\>\`.
When
:ref:\`playback_auto_capture\<class_AnimationPlayer_property_playback_auto_capture\>\`
is `false`{.docutils .literal}, this method is almost the same as the
following:

``` literal-block

capture(name, duration, trans_type, ease_type)
play(name, custom_blend, custom_speed, from_end)
```

If `name`{.docutils .literal} is blank, it specifies
:ref:\`assigned_animation\<class_AnimationPlayer_property_assigned_animation\>\`.

If `duration`{.docutils .literal} is a negative value, the duration is
set to the interval between the current position and the first key, when
`from_end`{.docutils .literal} is `true`{.docutils .literal}, uses the
interval between the current position and the last key instead.

**Note:** The `duration`{.docutils .literal} takes
:ref:\`speed_scale\<class_AnimationPlayer_property_speed_scale\>\` into
account, but `custom_speed`{.docutils .literal} does not, because the
capture cache is interpolated with the blend result and the result may
contain multiple animations.

------------------------------------------------------------------------

\|void\| **queue**(name: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_AnimationPlayer_method_queue\>\`

Queues an animation for playback once the current animation and all
previously queued animations are done.

**Note:** If a looped animation is currently playing, the queued
animation will never play unless the looped animation is stopped
somehow.

------------------------------------------------------------------------

\|void\| **reset_section**()
:ref:\`🔗\<class_AnimationPlayer_method_reset_section\>\`

Resets the current section. Does nothing if a section has not been set.

------------------------------------------------------------------------

\|void\| **seek**(seconds: :ref:\`float\<class_float\>\`, update:
:ref:\`bool\<class_bool\>\` = false, update_only:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_AnimationPlayer_method_seek\>\`

Seeks the animation to the `seconds`{.docutils .literal} point in time
(in seconds). If `update`{.docutils .literal} is `true`{.docutils
.literal}, the animation updates too, otherwise it updates at process
time. Events between the current frame and `seconds`{.docutils .literal}
are skipped.

If `update_only`{.docutils .literal} is `true`{.docutils .literal}, the
method / audio / animation playback tracks will not be processed.

**Note:** Seeking to the end of the animation doesn\'t emit
:ref:\`AnimationMixer.animation_finished\<class_AnimationMixer_signal_animation_finished\>\`.
If you want to skip animation and emit the signal, use
:ref:\`AnimationMixer.advance()\<class_AnimationMixer_method_advance\>\`.

------------------------------------------------------------------------

\|void\| **set_blend_time**(animation_from:
:ref:\`StringName\<class_StringName\>\`, animation_to:
:ref:\`StringName\<class_StringName\>\`, sec:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_AnimationPlayer_method_set_blend_time\>\`

Specifies a blend time (in seconds) between two animations, referenced
by their keys.

------------------------------------------------------------------------

\|void\| **set_method_call_mode**(mode:
:ref:\`AnimationMethodCallMode\<enum_AnimationPlayer_AnimationMethodCallMode\>\`)
:ref:\`🔗\<class_AnimationPlayer_method_set_method_call_mode\>\`

**Deprecated:** Use
:ref:\`AnimationMixer.callback_mode_method\<class_AnimationMixer_property_callback_mode_method\>\`
instead.

Sets the call mode used for \"Call Method\" tracks.

------------------------------------------------------------------------

\|void\| **set_process_callback**(mode:
:ref:\`AnimationProcessCallback\<enum_AnimationPlayer_AnimationProcessCallback\>\`)
:ref:\`🔗\<class_AnimationPlayer_method_set_process_callback\>\`

**Deprecated:** Use
:ref:\`AnimationMixer.callback_mode_process\<class_AnimationMixer_property_callback_mode_process\>\`
instead.

Sets the process notification in which to update animations.

------------------------------------------------------------------------

\|void\| **set_root**(path: :ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_AnimationPlayer_method_set_root\>\`

**Deprecated:** Use
:ref:\`AnimationMixer.root_node\<class_AnimationMixer_property_root_node\>\`
instead.

Sets the node which node path references will travel from.

------------------------------------------------------------------------

\|void\| **set_section**(start_time: :ref:\`float\<class_float\>\` = -1,
end_time: :ref:\`float\<class_float\>\` = -1)
:ref:\`🔗\<class_AnimationPlayer_method_set_section\>\`

Changes the start and end times of the section being played. The current
playback position will be clamped within the new section. See also
:ref:\`play_section()\<class_AnimationPlayer_method_play_section\>\`.

------------------------------------------------------------------------

\|void\| **set_section_with_markers**(start_marker:
:ref:\`StringName\<class_StringName\>\` = &\"\", end_marker:
:ref:\`StringName\<class_StringName\>\` = &\"\")
:ref:\`🔗\<class_AnimationPlayer_method_set_section_with_markers\>\`

Changes the start and end markers of the section being played. The
current playback position will be clamped within the new section. See
also
:ref:\`play_section_with_markers()\<class_AnimationPlayer_method_play_section_with_markers\>\`.

If the argument is empty, the section uses the beginning or end of the
animation. If both are empty, it means that the section is not set.

------------------------------------------------------------------------

\|void\| **stop**(keep_state: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_AnimationPlayer_method_stop\>\`

Stops the currently playing animation. The animation position is reset
to `0`{.docutils .literal} and the `custom_speed`{.docutils .literal} is
reset to `1.0`{.docutils .literal}. See also
:ref:\`pause()\<class_AnimationPlayer_method_pause\>\`.

If `keep_state`{.docutils .literal} is `true`{.docutils .literal}, the
animation state is not updated visually.

**Note:** The method / audio / animation playback tracks will not be
processed by this method.
:::
:::::::::::
::::::::::::
