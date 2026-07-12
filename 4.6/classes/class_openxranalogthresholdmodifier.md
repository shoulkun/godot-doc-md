::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxranalogthresholdmodifier .section}
[]{#class-openxranalogthresholdmodifier}

# OpenXRAnalogThresholdModifier

**Inherits:**
:ref:\`OpenXRActionBindingModifier\<class_OpenXRActionBindingModifier\>\`
**\<** :ref:\`OpenXRBindingModifier\<class_OpenXRBindingModifier\>\`
**\<** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

The analog threshold binding modifier can modify a float input to a
boolean input with specified thresholds.

::: {#description .classref-introduction-group .section}
## Description

The analog threshold binding modifier can modify a float input to a
boolean input with specified thresholds.

See
[XR_VALVE_analog_threshold](https://registry.khronos.org/OpenXR/specs/1.1/html/xrspec.html#XR_VALVE_analog_threshold){.reference
.external} for in-depth details.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------- -------------------------------------------------------------------------------------- ---------------------------
  :ref:\`OpenXRHapticBase\<class_OpenXRHapticBase\>\`   :ref:\`off_haptic\<class_OpenXRAnalogThresholdModifier_property_off_haptic\>\`          
  :ref:\`float\<class_float\>\`                         :ref:\`off_threshold\<class_OpenXRAnalogThresholdModifier_property_off_threshold\>\`   `0.4`{.docutils .literal}
  :ref:\`OpenXRHapticBase\<class_OpenXRHapticBase\>\`   :ref:\`on_haptic\<class_OpenXRAnalogThresholdModifier_property_on_haptic\>\`            
  :ref:\`float\<class_float\>\`                         :ref:\`on_threshold\<class_OpenXRAnalogThresholdModifier_property_on_threshold\>\`     `0.6`{.docutils .literal}
  ----------------------------------------------------- -------------------------------------------------------------------------------------- ---------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`OpenXRHapticBase\<class_OpenXRHapticBase\>\` **off_haptic**
:ref:\`🔗\<class_OpenXRAnalogThresholdModifier_property_off_haptic\>\`

- \|void\| **set_off_haptic**(value:
  :ref:\`OpenXRHapticBase\<class_OpenXRHapticBase\>\`)
- :ref:\`OpenXRHapticBase\<class_OpenXRHapticBase\>\`
  **get_off_haptic**()

Haptic pulse to emit when the user releases the input.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **off_threshold** = `0.4`{.docutils
.literal}
:ref:\`🔗\<class_OpenXRAnalogThresholdModifier_property_off_threshold\>\`

- \|void\| **set_off_threshold**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_off_threshold**()

When our input value falls below this, our output becomes
`false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`OpenXRHapticBase\<class_OpenXRHapticBase\>\` **on_haptic**
:ref:\`🔗\<class_OpenXRAnalogThresholdModifier_property_on_haptic\>\`

- \|void\| **set_on_haptic**(value:
  :ref:\`OpenXRHapticBase\<class_OpenXRHapticBase\>\`)
- :ref:\`OpenXRHapticBase\<class_OpenXRHapticBase\>\`
  **get_on_haptic**()

Haptic pulse to emit when the user presses the input.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **on_threshold** = `0.6`{.docutils
.literal}
:ref:\`🔗\<class_OpenXRAnalogThresholdModifier_property_on_threshold\>\`

- \|void\| **set_on_threshold**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_on_threshold**()

When our input value is equal or larger than this value, our output
becomes `true`{.docutils .literal}. It stays `true`{.docutils .literal}
until it falls under the
:ref:\`off_threshold\<class_OpenXRAnalogThresholdModifier_property_off_threshold\>\`
value.
:::
::::::
:::::::
