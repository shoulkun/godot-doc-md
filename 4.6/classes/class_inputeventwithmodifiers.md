:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#inputeventwithmodifiers .section}
[]{#class-inputeventwithmodifiers}

# InputEventWithModifiers

**Inherits:**
:ref:\`InputEventFromWindow\<class_InputEventFromWindow\>\` **\<**
:ref:\`InputEvent\<class_InputEvent\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`InputEventGesture\<class_InputEventGesture\>\`,
:ref:\`InputEventKey\<class_InputEventKey\>\`,
:ref:\`InputEventMouse\<class_InputEventMouse\>\`

Abstract base class for input events affected by modifier keys like
:kbd:\`Shift\` and :kbd:\`Alt\`.

::: {#description .classref-introduction-group .section}
## Description

Stores information about mouse, keyboard, and touch gesture input
events. This includes information about which modifier keys are pressed,
such as :kbd:\`Shift\` or :kbd:\`Alt\`. See
:ref:\`Node._input()\<class_Node_private_method__input\>\`.

**Note:** Modifier keys are considered modifiers only when used in
combination with another key. As a result, their corresponding member
variables, such as
:ref:\`ctrl_pressed\<class_InputEventWithModifiers_property_ctrl_pressed\>\`,
will return `false`{.docutils .literal} if the key is pressed on its
own.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using InputEvent \<../tutorials/inputs/inputevent\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- -------------------------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`alt_pressed\<class_InputEventWithModifiers_property_alt_pressed\>\`                                     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   :ref:\`command_or_control_autoremap\<class_InputEventWithModifiers_property_command_or_control_autoremap\>\`   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   :ref:\`ctrl_pressed\<class_InputEventWithModifiers_property_ctrl_pressed\>\`                                   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   :ref:\`meta_pressed\<class_InputEventWithModifiers_property_meta_pressed\>\`                                   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   :ref:\`shift_pressed\<class_InputEventWithModifiers_property_shift_pressed\>\`                                 `false`{.docutils .literal}
  ----------------------------- -------------------------------------------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------
  \|bitfield\|\[:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`\]   :ref:\`get_modifiers_mask\<class_InputEventWithModifiers_method_get_modifiers_mask\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`is_command_or_control_pressed\<class_InputEventWithModifiers_method_is_command_or_control_pressed\>\`() \|const\|
  -------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **alt_pressed** = `false`{.docutils
.literal}
:ref:\`🔗\<class_InputEventWithModifiers_property_alt_pressed\>\`

- \|void\| **set_alt_pressed**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_alt_pressed**()

State of the :kbd:\`Alt\` modifier.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **command_or_control_autoremap** =
`false`{.docutils .literal}
:ref:\`🔗\<class_InputEventWithModifiers_property_command_or_control_autoremap\>\`

- \|void\| **set_command_or_control_autoremap**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_command_or_control_autoremap**()

Automatically use :kbd:\`Meta\` (:kbd:\`Cmd\`) on macOS and
:kbd:\`Ctrl\` on other platforms. If `true`{.docutils .literal},
:ref:\`ctrl_pressed\<class_InputEventWithModifiers_property_ctrl_pressed\>\`
and
:ref:\`meta_pressed\<class_InputEventWithModifiers_property_meta_pressed\>\`
cannot be set.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **ctrl_pressed** = `false`{.docutils
.literal}
:ref:\`🔗\<class_InputEventWithModifiers_property_ctrl_pressed\>\`

- \|void\| **set_ctrl_pressed**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_ctrl_pressed**()

State of the :kbd:\`Ctrl\` modifier.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **meta_pressed** = `false`{.docutils
.literal}
:ref:\`🔗\<class_InputEventWithModifiers_property_meta_pressed\>\`

- \|void\| **set_meta_pressed**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_meta_pressed**()

State of the :kbd:\`Meta\` modifier. On Windows and Linux, this
represents the Windows key (sometimes called \"meta\" or \"super\" on
Linux). On macOS, this represents the Command key.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shift_pressed** = `false`{.docutils
.literal}
:ref:\`🔗\<class_InputEventWithModifiers_property_shift_pressed\>\`

- \|void\| **set_shift_pressed**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_shift_pressed**()

State of the :kbd:\`Shift\` modifier.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|bitfield\|\[:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`\]
**get_modifiers_mask**() \|const\|
:ref:\`🔗\<class_InputEventWithModifiers_method_get_modifiers_mask\>\`

Returns the keycode combination of modifier keys.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_command_or_control_pressed**()
\|const\|
:ref:\`🔗\<class_InputEventWithModifiers_method_is_command_or_control_pressed\>\`

On macOS, returns `true`{.docutils .literal} if :kbd:\`Meta\`
(:kbd:\`Cmd\`) is pressed.

On other platforms, returns `true`{.docutils .literal} if :kbd:\`Ctrl\`
is pressed.
:::
:::::::::
::::::::::
