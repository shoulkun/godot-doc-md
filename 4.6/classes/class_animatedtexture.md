:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#animatedtexture .section}
[]{#class-animatedtexture}

# AnimatedTexture

**Deprecated:** This class does not work properly in current versions
and may be removed in the future. There is currently no equivalent
workaround.

**Inherits:** :ref:\`Texture2D\<class_Texture2D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Proxy texture for simple frame-based animations.

::: {#description .classref-introduction-group .section}
## Description

**AnimatedTexture** is a resource format for frame-based animations,
where multiple textures can be chained automatically with a predefined
delay for each frame. Unlike
:ref:\`AnimationPlayer\<class_AnimationPlayer\>\` or
:ref:\`AnimatedSprite2D\<class_AnimatedSprite2D\>\`, it isn\'t a
:ref:\`Node\<class_Node\>\`, but has the advantage of being usable
anywhere a :ref:\`Texture2D\<class_Texture2D\>\` resource can be used,
e.g. in a :ref:\`TileSet\<class_TileSet\>\`.

The playback of the animation is controlled by the
:ref:\`speed_scale\<class_AnimatedTexture_property_speed_scale\>\`
property, as well as each frame\'s duration (see
:ref:\`set_frame_duration()\<class_AnimatedTexture_method_set_frame_duration\>\`).
The animation loops, i.e. it will restart at frame 0 automatically after
playing the last frame.

**AnimatedTexture** currently requires all frame textures to have the
same size, otherwise the bigger ones will be cropped to match the
smallest one.

**Note:** AnimatedTexture doesn\'t support using
:ref:\`AtlasTexture\<class_AtlasTexture\>\`s. Each frame needs to be a
separate :ref:\`Texture2D\<class_Texture2D\>\`.

**Warning:** The current implementation is not efficient for the modern
renderers.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------------ --------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`       :ref:\`current_frame\<class_AnimatedTexture_property_current_frame\>\`    
  :ref:\`int\<class_int\>\`       :ref:\`frames\<class_AnimatedTexture_property_frames\>\`                 `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`one_shot\<class_AnimatedTexture_property_one_shot\>\`             `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`pause\<class_AnimatedTexture_property_pause\>\`                   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     resource_local_to_scene                                                  `false`{.docutils .literal} (overrides :ref:\`Resource\<class_Resource_property_resource_local_to_scene\>\`)
  :ref:\`float\<class_float\>\`   :ref:\`speed_scale\<class_AnimatedTexture_property_speed_scale\>\`       `1.0`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------------ --------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`           :ref:\`get_frame_duration\<class_AnimatedTexture_method_get_frame_duration\>\`(frame: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`get_frame_texture\<class_AnimatedTexture_method_get_frame_texture\>\`(frame: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                :ref:\`set_frame_duration\<class_AnimatedTexture_method_set_frame_duration\>\`(frame: :ref:\`int\<class_int\>\`, duration: :ref:\`float\<class_float\>\`)
  \|void\|                                :ref:\`set_frame_texture\<class_AnimatedTexture_method_set_frame_texture\>\`(frame: :ref:\`int\<class_int\>\`, texture: :ref:\`Texture2D\<class_Texture2D\>\`)
  --------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**MAX_FRAMES** = `256`{.docutils .literal}
:ref:\`🔗\<class_AnimatedTexture_constant_MAX_FRAMES\>\`

The maximum number of frames supported by **AnimatedTexture**. If you
need more frames in your animation, use
:ref:\`AnimationPlayer\<class_AnimationPlayer\>\` or
:ref:\`AnimatedSprite2D\<class_AnimatedSprite2D\>\`.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **current_frame**
:ref:\`🔗\<class_AnimatedTexture_property_current_frame\>\`

- \|void\| **set_current_frame**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_current_frame**()

Sets the currently visible frame of the texture. Setting this frame
while playing resets the current frame time, so the newly selected frame
plays for its whole configured frame duration.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **frames** = `1`{.docutils .literal}
:ref:\`🔗\<class_AnimatedTexture_property_frames\>\`

- \|void\| **set_frames**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_frames**()

Number of frames to use in the animation. While you can create the
frames independently with
:ref:\`set_frame_texture()\<class_AnimatedTexture_method_set_frame_texture\>\`,
you need to set this value for the animation to take new frames into
account. The maximum number of frames is
:ref:\`MAX_FRAMES\<class_AnimatedTexture_constant_MAX_FRAMES\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **one_shot** = `false`{.docutils .literal}
:ref:\`🔗\<class_AnimatedTexture_property_one_shot\>\`

- \|void\| **set_one_shot**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_one_shot**()

If `true`{.docutils .literal}, the animation will only play once and
will not loop back to the first frame after reaching the end. Note that
reaching the end will not set
:ref:\`pause\<class_AnimatedTexture_property_pause\>\` to
`true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **pause** = `false`{.docutils .literal}
:ref:\`🔗\<class_AnimatedTexture_property_pause\>\`

- \|void\| **set_pause**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_pause**()

If `true`{.docutils .literal}, the animation will pause where it
currently is (i.e. at
:ref:\`current_frame\<class_AnimatedTexture_property_current_frame\>\`).
The animation will continue from where it was paused when changing this
property to `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **speed_scale** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_AnimatedTexture_property_speed_scale\>\`

- \|void\| **set_speed_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_speed_scale**()

The animation speed is multiplied by this value. If set to a negative
value, the animation is played in reverse.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **get_frame_duration**(frame:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AnimatedTexture_method_get_frame_duration\>\`

Returns the given `frame`{.docutils .literal}\'s duration, in seconds.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_frame_texture**(frame:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AnimatedTexture_method_get_frame_texture\>\`

Returns the given frame\'s :ref:\`Texture2D\<class_Texture2D\>\`.

------------------------------------------------------------------------

\|void\| **set_frame_duration**(frame: :ref:\`int\<class_int\>\`,
duration: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_AnimatedTexture_method_set_frame_duration\>\`

Sets the duration of any given `frame`{.docutils .literal}. The final
duration is affected by the
:ref:\`speed_scale\<class_AnimatedTexture_property_speed_scale\>\`. If
set to `0`{.docutils .literal}, the frame is skipped during playback.

------------------------------------------------------------------------

\|void\| **set_frame_texture**(frame: :ref:\`int\<class_int\>\`,
texture: :ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_AnimatedTexture_method_set_frame_texture\>\`

Assigns a :ref:\`Texture2D\<class_Texture2D\>\` to the given frame.
Frame IDs start at 0, so the first frame has ID 0, and the last frame of
the animation has ID
:ref:\`frames\<class_AnimatedTexture_property_frames\>\` - 1.

You can define any number of textures up to
:ref:\`MAX_FRAMES\<class_AnimatedTexture_constant_MAX_FRAMES\>\`, but
keep in mind that only frames from 0 to
:ref:\`frames\<class_AnimatedTexture_property_frames\>\` - 1 will be
part of the animation.
:::
:::::::::
::::::::::
