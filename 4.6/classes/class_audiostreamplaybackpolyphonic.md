:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#audiostreamplaybackpolyphonic .section}
[]{#class-audiostreamplaybackpolyphonic}

# AudioStreamPlaybackPolyphonic

**Inherits:** :ref:\`AudioStreamPlayback\<class_AudioStreamPlayback\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Playback instance for
:ref:\`AudioStreamPolyphonic\<class_AudioStreamPolyphonic\>\`.

::: {#description .classref-introduction-group .section}
## Description

Playback instance for
:ref:\`AudioStreamPolyphonic\<class_AudioStreamPolyphonic\>\`. After
setting the `stream`{.docutils .literal} property of
:ref:\`AudioStreamPlayer\<class_AudioStreamPlayer\>\`,
:ref:\`AudioStreamPlayer2D\<class_AudioStreamPlayer2D\>\`, or
:ref:\`AudioStreamPlayer3D\<class_AudioStreamPlayer3D\>\`, the playback
instance can be obtained by calling
:ref:\`AudioStreamPlayer.get_stream_playback()\<class_AudioStreamPlayer_method_get_stream_playback\>\`,
:ref:\`AudioStreamPlayer2D.get_stream_playback()\<class_AudioStreamPlayer2D_method_get_stream_playback\>\`
or
:ref:\`AudioStreamPlayer3D.get_stream_playback()\<class_AudioStreamPlayer3D_method_get_stream_playback\>\`
methods.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`is_stream_playing\<class_AudioStreamPlaybackPolyphonic_method_is_stream_playing\>\`(stream: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`     :ref:\`play_stream\<class_AudioStreamPlaybackPolyphonic_method_play_stream\>\`(stream: :ref:\`AudioStream\<class_AudioStream\>\`, from_offset: :ref:\`float\<class_float\>\` = 0, volume_db: :ref:\`float\<class_float\>\` = 0, pitch_scale: :ref:\`float\<class_float\>\` = 1.0, playback_type: :ref:\`PlaybackType\<enum_AudioServer_PlaybackType\>\` = 0, bus: :ref:\`StringName\<class_StringName\>\` = &\"Master\")
  \|void\|                      :ref:\`set_stream_pitch_scale\<class_AudioStreamPlaybackPolyphonic_method_set_stream_pitch_scale\>\`(stream: :ref:\`int\<class_int\>\`, pitch_scale: :ref:\`float\<class_float\>\`)
  \|void\|                      :ref:\`set_stream_volume\<class_AudioStreamPlaybackPolyphonic_method_set_stream_volume\>\`(stream: :ref:\`int\<class_int\>\`, volume_db: :ref:\`float\<class_float\>\`)
  \|void\|                      :ref:\`stop_stream\<class_AudioStreamPlaybackPolyphonic_method_stop_stream\>\`(stream: :ref:\`int\<class_int\>\`)
  ----------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**INVALID_ID** = [`-1`{.docutils .literal}](.pre)
:ref:\`🔗\<class_AudioStreamPlaybackPolyphonic_constant_INVALID_ID\>\`

Returned by
:ref:\`play_stream()\<class_AudioStreamPlaybackPolyphonic_method_play_stream\>\`
in case it could not allocate a stream for playback.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **is_stream_playing**(stream:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AudioStreamPlaybackPolyphonic_method_is_stream_playing\>\`

Returns `true`{.docutils .literal} if the stream associated with the
given integer ID is still playing. Check
:ref:\`play_stream()\<class_AudioStreamPlaybackPolyphonic_method_play_stream\>\`
for information on when this ID becomes invalid.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **play_stream**(stream:
:ref:\`AudioStream\<class_AudioStream\>\`, from_offset:
:ref:\`float\<class_float\>\` = 0, volume_db:
:ref:\`float\<class_float\>\` = 0, pitch_scale:
:ref:\`float\<class_float\>\` = 1.0, playback_type:
:ref:\`PlaybackType\<enum_AudioServer_PlaybackType\>\` = 0, bus:
:ref:\`StringName\<class_StringName\>\` = &\"Master\")
:ref:\`🔗\<class_AudioStreamPlaybackPolyphonic_method_play_stream\>\`

Play an :ref:\`AudioStream\<class_AudioStream\>\` at a given offset,
volume, pitch scale, playback type, and bus. Playback starts
immediately.

The return value is a unique integer ID that is associated to this
playback stream and which can be used to control it.

This ID becomes invalid when the stream ends (if it does not loop), when
the **AudioStreamPlaybackPolyphonic** is stopped, or when
:ref:\`stop_stream()\<class_AudioStreamPlaybackPolyphonic_method_stop_stream\>\`
is called.

This function returns
:ref:\`INVALID_ID\<class_AudioStreamPlaybackPolyphonic_constant_INVALID_ID\>\`
if the amount of streams currently playing equals
:ref:\`AudioStreamPolyphonic.polyphony\<class_AudioStreamPolyphonic_property_polyphony\>\`.
If you need a higher amount of maximum polyphony, raise this value.

------------------------------------------------------------------------

\|void\| **set_stream_pitch_scale**(stream: :ref:\`int\<class_int\>\`,
pitch_scale: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_AudioStreamPlaybackPolyphonic_method_set_stream_pitch_scale\>\`

Change the stream pitch scale. The `stream`{.docutils .literal} argument
is an integer ID returned by
:ref:\`play_stream()\<class_AudioStreamPlaybackPolyphonic_method_play_stream\>\`.

------------------------------------------------------------------------

\|void\| **set_stream_volume**(stream: :ref:\`int\<class_int\>\`,
volume_db: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_AudioStreamPlaybackPolyphonic_method_set_stream_volume\>\`

Change the stream volume (in db). The `stream`{.docutils .literal}
argument is an integer ID returned by
:ref:\`play_stream()\<class_AudioStreamPlaybackPolyphonic_method_play_stream\>\`.

------------------------------------------------------------------------

\|void\| **stop_stream**(stream: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_AudioStreamPlaybackPolyphonic_method_stop_stream\>\`

Stop a stream. The `stream`{.docutils .literal} argument is an integer
ID returned by
:ref:\`play_stream()\<class_AudioStreamPlaybackPolyphonic_method_play_stream\>\`,
which becomes invalid after calling this function.
:::
:::::::
::::::::
