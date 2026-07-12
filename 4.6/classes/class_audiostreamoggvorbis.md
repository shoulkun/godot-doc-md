::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#audiostreamoggvorbis .section}
[]{#class-audiostreamoggvorbis}

# AudioStreamOggVorbis

**Inherits:** :ref:\`AudioStream\<class_AudioStream\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A class representing an Ogg Vorbis audio stream.

::: {#description .classref-introduction-group .section}
## Description

The AudioStreamOggVorbis class is a specialized
:ref:\`AudioStream\<class_AudioStream\>\` for handling Ogg Vorbis file
formats. It offers functionality for loading and playing back Ogg Vorbis
files, as well as managing looping and other playback properties. This
class is part of the audio stream system, which also supports WAV files
through the :ref:\`AudioStreamWAV\<class_AudioStreamWAV\>\` class.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Runtime file loading and saving
  \<../tutorials/io/runtime_file_loading_and_saving\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------- --------------------------------------------------------------------------------- -----------------------------
  :ref:\`int\<class_int\>\`                               :ref:\`bar_beats\<class_AudioStreamOggVorbis_property_bar_beats\>\`               `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`                               :ref:\`beat_count\<class_AudioStreamOggVorbis_property_beat_count\>\`             `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                           :ref:\`bpm\<class_AudioStreamOggVorbis_property_bpm\>\`                           `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                             :ref:\`loop\<class_AudioStreamOggVorbis_property_loop\>\`                         `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                           :ref:\`loop_offset\<class_AudioStreamOggVorbis_property_loop_offset\>\`           `0.0`{.docutils .literal}
  :ref:\`OggPacketSequence\<class_OggPacketSequence\>\`   :ref:\`packet_sequence\<class_AudioStreamOggVorbis_property_packet_sequence\>\`    
  :ref:\`Dictionary\<class_Dictionary\>\`                 :ref:\`tags\<class_AudioStreamOggVorbis_property_tags\>\`                         `{}`{.docutils .literal}
  ------------------------------------------------------- --------------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`AudioStreamOggVorbis\<class_AudioStreamOggVorbis\>\`   :ref:\`load_from_buffer\<class_AudioStreamOggVorbis_method_load_from_buffer\>\`(stream_data: :ref:\`PackedByteArray\<class_PackedByteArray\>\`) \|static\|
  :ref:\`AudioStreamOggVorbis\<class_AudioStreamOggVorbis\>\`   :ref:\`load_from_file\<class_AudioStreamOggVorbis_method_load_from_file\>\`(path: :ref:\`String\<class_String\>\`) \|static\|
  ------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

:::::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **bar_beats** = `4`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamOggVorbis_property_bar_beats\>\`

- \|void\| **set_bar_beats**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_bar_beats**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **beat_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamOggVorbis_property_beat_count\>\`

- \|void\| **set_beat_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_beat_count**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **bpm** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamOggVorbis_property_bpm\>\`

- \|void\| **set_bpm**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_bpm**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **loop** = `false`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamOggVorbis_property_loop\>\`

- \|void\| **set_loop**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **has_loop**()

If `true`{.docutils .literal}, the audio will play again from the
specified
:ref:\`loop_offset\<class_AudioStreamOggVorbis_property_loop_offset\>\`
once it is done playing. Useful for ambient sounds and background music.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **loop_offset** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_AudioStreamOggVorbis_property_loop_offset\>\`

- \|void\| **set_loop_offset**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_loop_offset**()

Time in seconds at which the stream starts after being looped.

------------------------------------------------------------------------

:ref:\`OggPacketSequence\<class_OggPacketSequence\>\`
**packet_sequence**
:ref:\`🔗\<class_AudioStreamOggVorbis_property_packet_sequence\>\`

- \|void\| **set_packet_sequence**(value:
  :ref:\`OggPacketSequence\<class_OggPacketSequence\>\`)
- :ref:\`OggPacketSequence\<class_OggPacketSequence\>\`
  **get_packet_sequence**()

Contains the raw Ogg data for this stream.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **tags** = `{}`{.docutils
.literal} :ref:\`🔗\<class_AudioStreamOggVorbis_property_tags\>\`

- \|void\| **set_tags**(value: :ref:\`Dictionary\<class_Dictionary\>\`)
- :ref:\`Dictionary\<class_Dictionary\>\` **get_tags**()

Contains user-defined tags if found in the Ogg Vorbis data.

Commonly used tags include `title`{.docutils .literal},
`artist`{.docutils .literal}, `album`{.docutils .literal},
`tracknumber`{.docutils .literal}, and `date`{.docutils .literal}
(`date`{.docutils .literal} does not have a standard date format).

**Note:** No tag is *guaranteed* to be present in every file, so make
sure to account for the keys not always existing.
::::::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`AudioStreamOggVorbis\<class_AudioStreamOggVorbis\>\`
**load_from_buffer**(stream_data:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`) \|static\|
:ref:\`🔗\<class_AudioStreamOggVorbis_method_load_from_buffer\>\`

Creates a new **AudioStreamOggVorbis** instance from the given buffer.
The buffer must contain Ogg Vorbis data.

------------------------------------------------------------------------

:ref:\`AudioStreamOggVorbis\<class_AudioStreamOggVorbis\>\`
**load_from_file**(path: :ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_AudioStreamOggVorbis_method_load_from_file\>\`

Creates a new **AudioStreamOggVorbis** instance from the given file
path. The file must be in Ogg Vorbis format.
:::
::::::::::::
:::::::::::::
