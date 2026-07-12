::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#audioeffectspectrumanalyzerinstance .section}
[]{#class-audioeffectspectrumanalyzerinstance}

# AudioEffectSpectrumAnalyzerInstance

**Inherits:** :ref:\`AudioEffectInstance\<class_AudioEffectInstance\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Queryable instance of an
:ref:\`AudioEffectSpectrumAnalyzer\<class_AudioEffectSpectrumAnalyzer\>\`.

::: {#description .classref-introduction-group .section}
## Description

The runtime part of an
:ref:\`AudioEffectSpectrumAnalyzer\<class_AudioEffectSpectrumAnalyzer\>\`,
which can be used to query the magnitude of a frequency range on its
host bus.

An instance of this class can be obtained with
:ref:\`AudioServer.get_bus_effect_instance()\<class_AudioServer_method_get_bus_effect_instance\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Audio Spectrum Visualizer
  Demo](https://godotengine.org/asset-library/asset/2762){.reference
  .external}
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_magnitude_for_frequency_range\<class_AudioEffectSpectrumAnalyzerInstance_method_get_magnitude_for_frequency_range\>\`(from_hz: :ref:\`float\<class_float\>\`, to_hz: :ref:\`float\<class_float\>\`, mode: :ref:\`MagnitudeMode\<enum_AudioEffectSpectrumAnalyzerInstance_MagnitudeMode\>\` = 1) \|const\|
  ----------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **MagnitudeMode**:
:ref:\`🔗\<enum_AudioEffectSpectrumAnalyzerInstance_MagnitudeMode\>\`

:ref:\`MagnitudeMode\<enum_AudioEffectSpectrumAnalyzerInstance_MagnitudeMode\>\`
**MAGNITUDE_AVERAGE** = `0`{.docutils .literal}

Use the average value across the frequency range as magnitude.

:ref:\`MagnitudeMode\<enum_AudioEffectSpectrumAnalyzerInstance_MagnitudeMode\>\`
**MAGNITUDE_MAX** = `1`{.docutils .literal}

Use the maximum value of the frequency range as magnitude.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Vector2\<class_Vector2\>\`
**get_magnitude_for_frequency_range**(from_hz:
:ref:\`float\<class_float\>\`, to_hz: :ref:\`float\<class_float\>\`,
mode:
:ref:\`MagnitudeMode\<enum_AudioEffectSpectrumAnalyzerInstance_MagnitudeMode\>\`
= 1) \|const\|
:ref:\`🔗\<class_AudioEffectSpectrumAnalyzerInstance_method_get_magnitude_for_frequency_range\>\`

Returns the magnitude of the frequencies from `from_hz`{.docutils
.literal} to `to_hz`{.docutils .literal} in linear energy as a Vector2.
The `x`{.docutils .literal} component of the return value represents the
left stereo channel, and `y`{.docutils .literal} represents the right
channel.

`mode`{.docutils .literal} determines how the frequency range will be
processed.
:::
::::::::
:::::::::
