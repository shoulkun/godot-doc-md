::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#videostreamplayback .section}
[]{#class-videostreamplayback}

# VideoStreamPlayback

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Internal class used by :ref:\`VideoStream\<class_VideoStream\>\` to
manage playback state when played from a
:ref:\`VideoStreamPlayer\<class_VideoStreamPlayer\>\`.

::: {#description .classref-introduction-group .section}
## Description

This class is intended to be overridden by video decoder extensions with
custom implementations of :ref:\`VideoStream\<class_VideoStream\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`               :ref:\`_get_channels\<class_VideoStreamPlayback_private_method__get_channels\>\`() \|virtual\| \|const\|
  :ref:\`float\<class_float\>\`           :ref:\`_get_length\<class_VideoStreamPlayback_private_method__get_length\>\`() \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`               :ref:\`_get_mix_rate\<class_VideoStreamPlayback_private_method__get_mix_rate\>\`() \|virtual\| \|const\|
  :ref:\`float\<class_float\>\`           :ref:\`_get_playback_position\<class_VideoStreamPlayback_private_method__get_playback_position\>\`() \|virtual\| \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`_get_texture\<class_VideoStreamPlayback_private_method__get_texture\>\`() \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`             :ref:\`_is_paused\<class_VideoStreamPlayback_private_method__is_paused\>\`() \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`             :ref:\`_is_playing\<class_VideoStreamPlayback_private_method__is_playing\>\`() \|virtual\| \|const\|
  \|void\|                                :ref:\`_play\<class_VideoStreamPlayback_private_method__play\>\`() \|virtual\|
  \|void\|                                :ref:\`_seek\<class_VideoStreamPlayback_private_method__seek\>\`(time: :ref:\`float\<class_float\>\`) \|virtual\|
  \|void\|                                :ref:\`_set_audio_track\<class_VideoStreamPlayback_private_method__set_audio_track\>\`(idx: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                :ref:\`_set_paused\<class_VideoStreamPlayback_private_method__set_paused\>\`(paused: :ref:\`bool\<class_bool\>\`) \|virtual\|
  \|void\|                                :ref:\`_stop\<class_VideoStreamPlayback_private_method__stop\>\`() \|virtual\|
  \|void\|                                :ref:\`_update\<class_VideoStreamPlayback_private_method__update\>\`(delta: :ref:\`float\<class_float\>\`) \|virtual\| \|required\|
  :ref:\`int\<class_int\>\`               :ref:\`mix_audio\<class_VideoStreamPlayback_method_mix_audio\>\`(num_frames: :ref:\`int\<class_int\>\`, buffer: :ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\` = PackedFloat32Array(), offset: :ref:\`int\<class_int\>\` = 0)
  --------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **_get_channels**() \|virtual\| \|const\|
:ref:\`🔗\<class_VideoStreamPlayback_private_method__get_channels\>\`

Returns the number of audio channels.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_get_length**() \|virtual\| \|const\|
:ref:\`🔗\<class_VideoStreamPlayback_private_method__get_length\>\`

Returns the video duration in seconds, if known, or 0 if unknown.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_mix_rate**() \|virtual\| \|const\|
:ref:\`🔗\<class_VideoStreamPlayback_private_method__get_mix_rate\>\`

Returns the audio sample rate used for mixing.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_get_playback_position**() \|virtual\|
\|const\|
:ref:\`🔗\<class_VideoStreamPlayback_private_method__get_playback_position\>\`

Return the current playback timestamp. Called in response to the
:ref:\`VideoStreamPlayer.stream_position\<class_VideoStreamPlayer_property_stream_position\>\`
getter.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **_get_texture**() \|virtual\|
\|const\|
:ref:\`🔗\<class_VideoStreamPlayback_private_method__get_texture\>\`

Allocates a :ref:\`Texture2D\<class_Texture2D\>\` in which decoded video
frames will be drawn.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_is_paused**() \|virtual\| \|const\|
:ref:\`🔗\<class_VideoStreamPlayback_private_method__is_paused\>\`

Returns the paused status, as set by
:ref:\`_set_paused()\<class_VideoStreamPlayback_private_method__set_paused\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_is_playing**() \|virtual\| \|const\|
:ref:\`🔗\<class_VideoStreamPlayback_private_method__is_playing\>\`

Returns the playback state, as determined by calls to
:ref:\`_play()\<class_VideoStreamPlayback_private_method__play\>\`
and
:ref:\`_stop()\<class_VideoStreamPlayback_private_method__stop\>\`.

------------------------------------------------------------------------

\|void\| **_play**() \|virtual\|
:ref:\`🔗\<class_VideoStreamPlayback_private_method__play\>\`

Called in response to
:ref:\`VideoStreamPlayer.autoplay\<class_VideoStreamPlayer_property_autoplay\>\`
or
:ref:\`VideoStreamPlayer.play()\<class_VideoStreamPlayer_method_play\>\`.
Note that manual playback may also invoke
:ref:\`_stop()\<class_VideoStreamPlayback_private_method__stop\>\`
multiple times before this method is called.
:ref:\`_is_playing()\<class_VideoStreamPlayback_private_method__is_playing\>\`
should return `true`{.docutils .literal} once playing.

------------------------------------------------------------------------

\|void\| **_seek**(time: :ref:\`float\<class_float\>\`) \|virtual\|
:ref:\`🔗\<class_VideoStreamPlayback_private_method__seek\>\`

Seeks to `time`{.docutils .literal} seconds. Called in response to the
:ref:\`VideoStreamPlayer.stream_position\<class_VideoStreamPlayer_property_stream_position\>\`
setter.

------------------------------------------------------------------------

\|void\| **_set_audio_track**(idx: :ref:\`int\<class_int\>\`)
\|virtual\|
:ref:\`🔗\<class_VideoStreamPlayback_private_method__set_audio_track\>\`

Select the audio track `idx`{.docutils .literal}. Called when playback
starts, and in response to the
:ref:\`VideoStreamPlayer.audio_track\<class_VideoStreamPlayer_property_audio_track\>\`
setter.

------------------------------------------------------------------------

\|void\| **_set_paused**(paused: :ref:\`bool\<class_bool\>\`)
\|virtual\|
:ref:\`🔗\<class_VideoStreamPlayback_private_method__set_paused\>\`

Set the paused status of video playback.
:ref:\`_is_paused()\<class_VideoStreamPlayback_private_method__is_paused\>\`
must return `paused`{.docutils .literal}. Called in response to the
:ref:\`VideoStreamPlayer.paused\<class_VideoStreamPlayer_property_paused\>\`
setter.

------------------------------------------------------------------------

\|void\| **_stop**() \|virtual\|
:ref:\`🔗\<class_VideoStreamPlayback_private_method__stop\>\`

Stops playback. May be called multiple times before
:ref:\`_play()\<class_VideoStreamPlayback_private_method__play\>\`,
or in response to
:ref:\`VideoStreamPlayer.stop()\<class_VideoStreamPlayer_method_stop\>\`.
:ref:\`_is_playing()\<class_VideoStreamPlayback_private_method__is_playing\>\`
should return `false`{.docutils .literal} once stopped.

------------------------------------------------------------------------

\|void\| **_update**(delta: :ref:\`float\<class_float\>\`) \|virtual\|
\|required\|
:ref:\`🔗\<class_VideoStreamPlayback_private_method__update\>\`

Ticks video playback for `delta`{.docutils .literal} seconds. Called
every frame as long as both
:ref:\`_is_paused()\<class_VideoStreamPlayback_private_method__is_paused\>\`
and
:ref:\`_is_playing()\<class_VideoStreamPlayback_private_method__is_playing\>\`
return `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **mix_audio**(num_frames:
:ref:\`int\<class_int\>\`, buffer:
:ref:\`PackedFloat32Array\<class_PackedFloat32Array\>\` =
PackedFloat32Array(), offset: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_VideoStreamPlayback_method_mix_audio\>\`

Render `num_frames`{.docutils .literal} audio frames (of
:ref:\`_get_channels()\<class_VideoStreamPlayback_private_method__get_channels\>\`
floats each) from `buffer`{.docutils .literal}, starting from index
`offset`{.docutils .literal} in the array. Returns the number of audio
frames rendered, or -1 on error.
:::
::::::
:::::::
