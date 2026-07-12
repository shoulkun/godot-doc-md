:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#inputeventjoypadbutton .section}
[]{#class-inputeventjoypadbutton}

# InputEventJoypadButton

**Inherits:** :ref:\`InputEvent\<class_InputEvent\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents a gamepad button being pressed or released.

::: {#description .classref-introduction-group .section}
## Description

Input event type for gamepad buttons. For gamepad analog sticks and
joysticks, see
:ref:\`InputEventJoypadMotion\<class_InputEventJoypadMotion\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using InputEvent \<../tutorials/inputs/inputevent\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------- ----------------------------------------------------------------------------- -----------------------------
  :ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`   :ref:\`button_index\<class_InputEventJoypadButton_property_button_index\>\`   `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                          :ref:\`pressed\<class_InputEventJoypadButton_property_pressed\>\`             `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                        :ref:\`pressure\<class_InputEventJoypadButton_property_pressure\>\`           `0.0`{.docutils .literal}
  ---------------------------------------------------- ----------------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\` **button_index** =
`0`{.docutils .literal}
:ref:\`🔗\<class_InputEventJoypadButton_property_button_index\>\`

- \|void\| **set_button_index**(value:
  :ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`)
- :ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\`
  **get_button_index**()

Button identifier. One of the
:ref:\`JoyButton\<enum_@GlobalScope_JoyButton\>\` button constants.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **pressed** = `false`{.docutils .literal}
:ref:\`🔗\<class_InputEventJoypadButton_property_pressed\>\`

- \|void\| **set_pressed**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_pressed**()

If `true`{.docutils .literal}, the button\'s state is pressed. If
`false`{.docutils .literal}, the button\'s state is released.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **pressure** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_InputEventJoypadButton_property_pressure\>\`

- \|void\| **set_pressure**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_pressure**()

**Deprecated:** This property is never set by the engine and is always
`0`{.docutils .literal}.
:::
:::::::
::::::::
