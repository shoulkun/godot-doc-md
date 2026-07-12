:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#acceptdialog .section}
[]{#class-acceptdialog}

# AcceptDialog

**Inherits:** :ref:\`Window\<class_Window\>\` **\<**
:ref:\`Viewport\<class_Viewport\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`ConfirmationDialog\<class_ConfirmationDialog\>\`

A base dialog used for user notification.

::: {#description .classref-introduction-group .section}
## Description

The default use of **AcceptDialog** is to allow it to only be accepted
or closed, with the same result. However, the
:ref:\`confirmed\<class_AcceptDialog_signal_confirmed\>\` and
:ref:\`canceled\<class_AcceptDialog_signal_canceled\>\` signals allow to
make the two actions different, and the
:ref:\`add_button()\<class_AcceptDialog_method_add_button\>\` method
allows to add custom buttons and actions.

**Note:** **AcceptDialog** is invisible by default. To make it visible,
call one of the `popup_*`{.docutils .literal} methods from
:ref:\`Window\<class_Window\>\` on the node, such as
:ref:\`Window.popup_centered_clamped()\<class_Window_method_popup_centered_clamped\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- --------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`       :ref:\`dialog_autowrap\<class_AcceptDialog_property_dialog_autowrap\>\`                 `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`       :ref:\`dialog_close_on_escape\<class_AcceptDialog_property_dialog_close_on_escape\>\`   `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`       :ref:\`dialog_hide_on_ok\<class_AcceptDialog_property_dialog_hide_on_ok\>\`             `true`{.docutils .literal}
  :ref:\`String\<class_String\>\`   :ref:\`dialog_text\<class_AcceptDialog_property_dialog_text\>\`                         `""`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`       exclusive                                                                               `true`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_exclusive\>\`)
  :ref:\`bool\<class_bool\>\`       keep_title_visible                                                                      `true`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_keep_title_visible\>\`)
  :ref:\`bool\<class_bool\>\`       maximize_disabled                                                                       `true`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_maximize_disabled\>\`)
  :ref:\`bool\<class_bool\>\`       minimize_disabled                                                                       `true`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_minimize_disabled\>\`)
  :ref:\`String\<class_String\>\`   :ref:\`ok_button_text\<class_AcceptDialog_property_ok_button_text\>\`                   `""`{.docutils .literal}
  :ref:\`String\<class_String\>\`   title                                                                                   `"Alert!"`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_title\>\`)
  :ref:\`bool\<class_bool\>\`       transient                                                                               `true`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_transient\>\`)
  :ref:\`bool\<class_bool\>\`       visible                                                                                 `false`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_visible\>\`)
  :ref:\`bool\<class_bool\>\`       wrap_controls                                                                           `true`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_wrap_controls\>\`)
  --------------------------------- --------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Button\<class_Button\>\`   :ref:\`add_button\<class_AcceptDialog_method_add_button\>\`(text: :ref:\`String\<class_String\>\`, right: :ref:\`bool\<class_bool\>\` = false, action: :ref:\`String\<class_String\>\` = \"\")
  :ref:\`Button\<class_Button\>\`   :ref:\`add_cancel_button\<class_AcceptDialog_method_add_cancel_button\>\`(name: :ref:\`String\<class_String\>\`)
  :ref:\`Label\<class_Label\>\`     :ref:\`get_label\<class_AcceptDialog_method_get_label\>\`()
  :ref:\`Button\<class_Button\>\`   :ref:\`get_ok_button\<class_AcceptDialog_method_get_ok_button\>\`()
  \|void\|                          :ref:\`register_text_enter\<class_AcceptDialog_method_register_text_enter\>\`(line_edit: :ref:\`LineEdit\<class_LineEdit\>\`)
  \|void\|                          :ref:\`remove_button\<class_AcceptDialog_method_remove_button\>\`(button: :ref:\`Button\<class_Button\>\`)
  --------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  ------------------------------------- ------------------------------------------------------------------------------------- --------------------------
  :ref:\`int\<class_int\>\`             :ref:\`buttons_min_height\<class_AcceptDialog_theme_constant_buttons_min_height\>\`   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`             :ref:\`buttons_min_width\<class_AcceptDialog_theme_constant_buttons_min_width\>\`     `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`             :ref:\`buttons_separation\<class_AcceptDialog_theme_constant_buttons_separation\>\`   `10`{.docutils .literal}
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`panel\<class_AcceptDialog_theme_style_panel\>\`                                 
  ------------------------------------- ------------------------------------------------------------------------------------- --------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**canceled**() :ref:\`🔗\<class_AcceptDialog_signal_canceled\>\`

Emitted when the dialog is closed or the button created with
:ref:\`add_cancel_button()\<class_AcceptDialog_method_add_cancel_button\>\`
is pressed.

------------------------------------------------------------------------

**confirmed**() :ref:\`🔗\<class_AcceptDialog_signal_confirmed\>\`

Emitted when the dialog is accepted, i.e. the OK button is pressed.

------------------------------------------------------------------------

**custom_action**(action: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_AcceptDialog_signal_custom_action\>\`

Emitted when a custom button with an action is pressed. See
:ref:\`add_button()\<class_AcceptDialog_method_add_button\>\`.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **dialog_autowrap** = `false`{.docutils
.literal} :ref:\`🔗\<class_AcceptDialog_property_dialog_autowrap\>\`

- \|void\| **set_autowrap**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **has_autowrap**()

Sets autowrapping for the text in the dialog.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **dialog_close_on_escape** =
`true`{.docutils .literal}
:ref:\`🔗\<class_AcceptDialog_property_dialog_close_on_escape\>\`

- \|void\| **set_close_on_escape**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_close_on_escape**()

If `true`{.docutils .literal}, the dialog will be hidden when the
`ui_close_dialog`{.docutils .literal} action is pressed (by default,
this action is bound to :kbd:\`Escape\`, or :kbd:\`Cmd + W\` on macOS).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **dialog_hide_on_ok** = `true`{.docutils
.literal} :ref:\`🔗\<class_AcceptDialog_property_dialog_hide_on_ok\>\`

- \|void\| **set_hide_on_ok**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_hide_on_ok**()

If `true`{.docutils .literal}, the dialog is hidden when the OK button
is pressed. You can set it to `false`{.docutils .literal} if you want to
do e.g. input validation when receiving the
:ref:\`confirmed\<class_AcceptDialog_signal_confirmed\>\` signal, and
handle hiding the dialog in your own logic.

**Note:** Some nodes derived from this class can have a different
default value, and potentially their own built-in logic overriding this
setting. For example :ref:\`FileDialog\<class_FileDialog\>\` defaults to
`false`{.docutils .literal}, and has its own input validation code that
is called when you press OK, which eventually hides the dialog if the
input is valid. As such, this property can\'t be used in
:ref:\`FileDialog\<class_FileDialog\>\` to disable hiding the dialog
when pressing OK.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **dialog_text** = `""`{.docutils
.literal} :ref:\`🔗\<class_AcceptDialog_property_dialog_text\>\`

- \|void\| **set_text**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_text**()

The text displayed by the dialog.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **ok_button_text** = `""`{.docutils
.literal} :ref:\`🔗\<class_AcceptDialog_property_ok_button_text\>\`

- \|void\| **set_ok_button_text**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_ok_button_text**()

The text displayed by the OK button (see
:ref:\`get_ok_button()\<class_AcceptDialog_method_get_ok_button\>\`). If
empty, a default text will be used.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Button\<class_Button\>\` **add_button**(text:
:ref:\`String\<class_String\>\`, right: :ref:\`bool\<class_bool\>\` =
false, action: :ref:\`String\<class_String\>\` = \"\")
:ref:\`🔗\<class_AcceptDialog_method_add_button\>\`

Adds a button with label `text`{.docutils .literal} and a custom
`action`{.docutils .literal} to the dialog and returns the created
button.

If `action`{.docutils .literal} is not empty, pressing the button will
emit the
:ref:\`custom_action\<class_AcceptDialog_signal_custom_action\>\` signal
with the specified action string.

If `true`{.docutils .literal}, `right`{.docutils .literal} will place
the button to the right of any sibling buttons.

You can use
:ref:\`remove_button()\<class_AcceptDialog_method_remove_button\>\`
method to remove a button created with this method from the dialog.

------------------------------------------------------------------------

:ref:\`Button\<class_Button\>\` **add_cancel_button**(name:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_AcceptDialog_method_add_cancel_button\>\`

Adds a button with label `name`{.docutils .literal} and a cancel action
to the dialog and returns the created button.

You can use
:ref:\`remove_button()\<class_AcceptDialog_method_remove_button\>\`
method to remove a button created with this method from the dialog.

------------------------------------------------------------------------

:ref:\`Label\<class_Label\>\` **get_label**()
:ref:\`🔗\<class_AcceptDialog_method_get_label\>\`

Returns the label used for built-in text.

**Warning:** This is a required internal node, removing and freeing it
may cause a crash. If you wish to hide it or any of its children, use
their :ref:\`CanvasItem.visible\<class_CanvasItem_property_visible\>\`
property.

------------------------------------------------------------------------

:ref:\`Button\<class_Button\>\` **get_ok_button**()
:ref:\`🔗\<class_AcceptDialog_method_get_ok_button\>\`

Returns the OK :ref:\`Button\<class_Button\>\` instance.

**Warning:** This is a required internal node, removing and freeing it
may cause a crash. If you wish to hide it or any of its children, use
their :ref:\`CanvasItem.visible\<class_CanvasItem_property_visible\>\`
property.

------------------------------------------------------------------------

\|void\| **register_text_enter**(line_edit:
:ref:\`LineEdit\<class_LineEdit\>\`)
:ref:\`🔗\<class_AcceptDialog_method_register_text_enter\>\`

Registers a :ref:\`LineEdit\<class_LineEdit\>\` in the dialog. When the
enter key is pressed, the dialog will be accepted.

------------------------------------------------------------------------

\|void\| **remove_button**(button: :ref:\`Button\<class_Button\>\`)
:ref:\`🔗\<class_AcceptDialog_method_remove_button\>\`

Removes the `button`{.docutils .literal} from the dialog. Does NOT free
the `button`{.docutils .literal}. The `button`{.docutils .literal} must
be a :ref:\`Button\<class_Button\>\` added with
:ref:\`add_button()\<class_AcceptDialog_method_add_button\>\` or
:ref:\`add_cancel_button()\<class_AcceptDialog_method_add_cancel_button\>\`
method. After removal, pressing the `button`{.docutils .literal} will no
longer emit this dialog\'s
:ref:\`custom_action\<class_AcceptDialog_signal_custom_action\>\` or
:ref:\`canceled\<class_AcceptDialog_signal_canceled\>\` signals.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`int\<class_int\>\` **buttons_min_height** = `0`{.docutils
.literal}
:ref:\`🔗\<class_AcceptDialog_theme_constant_buttons_min_height\>\`

The minimum height of each button in the bottom row (such as OK/Cancel)
in pixels. This can be increased to make buttons with short texts easier
to click/tap.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **buttons_min_width** = `0`{.docutils
.literal}
:ref:\`🔗\<class_AcceptDialog_theme_constant_buttons_min_width\>\`

The minimum width of each button in the bottom row (such as OK/Cancel)
in pixels. This can be increased to make buttons with short texts easier
to click/tap.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **buttons_separation** = `10`{.docutils
.literal}
:ref:\`🔗\<class_AcceptDialog_theme_constant_buttons_separation\>\`

The size of the vertical space between the dialog\'s content and the
button row.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **panel**
:ref:\`🔗\<class_AcceptDialog_theme_style_panel\>\`

The panel that fills the background of the window.
:::
:::::::::::
::::::::::::
