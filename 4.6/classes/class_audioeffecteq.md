:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#audioeffecteq .section}
[]{#class-audioeffecteq}

# AudioEffectEQ

**Inherits:** :ref:\`AudioEffect\<class_AudioEffect\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`AudioEffectEQ10\<class_AudioEffectEQ10\>\`,
:ref:\`AudioEffectEQ21\<class_AudioEffectEQ21\>\`,
:ref:\`AudioEffectEQ6\<class_AudioEffectEQ6\>\`

Base class for audio equalizers. Gives you control over frequencies.

Use it to create a custom equalizer if
:ref:\`AudioEffectEQ6\<class_AudioEffectEQ6\>\`,
:ref:\`AudioEffectEQ10\<class_AudioEffectEQ10\>\` or
:ref:\`AudioEffectEQ21\<class_AudioEffectEQ21\>\` don\'t fit your needs.

::: {#description .classref-introduction-group .section}
## Description

AudioEffectEQ gives you control over frequencies. Use it to compensate
for existing deficiencies in audio. AudioEffectEQs are useful on the
Master bus to completely master a mix and give it more character. They
are also useful when a game is run on a mobile device, to adjust the mix
to that kind of speakers (it can be added but disabled when headphones
are plugged).
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Audio buses \<../tutorials/audio/audio_buses\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`       :ref:\`get_band_count\<class_AudioEffectEQ_method_get_band_count\>\`() \|const\|
  :ref:\`float\<class_float\>\`   :ref:\`get_band_gain_db\<class_AudioEffectEQ_method_get_band_gain_db\>\`(band_idx: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                        :ref:\`set_band_gain_db\<class_AudioEffectEQ_method_set_band_gain_db\>\`(band_idx: :ref:\`int\<class_int\>\`, volume_db: :ref:\`float\<class_float\>\`)
  ------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **get_band_count**() \|const\|
:ref:\`🔗\<class_AudioEffectEQ_method_get_band_count\>\`

Returns the number of bands of the equalizer.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_band_gain_db**(band_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AudioEffectEQ_method_get_band_gain_db\>\`

Returns the band\'s gain at the specified index, in dB.

------------------------------------------------------------------------

\|void\| **set_band_gain_db**(band_idx: :ref:\`int\<class_int\>\`,
volume_db: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_AudioEffectEQ_method_set_band_gain_db\>\`

Sets band\'s gain at the specified index, in dB.
:::
:::::::
::::::::
