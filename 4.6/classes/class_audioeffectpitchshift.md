::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#audioeffectpitchshift .section}
[]{#class-audioeffectpitchshift}

# AudioEffectPitchShift

**Inherits:** :ref:\`AudioEffect\<class_AudioEffect\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Adds a pitch-shifting audio effect to an audio bus.

Raises or lowers the pitch of original sound.

::: {#description .classref-introduction-group .section}
## Description

Allows modulation of pitch independently of tempo. All frequencies can
be increased/decreased with minimal effect on transients.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Audio buses \<../tutorials/audio/audio_buses\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------- ---------------------------------------------------------------------------- ---------------------------
  :ref:\`FFTSize\<enum_AudioEffectPitchShift_FFTSize\>\`   :ref:\`fft_size\<class_AudioEffectPitchShift_property_fft_size\>\`           `3`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                :ref:\`oversampling\<class_AudioEffectPitchShift_property_oversampling\>\`   `4`{.docutils .literal}
  :ref:\`float\<class_float\>\`                            :ref:\`pitch_scale\<class_AudioEffectPitchShift_property_pitch_scale\>\`     `1.0`{.docutils .literal}
  -------------------------------------------------------- ---------------------------------------------------------------------------- ---------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **FFTSize**: :ref:\`🔗\<enum_AudioEffectPitchShift_FFTSize\>\`

:ref:\`FFTSize\<enum_AudioEffectPitchShift_FFTSize\>\` **FFT_SIZE_256**
= `0`{.docutils .literal}

Use a buffer of 256 samples for the Fast Fourier transform. Lowest
latency, but least stable over time.

:ref:\`FFTSize\<enum_AudioEffectPitchShift_FFTSize\>\` **FFT_SIZE_512**
= `1`{.docutils .literal}

Use a buffer of 512 samples for the Fast Fourier transform. Low latency,
but less stable over time.

:ref:\`FFTSize\<enum_AudioEffectPitchShift_FFTSize\>\` **FFT_SIZE_1024**
= `2`{.docutils .literal}

Use a buffer of 1024 samples for the Fast Fourier transform. This is a
compromise between latency and stability over time.

:ref:\`FFTSize\<enum_AudioEffectPitchShift_FFTSize\>\` **FFT_SIZE_2048**
= `3`{.docutils .literal}

Use a buffer of 2048 samples for the Fast Fourier transform. High
latency, but stable over time.

:ref:\`FFTSize\<enum_AudioEffectPitchShift_FFTSize\>\` **FFT_SIZE_4096**
= `4`{.docutils .literal}

Use a buffer of 4096 samples for the Fast Fourier transform. Highest
latency, but most stable over time.

:ref:\`FFTSize\<enum_AudioEffectPitchShift_FFTSize\>\` **FFT_SIZE_MAX**
= `5`{.docutils .literal}

Represents the size of the
:ref:\`FFTSize\<enum_AudioEffectPitchShift_FFTSize\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`FFTSize\<enum_AudioEffectPitchShift_FFTSize\>\` **fft_size** =
`3`{.docutils .literal}
:ref:\`🔗\<class_AudioEffectPitchShift_property_fft_size\>\`

- \|void\| **set_fft_size**(value:
  :ref:\`FFTSize\<enum_AudioEffectPitchShift_FFTSize\>\`)
- :ref:\`FFTSize\<enum_AudioEffectPitchShift_FFTSize\>\`
  **get_fft_size**()

The size of the [Fast Fourier
transform](https://en.wikipedia.org/wiki/Fast_Fourier_transform){.reference
.external} buffer. Higher values smooth out the effect over time, but
have greater latency. The effects of this higher latency are especially
noticeable on sounds that have sudden amplitude changes.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **oversampling** = `4`{.docutils .literal}
:ref:\`🔗\<class_AudioEffectPitchShift_property_oversampling\>\`

- \|void\| **set_oversampling**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_oversampling**()

The oversampling factor to use. Higher values result in better quality,
but are more demanding on the CPU and may cause audio cracking if the
CPU can\'t keep up.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **pitch_scale** = `1.0`{.docutils
.literal}
:ref:\`🔗\<class_AudioEffectPitchShift_property_pitch_scale\>\`

- \|void\| **set_pitch_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_pitch_scale**()

The pitch scale to use. `1.0`{.docutils .literal} is the default pitch
and plays sounds unaffected.
:ref:\`pitch_scale\<class_AudioEffectPitchShift_property_pitch_scale\>\`
can range from `0.0`{.docutils .literal} (infinitely low pitch,
inaudible) to `16`{.docutils .literal} (16 times higher than the initial
pitch).
:::
::::::::
:::::::::
