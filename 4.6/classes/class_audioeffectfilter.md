::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#audioeffectfilter .section}
[]{#class-audioeffectfilter}

# AudioEffectFilter

**Inherits:** :ref:\`AudioEffect\<class_AudioEffect\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`AudioEffectBandLimitFilter\<class_AudioEffectBandLimitFilter\>\`,
:ref:\`AudioEffectBandPassFilter\<class_AudioEffectBandPassFilter\>\`,
:ref:\`AudioEffectHighPassFilter\<class_AudioEffectHighPassFilter\>\`,
:ref:\`AudioEffectHighShelfFilter\<class_AudioEffectHighShelfFilter\>\`,
:ref:\`AudioEffectLowPassFilter\<class_AudioEffectLowPassFilter\>\`,
:ref:\`AudioEffectLowShelfFilter\<class_AudioEffectLowShelfFilter\>\`,
:ref:\`AudioEffectNotchFilter\<class_AudioEffectNotchFilter\>\`

Adds a filter to the audio bus.

::: {#description .classref-introduction-group .section}
## Description

Allows frequencies other than the
:ref:\`cutoff_hz\<class_AudioEffectFilter_property_cutoff_hz\>\` to
pass.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Audio buses \<../tutorials/audio/audio_buses\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------ ------------------------------------------------------------------ ------------------------------
  :ref:\`float\<class_float\>\`                          :ref:\`cutoff_hz\<class_AudioEffectFilter_property_cutoff_hz\>\`   `2000.0`{.docutils .literal}
  :ref:\`FilterDB\<enum_AudioEffectFilter_FilterDB\>\`   :ref:\`db\<class_AudioEffectFilter_property_db\>\`                 `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                          :ref:\`gain\<class_AudioEffectFilter_property_gain\>\`             `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                          :ref:\`resonance\<class_AudioEffectFilter_property_resonance\>\`   `0.5`{.docutils .literal}
  ------------------------------------------------------ ------------------------------------------------------------------ ------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **FilterDB**: :ref:\`🔗\<enum_AudioEffectFilter_FilterDB\>\`

:ref:\`FilterDB\<enum_AudioEffectFilter_FilterDB\>\` **FILTER_6DB** =
`0`{.docutils .literal}

Cutting off at 6dB per octave.

:ref:\`FilterDB\<enum_AudioEffectFilter_FilterDB\>\` **FILTER_12DB** =
`1`{.docutils .literal}

Cutting off at 12dB per octave.

:ref:\`FilterDB\<enum_AudioEffectFilter_FilterDB\>\` **FILTER_18DB** =
`2`{.docutils .literal}

Cutting off at 18dB per octave.

:ref:\`FilterDB\<enum_AudioEffectFilter_FilterDB\>\` **FILTER_24DB** =
`3`{.docutils .literal}

Cutting off at 24dB per octave.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **cutoff_hz** = `2000.0`{.docutils
.literal} :ref:\`🔗\<class_AudioEffectFilter_property_cutoff_hz\>\`

- \|void\| **set_cutoff**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_cutoff**()

Threshold frequency for the filter, in Hz.

------------------------------------------------------------------------

:ref:\`FilterDB\<enum_AudioEffectFilter_FilterDB\>\` **db** =
`0`{.docutils .literal}
:ref:\`🔗\<class_AudioEffectFilter_property_db\>\`

- \|void\| **set_db**(value:
  :ref:\`FilterDB\<enum_AudioEffectFilter_FilterDB\>\`)
- :ref:\`FilterDB\<enum_AudioEffectFilter_FilterDB\>\` **get_db**()

Steepness of the cutoff curve in dB per octave, also known as the order
of the filter. Higher orders have a more aggressive cutoff.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **gain** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_AudioEffectFilter_property_gain\>\`

- \|void\| **set_gain**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_gain**()

Gain amount of the frequencies after the filter.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **resonance** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_AudioEffectFilter_property_resonance\>\`

- \|void\| **set_resonance**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_resonance**()

Amount of boost in the frequency range near the cutoff frequency.
:::
::::::::
:::::::::
