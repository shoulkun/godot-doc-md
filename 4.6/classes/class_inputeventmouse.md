:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#inputeventmouse .section}
[]{#class-inputeventmouse}

# InputEventMouse

**Inherits:**
:ref:\`InputEventWithModifiers\<class_InputEventWithModifiers\>\` **\<**
:ref:\`InputEventFromWindow\<class_InputEventFromWindow\>\` **\<**
:ref:\`InputEvent\<class_InputEvent\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`InputEventMouseButton\<class_InputEventMouseButton\>\`,
:ref:\`InputEventMouseMotion\<class_InputEventMouseMotion\>\`

Base input event type for mouse events.

::: {#description .classref-introduction-group .section}
## Description

Stores general information about mouse events.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using InputEvent \<../tutorials/inputs/inputevent\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------------------------------- ---------------------------------------------------------------------------- -------------------------------------
  \|bitfield\|\[:ref:\`MouseButtonMask\<enum_@GlobalScope_MouseButtonMask\>\`\]   :ref:\`button_mask\<class_InputEventMouse_property_button_mask\>\`           `0`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                                :ref:\`global_position\<class_InputEventMouse_property_global_position\>\`   `Vector2(0, 0)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                                :ref:\`position\<class_InputEventMouse_property_position\>\`                 `Vector2(0, 0)`{.docutils .literal}
  -------------------------------------------------------------------------------- ---------------------------------------------------------------------------- -------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

\|bitfield\|\[:ref:\`MouseButtonMask\<enum_@GlobalScope_MouseButtonMask\>\`\]
**button_mask** = `0`{.docutils .literal}
:ref:\`🔗\<class_InputEventMouse_property_button_mask\>\`

- \|void\| **set_button_mask**(value:
  \|bitfield\|\[:ref:\`MouseButtonMask\<enum_@GlobalScope_MouseButtonMask\>\`\])
- \|bitfield\|\[:ref:\`MouseButtonMask\<enum_@GlobalScope_MouseButtonMask\>\`\]
  **get_button_mask**()

The mouse button mask identifier, one of or a bitwise combination of the
:ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\` button masks.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **global_position** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_InputEventMouse_property_global_position\>\`

- \|void\| **set_global_position**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_global_position**()

When received in
:ref:\`Node._input()\<class_Node_private_method__input\>\` or
:ref:\`Node._unhandled_input()\<class_Node_private_method__unhandled_input\>\`,
returns the mouse\'s position in the root
:ref:\`Viewport\<class_Viewport\>\` using the coordinate system of the
root :ref:\`Viewport\<class_Viewport\>\`.

When received in
:ref:\`Control._gui_input()\<class_Control_private_method__gui_input\>\`,
returns the mouse\'s position in the
:ref:\`CanvasLayer\<class_CanvasLayer\>\` that the
:ref:\`Control\<class_Control\>\` is in using the coordinate system of
the :ref:\`CanvasLayer\<class_CanvasLayer\>\`.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **position** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_InputEventMouse_property_position\>\`

- \|void\| **set_position**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_position**()

When received in
:ref:\`Node._input()\<class_Node_private_method__input\>\` or
:ref:\`Node._unhandled_input()\<class_Node_private_method__unhandled_input\>\`,
returns the mouse\'s position in the :ref:\`Viewport\<class_Viewport\>\`
this :ref:\`Node\<class_Node\>\` is in using the coordinate system of
this :ref:\`Viewport\<class_Viewport\>\`.

When received in
:ref:\`Control._gui_input()\<class_Control_private_method__gui_input\>\`,
returns the mouse\'s position in the :ref:\`Control\<class_Control\>\`
using the local coordinate system of the
:ref:\`Control\<class_Control\>\`.
:::
:::::::
::::::::
