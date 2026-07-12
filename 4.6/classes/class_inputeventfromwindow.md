::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#inputeventfromwindow .section}
[]{#class-inputeventfromwindow}

# InputEventFromWindow

**Inherits:** :ref:\`InputEvent\<class_InputEvent\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`InputEventScreenDrag\<class_InputEventScreenDrag\>\`,
:ref:\`InputEventScreenTouch\<class_InputEventScreenTouch\>\`,
:ref:\`InputEventWithModifiers\<class_InputEventWithModifiers\>\`

Abstract base class for :ref:\`Viewport\<class_Viewport\>\`-based input
events.

::: {#description .classref-introduction-group .section}
## Description

InputEventFromWindow represents events specifically received by windows.
This includes mouse events, keyboard events in focused windows or touch
screen actions.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- --------------------------------------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`window_id\<class_InputEventFromWindow_property_window_id\>\`   `0`{.docutils .literal}
  --------------------------- --------------------------------------------------------------------- -------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **window_id** = `0`{.docutils .literal}
:ref:\`🔗\<class_InputEventFromWindow_property_window_id\>\`

- \|void\| **set_window_id**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_window_id**()

The ID of a :ref:\`Window\<class_Window\>\` that received this event.
:::
::::::
:::::::
