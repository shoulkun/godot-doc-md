::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#openxrdpadbindingmodifier .section}
[]{#class-openxrdpadbindingmodifier}

# OpenXRDpadBindingModifier

**Inherits:**
:ref:\`OpenXRIPBindingModifier\<class_OpenXRIPBindingModifier\>\` **\<**
:ref:\`OpenXRBindingModifier\<class_OpenXRBindingModifier\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

The DPad binding modifier converts an axis input to a dpad output.

::: {#description .classref-introduction-group .section}
## Description

The DPad binding modifier converts an axis input to a dpad output,
emulating a DPad. New input paths for each dpad direction will be added
to the interaction profile. When bound to actions the DPad emulation
will be activated. You should **not** combine dpad inputs with normal
inputs in the same action set for the same control, this will result in
an error being returned when suggested bindings are submitted to OpenXR.

See
[XR_EXT_dpad_binding](https://registry.khronos.org/OpenXR/specs/1.1/html/xrspec.html#XR_EXT_dpad_binding){.reference
.external} for in-depth details.

**Note:** If the DPad binding modifier extension is enabled, all dpad
binding paths will be available in the action map. Adding the modifier
to an interaction profile allows you to further customize the behavior.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------- -------------------------------------------------------------------------------------------- ---------------------------------
  :ref:\`OpenXRActionSet\<class_OpenXRActionSet\>\`     :ref:\`action_set\<class_OpenXRDpadBindingModifier_property_action_set\>\`                    
  :ref:\`float\<class_float\>\`                         :ref:\`center_region\<class_OpenXRDpadBindingModifier_property_center_region\>\`             `0.1`{.docutils .literal}
  :ref:\`String\<class_String\>\`                       :ref:\`input_path\<class_OpenXRDpadBindingModifier_property_input_path\>\`                   `""`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`is_sticky\<class_OpenXRDpadBindingModifier_property_is_sticky\>\`                     `false`{.docutils .literal}
  :ref:\`OpenXRHapticBase\<class_OpenXRHapticBase\>\`   :ref:\`off_haptic\<class_OpenXRDpadBindingModifier_property_off_haptic\>\`                    
  :ref:\`OpenXRHapticBase\<class_OpenXRHapticBase\>\`   :ref:\`on_haptic\<class_OpenXRDpadBindingModifier_property_on_haptic\>\`                      
  :ref:\`float\<class_float\>\`                         :ref:\`threshold\<class_OpenXRDpadBindingModifier_property_threshold\>\`                     `0.6`{.docutils .literal}
  :ref:\`float\<class_float\>\`                         :ref:\`threshold_released\<class_OpenXRDpadBindingModifier_property_threshold_released\>\`   `0.4`{.docutils .literal}
  :ref:\`float\<class_float\>\`                         :ref:\`wedge_angle\<class_OpenXRDpadBindingModifier_property_wedge_angle\>\`                 `1.5707964`{.docutils .literal}
  ----------------------------------------------------- -------------------------------------------------------------------------------------------- ---------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`OpenXRActionSet\<class_OpenXRActionSet\>\` **action_set**
:ref:\`🔗\<class_OpenXRDpadBindingModifier_property_action_set\>\`

- \|void\| **set_action_set**(value:
  :ref:\`OpenXRActionSet\<class_OpenXRActionSet\>\`)
- :ref:\`OpenXRActionSet\<class_OpenXRActionSet\>\` **get_action_set**()

Action set for which this dpad binding modifier is active.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **center_region** = `0.1`{.docutils
.literal}
:ref:\`🔗\<class_OpenXRDpadBindingModifier_property_center_region\>\`

- \|void\| **set_center_region**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_center_region**()

Center region in which our center position of our dpad return
`true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **input_path** = `""`{.docutils
.literal}
:ref:\`🔗\<class_OpenXRDpadBindingModifier_property_input_path\>\`

- \|void\| **set_input_path**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_input_path**()

Input path for this dpad binding modifier.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_sticky** = `false`{.docutils .literal}
:ref:\`🔗\<class_OpenXRDpadBindingModifier_property_is_sticky\>\`

- \|void\| **set_is_sticky**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_is_sticky**()

If `false`{.docutils .literal}, when the joystick enters a new dpad zone
this becomes `true`{.docutils .literal}.

If `true`{.docutils .literal}, when the joystick remains in active dpad
zone, this remains `true`{.docutils .literal} even if we overlap with
another zone.

------------------------------------------------------------------------

:ref:\`OpenXRHapticBase\<class_OpenXRHapticBase\>\` **off_haptic**
:ref:\`🔗\<class_OpenXRDpadBindingModifier_property_off_haptic\>\`

- \|void\| **set_off_haptic**(value:
  :ref:\`OpenXRHapticBase\<class_OpenXRHapticBase\>\`)
- :ref:\`OpenXRHapticBase\<class_OpenXRHapticBase\>\`
  **get_off_haptic**()

Haptic pulse to emit when the user releases the input.

------------------------------------------------------------------------

:ref:\`OpenXRHapticBase\<class_OpenXRHapticBase\>\` **on_haptic**
:ref:\`🔗\<class_OpenXRDpadBindingModifier_property_on_haptic\>\`

- \|void\| **set_on_haptic**(value:
  :ref:\`OpenXRHapticBase\<class_OpenXRHapticBase\>\`)
- :ref:\`OpenXRHapticBase\<class_OpenXRHapticBase\>\`
  **get_on_haptic**()

Haptic pulse to emit when the user presses the input.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **threshold** = `0.6`{.docutils .literal}
:ref:\`🔗\<class_OpenXRDpadBindingModifier_property_threshold\>\`

- \|void\| **set_threshold**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_threshold**()

When our input value is equal or larger than this value, our dpad in
that direction becomes `true`{.docutils .literal}. It stays
`true`{.docutils .literal} until it falls under the
:ref:\`threshold_released\<class_OpenXRDpadBindingModifier_property_threshold_released\>\`
value.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **threshold_released** = `0.4`{.docutils
.literal}
:ref:\`🔗\<class_OpenXRDpadBindingModifier_property_threshold_released\>\`

- \|void\| **set_threshold_released**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_threshold_released**()

When our input value falls below this, our output becomes
`false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **wedge_angle** = `1.5707964`{.docutils
.literal}
:ref:\`🔗\<class_OpenXRDpadBindingModifier_property_wedge_angle\>\`

- \|void\| **set_wedge_angle**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_wedge_angle**()

The angle of each wedge that identifies the 4 directions of the emulated
dpad.
:::
::::::
:::::::
