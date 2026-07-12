:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#audiostreamrandomizer .section}
[]{#class-audiostreamrandomizer}

# AudioStreamRandomizer

**Inherits:** :ref:\`AudioStream\<class_AudioStream\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Wraps a pool of audio streams with pitch and volume shifting.

::: {#description .classref-introduction-group .section}
## Description

Picks a random AudioStream from the pool, depending on the playback
mode, and applies random pitch shifting and volume shifting during
playback.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------ -------------------------------------------------------------------------------------------------- ---------------------------
  :ref:\`PlaybackMode\<enum_AudioStreamRandomizer_PlaybackMode\>\`   :ref:\`playback_mode\<class_AudioStreamRandomizer_property_playback_mode\>\`                       `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                      :ref:\`random_pitch\<class_AudioStreamRandomizer_property_random_pitch\>\`                         `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                      :ref:\`random_pitch_semitones\<class_AudioStreamRandomizer_property_random_pitch_semitones\>\`     `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                      :ref:\`random_volume_offset_db\<class_AudioStreamRandomizer_property_random_volume_offset_db\>\`   `0.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                          :ref:\`streams_count\<class_AudioStreamRandomizer_property_streams_count\>\`                       `0`{.docutils .literal}
  ------------------------------------------------------------------ -------------------------------------------------------------------------------------------------- ---------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                    :ref:\`add_stream\<class_AudioStreamRandomizer_method_add_stream\>\`(index: :ref:\`int\<class_int\>\`, stream: :ref:\`AudioStream\<class_AudioStream\>\`, weight: :ref:\`float\<class_float\>\` = 1.0)
  :ref:\`AudioStream\<class_AudioStream\>\`   :ref:\`get_stream\<class_AudioStreamRandomizer_method_get_stream\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`               :ref:\`get_stream_probability_weight\<class_AudioStreamRandomizer_method_get_stream_probability_weight\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                    :ref:\`move_stream\<class_AudioStreamRandomizer_method_move_stream\>\`(index_from: :ref:\`int\<class_int\>\`, index_to: :ref:\`int\<class_int\>\`)
  \|void\|                                    :ref:\`remove_stream\<class_AudioStreamRandomizer_method_remove_stream\>\`(index: :ref:\`int\<class_int\>\`)
  \|void\|                                    :ref:\`set_stream\<class_AudioStreamRandomizer_method_set_stream\>\`(index: :ref:\`int\<class_int\>\`, stream: :ref:\`AudioStream\<class_AudioStream\>\`)
  \|void\|                                    :ref:\`set_stream_probability_weight\<class_AudioStreamRandomizer_method_set_stream_probability_weight\>\`(index: :ref:\`int\<class_int\>\`, weight: :ref:\`float\<class_float\>\`)
  ------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **PlaybackMode**:
:ref:\`🔗\<enum_AudioStreamRandomizer_PlaybackMode\>\`

:ref:\`PlaybackMode\<enum_AudioStreamRandomizer_PlaybackMode\>\`
**PLAYBACK_RANDOM_NO_REPEATS** = `0`{.docutils .literal}

Pick a stream at random according to the probability weights chosen for
each stream, but avoid playing the same stream twice in a row whenever
possible. If only 1 sound is present in the pool, the same sound will
always play, effectively allowing repeats to occur.

:ref:\`PlaybackMode\<enum_AudioStreamRandomizer_PlaybackMode\>\`
**PLAYBACK_RANDOM** = `1`{.docutils .literal}

Pick a stream at random according to the probability weights chosen for
each stream. If only 1 sound is present in the pool, the same sound will
always play.

:ref:\`PlaybackMode\<enum_AudioStreamRandomizer_PlaybackMode\>\`
**PLAYBACK_SEQUENTIAL** = `2`{.docutils .literal}

Play streams in the order they appear in the stream pool. If only 1
sound is present in the pool, the same sound will always play.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`PlaybackMode\<enum_AudioStreamRandomizer_PlaybackMode\>\`
**playback_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamRandomizer_property_playback_mode\>\`

- \|void\| **set_playback_mode**(value:
  :ref:\`PlaybackMode\<enum_AudioStreamRandomizer_PlaybackMode\>\`)
- :ref:\`PlaybackMode\<enum_AudioStreamRandomizer_PlaybackMode\>\`
  **get_playback_mode**()

Controls how this AudioStreamRandomizer picks which AudioStream to play
next.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **random_pitch** = `1.0`{.docutils
.literal}
:ref:\`🔗\<class_AudioStreamRandomizer_property_random_pitch\>\`

- \|void\| **set_random_pitch**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_random_pitch**()

The largest possible frequency multiplier of the random pitch variation.
Pitch will be randomly chosen within a range of
`1.0 / random_pitch`{.docutils .literal} and `random_pitch`{.docutils
.literal}. A value of `1.0`{.docutils .literal} means no variation. A
value of `2.0`{.docutils .literal} means pitch will be randomized
between double and half.

**Note:** Setting this property also sets
:ref:\`random_pitch_semitones\<class_AudioStreamRandomizer_property_random_pitch_semitones\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **random_pitch_semitones** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamRandomizer_property_random_pitch_semitones\>\`

- \|void\| **set_random_pitch_semitones**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_random_pitch_semitones**()

The largest possible distance, in semitones, of the random pitch
variation. A value of `0.0`{.docutils .literal} means no variation.

**Note:** Setting this property also sets
:ref:\`random_pitch\<class_AudioStreamRandomizer_property_random_pitch\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **random_volume_offset_db** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamRandomizer_property_random_volume_offset_db\>\`

- \|void\| **set_random_volume_offset_db**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_random_volume_offset_db**()

The intensity of random volume variation. Volume will be increased or
decreased by a random value up to `random_volume_offset_db`{.docutils
.literal}. A value of `0.0`{.docutils .literal} means no variation. A
value of `3.0`{.docutils .literal} means volume will be randomized
between [`-3.0`{.docutils .literal}](.pre)` dB`{.docutils .literal} and
`+3.0 dB`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **streams_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamRandomizer_property_streams_count\>\`

- \|void\| **set_streams_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_streams_count**()

The number of streams in the stream pool.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_stream**(index: :ref:\`int\<class_int\>\`, stream:
:ref:\`AudioStream\<class_AudioStream\>\`, weight:
:ref:\`float\<class_float\>\` = 1.0)
:ref:\`🔗\<class_AudioStreamRandomizer_method_add_stream\>\`

Insert a stream at the specified index. If the index is less than zero,
the insertion occurs at the end of the underlying pool.

------------------------------------------------------------------------

:ref:\`AudioStream\<class_AudioStream\>\` **get_stream**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AudioStreamRandomizer_method_get_stream\>\`

Returns the stream at the specified index.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_stream_probability_weight**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AudioStreamRandomizer_method_get_stream_probability_weight\>\`

Returns the probability weight associated with the stream at the given
index.

------------------------------------------------------------------------

\|void\| **move_stream**(index_from: :ref:\`int\<class_int\>\`,
index_to: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_AudioStreamRandomizer_method_move_stream\>\`

Move a stream from one index to another.

------------------------------------------------------------------------

\|void\| **remove_stream**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_AudioStreamRandomizer_method_remove_stream\>\`

Remove the stream at the specified index.

------------------------------------------------------------------------

\|void\| **set_stream**(index: :ref:\`int\<class_int\>\`, stream:
:ref:\`AudioStream\<class_AudioStream\>\`)
:ref:\`🔗\<class_AudioStreamRandomizer_method_set_stream\>\`

Set the AudioStream at the specified index.

------------------------------------------------------------------------

\|void\| **set_stream_probability_weight**(index:
:ref:\`int\<class_int\>\`, weight: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_AudioStreamRandomizer_method_set_stream_probability_weight\>\`

Set the probability weight of the stream at the specified index. The
higher this value, the more likely that the randomizer will choose this
stream during random playback modes.
:::
:::::::::
::::::::::
