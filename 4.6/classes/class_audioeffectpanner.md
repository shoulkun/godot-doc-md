:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#audioeffectpanner .section}
[]{#class-audioeffectpanner}

# AudioEffectPanner

**Inherits:** :ref:\`AudioEffect\<class_AudioEffect\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Adds a panner audio effect to an audio bus. Pans sound left or right.

::: {#description .classref-introduction-group .section}
## Description

Determines how much of an audio signal is sent to the left and right
buses.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Audio buses \<../tutorials/audio/audio_buses\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------ ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`pan\<class_AudioEffectPanner_property_pan\>\`   `0.0`{.docutils .literal}
  ------------------------------- ------------------------------------------------------ ---------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **pan** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_AudioEffectPanner_property_pan\>\`

- \|void\| **set_pan**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_pan**()

Pan position. Value can range from -1 (fully left) to 1 (fully right).
:::
:::::::
::::::::
