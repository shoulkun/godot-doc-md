:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#inputeventmagnifygesture .section}
[]{#class-inputeventmagnifygesture}

# InputEventMagnifyGesture

**Inherits:** :ref:\`InputEventGesture\<class_InputEventGesture\>\`
**\<** :ref:\`InputEventWithModifiers\<class_InputEventWithModifiers\>\`
**\<** :ref:\`InputEventFromWindow\<class_InputEventFromWindow\>\`
**\<** :ref:\`InputEvent\<class_InputEvent\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents a magnifying touch gesture.

::: {#description .classref-introduction-group .section}
## Description

Stores the factor of a magnifying touch gesture. This is usually
performed when the user pinches the touch screen and used for zooming
in/out.

**Note:** On Android, this requires the
:ref:\`ProjectSettings.input_devices/pointing/android/enable_pan_and_scale_gestures\<class_ProjectSettings_property_input_devices/pointing/android/enable_pan_and_scale_gestures\>\`
project setting to be enabled.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using InputEvent \<../tutorials/inputs/inputevent\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------- ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`factor\<class_InputEventMagnifyGesture_property_factor\>\`   `1.0`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------- ---------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **factor** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_InputEventMagnifyGesture_property_factor\>\`

- \|void\| **set_factor**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_factor**()

The amount (or delta) of the event. This value is closer to
`1.0`{.docutils .literal} the slower the gesture is performed.
:::
:::::::
::::::::
