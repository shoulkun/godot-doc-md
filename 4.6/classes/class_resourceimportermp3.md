:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#resourceimportermp3 .section}
[]{#class-resourceimportermp3}

# ResourceImporterMP3

**Inherits:** :ref:\`ResourceImporter\<class_ResourceImporter\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Imports an MP3 audio file for playback.

::: {#description .classref-introduction-group .section}
## Description

MP3 is a lossy audio format, with worse audio quality compared to
:ref:\`ResourceImporterOggVorbis\<class_ResourceImporterOggVorbis\>\` at
a given bitrate.

In most cases, it\'s recommended to use Ogg Vorbis over MP3. However, if
you\'re using an MP3 sound source with no higher quality source
available, then it\'s recommended to use the MP3 file directly to avoid
double lossy compression.

MP3 requires more CPU to decode than
:ref:\`ResourceImporterWAV\<class_ResourceImporterWAV\>\`. If you need
to play a lot of simultaneous sounds, it\'s recommended to use WAV for
those sounds instead, especially if targeting low-end devices.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Importing audio samples
  \<../tutorials/assets_pipeline/importing_audio_samples\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------------ -----------------------------
  :ref:\`int\<class_int\>\`       :ref:\`bar_beats\<class_ResourceImporterMP3_property_bar_beats\>\`       `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`beat_count\<class_ResourceImporterMP3_property_beat_count\>\`     `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`bpm\<class_ResourceImporterMP3_property_bpm\>\`                   `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`     :ref:\`loop\<class_ResourceImporterMP3_property_loop\>\`                 `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`loop_offset\<class_ResourceImporterMP3_property_loop_offset\>\`   `0`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------------ -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **bar_beats** = `4`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterMP3_property_bar_beats\>\`

The number of bars within a single beat in the audio track. This is only
relevant for music that wishes to make use of interactive music
functionality, not sound effects.

A more convenient editor for
:ref:\`bar_beats\<class_ResourceImporterMP3_property_bar_beats\>\` is
provided in the **Advanced Import Settings** dialog, as it lets you
preview your changes without having to reimport the audio.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **beat_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterMP3_property_beat_count\>\`

The beat count of the audio track. This is only relevant for music that
wishes to make use of interactive music functionality, not sound
effects.

A more convenient editor for
:ref:\`beat_count\<class_ResourceImporterMP3_property_beat_count\>\` is
provided in the **Advanced Import Settings** dialog, as it lets you
preview your changes without having to reimport the audio.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **bpm** = `0`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterMP3_property_bpm\>\`

The beats per minute of the audio track. This should match the BPM
measure that was used to compose the track. This is only relevant for
music that wishes to make use of interactive music functionality, not
sound effects.

A more convenient editor for
:ref:\`bpm\<class_ResourceImporterMP3_property_bpm\>\` is provided in
the **Advanced Import Settings** dialog, as it lets you preview your
changes without having to reimport the audio.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **loop** = `false`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterMP3_property_loop\>\`

If enabled, the audio will begin playing at the beginning after playback
ends by reaching the end of the audio.

**Note:** In :ref:\`AudioStreamPlayer\<class_AudioStreamPlayer\>\`, the
:ref:\`AudioStreamPlayer.finished\<class_AudioStreamPlayer_signal_finished\>\`
signal won\'t be emitted for looping audio when it reaches the end of
the audio file, as the audio will keep playing indefinitely.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **loop_offset** = `0`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterMP3_property_loop_offset\>\`

Determines where audio will start to loop after playback reaches the end
of the audio. This can be used to only loop a part of the audio file,
which is useful for some ambient sounds or music. The value is
determined in seconds relative to the beginning of the audio. A value of
`0.0`{.docutils .literal} will loop the entire audio file.

Only has an effect if
:ref:\`loop\<class_ResourceImporterMP3_property_loop\>\` is
`true`{.docutils .literal}.

A more convenient editor for
:ref:\`loop_offset\<class_ResourceImporterMP3_property_loop_offset\>\`
is provided in the **Advanced Import Settings** dialog, as it lets you
preview your changes without having to reimport the audio.
:::
:::::::
::::::::
