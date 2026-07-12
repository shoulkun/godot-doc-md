::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrhapticvibration .section}
[]{#class-openxrhapticvibration}

# OpenXRHapticVibration

**Inherits:** :ref:\`OpenXRHapticBase\<class_OpenXRHapticBase\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Vibration haptic feedback.

::: {#description .classref-introduction-group .section}
## Description

This haptic feedback resource makes it possible to define a vibration
based haptic feedback pulse that can be triggered through actions in the
OpenXR action map.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ---------------------------------------------------------------------- ----------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`amplitude\<class_OpenXRHapticVibration_property_amplitude\>\`   `1.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`duration\<class_OpenXRHapticVibration_property_duration\>\`     [`-1`{.docutils .literal}](.pre)
  :ref:\`float\<class_float\>\`   :ref:\`frequency\<class_OpenXRHapticVibration_property_frequency\>\`   `0.0`{.docutils .literal}
  ------------------------------- ---------------------------------------------------------------------- ----------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **amplitude** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_OpenXRHapticVibration_property_amplitude\>\`

- \|void\| **set_amplitude**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_amplitude**()

The amplitude of the pulse between `0.0`{.docutils .literal} and
`1.0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **duration** = [`-1`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_OpenXRHapticVibration_property_duration\>\`

- \|void\| **set_duration**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_duration**()

The duration of the pulse in nanoseconds. Use [`-1`{.docutils
.literal}](.pre) for a minimum duration pulse for the current XR
runtime.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **frequency** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_OpenXRHapticVibration_property_frequency\>\`

- \|void\| **set_frequency**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_frequency**()

The frequency of the pulse in Hz. `0.0`{.docutils .literal} will let the
XR runtime chose an optimal frequency for the device used.
:::
::::::
:::::::
