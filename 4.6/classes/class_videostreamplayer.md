::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#videostreamplayer .section}
[]{#class-videostreamplayer}

# VideoStreamPlayer

**Inherits:** :ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A control used for video playback.

::: {#description .classref-introduction-group .section}
## Description

A control used for playback of :ref:\`VideoStream\<class_VideoStream\>\`
resources.

Supported video formats are [Ogg
Theora](https://www.theora.org/){.reference .external} (`.ogv`{.docutils
.literal}, :ref:\`VideoStreamTheora\<class_VideoStreamTheora\>\`) and
any format exposed via a GDExtension plugin.

**Warning:** On Web, video playback *will* perform poorly due to missing
architecture-specific assembly optimizations.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Playing videos \<../tutorials/animation/playing_videos\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------- ------------------------------------------------------------------------------ ---------------------------------
  :ref:\`int\<class_int\>\`                   :ref:\`audio_track\<class_VideoStreamPlayer_property_audio_track\>\`           `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                 :ref:\`autoplay\<class_VideoStreamPlayer_property_autoplay\>\`                 `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                   :ref:\`buffering_msec\<class_VideoStreamPlayer_property_buffering_msec\>\`     `500`{.docutils .literal}
  :ref:\`StringName\<class_StringName\>\`     :ref:\`bus\<class_VideoStreamPlayer_property_bus\>\`                           `&"Master"`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                 :ref:\`expand\<class_VideoStreamPlayer_property_expand\>\`                     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                 :ref:\`loop\<class_VideoStreamPlayer_property_loop\>\`                         `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                 :ref:\`paused\<class_VideoStreamPlayer_property_paused\>\`                     `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`               :ref:\`speed_scale\<class_VideoStreamPlayer_property_speed_scale\>\`           `1.0`{.docutils .literal}
  :ref:\`VideoStream\<class_VideoStream\>\`   :ref:\`stream\<class_VideoStreamPlayer_property_stream\>\`                      
  :ref:\`float\<class_float\>\`               :ref:\`stream_position\<class_VideoStreamPlayer_property_stream_position\>\`    
  :ref:\`float\<class_float\>\`               :ref:\`volume\<class_VideoStreamPlayer_property_volume\>\`                      
  :ref:\`float\<class_float\>\`               :ref:\`volume_db\<class_VideoStreamPlayer_property_volume_db\>\`               `0.0`{.docutils .literal}
  ------------------------------------------- ------------------------------------------------------------------------------ ---------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------- --------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`           :ref:\`get_stream_length\<class_VideoStreamPlayer_method_get_stream_length\>\`() \|const\|
  :ref:\`String\<class_String\>\`         :ref:\`get_stream_name\<class_VideoStreamPlayer_method_get_stream_name\>\`() \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`get_video_texture\<class_VideoStreamPlayer_method_get_video_texture\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`             :ref:\`is_playing\<class_VideoStreamPlayer_method_is_playing\>\`() \|const\|
  \|void\|                                :ref:\`play\<class_VideoStreamPlayer_method_play\>\`()
  \|void\|                                :ref:\`stop\<class_VideoStreamPlayer_method_stop\>\`()
  --------------------------------------- --------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**finished**() :ref:\`🔗\<class_VideoStreamPlayer_signal_finished\>\`

Emitted when playback is finished.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **audio_track** = `0`{.docutils .literal}
:ref:\`🔗\<class_VideoStreamPlayer_property_audio_track\>\`

- \|void\| **set_audio_track**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_audio_track**()

The embedded audio track to play.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **autoplay** = `false`{.docutils .literal}
:ref:\`🔗\<class_VideoStreamPlayer_property_autoplay\>\`

- \|void\| **set_autoplay**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **has_autoplay**()

If `true`{.docutils .literal}, playback starts when the scene loads.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **buffering_msec** = `500`{.docutils .literal}
:ref:\`🔗\<class_VideoStreamPlayer_property_buffering_msec\>\`

- \|void\| **set_buffering_msec**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_buffering_msec**()

Amount of time in milliseconds to store in buffer while playing.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **bus** = `&"Master"`{.docutils
.literal} :ref:\`🔗\<class_VideoStreamPlayer_property_bus\>\`

- \|void\| **set_bus**(value: :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_bus**()

Audio bus to use for sound playback.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **expand** = `false`{.docutils .literal}
:ref:\`🔗\<class_VideoStreamPlayer_property_expand\>\`

- \|void\| **set_expand**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **has_expand**()

If `true`{.docutils .literal}, the video scales to the control size.
Otherwise, the control minimum size will be automatically adjusted to
match the video stream\'s dimensions.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **loop** = `false`{.docutils .literal}
:ref:\`🔗\<class_VideoStreamPlayer_property_loop\>\`

- \|void\| **set_loop**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **has_loop**()

If `true`{.docutils .literal}, the video restarts when it reaches its
end.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **paused** = `false`{.docutils .literal}
:ref:\`🔗\<class_VideoStreamPlayer_property_paused\>\`

- \|void\| **set_paused**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_paused**()

If `true`{.docutils .literal}, the video is paused.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **speed_scale** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_VideoStreamPlayer_property_speed_scale\>\`

- \|void\| **set_speed_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_speed_scale**()

The stream\'s current speed scale. `1.0`{.docutils .literal} is the
normal speed, while `2.0`{.docutils .literal} is double speed and
`0.5`{.docutils .literal} is half speed. A speed scale of
`0.0`{.docutils .literal} pauses the video, similar to setting
:ref:\`paused\<class_VideoStreamPlayer_property_paused\>\` to
`true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`VideoStream\<class_VideoStream\>\` **stream**
:ref:\`🔗\<class_VideoStreamPlayer_property_stream\>\`

- \|void\| **set_stream**(value:
  :ref:\`VideoStream\<class_VideoStream\>\`)
- :ref:\`VideoStream\<class_VideoStream\>\` **get_stream**()

The assigned video stream. See description for supported formats.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **stream_position**
:ref:\`🔗\<class_VideoStreamPlayer_property_stream_position\>\`

- \|void\| **set_stream_position**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_stream_position**()

The current position of the stream, in seconds.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **volume**
:ref:\`🔗\<class_VideoStreamPlayer_property_volume\>\`

- \|void\| **set_volume**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_volume**()

Audio volume as a linear value.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **volume_db** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_VideoStreamPlayer_property_volume_db\>\`

- \|void\| **set_volume_db**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_volume_db**()

Audio volume in dB.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **get_stream_length**() \|const\|
:ref:\`🔗\<class_VideoStreamPlayer_method_get_stream_length\>\`

The length of the current stream, in seconds.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_stream_name**() \|const\|
:ref:\`🔗\<class_VideoStreamPlayer_method_get_stream_name\>\`

Returns the video stream\'s name, or `"<No Stream>"`{.docutils .literal}
if no video stream is assigned.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_video_texture**() \|const\|
:ref:\`🔗\<class_VideoStreamPlayer_method_get_video_texture\>\`

Returns the current frame as a :ref:\`Texture2D\<class_Texture2D\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_playing**() \|const\|
:ref:\`🔗\<class_VideoStreamPlayer_method_is_playing\>\`

Returns `true`{.docutils .literal} if the video is playing.

**Note:** The video is still considered playing if paused during
playback.

------------------------------------------------------------------------

\|void\| **play**() :ref:\`🔗\<class_VideoStreamPlayer_method_play\>\`

Starts the video playback from the beginning. If the video is paused,
this will not unpause the video.

------------------------------------------------------------------------

\|void\| **stop**() :ref:\`🔗\<class_VideoStreamPlayer_method_stop\>\`

Stops the video playback and sets the stream position to 0.

**Note:** Although the stream position will be set to 0, the first frame
of the video stream won\'t become the current frame.
:::
::::::::::
:::::::::::
