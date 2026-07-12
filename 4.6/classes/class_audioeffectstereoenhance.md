:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#audioeffectstereoenhance .section}
[]{#class-audioeffectstereoenhance}

# AudioEffectStereoEnhance

**Inherits:** :ref:\`AudioEffect\<class_AudioEffect\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

An audio effect that can be used to adjust the intensity of stereo
panning.

::: {#description .classref-introduction-group .section}
## Description

An audio effect that can be used to adjust the intensity of stereo
panning.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Audio buses \<../tutorials/audio/audio_buses\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------------------------- ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`pan_pullout\<class_AudioEffectStereoEnhance_property_pan_pullout\>\`           `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`surround\<class_AudioEffectStereoEnhance_property_surround\>\`                 `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`time_pullout_ms\<class_AudioEffectStereoEnhance_property_time_pullout_ms\>\`   `0.0`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------------------------- ---------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **pan_pullout** = `1.0`{.docutils
.literal}
:ref:\`🔗\<class_AudioEffectStereoEnhance_property_pan_pullout\>\`

- \|void\| **set_pan_pullout**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_pan_pullout**()

Amplifies the difference between stereo channels, increasing or
decreasing existing panning. A value of 0.0 will downmix stereo to mono.
Does not affect a mono signal.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **surround** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_AudioEffectStereoEnhance_property_surround\>\`

- \|void\| **set_surround**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_surround**()

Widens sound stage through phase shifting in conjunction with
:ref:\`time_pullout_ms\<class_AudioEffectStereoEnhance_property_time_pullout_ms\>\`.
Just pans sound to the left channel if
:ref:\`time_pullout_ms\<class_AudioEffectStereoEnhance_property_time_pullout_ms\>\`
is 0.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **time_pullout_ms** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_AudioEffectStereoEnhance_property_time_pullout_ms\>\`

- \|void\| **set_time_pullout**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_time_pullout**()

Widens sound stage through phase shifting in conjunction with
:ref:\`surround\<class_AudioEffectStereoEnhance_property_surround\>\`.
Just delays the right channel if
:ref:\`surround\<class_AudioEffectStereoEnhance_property_surround\>\` is
0.
:::
:::::::
::::::::
