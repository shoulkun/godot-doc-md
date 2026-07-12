::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#spriteframes .section}
[]{#class-spriteframes}

# SpriteFrames

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Sprite frame library for AnimatedSprite2D and AnimatedSprite3D.

::: {#description .classref-introduction-group .section}
## Description

Sprite frame library for an
:ref:\`AnimatedSprite2D\<class_AnimatedSprite2D\>\` or
:ref:\`AnimatedSprite3D\<class_AnimatedSprite3D\>\` node. Contains
frames and animation data for playback.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                :ref:\`add_animation\<class_SpriteFrames_method_add_animation\>\`(anim: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                :ref:\`add_frame\<class_SpriteFrames_method_add_frame\>\`(anim: :ref:\`StringName\<class_StringName\>\`, texture: :ref:\`Texture2D\<class_Texture2D\>\`, duration: :ref:\`float\<class_float\>\` = 1.0, at_position: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                :ref:\`clear\<class_SpriteFrames_method_clear\>\`(anim: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                :ref:\`clear_all\<class_SpriteFrames_method_clear_all\>\`()
  \|void\|                                                :ref:\`duplicate_animation\<class_SpriteFrames_method_duplicate_animation\>\`(anim_from: :ref:\`StringName\<class_StringName\>\`, anim_to: :ref:\`StringName\<class_StringName\>\`)
  :ref:\`bool\<class_bool\>\`                             :ref:\`get_animation_loop\<class_SpriteFrames_method_get_animation_loop\>\`(anim: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`get_animation_names\<class_SpriteFrames_method_get_animation_names\>\`() \|const\|
  :ref:\`float\<class_float\>\`                           :ref:\`get_animation_speed\<class_SpriteFrames_method_get_animation_speed\>\`(anim: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`int\<class_int\>\`                               :ref:\`get_frame_count\<class_SpriteFrames_method_get_frame_count\>\`(anim: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`float\<class_float\>\`                           :ref:\`get_frame_duration\<class_SpriteFrames_method_get_frame_duration\>\`(anim: :ref:\`StringName\<class_StringName\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`                   :ref:\`get_frame_texture\<class_SpriteFrames_method_get_frame_texture\>\`(anim: :ref:\`StringName\<class_StringName\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                             :ref:\`has_animation\<class_SpriteFrames_method_has_animation\>\`(anim: :ref:\`StringName\<class_StringName\>\`) \|const\|
  \|void\|                                                :ref:\`remove_animation\<class_SpriteFrames_method_remove_animation\>\`(anim: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                :ref:\`remove_frame\<class_SpriteFrames_method_remove_frame\>\`(anim: :ref:\`StringName\<class_StringName\>\`, idx: :ref:\`int\<class_int\>\`)
  \|void\|                                                :ref:\`rename_animation\<class_SpriteFrames_method_rename_animation\>\`(anim: :ref:\`StringName\<class_StringName\>\`, newname: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                :ref:\`set_animation_loop\<class_SpriteFrames_method_set_animation_loop\>\`(anim: :ref:\`StringName\<class_StringName\>\`, loop: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                :ref:\`set_animation_speed\<class_SpriteFrames_method_set_animation_speed\>\`(anim: :ref:\`StringName\<class_StringName\>\`, fps: :ref:\`float\<class_float\>\`)
  \|void\|                                                :ref:\`set_frame\<class_SpriteFrames_method_set_frame\>\`(anim: :ref:\`StringName\<class_StringName\>\`, idx: :ref:\`int\<class_int\>\`, texture: :ref:\`Texture2D\<class_Texture2D\>\`, duration: :ref:\`float\<class_float\>\` = 1.0)
  ------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_animation**(anim:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_SpriteFrames_method_add_animation\>\`

Adds a new `anim`{.docutils .literal} animation to the library.

------------------------------------------------------------------------

\|void\| **add_frame**(anim: :ref:\`StringName\<class_StringName\>\`,
texture: :ref:\`Texture2D\<class_Texture2D\>\`, duration:
:ref:\`float\<class_float\>\` = 1.0, at_position:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_SpriteFrames_method_add_frame\>\`

Adds a frame to the `anim`{.docutils .literal} animation. If
`at_position`{.docutils .literal} is [`-1`{.docutils .literal}](.pre),
the frame will be added to the end of the animation.
`duration`{.docutils .literal} specifies the relative duration, see
:ref:\`get_frame_duration()\<class_SpriteFrames_method_get_frame_duration\>\`
for details.

------------------------------------------------------------------------

\|void\| **clear**(anim: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_SpriteFrames_method_clear\>\`

Removes all frames from the `anim`{.docutils .literal} animation.

------------------------------------------------------------------------

\|void\| **clear_all**()
:ref:\`🔗\<class_SpriteFrames_method_clear_all\>\`

Removes all animations. An empty `default`{.docutils .literal} animation
will be created.

------------------------------------------------------------------------

\|void\| **duplicate_animation**(anim_from:
:ref:\`StringName\<class_StringName\>\`, anim_to:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_SpriteFrames_method_duplicate_animation\>\`

Duplicates the animation `anim_from`{.docutils .literal} to a new
animation named `anim_to`{.docutils .literal}. Fails if
`anim_to`{.docutils .literal} already exists, or if
`anim_from`{.docutils .literal} does not exist.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_animation_loop**(anim:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_SpriteFrames_method_get_animation_loop\>\`

Returns `true`{.docutils .literal} if the given animation is configured
to loop when it finishes playing. Otherwise, returns `false`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_animation_names**() \|const\|
:ref:\`🔗\<class_SpriteFrames_method_get_animation_names\>\`

Returns an array containing the names associated to each animation.
Values are placed in alphabetical order.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_animation_speed**(anim:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_SpriteFrames_method_get_animation_speed\>\`

Returns the speed in frames per second for the `anim`{.docutils
.literal} animation.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_frame_count**(anim:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_SpriteFrames_method_get_frame_count\>\`

Returns the number of frames for the `anim`{.docutils .literal}
animation.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_frame_duration**(anim:
:ref:\`StringName\<class_StringName\>\`, idx: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_SpriteFrames_method_get_frame_duration\>\`

Returns a relative duration of the frame `idx`{.docutils .literal} in
the `anim`{.docutils .literal} animation (defaults to `1.0`{.docutils
.literal}). For example, a frame with a duration of `2.0`{.docutils
.literal} is displayed twice as long as a frame with a duration of
`1.0`{.docutils .literal}. You can calculate the absolute duration (in
seconds) of a frame using the following formula:

``` literal-block

absolute_duration = relative_duration / (animation_fps * abs(playing_speed))
```

In this example, `playing_speed`{.docutils .literal} refers to either
:ref:\`AnimatedSprite2D.get_playing_speed()\<class_AnimatedSprite2D_method_get_playing_speed\>\`
or
:ref:\`AnimatedSprite3D.get_playing_speed()\<class_AnimatedSprite3D_method_get_playing_speed\>\`.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_frame_texture**(anim:
:ref:\`StringName\<class_StringName\>\`, idx: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_SpriteFrames_method_get_frame_texture\>\`

Returns the texture of the frame `idx`{.docutils .literal} in the
`anim`{.docutils .literal} animation.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_animation**(anim:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_SpriteFrames_method_has_animation\>\`

Returns `true`{.docutils .literal} if the `anim`{.docutils .literal}
animation exists.

------------------------------------------------------------------------

\|void\| **remove_animation**(anim:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_SpriteFrames_method_remove_animation\>\`

Removes the `anim`{.docutils .literal} animation.

------------------------------------------------------------------------

\|void\| **remove_frame**(anim: :ref:\`StringName\<class_StringName\>\`,
idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SpriteFrames_method_remove_frame\>\`

Removes the `anim`{.docutils .literal} animation\'s frame
`idx`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **rename_animation**(anim:
:ref:\`StringName\<class_StringName\>\`, newname:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_SpriteFrames_method_rename_animation\>\`

Changes the `anim`{.docutils .literal} animation\'s name to
`newname`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_animation_loop**(anim:
:ref:\`StringName\<class_StringName\>\`, loop:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SpriteFrames_method_set_animation_loop\>\`

If `loop`{.docutils .literal} is `true`{.docutils .literal}, the
`anim`{.docutils .literal} animation will loop when it reaches the end,
or the start if it is played in reverse.

------------------------------------------------------------------------

\|void\| **set_animation_speed**(anim:
:ref:\`StringName\<class_StringName\>\`, fps:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SpriteFrames_method_set_animation_speed\>\`

Sets the speed for the `anim`{.docutils .literal} animation in frames
per second.

------------------------------------------------------------------------

\|void\| **set_frame**(anim: :ref:\`StringName\<class_StringName\>\`,
idx: :ref:\`int\<class_int\>\`, texture:
:ref:\`Texture2D\<class_Texture2D\>\`, duration:
:ref:\`float\<class_float\>\` = 1.0)
:ref:\`🔗\<class_SpriteFrames_method_set_frame\>\`

Sets the `texture`{.docutils .literal} and the `duration`{.docutils
.literal} of the frame `idx`{.docutils .literal} in the `anim`{.docutils
.literal} animation. `duration`{.docutils .literal} specifies the
relative duration, see
:ref:\`get_frame_duration()\<class_SpriteFrames_method_get_frame_duration\>\`
for details.
:::
::::::
:::::::
