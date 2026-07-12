:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#inputeventjoypadmotion .section}
[]{#class-inputeventjoypadmotion}

# InputEventJoypadMotion

**Inherits:** :ref:\`InputEvent\<class_InputEvent\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents axis motions (such as joystick or analog triggers) from a
gamepad.

::: {#description .classref-introduction-group .section}
## Description

Stores information about joystick motions. One
**InputEventJoypadMotion** represents one axis at a time. For gamepad
buttons, see
:ref:\`InputEventJoypadButton\<class_InputEventJoypadButton\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using InputEvent \<../tutorials/inputs/inputevent\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------ ------------------------------------------------------------------------- ---------------------------
  :ref:\`JoyAxis\<enum_@GlobalScope_JoyAxis\>\`   :ref:\`axis\<class_InputEventJoypadMotion_property_axis\>\`               `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                    :ref:\`axis_value\<class_InputEventJoypadMotion_property_axis_value\>\`   `0.0`{.docutils .literal}
  ------------------------------------------------ ------------------------------------------------------------------------- ---------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`JoyAxis\<enum_@GlobalScope_JoyAxis\>\` **axis** = `0`{.docutils
.literal} :ref:\`🔗\<class_InputEventJoypadMotion_property_axis\>\`

- \|void\| **set_axis**(value:
  :ref:\`JoyAxis\<enum_@GlobalScope_JoyAxis\>\`)
- :ref:\`JoyAxis\<enum_@GlobalScope_JoyAxis\>\` **get_axis**()

Axis identifier.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **axis_value** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_InputEventJoypadMotion_property_axis_value\>\`

- \|void\| **set_axis_value**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_axis_value**()

Current position of the joystick on the given axis. The value ranges
from [`-1.0`{.docutils .literal}](.pre) to `1.0`{.docutils .literal}. A
value of `0`{.docutils .literal} means the axis is in its resting
position.
:::
:::::::
::::::::
