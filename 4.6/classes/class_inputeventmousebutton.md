:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#inputeventmousebutton .section}
[]{#class-inputeventmousebutton}

# InputEventMouseButton

**Inherits:** :ref:\`InputEventMouse\<class_InputEventMouse\>\` **\<**
:ref:\`InputEventWithModifiers\<class_InputEventWithModifiers\>\` **\<**
:ref:\`InputEventFromWindow\<class_InputEventFromWindow\>\` **\<**
:ref:\`InputEvent\<class_InputEvent\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents a mouse button being pressed or released.

::: {#description .classref-introduction-group .section}
## Description

Stores information about mouse click events. See
:ref:\`Node._input()\<class_Node_private_method__input\>\`.

**Note:** On Wear OS devices, rotary input is mapped to
:ref:\`@GlobalScope.MOUSE_BUTTON_WHEEL_UP\<class_@GlobalScope_constant_MOUSE_BUTTON_WHEEL_UP\>\`
and
:ref:\`@GlobalScope.MOUSE_BUTTON_WHEEL_DOWN\<class_@GlobalScope_constant_MOUSE_BUTTON_WHEEL_DOWN\>\`.
This can be changed to
:ref:\`@GlobalScope.MOUSE_BUTTON_WHEEL_LEFT\<class_@GlobalScope_constant_MOUSE_BUTTON_WHEEL_LEFT\>\`
and
:ref:\`@GlobalScope.MOUSE_BUTTON_WHEEL_RIGHT\<class_@GlobalScope_constant_MOUSE_BUTTON_WHEEL_RIGHT\>\`
with the
:ref:\`ProjectSettings.input_devices/pointing/android/rotary_input_scroll_axis\<class_ProjectSettings_property_input_devices/pointing/android/rotary_input_scroll_axis\>\`
setting.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using InputEvent \<../tutorials/inputs/inputevent\>\`
- :doc:\`Mouse and input coordinates
  \<../tutorials/inputs/mouse_and_input_coordinates\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------- ---------------------------------------------------------------------------- -----------------------------
  :ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\`   :ref:\`button_index\<class_InputEventMouseButton_property_button_index\>\`   `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                              :ref:\`canceled\<class_InputEventMouseButton_property_canceled\>\`           `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                              :ref:\`double_click\<class_InputEventMouseButton_property_double_click\>\`   `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                            :ref:\`factor\<class_InputEventMouseButton_property_factor\>\`               `1.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                              :ref:\`pressed\<class_InputEventMouseButton_property_pressed\>\`             `false`{.docutils .literal}
  -------------------------------------------------------- ---------------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\` **button_index**
= `0`{.docutils .literal}
:ref:\`🔗\<class_InputEventMouseButton_property_button_index\>\`

- \|void\| **set_button_index**(value:
  :ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\`)
- :ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\`
  **get_button_index**()

The mouse button identifier, one of the
:ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\` button or button
wheel constants.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **canceled** = `false`{.docutils .literal}
:ref:\`🔗\<class_InputEventMouseButton_property_canceled\>\`

- \|void\| **set_canceled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_canceled**()

If `true`{.docutils .literal}, the mouse button event has been canceled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **double_click** = `false`{.docutils
.literal}
:ref:\`🔗\<class_InputEventMouseButton_property_double_click\>\`

- \|void\| **set_double_click**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_double_click**()

If `true`{.docutils .literal}, the mouse button\'s state is a
double-click.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **factor** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_InputEventMouseButton_property_factor\>\`

- \|void\| **set_factor**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_factor**()

The amount (or delta) of the event. When used for high-precision scroll
events, this indicates the scroll amount (vertical or horizontal). This
is only supported on some platforms; the reported sensitivity varies
depending on the platform. May be `0`{.docutils .literal} if not
supported.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **pressed** = `false`{.docutils .literal}
:ref:\`🔗\<class_InputEventMouseButton_property_pressed\>\`

- \|void\| **set_pressed**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_pressed**()

If `true`{.docutils .literal}, the mouse button\'s state is pressed. If
`false`{.docutils .literal}, the mouse button\'s state is released.
:::
:::::::
::::::::
