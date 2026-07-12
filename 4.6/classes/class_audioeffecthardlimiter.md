:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#audioeffecthardlimiter .section}
[]{#class-audioeffecthardlimiter}

# AudioEffectHardLimiter

**Inherits:** :ref:\`AudioEffect\<class_AudioEffect\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Adds a hard limiter audio effect to an Audio bus.

::: {#description .classref-introduction-group .section}
## Description

A limiter is an effect designed to disallow sound from going over a
given dB threshold. Hard limiters predict volume peaks, and will
smoothly apply gain reduction when a peak crosses the ceiling threshold
to prevent clipping and distortion. It preserves the waveform and
prevents it from crossing the ceiling threshold. Adding one in the
Master bus is recommended as a safety measure to prevent sudden volume
peaks from occurring, and to prevent distortion caused by clipping.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Audio buses \<../tutorials/audio/audio_buses\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- --------------------------------------------------------------------------- ------------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`ceiling_db\<class_AudioEffectHardLimiter_property_ceiling_db\>\`     [`-0.3`{.docutils .literal}](.pre)
  :ref:\`float\<class_float\>\`   :ref:\`pre_gain_db\<class_AudioEffectHardLimiter_property_pre_gain_db\>\`   `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`release\<class_AudioEffectHardLimiter_property_release\>\`           `0.1`{.docutils .literal}
  ------------------------------- --------------------------------------------------------------------------- ------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **ceiling_db** = [`-0.3`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_AudioEffectHardLimiter_property_ceiling_db\>\`

- \|void\| **set_ceiling_db**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_ceiling_db**()

The waveform\'s maximum allowed value, in decibels. This value can range
from [`-24.0`{.docutils .literal}](.pre) to `0.0`{.docutils .literal}.

The default value of [`-0.3`{.docutils .literal}](.pre) prevents
potential inter-sample peaks (ISP) from crossing over 0 dB, which can
cause slight distortion on some older hardware.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **pre_gain_db** = `0.0`{.docutils
.literal}
:ref:\`🔗\<class_AudioEffectHardLimiter_property_pre_gain_db\>\`

- \|void\| **set_pre_gain_db**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_pre_gain_db**()

Gain to apply before limiting, in decibels.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **release** = `0.1`{.docutils .literal}
:ref:\`🔗\<class_AudioEffectHardLimiter_property_release\>\`

- \|void\| **set_release**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_release**()

Time it takes in seconds for the gain reduction to fully release.
:::
:::::::
::::::::
