::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#audiostreamgenerator .section}
[]{#class-audiostreamgenerator}

# AudioStreamGenerator

**Inherits:** :ref:\`AudioStream\<class_AudioStream\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

An audio stream with utilities for procedural sound generation.

::: {#description .classref-introduction-group .section}
## Description

**AudioStreamGenerator** is a type of audio stream that does not play
back sounds on its own; instead, it expects a script to generate audio
data for it. See also
:ref:\`AudioStreamGeneratorPlayback\<class_AudioStreamGeneratorPlayback\>\`.

Here\'s a sample on how to use it to generate a sine wave:

In the example above, the \"AudioStreamPlayer\" node must use an
**AudioStreamGenerator** as its stream. The `fill_buffer`{.docutils
.literal} function provides audio data for approximating a sine wave.

See also
:ref:\`AudioEffectSpectrumAnalyzer\<class_AudioEffectSpectrumAnalyzer\>\`
for performing real-time audio spectrum analysis.

**Note:** Due to performance constraints, this class is best used from
C# or from a compiled language via GDExtension. If you still want to use
this class from GDScript, consider using a lower
:ref:\`mix_rate\<class_AudioStreamGenerator_property_mix_rate\>\` such
as 11,025 Hz or 22,050 Hz.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Audio Generator
  Demo](https://godotengine.org/asset-library/asset/2759){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------- -------------------------------
  :ref:\`float\<class_float\>\`                                                                   :ref:\`buffer_length\<class_AudioStreamGenerator_property_buffer_length\>\`   `0.5`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                                   :ref:\`mix_rate\<class_AudioStreamGenerator_property_mix_rate\>\`             `44100.0`{.docutils .literal}
  :ref:\`AudioStreamGeneratorMixRate\<enum_AudioStreamGenerator_AudioStreamGeneratorMixRate\>\`   :ref:\`mix_rate_mode\<class_AudioStreamGenerator_property_mix_rate_mode\>\`   `2`{.docutils .literal}
  ----------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------- -------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **AudioStreamGeneratorMixRate**:
:ref:\`🔗\<enum_AudioStreamGenerator_AudioStreamGeneratorMixRate\>\`

:ref:\`AudioStreamGeneratorMixRate\<enum_AudioStreamGenerator_AudioStreamGeneratorMixRate\>\`
**MIX_RATE_OUTPUT** = `0`{.docutils .literal}

Current :ref:\`AudioServer\<class_AudioServer\>\` output mixing rate.

:ref:\`AudioStreamGeneratorMixRate\<enum_AudioStreamGenerator_AudioStreamGeneratorMixRate\>\`
**MIX_RATE_INPUT** = `1`{.docutils .literal}

Current :ref:\`AudioServer\<class_AudioServer\>\` input mixing rate.

:ref:\`AudioStreamGeneratorMixRate\<enum_AudioStreamGenerator_AudioStreamGeneratorMixRate\>\`
**MIX_RATE_CUSTOM** = `2`{.docutils .literal}

Custom mixing rate, specified by
:ref:\`mix_rate\<class_AudioStreamGenerator_property_mix_rate\>\`.

:ref:\`AudioStreamGeneratorMixRate\<enum_AudioStreamGenerator_AudioStreamGeneratorMixRate\>\`
**MIX_RATE_MAX** = `3`{.docutils .literal}

Maximum value for the mixing rate mode enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **buffer_length** = `0.5`{.docutils
.literal}
:ref:\`🔗\<class_AudioStreamGenerator_property_buffer_length\>\`

- \|void\| **set_buffer_length**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_buffer_length**()

The length of the buffer to generate (in seconds). Lower values result
in less latency, but require the script to generate audio data faster,
resulting in increased CPU usage and more risk for audio cracking if the
CPU can\'t keep up.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **mix_rate** = `44100.0`{.docutils
.literal} :ref:\`🔗\<class_AudioStreamGenerator_property_mix_rate\>\`

- \|void\| **set_mix_rate**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_mix_rate**()

The sample rate to use (in Hz). Higher values are more demanding for the
CPU to generate, but result in better quality.

In games, common sample rates in use are `11025`{.docutils .literal},
`16000`{.docutils .literal}, `22050`{.docutils .literal},
`32000`{.docutils .literal}, `44100`{.docutils .literal}, and
`48000`{.docutils .literal}.

According to the [Nyquist-Shannon sampling
theorem](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem){.reference
.external}, there is no quality difference to human hearing when going
past 40,000 Hz (since most humans can only hear up to \~20,000 Hz, often
less). If you are generating lower-pitched sounds such as voices, lower
sample rates such as `32000`{.docutils .literal} or `22050`{.docutils
.literal} may be usable with no loss in quality.

**Note:** **AudioStreamGenerator** is not automatically resampling input
data, to produce expected result
:ref:\`mix_rate_mode\<class_AudioStreamGenerator_property_mix_rate_mode\>\`
should match the sampling rate of input data.

**Note:** If you are using
:ref:\`AudioEffectCapture\<class_AudioEffectCapture\>\` as the source of
your data, set
:ref:\`mix_rate_mode\<class_AudioStreamGenerator_property_mix_rate_mode\>\`
to
:ref:\`MIX_RATE_INPUT\<class_AudioStreamGenerator_constant_MIX_RATE_INPUT\>\`
or
:ref:\`MIX_RATE_OUTPUT\<class_AudioStreamGenerator_constant_MIX_RATE_OUTPUT\>\`
to automatically match current :ref:\`AudioServer\<class_AudioServer\>\`
mixing rate.

------------------------------------------------------------------------

:ref:\`AudioStreamGeneratorMixRate\<enum_AudioStreamGenerator_AudioStreamGeneratorMixRate\>\`
**mix_rate_mode** = `2`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamGenerator_property_mix_rate_mode\>\`

- \|void\| **set_mix_rate_mode**(value:
  :ref:\`AudioStreamGeneratorMixRate\<enum_AudioStreamGenerator_AudioStreamGeneratorMixRate\>\`)
- :ref:\`AudioStreamGeneratorMixRate\<enum_AudioStreamGenerator_AudioStreamGeneratorMixRate\>\`
  **get_mix_rate_mode**()

Mixing rate mode. If set to
:ref:\`MIX_RATE_CUSTOM\<class_AudioStreamGenerator_constant_MIX_RATE_CUSTOM\>\`,
:ref:\`mix_rate\<class_AudioStreamGenerator_property_mix_rate\>\` is
used, otherwise current :ref:\`AudioServer\<class_AudioServer\>\` mixing
rate is used.
:::
::::::::
:::::::::
