::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#audiostreamwav .section}
[]{#class-audiostreamwav}

# AudioStreamWAV

**Inherits:** :ref:\`AudioStream\<class_AudioStream\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Stores audio data loaded from WAV files.

::: {#description .classref-introduction-group .section}
## Description

AudioStreamWAV stores sound samples loaded from WAV files. To play the
stored sound, use an
:ref:\`AudioStreamPlayer\<class_AudioStreamPlayer\>\` (for
non-positional audio) or
:ref:\`AudioStreamPlayer2D\<class_AudioStreamPlayer2D\>\`/:ref:\`AudioStreamPlayer3D\<class_AudioStreamPlayer3D\>\`
(for positional audio). The sound can be looped.

This class can also be used to store dynamically-generated PCM audio
data. See also
:ref:\`AudioStreamGenerator\<class_AudioStreamGenerator\>\` for
procedural audio generation.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Runtime file loading and saving
  \<../tutorials/io/runtime_file_loading_and_saving\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------- ----------------------------------------------------------------- -----------------------------------------
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`   :ref:\`data\<class_AudioStreamWAV_property_data\>\`               `PackedByteArray()`{.docutils .literal}
  :ref:\`Format\<enum_AudioStreamWAV_Format\>\`       :ref:\`format\<class_AudioStreamWAV_property_format\>\`           `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                           :ref:\`loop_begin\<class_AudioStreamWAV_property_loop_begin\>\`   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                           :ref:\`loop_end\<class_AudioStreamWAV_property_loop_end\>\`       `0`{.docutils .literal}
  :ref:\`LoopMode\<enum_AudioStreamWAV_LoopMode\>\`   :ref:\`loop_mode\<class_AudioStreamWAV_property_loop_mode\>\`     `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                           :ref:\`mix_rate\<class_AudioStreamWAV_property_mix_rate\>\`       `44100`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                         :ref:\`stereo\<class_AudioStreamWAV_property_stereo\>\`           `false`{.docutils .literal}
  :ref:\`Dictionary\<class_Dictionary\>\`             :ref:\`tags\<class_AudioStreamWAV_property_tags\>\`               `{}`{.docutils .literal}
  --------------------------------------------------- ----------------------------------------------------------------- -----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`AudioStreamWAV\<class_AudioStreamWAV\>\`   :ref:\`load_from_buffer\<class_AudioStreamWAV_method_load_from_buffer\>\`(stream_data: :ref:\`PackedByteArray\<class_PackedByteArray\>\`, options: :ref:\`Dictionary\<class_Dictionary\>\` = {}) \|static\|
  :ref:\`AudioStreamWAV\<class_AudioStreamWAV\>\`   :ref:\`load_from_file\<class_AudioStreamWAV_method_load_from_file\>\`(path: :ref:\`String\<class_String\>\`, options: :ref:\`Dictionary\<class_Dictionary\>\` = {}) \|static\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`        :ref:\`save_to_wav\<class_AudioStreamWAV_method_save_to_wav\>\`(path: :ref:\`String\<class_String\>\`)
  ------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Format**: :ref:\`🔗\<enum_AudioStreamWAV_Format\>\`

:ref:\`Format\<enum_AudioStreamWAV_Format\>\` **FORMAT_8_BITS** =
`0`{.docutils .literal}

8-bit PCM audio codec.

:ref:\`Format\<enum_AudioStreamWAV_Format\>\` **FORMAT_16_BITS** =
`1`{.docutils .literal}

16-bit PCM audio codec.

:ref:\`Format\<enum_AudioStreamWAV_Format\>\` **FORMAT_IMA_ADPCM** =
`2`{.docutils .literal}

Audio is lossily compressed as IMA ADPCM.

:ref:\`Format\<enum_AudioStreamWAV_Format\>\` **FORMAT_QOA** =
`3`{.docutils .literal}

Audio is lossily compressed as [Quite OK
Audio](https://qoaformat.org/){.reference .external}.

------------------------------------------------------------------------

enum **LoopMode**: :ref:\`🔗\<enum_AudioStreamWAV_LoopMode\>\`

:ref:\`LoopMode\<enum_AudioStreamWAV_LoopMode\>\` **LOOP_DISABLED** =
`0`{.docutils .literal}

Audio does not loop.

:ref:\`LoopMode\<enum_AudioStreamWAV_LoopMode\>\` **LOOP_FORWARD** =
`1`{.docutils .literal}

Audio loops the data between
:ref:\`loop_begin\<class_AudioStreamWAV_property_loop_begin\>\` and
:ref:\`loop_end\<class_AudioStreamWAV_property_loop_end\>\`, playing
forward only.

:ref:\`LoopMode\<enum_AudioStreamWAV_LoopMode\>\` **LOOP_PINGPONG** =
`2`{.docutils .literal}

Audio loops the data between
:ref:\`loop_begin\<class_AudioStreamWAV_property_loop_begin\>\` and
:ref:\`loop_end\<class_AudioStreamWAV_property_loop_end\>\`, playing
back and forth.

:ref:\`LoopMode\<enum_AudioStreamWAV_LoopMode\>\` **LOOP_BACKWARD** =
`3`{.docutils .literal}

Audio loops the data between
:ref:\`loop_begin\<class_AudioStreamWAV_property_loop_begin\>\` and
:ref:\`loop_end\<class_AudioStreamWAV_property_loop_end\>\`, playing
backward only.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`PackedByteArray\<class_PackedByteArray\>\` **data** =
`PackedByteArray()`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamWAV_property_data\>\`

- \|void\| **set_data**(value:
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
- :ref:\`PackedByteArray\<class_PackedByteArray\>\` **get_data**()

Contains the audio data in bytes.

**Note:** If :ref:\`format\<class_AudioStreamWAV_property_format\>\` is
set to
:ref:\`FORMAT_8_BITS\<class_AudioStreamWAV_constant_FORMAT_8_BITS\>\`,
this property expects signed 8-bit PCM data. To convert from unsigned
8-bit PCM, subtract 128 from each byte.

**Note:** If :ref:\`format\<class_AudioStreamWAV_property_format\>\` is
set to :ref:\`FORMAT_QOA\<class_AudioStreamWAV_constant_FORMAT_QOA\>\`,
this property expects data from a full QOA file.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedByteArray\<class_PackedByteArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`Format\<enum_AudioStreamWAV_Format\>\` **format** = `0`{.docutils
.literal} :ref:\`🔗\<class_AudioStreamWAV_property_format\>\`

- \|void\| **set_format**(value:
  :ref:\`Format\<enum_AudioStreamWAV_Format\>\`)
- :ref:\`Format\<enum_AudioStreamWAV_Format\>\` **get_format**()

Audio format.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **loop_begin** = `0`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamWAV_property_loop_begin\>\`

- \|void\| **set_loop_begin**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_loop_begin**()

The loop start point (in number of samples, relative to the beginning of
the stream).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **loop_end** = `0`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamWAV_property_loop_end\>\`

- \|void\| **set_loop_end**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_loop_end**()

The loop end point (in number of samples, relative to the beginning of
the stream).

------------------------------------------------------------------------

:ref:\`LoopMode\<enum_AudioStreamWAV_LoopMode\>\` **loop_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamWAV_property_loop_mode\>\`

- \|void\| **set_loop_mode**(value:
  :ref:\`LoopMode\<enum_AudioStreamWAV_LoopMode\>\`)
- :ref:\`LoopMode\<enum_AudioStreamWAV_LoopMode\>\` **get_loop_mode**()

The loop mode.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **mix_rate** = `44100`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamWAV_property_mix_rate\>\`

- \|void\| **set_mix_rate**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_mix_rate**()

The sample rate for mixing this audio. Higher values require more
storage space, but result in better quality.

In games, common sample rates in use are `11025`{.docutils .literal},
`16000`{.docutils .literal}, `22050`{.docutils .literal},
`32000`{.docutils .literal}, `44100`{.docutils .literal}, and
`48000`{.docutils .literal}.

According to the [Nyquist-Shannon sampling
theorem](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem){.reference
.external}, there is no quality difference to human hearing when going
past 40,000 Hz (since most humans can only hear up to \~20,000 Hz, often
less). If you are using lower-pitched sounds such as voices, lower
sample rates such as `32000`{.docutils .literal} or `22050`{.docutils
.literal} may be usable with no loss in quality.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **stereo** = `false`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamWAV_property_stereo\>\`

- \|void\| **set_stereo**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_stereo**()

If `true`{.docutils .literal}, audio is stereo.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **tags** = `{}`{.docutils
.literal} :ref:\`🔗\<class_AudioStreamWAV_property_tags\>\`

- \|void\| **set_tags**(value: :ref:\`Dictionary\<class_Dictionary\>\`)
- :ref:\`Dictionary\<class_Dictionary\>\` **get_tags**()

Contains user-defined tags if found in the WAV data.

Commonly used tags include `title`{.docutils .literal},
`artist`{.docutils .literal}, `album`{.docutils .literal},
`tracknumber`{.docutils .literal}, and `date`{.docutils .literal}
(`date`{.docutils .literal} does not have a standard date format).

**Note:** No tag is *guaranteed* to be present in every file, so make
sure to account for the keys not always existing.

**Note:** Only WAV files using a `LIST`{.docutils .literal} chunk with
an identifier of `INFO`{.docutils .literal} to encode the tags are
currently supported.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`AudioStreamWAV\<class_AudioStreamWAV\>\`
**load_from_buffer**(stream_data:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`, options:
:ref:\`Dictionary\<class_Dictionary\>\` = {}) \|static\|
:ref:\`🔗\<class_AudioStreamWAV_method_load_from_buffer\>\`

Creates a new **AudioStreamWAV** instance from the given buffer. The
buffer must contain WAV data.

The keys and values of `options`{.docutils .literal} match the
properties of :ref:\`ResourceImporterWAV\<class_ResourceImporterWAV\>\`.
The usage of `options`{.docutils .literal} is identical to
:ref:\`load_from_file()\<class_AudioStreamWAV_method_load_from_file\>\`.

------------------------------------------------------------------------

:ref:\`AudioStreamWAV\<class_AudioStreamWAV\>\` **load_from_file**(path:
:ref:\`String\<class_String\>\`, options:
:ref:\`Dictionary\<class_Dictionary\>\` = {}) \|static\|
:ref:\`🔗\<class_AudioStreamWAV_method_load_from_file\>\`

Creates a new **AudioStreamWAV** instance from the given file path. The
file must be in WAV format.

The keys and values of `options`{.docutils .literal} match the
properties of :ref:\`ResourceImporterWAV\<class_ResourceImporterWAV\>\`.

**Example:** Load the first file dropped as a WAV and play it:

``` literal-block

@onready var audio_player = $AudioStreamPlayer

func _ready():
    get_window().files_dropped.connect(_on_files_dropped)

func _on_files_dropped(files):
    if files[0].get_extension() == "wav":
        audio_player.stream = AudioStreamWAV.load_from_file(files[0], {
                "force/max_rate": true,
                "force/max_rate_hz": 11025
            })
        audio_player.play()
```

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **save_to_wav**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_AudioStreamWAV_method_save_to_wav\>\`

Saves the AudioStreamWAV as a WAV file to `path`{.docutils .literal}.
Samples with IMA ADPCM or Quite OK Audio formats can\'t be saved.

**Note:** A `.wav`{.docutils .literal} extension is automatically
appended to `path`{.docutils .literal} if it is missing.
:::
::::::::::
:::::::::::
