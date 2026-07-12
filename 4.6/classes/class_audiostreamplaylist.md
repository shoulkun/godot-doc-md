::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#audiostreamplaylist .section}
[]{#class-audiostreamplaylist}

# AudioStreamPlaylist

**Inherits:** :ref:\`AudioStream\<class_AudioStream\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

:ref:\`AudioStream\<class_AudioStream\>\` that includes sub-streams and
plays them back like a playlist.

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- -------------------------------------------------------------------------- -----------------------------
  :ref:\`float\<class_float\>\`   :ref:\`fade_time\<class_AudioStreamPlaylist_property_fade_time\>\`         `0.3`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`loop\<class_AudioStreamPlaylist_property_loop\>\`                   `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`shuffle\<class_AudioStreamPlaylist_property_shuffle\>\`             `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`stream_count\<class_AudioStreamPlaylist_property_stream_count\>\`   `0`{.docutils .literal}
  ------------------------------- -------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`               :ref:\`get_bpm\<class_AudioStreamPlaylist_method_get_bpm\>\`() \|const\|
  :ref:\`AudioStream\<class_AudioStream\>\`   :ref:\`get_list_stream\<class_AudioStreamPlaylist_method_get_list_stream\>\`(stream_index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                    :ref:\`set_list_stream\<class_AudioStreamPlaylist_method_set_list_stream\>\`(stream_index: :ref:\`int\<class_int\>\`, audio_stream: :ref:\`AudioStream\<class_AudioStream\>\`)
  ------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**MAX_STREAMS** = `64`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamPlaylist_constant_MAX_STREAMS\>\`

Maximum amount of streams supported in the playlist.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **fade_time** = `0.3`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamPlaylist_property_fade_time\>\`

- \|void\| **set_fade_time**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_fade_time**()

Fade time used when a stream ends, when going to the next one. Streams
are expected to have an extra bit of audio after the end to help with
fading.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **loop** = `true`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamPlaylist_property_loop\>\`

- \|void\| **set_loop**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **has_loop**()

If `true`{.docutils .literal}, the playlist will loop, otherwise the
playlist will end when the last stream is finished.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shuffle** = `false`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamPlaylist_property_shuffle\>\`

- \|void\| **set_shuffle**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_shuffle**()

If `true`{.docutils .literal}, the playlist will shuffle each time
playback starts and each time it loops.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **stream_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamPlaylist_property_stream_count\>\`

- \|void\| **set_stream_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_stream_count**()

Amount of streams in the playlist.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **get_bpm**() \|const\|
:ref:\`🔗\<class_AudioStreamPlaylist_method_get_bpm\>\`

Returns the BPM of the playlist, which can vary depending on the clip
being played.

------------------------------------------------------------------------

:ref:\`AudioStream\<class_AudioStream\>\`
**get_list_stream**(stream_index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AudioStreamPlaylist_method_get_list_stream\>\`

Returns the stream at playback position index.

------------------------------------------------------------------------

\|void\| **set_list_stream**(stream_index: :ref:\`int\<class_int\>\`,
audio_stream: :ref:\`AudioStream\<class_AudioStream\>\`)
:ref:\`🔗\<class_AudioStreamPlaylist_method_set_list_stream\>\`

Sets the stream at playback position index.
:::
::::::::
:::::::::
