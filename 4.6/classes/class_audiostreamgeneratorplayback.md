:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#audiostreamgeneratorplayback .section}
[]{#class-audiostreamgeneratorplayback}

# AudioStreamGeneratorPlayback

**Inherits:**
:ref:\`AudioStreamPlaybackResampled\<class_AudioStreamPlaybackResampled\>\`
**\<** :ref:\`AudioStreamPlayback\<class_AudioStreamPlayback\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Plays back audio generated using
:ref:\`AudioStreamGenerator\<class_AudioStreamGenerator\>\`.

::: {#description .classref-introduction-group .section}
## Description

This class is meant to be used with
:ref:\`AudioStreamGenerator\<class_AudioStreamGenerator\>\` to play back
the generated audio in real-time.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Audio Generator
  Demo](https://godotengine.org/asset-library/asset/2759){.reference
  .external}
- [Godot 3.2 will get new audio
  features](https://godotengine.org/article/godot-32-will-get-new-audio-features){.reference
  .external}
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`can_push_buffer\<class_AudioStreamGeneratorPlayback_method_can_push_buffer\>\`(amount: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                      :ref:\`clear_buffer\<class_AudioStreamGeneratorPlayback_method_clear_buffer\>\`()
  :ref:\`int\<class_int\>\`     :ref:\`get_frames_available\<class_AudioStreamGeneratorPlayback_method_get_frames_available\>\`() \|const\|
  :ref:\`int\<class_int\>\`     :ref:\`get_skips\<class_AudioStreamGeneratorPlayback_method_get_skips\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`   :ref:\`push_buffer\<class_AudioStreamGeneratorPlayback_method_push_buffer\>\`(frames: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
  :ref:\`bool\<class_bool\>\`   :ref:\`push_frame\<class_AudioStreamGeneratorPlayback_method_push_frame\>\`(frame: :ref:\`Vector2\<class_Vector2\>\`)
  ----------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **can_push_buffer**(amount:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AudioStreamGeneratorPlayback_method_can_push_buffer\>\`

Returns `true`{.docutils .literal} if a buffer of the size
`amount`{.docutils .literal} can be pushed to the audio sample data
buffer without overflowing it, `false`{.docutils .literal} otherwise.

------------------------------------------------------------------------

\|void\| **clear_buffer**()
:ref:\`🔗\<class_AudioStreamGeneratorPlayback_method_clear_buffer\>\`

Clears the audio sample data buffer.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_frames_available**() \|const\|
:ref:\`🔗\<class_AudioStreamGeneratorPlayback_method_get_frames_available\>\`

Returns the number of frames that can be pushed to the audio sample data
buffer without overflowing it. If the result is `0`{.docutils .literal},
the buffer is full.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_skips**() \|const\|
:ref:\`🔗\<class_AudioStreamGeneratorPlayback_method_get_skips\>\`

Returns the number of times the playback skipped due to a buffer
underrun in the audio sample data. This value is reset at the start of
the playback.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **push_buffer**(frames:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`)
:ref:\`🔗\<class_AudioStreamGeneratorPlayback_method_push_buffer\>\`

Pushes several audio data frames to the buffer. This is usually more
efficient than
:ref:\`push_frame()\<class_AudioStreamGeneratorPlayback_method_push_frame\>\`
in C# and compiled languages via GDExtension, but
:ref:\`push_buffer()\<class_AudioStreamGeneratorPlayback_method_push_buffer\>\`
may be *less* efficient in GDScript.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **push_frame**(frame:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_AudioStreamGeneratorPlayback_method_push_frame\>\`

Pushes a single audio data frame to the buffer. This is usually less
efficient than
:ref:\`push_buffer()\<class_AudioStreamGeneratorPlayback_method_push_buffer\>\`
in C# and compiled languages via GDExtension, but
:ref:\`push_frame()\<class_AudioStreamGeneratorPlayback_method_push_frame\>\`
may be *more* efficient in GDScript.
:::
:::::::
::::::::
