::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#basebutton .section}
[]{#class-basebutton}

# BaseButton

**Inherits:** :ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`Button\<class_Button\>\`,
:ref:\`LinkButton\<class_LinkButton\>\`,
:ref:\`TextureButton\<class_TextureButton\>\`

Abstract base class for GUI buttons.

::: {#description .classref-introduction-group .section}
## Description

**BaseButton** is an abstract base class for GUI buttons. It doesn\'t
display anything by itself.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------------------------------- --------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------
  :ref:\`ActionMode\<enum_BaseButton_ActionMode\>\`                                :ref:\`action_mode\<class_BaseButton_property_action_mode\>\`                     `1`{.docutils .literal}
  :ref:\`ButtonGroup\<class_ButtonGroup\>\`                                        :ref:\`button_group\<class_BaseButton_property_button_group\>\`                    
  \|bitfield\|\[:ref:\`MouseButtonMask\<enum_@GlobalScope_MouseButtonMask\>\`\]   :ref:\`button_mask\<class_BaseButton_property_button_mask\>\`                     `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`button_pressed\<class_BaseButton_property_button_pressed\>\`               `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`disabled\<class_BaseButton_property_disabled\>\`                           `false`{.docutils .literal}
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`                                     focus_mode                                                                        `2`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_focus_mode\>\`)
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`keep_pressed_outside\<class_BaseButton_property_keep_pressed_outside\>\`   `false`{.docutils .literal}
  :ref:\`Shortcut\<class_Shortcut\>\`                                              :ref:\`shortcut\<class_BaseButton_property_shortcut\>\`                            
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`shortcut_feedback\<class_BaseButton_property_shortcut_feedback\>\`         `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`shortcut_in_tooltip\<class_BaseButton_property_shortcut_in_tooltip\>\`     `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`toggle_mode\<class_BaseButton_property_toggle_mode\>\`                     `false`{.docutils .literal}
  -------------------------------------------------------------------------------- --------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------- -----------------------------------------------------------------------------------------------------------------------
  \|void\|                                        :ref:\`_pressed\<class_BaseButton_private_method__pressed\>\`() \|virtual\|
  \|void\|                                        :ref:\`_toggled\<class_BaseButton_private_method__toggled\>\`(toggled_on: :ref:\`bool\<class_bool\>\`) \|virtual\|
  :ref:\`DrawMode\<enum_BaseButton_DrawMode\>\`   :ref:\`get_draw_mode\<class_BaseButton_method_get_draw_mode\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                     :ref:\`is_hovered\<class_BaseButton_method_is_hovered\>\`() \|const\|
  \|void\|                                        :ref:\`set_pressed_no_signal\<class_BaseButton_method_set_pressed_no_signal\>\`(pressed: :ref:\`bool\<class_bool\>\`)
  ----------------------------------------------- -----------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**button_down**() :ref:\`🔗\<class_BaseButton_signal_button_down\>\`

Emitted when the button starts being held down.

------------------------------------------------------------------------

**button_up**() :ref:\`🔗\<class_BaseButton_signal_button_up\>\`

Emitted when the button stops being held down.

------------------------------------------------------------------------

**pressed**() :ref:\`🔗\<class_BaseButton_signal_pressed\>\`

Emitted when the button is toggled or pressed. This is on
:ref:\`button_down\<class_BaseButton_signal_button_down\>\` if
:ref:\`action_mode\<class_BaseButton_property_action_mode\>\` is
:ref:\`ACTION_MODE_BUTTON_PRESS\<class_BaseButton_constant_ACTION_MODE_BUTTON_PRESS\>\`
and on :ref:\`button_up\<class_BaseButton_signal_button_up\>\`
otherwise.

If you need to know the button\'s pressed state (and
:ref:\`toggle_mode\<class_BaseButton_property_toggle_mode\>\` is
active), use :ref:\`toggled\<class_BaseButton_signal_toggled\>\`
instead.

------------------------------------------------------------------------

**toggled**(toggled_on: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_BaseButton_signal_toggled\>\`

Emitted when the button was just toggled between pressed and normal
states (only if
:ref:\`toggle_mode\<class_BaseButton_property_toggle_mode\>\` is
active). The new state is contained in the `toggled_on`{.docutils
.literal} argument.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **DrawMode**: :ref:\`🔗\<enum_BaseButton_DrawMode\>\`

:ref:\`DrawMode\<enum_BaseButton_DrawMode\>\` **DRAW_NORMAL** =
`0`{.docutils .literal}

The normal state (i.e. not pressed, not hovered, not toggled and
enabled) of buttons.

:ref:\`DrawMode\<enum_BaseButton_DrawMode\>\` **DRAW_PRESSED** =
`1`{.docutils .literal}

The state of buttons are pressed.

:ref:\`DrawMode\<enum_BaseButton_DrawMode\>\` **DRAW_HOVER** =
`2`{.docutils .literal}

The state of buttons are hovered.

:ref:\`DrawMode\<enum_BaseButton_DrawMode\>\` **DRAW_DISABLED** =
`3`{.docutils .literal}

The state of buttons are disabled.

:ref:\`DrawMode\<enum_BaseButton_DrawMode\>\` **DRAW_HOVER_PRESSED** =
`4`{.docutils .literal}

The state of buttons are both hovered and pressed.

------------------------------------------------------------------------

enum **ActionMode**: :ref:\`🔗\<enum_BaseButton_ActionMode\>\`

:ref:\`ActionMode\<enum_BaseButton_ActionMode\>\`
**ACTION_MODE_BUTTON_PRESS** = `0`{.docutils .literal}

Require just a press to consider the button clicked.

:ref:\`ActionMode\<enum_BaseButton_ActionMode\>\`
**ACTION_MODE_BUTTON_RELEASE** = `1`{.docutils .literal}

Require a press and a subsequent release before considering the button
clicked.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`ActionMode\<enum_BaseButton_ActionMode\>\` **action_mode** =
`1`{.docutils .literal}
:ref:\`🔗\<class_BaseButton_property_action_mode\>\`

- \|void\| **set_action_mode**(value:
  :ref:\`ActionMode\<enum_BaseButton_ActionMode\>\`)
- :ref:\`ActionMode\<enum_BaseButton_ActionMode\>\`
  **get_action_mode**()

Determines when the button is considered clicked.

------------------------------------------------------------------------

:ref:\`ButtonGroup\<class_ButtonGroup\>\` **button_group**
:ref:\`🔗\<class_BaseButton_property_button_group\>\`

- \|void\| **set_button_group**(value:
  :ref:\`ButtonGroup\<class_ButtonGroup\>\`)
- :ref:\`ButtonGroup\<class_ButtonGroup\>\` **get_button_group**()

The :ref:\`ButtonGroup\<class_ButtonGroup\>\` associated with the
button. Not to be confused with node groups.

**Note:** The button will be configured as a radio button if a
:ref:\`ButtonGroup\<class_ButtonGroup\>\` is assigned to it.

------------------------------------------------------------------------

\|bitfield\|\[:ref:\`MouseButtonMask\<enum_@GlobalScope_MouseButtonMask\>\`\]
**button_mask** = `1`{.docutils .literal}
:ref:\`🔗\<class_BaseButton_property_button_mask\>\`

- \|void\| **set_button_mask**(value:
  \|bitfield\|\[:ref:\`MouseButtonMask\<enum_@GlobalScope_MouseButtonMask\>\`\])
- \|bitfield\|\[:ref:\`MouseButtonMask\<enum_@GlobalScope_MouseButtonMask\>\`\]
  **get_button_mask**()

Binary mask to choose which mouse buttons this button will respond to.

To allow both left-click and right-click, use
`MOUSE_BUTTON_MASK_LEFT | MOUSE_BUTTON_MASK_RIGHT`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **button_pressed** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseButton_property_button_pressed\>\`

- \|void\| **set_pressed**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_pressed**()

If `true`{.docutils .literal}, the button\'s state is pressed. Means the
button is pressed down or toggled (if
:ref:\`toggle_mode\<class_BaseButton_property_toggle_mode\>\` is
active). Only works if
:ref:\`toggle_mode\<class_BaseButton_property_toggle_mode\>\` is
`true`{.docutils .literal}.

**Note:** Changing the value of
:ref:\`button_pressed\<class_BaseButton_property_button_pressed\>\` will
result in :ref:\`toggled\<class_BaseButton_signal_toggled\>\` to be
emitted. If you want to change the pressed state without emitting that
signal, use
:ref:\`set_pressed_no_signal()\<class_BaseButton_method_set_pressed_no_signal\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **disabled** = `false`{.docutils .literal}
:ref:\`🔗\<class_BaseButton_property_disabled\>\`

- \|void\| **set_disabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_disabled**()

If `true`{.docutils .literal}, the button is in disabled state and
can\'t be clicked or toggled.

**Note:** If the button is disabled while held down,
:ref:\`button_up\<class_BaseButton_signal_button_up\>\` will be emitted.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **keep_pressed_outside** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseButton_property_keep_pressed_outside\>\`

- \|void\| **set_keep_pressed_outside**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_keep_pressed_outside**()

If `true`{.docutils .literal}, the button stays pressed when moving the
cursor outside the button while pressing it.

**Note:** This property only affects the button\'s visual appearance.
Signals will be emitted at the same moment regardless of this
property\'s value.

------------------------------------------------------------------------

:ref:\`Shortcut\<class_Shortcut\>\` **shortcut**
:ref:\`🔗\<class_BaseButton_property_shortcut\>\`

- \|void\| **set_shortcut**(value: :ref:\`Shortcut\<class_Shortcut\>\`)
- :ref:\`Shortcut\<class_Shortcut\>\` **get_shortcut**()

:ref:\`Shortcut\<class_Shortcut\>\` associated to the button.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shortcut_feedback** = `true`{.docutils
.literal} :ref:\`🔗\<class_BaseButton_property_shortcut_feedback\>\`

- \|void\| **set_shortcut_feedback**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_shortcut_feedback**()

If `true`{.docutils .literal}, the button will highlight for a short
amount of time when its shortcut is activated. If `false`{.docutils
.literal} and
:ref:\`toggle_mode\<class_BaseButton_property_toggle_mode\>\` is
`false`{.docutils .literal}, the shortcut will activate without any
visual feedback.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shortcut_in_tooltip** = `true`{.docutils
.literal} :ref:\`🔗\<class_BaseButton_property_shortcut_in_tooltip\>\`

- \|void\| **set_shortcut_in_tooltip**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_shortcut_in_tooltip_enabled**()

If `true`{.docutils .literal}, the button will add information about its
shortcut in the tooltip.

**Note:** This property does nothing when the tooltip control is
customized using
:ref:\`Control._make_custom_tooltip()\<class_Control_private_method__make_custom_tooltip\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **toggle_mode** = `false`{.docutils
.literal} :ref:\`🔗\<class_BaseButton_property_toggle_mode\>\`

- \|void\| **set_toggle_mode**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_toggle_mode**()

If `true`{.docutils .literal}, the button is in toggle mode. Makes the
button flip state between pressed and unpressed each time its area is
clicked.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_pressed**() \|virtual\|
:ref:\`🔗\<class_BaseButton_private_method__pressed\>\`

Called when the button is pressed. If you need to know the button\'s
pressed state (and
:ref:\`toggle_mode\<class_BaseButton_property_toggle_mode\>\` is
active), use
:ref:\`_toggled()\<class_BaseButton_private_method__toggled\>\`
instead.

------------------------------------------------------------------------

\|void\| **_toggled**(toggled_on: :ref:\`bool\<class_bool\>\`)
\|virtual\| :ref:\`🔗\<class_BaseButton_private_method__toggled\>\`

Called when the button is toggled (only if
:ref:\`toggle_mode\<class_BaseButton_property_toggle_mode\>\` is
active).

------------------------------------------------------------------------

:ref:\`DrawMode\<enum_BaseButton_DrawMode\>\` **get_draw_mode**()
\|const\| :ref:\`🔗\<class_BaseButton_method_get_draw_mode\>\`

Returns the visual state used to draw the button. This is useful mainly
when implementing your own draw code by either overriding _draw() or
connecting to \"draw\" signal. The visual state of the button is defined
by the :ref:\`DrawMode\<enum_BaseButton_DrawMode\>\` enum.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_hovered**() \|const\|
:ref:\`🔗\<class_BaseButton_method_is_hovered\>\`

Returns `true`{.docutils .literal} if the mouse has entered the button
and has not left it yet.

------------------------------------------------------------------------

\|void\| **set_pressed_no_signal**(pressed: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_BaseButton_method_set_pressed_no_signal\>\`

Changes the
:ref:\`button_pressed\<class_BaseButton_property_button_pressed\>\`
state of the button, without emitting
:ref:\`toggled\<class_BaseButton_signal_toggled\>\`. Use when you just
want to change the state of the button without sending the pressed event
(e.g. when initializing scene). Only works if
:ref:\`toggle_mode\<class_BaseButton_property_toggle_mode\>\` is
`true`{.docutils .literal}.

**Note:** This method doesn\'t unpress other buttons in
:ref:\`button_group\<class_BaseButton_property_button_group\>\`.
:::
::::::::::
:::::::::::
