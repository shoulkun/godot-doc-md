::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#animatedsprite3d .section}
[]{#class-animatedsprite3d}

# AnimatedSprite3D

**Inherits:** :ref:\`SpriteBase3D\<class_SpriteBase3D\>\` **\<**
:ref:\`GeometryInstance3D\<class_GeometryInstance3D\>\` **\<**
:ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

2D sprite node in 3D world, that can use multiple 2D textures for
animation.

::: {#description .classref-introduction-group .section}
## Description

**AnimatedSprite3D** is similar to the
:ref:\`Sprite3D\<class_Sprite3D\>\` node, except it carries multiple
textures as animation
:ref:\`sprite_frames\<class_AnimatedSprite3D_property_sprite_frames\>\`.
Animations are created using a
:ref:\`SpriteFrames\<class_SpriteFrames\>\` resource, which allows you
to import image files (or a folder containing said files) to provide the
animation frames for the sprite. The
:ref:\`SpriteFrames\<class_SpriteFrames\>\` resource can be configured
in the editor via the SpriteFrames bottom panel.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`2D Sprite animation (also applies to 3D)
  \<../tutorials/2d/2d_sprite_animation\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------- --------------------------------------------------------------------------- ----------------------------------
  :ref:\`StringName\<class_StringName\>\`       :ref:\`animation\<class_AnimatedSprite3D_property_animation\>\`             `&"default"`{.docutils .literal}
  :ref:\`String\<class_String\>\`               :ref:\`autoplay\<class_AnimatedSprite3D_property_autoplay\>\`               `""`{.docutils .literal}
  :ref:\`int\<class_int\>\`                     :ref:\`frame\<class_AnimatedSprite3D_property_frame\>\`                     `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                 :ref:\`frame_progress\<class_AnimatedSprite3D_property_frame_progress\>\`   `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                 :ref:\`speed_scale\<class_AnimatedSprite3D_property_speed_scale\>\`         `1.0`{.docutils .literal}
  :ref:\`SpriteFrames\<class_SpriteFrames\>\`   :ref:\`sprite_frames\<class_AnimatedSprite3D_property_sprite_frames\>\`      
  --------------------------------------------- --------------------------------------------------------------------------- ----------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`get_playing_speed\<class_AnimatedSprite3D_method_get_playing_speed\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`     :ref:\`is_playing\<class_AnimatedSprite3D_method_is_playing\>\`() \|const\|
  \|void\|                        :ref:\`pause\<class_AnimatedSprite3D_method_pause\>\`()
  \|void\|                        :ref:\`play\<class_AnimatedSprite3D_method_play\>\`(name: :ref:\`StringName\<class_StringName\>\` = &\"\", custom_speed: :ref:\`float\<class_float\>\` = 1.0, from_end: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                        :ref:\`play_backwards\<class_AnimatedSprite3D_method_play_backwards\>\`(name: :ref:\`StringName\<class_StringName\>\` = &\"\")
  \|void\|                        :ref:\`set_frame_and_progress\<class_AnimatedSprite3D_method_set_frame_and_progress\>\`(frame: :ref:\`int\<class_int\>\`, progress: :ref:\`float\<class_float\>\`)
  \|void\|                        :ref:\`stop\<class_AnimatedSprite3D_method_stop\>\`()
  ------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**animation_changed**()
:ref:\`🔗\<class_AnimatedSprite3D_signal_animation_changed\>\`

Emitted when
:ref:\`animation\<class_AnimatedSprite3D_property_animation\>\` changes.

------------------------------------------------------------------------

**animation_finished**()
:ref:\`🔗\<class_AnimatedSprite3D_signal_animation_finished\>\`

Emitted when the animation reaches the end, or the start if it is played
in reverse. When the animation finishes, it pauses the playback.

**Note:** This signal is not emitted if an animation is looping.

------------------------------------------------------------------------

**animation_looped**()
:ref:\`🔗\<class_AnimatedSprite3D_signal_animation_looped\>\`

Emitted when the animation loops.

------------------------------------------------------------------------

**frame_changed**()
:ref:\`🔗\<class_AnimatedSprite3D_signal_frame_changed\>\`

Emitted when :ref:\`frame\<class_AnimatedSprite3D_property_frame\>\`
changes.

------------------------------------------------------------------------

**sprite_frames_changed**()
:ref:\`🔗\<class_AnimatedSprite3D_signal_sprite_frames_changed\>\`

Emitted when
:ref:\`sprite_frames\<class_AnimatedSprite3D_property_sprite_frames\>\`
changes.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`StringName\<class_StringName\>\` **animation** =
`&"default"`{.docutils .literal}
:ref:\`🔗\<class_AnimatedSprite3D_property_animation\>\`

- \|void\| **set_animation**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_animation**()

The current animation from the
:ref:\`sprite_frames\<class_AnimatedSprite3D_property_sprite_frames\>\`
resource. If this value is changed, the
:ref:\`frame\<class_AnimatedSprite3D_property_frame\>\` counter and the
:ref:\`frame_progress\<class_AnimatedSprite3D_property_frame_progress\>\`
are reset.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **autoplay** = `""`{.docutils .literal}
:ref:\`🔗\<class_AnimatedSprite3D_property_autoplay\>\`

- \|void\| **set_autoplay**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_autoplay**()

The key of the animation to play when the scene loads.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **frame** = `0`{.docutils .literal}
:ref:\`🔗\<class_AnimatedSprite3D_property_frame\>\`

- \|void\| **set_frame**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_frame**()

The displayed animation frame\'s index. Setting this property also
resets
:ref:\`frame_progress\<class_AnimatedSprite3D_property_frame_progress\>\`.
If this is not desired, use
:ref:\`set_frame_and_progress()\<class_AnimatedSprite3D_method_set_frame_and_progress\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **frame_progress** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_AnimatedSprite3D_property_frame_progress\>\`

- \|void\| **set_frame_progress**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_frame_progress**()

The progress value between `0.0`{.docutils .literal} and `1.0`{.docutils
.literal} until the current frame transitions to the next frame. If the
animation is playing backwards, the value transitions from
`1.0`{.docutils .literal} to `0.0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **speed_scale** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_AnimatedSprite3D_property_speed_scale\>\`

- \|void\| **set_speed_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_speed_scale**()

The speed scaling ratio. For example, if this value is `1`{.docutils
.literal}, then the animation plays at normal speed. If it\'s
`0.5`{.docutils .literal}, then it plays at half speed. If it\'s
`2`{.docutils .literal}, then it plays at double speed.

If set to a negative value, the animation is played in reverse. If set
to `0`{.docutils .literal}, the animation will not advance.

------------------------------------------------------------------------

:ref:\`SpriteFrames\<class_SpriteFrames\>\` **sprite_frames**
:ref:\`🔗\<class_AnimatedSprite3D_property_sprite_frames\>\`

- \|void\| **set_sprite_frames**(value:
  :ref:\`SpriteFrames\<class_SpriteFrames\>\`)
- :ref:\`SpriteFrames\<class_SpriteFrames\>\` **get_sprite_frames**()

The :ref:\`SpriteFrames\<class_SpriteFrames\>\` resource containing the
animation(s). Allows you the option to load, edit, clear, make unique
and save the states of the :ref:\`SpriteFrames\<class_SpriteFrames\>\`
resource.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **get_playing_speed**() \|const\|
:ref:\`🔗\<class_AnimatedSprite3D_method_get_playing_speed\>\`

Returns the actual playing speed of current animation or `0`{.docutils
.literal} if not playing. This speed is the
:ref:\`speed_scale\<class_AnimatedSprite3D_property_speed_scale\>\`
property multiplied by `custom_speed`{.docutils .literal} argument
specified when calling the
:ref:\`play()\<class_AnimatedSprite3D_method_play\>\` method.

Returns a negative value if the current animation is playing backwards.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_playing**() \|const\|
:ref:\`🔗\<class_AnimatedSprite3D_method_is_playing\>\`

Returns `true`{.docutils .literal} if an animation is currently playing
(even if
:ref:\`speed_scale\<class_AnimatedSprite3D_property_speed_scale\>\`
and/or `custom_speed`{.docutils .literal} are `0`{.docutils .literal}).

------------------------------------------------------------------------

\|void\| **pause**() :ref:\`🔗\<class_AnimatedSprite3D_method_pause\>\`

Pauses the currently playing animation. The
:ref:\`frame\<class_AnimatedSprite3D_property_frame\>\` and
:ref:\`frame_progress\<class_AnimatedSprite3D_property_frame_progress\>\`
will be kept and calling
:ref:\`play()\<class_AnimatedSprite3D_method_play\>\` or
:ref:\`play_backwards()\<class_AnimatedSprite3D_method_play_backwards\>\`
without arguments will resume the animation from the current playback
position.

See also :ref:\`stop()\<class_AnimatedSprite3D_method_stop\>\`.

------------------------------------------------------------------------

\|void\| **play**(name: :ref:\`StringName\<class_StringName\>\` = &\"\",
custom_speed: :ref:\`float\<class_float\>\` = 1.0, from_end:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_AnimatedSprite3D_method_play\>\`

Plays the animation with key `name`{.docutils .literal}. If
`custom_speed`{.docutils .literal} is negative and `from_end`{.docutils
.literal} is `true`{.docutils .literal}, the animation will play
backwards (which is equivalent to calling
:ref:\`play_backwards()\<class_AnimatedSprite3D_method_play_backwards\>\`).

If this method is called with that same animation `name`{.docutils
.literal}, or with no `name`{.docutils .literal} parameter, the assigned
animation will resume playing if it was paused.

------------------------------------------------------------------------

\|void\| **play_backwards**(name:
:ref:\`StringName\<class_StringName\>\` = &\"\")
:ref:\`🔗\<class_AnimatedSprite3D_method_play_backwards\>\`

Plays the animation with key `name`{.docutils .literal} in reverse.

This method is a shorthand for
:ref:\`play()\<class_AnimatedSprite3D_method_play\>\` with
`custom_speed = `{.docutils .literal}[`-1.0`{.docutils .literal}](.pre)
and `from_end = true`{.docutils .literal}, so see its description for
more information.

------------------------------------------------------------------------

\|void\| **set_frame_and_progress**(frame: :ref:\`int\<class_int\>\`,
progress: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_AnimatedSprite3D_method_set_frame_and_progress\>\`

Sets :ref:\`frame\<class_AnimatedSprite3D_property_frame\>\` and
:ref:\`frame_progress\<class_AnimatedSprite3D_property_frame_progress\>\`
to the given values. Unlike setting
:ref:\`frame\<class_AnimatedSprite3D_property_frame\>\`, this method
does not reset the
:ref:\`frame_progress\<class_AnimatedSprite3D_property_frame_progress\>\`
to `0.0`{.docutils .literal} implicitly.

**Example:** Change the animation while keeping the same
:ref:\`frame\<class_AnimatedSprite3D_property_frame\>\` and
:ref:\`frame_progress\<class_AnimatedSprite3D_property_frame_progress\>\`:

------------------------------------------------------------------------

\|void\| **stop**() :ref:\`🔗\<class_AnimatedSprite3D_method_stop\>\`

Stops the currently playing animation. The animation position is reset
to `0`{.docutils .literal} and the `custom_speed`{.docutils .literal} is
reset to `1.0`{.docutils .literal}. See also
:ref:\`pause()\<class_AnimatedSprite3D_method_pause\>\`.
:::
::::::::::
:::::::::::
