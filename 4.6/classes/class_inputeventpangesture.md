:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#inputeventpangesture .section}
[]{#class-inputeventpangesture}

# InputEventPanGesture

**Inherits:** :ref:\`InputEventGesture\<class_InputEventGesture\>\`
**\<** :ref:\`InputEventWithModifiers\<class_InputEventWithModifiers\>\`
**\<** :ref:\`InputEventFromWindow\<class_InputEventFromWindow\>\`
**\<** :ref:\`InputEvent\<class_InputEvent\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents a panning touch gesture.

::: {#description .classref-introduction-group .section}
## Description

Stores information about pan gestures. A pan gesture is performed when
the user swipes the touch screen with two fingers. It\'s typically used
for panning/scrolling.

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

  ----------------------------------- ------------------------------------------------------------- -------------------------------------
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`delta\<class_InputEventPanGesture_property_delta\>\`   `Vector2(0, 0)`{.docutils .literal}
  ----------------------------------- ------------------------------------------------------------- -------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector2\<class_Vector2\>\` **delta** = `Vector2(0, 0)`{.docutils
.literal} :ref:\`🔗\<class_InputEventPanGesture_property_delta\>\`

- \|void\| **set_delta**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_delta**()

Panning amount since last pan event.
:::
:::::::
::::::::
