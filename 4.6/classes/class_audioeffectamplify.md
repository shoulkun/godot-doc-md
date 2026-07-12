:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#audioeffectamplify .section}
[]{#class-audioeffectamplify}

# AudioEffectAmplify

**Inherits:** :ref:\`AudioEffect\<class_AudioEffect\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Adds an amplifying audio effect to an audio bus.

::: {#description .classref-introduction-group .section}
## Description

Increases or decreases the volume being routed through the audio bus.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Audio buses \<../tutorials/audio/audio_buses\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- --------------------------------------------------------------------------- ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`volume_db\<class_AudioEffectAmplify_property_volume_db\>\`           `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`volume_linear\<class_AudioEffectAmplify_property_volume_linear\>\`    
  ------------------------------- --------------------------------------------------------------------------- ---------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **volume_db** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_AudioEffectAmplify_property_volume_db\>\`

- \|void\| **set_volume_db**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_volume_db**()

Amount of amplification in decibels. Positive values make the sound
louder, negative values make it quieter. Value can range from -80 to 24.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **volume_linear**
:ref:\`🔗\<class_AudioEffectAmplify_property_volume_linear\>\`

- \|void\| **set_volume_linear**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_volume_linear**()

Amount of amplification as a linear value.

**Note:** This member modifies
:ref:\`volume_db\<class_AudioEffectAmplify_property_volume_db\>\` for
convenience. The returned value is equivalent to the result of
:ref:\`@GlobalScope.db_to_linear()\<class_@GlobalScope_method_db_to_linear\>\`
on :ref:\`volume_db\<class_AudioEffectAmplify_property_volume_db\>\`.
Setting this member is equivalent to setting
:ref:\`volume_db\<class_AudioEffectAmplify_property_volume_db\>\` to the
result of
:ref:\`@GlobalScope.linear_to_db()\<class_@GlobalScope_method_linear_to_db\>\`
on a value.
:::
:::::::
::::::::
