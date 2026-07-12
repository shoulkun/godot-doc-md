:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#inputeventgesture .section}
[]{#class-inputeventgesture}

# InputEventGesture

**Inherits:**
:ref:\`InputEventWithModifiers\<class_InputEventWithModifiers\>\` **\<**
:ref:\`InputEventFromWindow\<class_InputEventFromWindow\>\` **\<**
:ref:\`InputEvent\<class_InputEvent\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`InputEventMagnifyGesture\<class_InputEventMagnifyGesture\>\`,
:ref:\`InputEventPanGesture\<class_InputEventPanGesture\>\`

Abstract base class for touch gestures.

::: {#description .classref-introduction-group .section}
## Description

InputEventGestures are sent when a user performs a supported gesture on
a touch screen. Gestures can\'t be emulated using mouse, because they
typically require multi-touch.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using InputEvent \<../tutorials/inputs/inputevent\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- ---------------------------------------------------------------- -------------------------------------
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`position\<class_InputEventGesture_property_position\>\`   `Vector2(0, 0)`{.docutils .literal}
  ----------------------------------- ---------------------------------------------------------------- -------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector2\<class_Vector2\>\` **position** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_InputEventGesture_property_position\>\`

- \|void\| **set_position**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_position**()

The local gesture position relative to the
:ref:\`Viewport\<class_Viewport\>\`. If used in
:ref:\`Control._gui_input()\<class_Control_private_method__gui_input\>\`,
the position is relative to the current
:ref:\`Control\<class_Control\>\` that received this gesture.
:::
:::::::
::::::::
