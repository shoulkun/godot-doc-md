::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#audioeffectlimiter .section}
[]{#class-audioeffectlimiter}

# AudioEffectLimiter

**Deprecated:** Use
:ref:\`AudioEffectHardLimiter\<class_AudioEffectHardLimiter\>\` instead.

**Inherits:** :ref:\`AudioEffect\<class_AudioEffect\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Adds a soft-clip limiter audio effect to an Audio bus.

::: {#description .classref-introduction-group .section}
## Description

A limiter is similar to a compressor, but it\'s less flexible and
designed to disallow sound going over a given dB threshold. Adding one
in the Master bus is always recommended to reduce the effects of
clipping.

Soft clipping starts to reduce the peaks a little below the threshold
level and progressively increases its effect as the input level
increases such that the threshold is never exceeded.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Audio buses \<../tutorials/audio/audio_buses\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------------------- ------------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`ceiling_db\<class_AudioEffectLimiter_property_ceiling_db\>\`             [`-0.1`{.docutils .literal}](.pre)
  :ref:\`float\<class_float\>\`   :ref:\`soft_clip_db\<class_AudioEffectLimiter_property_soft_clip_db\>\`         `2.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`soft_clip_ratio\<class_AudioEffectLimiter_property_soft_clip_ratio\>\`   `10.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`threshold_db\<class_AudioEffectLimiter_property_threshold_db\>\`         `0.0`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------------------- ------------------------------------
:::

------------------------------------------------------------------------

:::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **ceiling_db** = [`-0.1`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_AudioEffectLimiter_property_ceiling_db\>\`

- \|void\| **set_ceiling_db**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_ceiling_db**()

The waveform\'s maximum allowed value, in decibels. Value can range from
-20 to -0.1.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **soft_clip_db** = `2.0`{.docutils
.literal} :ref:\`🔗\<class_AudioEffectLimiter_property_soft_clip_db\>\`

- \|void\| **set_soft_clip_db**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_soft_clip_db**()

Applies a gain to the limited waves, in decibels. Value can range from 0
to 6.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **soft_clip_ratio** = `10.0`{.docutils
.literal}
:ref:\`🔗\<class_AudioEffectLimiter_property_soft_clip_ratio\>\`

- \|void\| **set_soft_clip_ratio**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_soft_clip_ratio**()

::: {.contribute .docutils .container}
There is currently no description for this property. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **threshold_db** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_AudioEffectLimiter_property_threshold_db\>\`

- \|void\| **set_threshold_db**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_threshold_db**()

Threshold from which the limiter begins to be active, in decibels. Value
can range from -30 to 0.
::::
::::::::
:::::::::
