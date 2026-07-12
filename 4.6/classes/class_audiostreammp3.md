:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#audiostreammp3 .section}
[]{#class-audiostreammp3}

# AudioStreamMP3

**Inherits:** :ref:\`AudioStream\<class_AudioStream\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

MP3 audio stream driver.

::: {#description .classref-introduction-group .section}
## Description

MP3 audio stream driver. See
:ref:\`data\<class_AudioStreamMP3_property_data\>\` if you want to load
an MP3 file at run-time.

**Note:** This class can optionally support legacy MP1 and MP2 formats,
provided that the engine is compiled with the
`minimp3_extra_formats=yes`{.docutils .literal} SCons option. These
extra formats are not enabled by default.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------- ------------------------------------------------------------------- -----------------------------------------
  :ref:\`int\<class_int\>\`                           :ref:\`bar_beats\<class_AudioStreamMP3_property_bar_beats\>\`       `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`                           :ref:\`beat_count\<class_AudioStreamMP3_property_beat_count\>\`     `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                       :ref:\`bpm\<class_AudioStreamMP3_property_bpm\>\`                   `0.0`{.docutils .literal}
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`data\<class_AudioStreamMP3_property_data\>\`                 `PackedByteArray()`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                         :ref:\`loop\<class_AudioStreamMP3_property_loop\>\`                 `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                       :ref:\`loop_offset\<class_AudioStreamMP3_property_loop_offset\>\`   `0.0`{.docutils .literal}
  --------------------------------------------------- ------------------------------------------------------------------- -----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`AudioStreamMP3\<class_AudioStreamMP3\>\`   :ref:\`load_from_buffer\<class_AudioStreamMP3_method_load_from_buffer\>\`(stream_data: :ref:\`PackedByteArray\<class_PackedByteArray\>\`) \|static\|
  :ref:\`AudioStreamMP3\<class_AudioStreamMP3\>\`   :ref:\`load_from_file\<class_AudioStreamMP3_method_load_from_file\>\`(path: :ref:\`String\<class_String\>\`) \|static\|
  ------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

:::::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **bar_beats** = `4`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamMP3_property_bar_beats\>\`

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
:ref:\`🔗\<class_AudioStreamMP3_property_beat_count\>\`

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
:ref:\`🔗\<class_AudioStreamMP3_property_bpm\>\`

- \|void\| **set_bpm**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_bpm**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **data** =
`PackedByteArray()`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamMP3_property_data\>\`

- \|void\| **set_data**(value:
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
- :ref:\`PackedByteArray\<class_PackedByteArray\>\` **get_data**()

Contains the audio data in bytes.

You can load a file without having to import it beforehand using the
code snippet below. Keep in mind that this snippet loads the whole file
into memory and may not be ideal for huge files (hundreds of megabytes
or more).

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedByteArray\<class_PackedByteArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **loop** = `false`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamMP3_property_loop\>\`

- \|void\| **set_loop**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **has_loop**()

If `true`{.docutils .literal}, the stream will automatically loop when
it reaches the end.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **loop_offset** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_AudioStreamMP3_property_loop_offset\>\`

- \|void\| **set_loop_offset**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_loop_offset**()

Time in seconds at which the stream starts after being looped.
::::::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`AudioStreamMP3\<class_AudioStreamMP3\>\`
**load_from_buffer**(stream_data:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`) \|static\|
:ref:\`🔗\<class_AudioStreamMP3_method_load_from_buffer\>\`

Creates a new **AudioStreamMP3** instance from the given buffer. The
buffer must contain MP3 data.

------------------------------------------------------------------------

:ref:\`AudioStreamMP3\<class_AudioStreamMP3\>\` **load_from_file**(path:
:ref:\`String\<class_String\>\`) \|static\|
:ref:\`🔗\<class_AudioStreamMP3_method_load_from_file\>\`

Creates a new **AudioStreamMP3** instance from the given file path. The
file must be in MP3 format.
:::
:::::::::::
::::::::::::
