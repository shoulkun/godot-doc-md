::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#lineedit .section}
[]{#class-lineedit}

# LineEdit

**Inherits:** :ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

An input field for single-line text.

::: {#description .classref-introduction-group .section}
## Description

**LineEdit** provides an input field for editing a single line of text.

- When the **LineEdit** control is focused using the keyboard arrow
  keys, it will only gain focus and not enter edit mode.
- To enter edit mode, click on the control with the mouse, see also
  :ref:\`keep_editing_on_text_submit\<class_LineEdit_property_keep_editing_on_text_submit\>\`.
- To exit edit mode, press `ui_text_submit`{.docutils .literal} or
  `ui_cancel`{.docutils .literal} (by default :kbd:\`Escape\`) actions.
- Check :ref:\`edit()\<class_LineEdit_method_edit\>\`,
  :ref:\`unedit()\<class_LineEdit_method_unedit\>\`,
  :ref:\`is_editing()\<class_LineEdit_method_is_editing\>\`, and
  :ref:\`editing_toggled\<class_LineEdit_signal_editing_toggled\>\` for
  more information.

While entering text, it is possible to insert special characters using
Unicode, OEM or Windows alt codes:

- To enter Unicode codepoints, hold :kbd:\`Alt\` and type the codepoint
  on the numpad. For example, to enter the character `á`{.docutils
  .literal} (U+00E1), hold :kbd:\`Alt\` and type :kbd:\`+E1\` on the
  numpad (the leading zeroes can be omitted).
- To enter OEM codepoints, hold :kbd:\`Alt\` and type the code on the
  numpad. For example, to enter the character `á`{.docutils .literal}
  (OEM 160), hold :kbd:\`Alt\` and type `160`{.docutils .literal} on the
  numpad.
- To enter Windows codepoints, hold :kbd:\`Alt\` and type the code on
  the numpad. For example, to enter the character `á`{.docutils
  .literal} (Windows 0225), hold :kbd:\`Alt\` and type :kbd:\`0\`,
  :kbd:\`2\`, :kbd:\`2\`, :kbd:\`5\` on the numpad. The leading zero
  here must **not** be omitted, as this is how Windows codepoints are
  distinguished from OEM codepoints.

**Important:**

- Focusing the **LineEdit** with `ui_focus_next`{.docutils .literal} (by
  default :kbd:\`Tab\`) or `ui_focus_prev`{.docutils .literal} (by
  default :kbd:\`Shift + Tab\`) or
  :ref:\`Control.grab_focus()\<class_Control_method_grab_focus\>\` still
  enters edit mode (for compatibility).

**LineEdit** features many built-in shortcuts that are always available
(:kbd:\`Ctrl\` here maps to :kbd:\`Cmd\` on macOS):

- :kbd:\`Ctrl + C\`: Copy
- :kbd:\`Ctrl + X\`: Cut
- :kbd:\`Ctrl + V\` or :kbd:\`Ctrl + Y\`: Paste/\"yank\"
- :kbd:\`Ctrl + Z\`: Undo
- :kbd:\`Ctrl + \~\`: Swap input direction.
- :kbd:\`Ctrl + Shift + Z\`: Redo
- :kbd:\`Ctrl + U\`: Delete text from the caret position to the
  beginning of the line
- :kbd:\`Ctrl + K\`: Delete text from the caret position to the end of
  the line
- :kbd:\`Ctrl + A\`: Select all text
- :kbd:\`Up Arrow\`/:kbd:\`Down Arrow\`: Move the caret to the
  beginning/end of the line

On macOS, some extra keyboard shortcuts are available:

- :kbd:\`Cmd + F\`: Same as :kbd:\`Right Arrow\`, move the caret one
  character right
- :kbd:\`Cmd + B\`: Same as :kbd:\`Left Arrow\`, move the caret one
  character left
- :kbd:\`Cmd + P\`: Same as :kbd:\`Up Arrow\`, move the caret to the
  previous line
- :kbd:\`Cmd + N\`: Same as :kbd:\`Down Arrow\`, move the caret to the
  next line
- :kbd:\`Cmd + D\`: Same as :kbd:\`Delete\`, delete the character on the
  right side of caret
- :kbd:\`Cmd + H\`: Same as :kbd:\`Backspace\`, delete the character on
  the left side of the caret
- :kbd:\`Cmd + A\`: Same as :kbd:\`Home\`, move the caret to the
  beginning of the line
- :kbd:\`Cmd + E\`: Same as :kbd:\`End\`, move the caret to the end of
  the line
- :kbd:\`Cmd + Left Arrow\`: Same as :kbd:\`Home\`, move the caret to
  the beginning of the line
- :kbd:\`Cmd + Right Arrow\`: Same as :kbd:\`End\`, move the caret to
  the end of the line

**Note:** Caret movement shortcuts listed above are not affected by
:ref:\`shortcut_keys_enabled\<class_LineEdit_property_shortcut_keys_enabled\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------ --------------------------------------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------
  :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`   :ref:\`alignment\<class_LineEdit_property_alignment\>\`                                                                           `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`backspace_deletes_composite_character_enabled\<class_LineEdit_property_backspace_deletes_composite_character_enabled\>\`   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`caret_blink\<class_LineEdit_property_caret_blink\>\`                                                                       `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                            :ref:\`caret_blink_interval\<class_LineEdit_property_caret_blink_interval\>\`                                                     `0.65`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                :ref:\`caret_column\<class_LineEdit_property_caret_column\>\`                                                                     `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`caret_force_displayed\<class_LineEdit_property_caret_force_displayed\>\`                                                   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`caret_mid_grapheme\<class_LineEdit_property_caret_mid_grapheme\>\`                                                         `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`clear_button_enabled\<class_LineEdit_property_clear_button_enabled\>\`                                                     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`context_menu_enabled\<class_LineEdit_property_context_menu_enabled\>\`                                                     `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`deselect_on_focus_loss_enabled\<class_LineEdit_property_deselect_on_focus_loss_enabled\>\`                                 `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`drag_and_drop_selection_enabled\<class_LineEdit_property_drag_and_drop_selection_enabled\>\`                               `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`draw_control_chars\<class_LineEdit_property_draw_control_chars\>\`                                                         `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`editable\<class_LineEdit_property_editable\>\`                                                                             `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`emoji_menu_enabled\<class_LineEdit_property_emoji_menu_enabled\>\`                                                         `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`expand_to_text_length\<class_LineEdit_property_expand_to_text_length\>\`                                                   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`flat\<class_LineEdit_property_flat\>\`                                                                                     `false`{.docutils .literal}
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`                             focus_mode                                                                                                                        `2`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_focus_mode\>\`)
  :ref:\`ExpandMode\<enum_LineEdit_ExpandMode\>\`                          :ref:\`icon_expand_mode\<class_LineEdit_property_icon_expand_mode\>\`                                                             `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`keep_editing_on_text_submit\<class_LineEdit_property_keep_editing_on_text_submit\>\`                                       `false`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                          :ref:\`language\<class_LineEdit_property_language\>\`                                                                             `""`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                :ref:\`max_length\<class_LineEdit_property_max_length\>\`                                                                         `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`middle_mouse_paste_enabled\<class_LineEdit_property_middle_mouse_paste_enabled\>\`                                         `true`{.docutils .literal}
  :ref:\`CursorShape\<enum_Control_CursorShape\>\`                         mouse_default_cursor_shape                                                                                                        `1`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_mouse_default_cursor_shape\>\`)
  :ref:\`String\<class_String\>\`                                          :ref:\`placeholder_text\<class_LineEdit_property_placeholder_text\>\`                                                             `""`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                    :ref:\`right_icon\<class_LineEdit_property_right_icon\>\`                                                                          
  :ref:\`float\<class_float\>\`                                            :ref:\`right_icon_scale\<class_LineEdit_property_right_icon_scale\>\`                                                             `1.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`secret\<class_LineEdit_property_secret\>\`                                                                                 `false`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                          :ref:\`secret_character\<class_LineEdit_property_secret_character\>\`                                                             `"•"`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`select_all_on_focus\<class_LineEdit_property_select_all_on_focus\>\`                                                       `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`selecting_enabled\<class_LineEdit_property_selecting_enabled\>\`                                                           `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`shortcut_keys_enabled\<class_LineEdit_property_shortcut_keys_enabled\>\`                                                   `true`{.docutils .literal}
  :ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`    :ref:\`structured_text_bidi_override\<class_LineEdit_property_structured_text_bidi_override\>\`                                   `0`{.docutils .literal}
  :ref:\`Array\<class_Array\>\`                                            :ref:\`structured_text_bidi_override_options\<class_LineEdit_property_structured_text_bidi_override_options\>\`                   `[]`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                          :ref:\`text\<class_LineEdit_property_text\>\`                                                                                     `""`{.docutils .literal}
  :ref:\`TextDirection\<enum_Control_TextDirection\>\`                     :ref:\`text_direction\<class_LineEdit_property_text_direction\>\`                                                                 `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`virtual_keyboard_enabled\<class_LineEdit_property_virtual_keyboard_enabled\>\`                                             `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`virtual_keyboard_show_on_focus\<class_LineEdit_property_virtual_keyboard_show_on_focus\>\`                                 `true`{.docutils .literal}
  :ref:\`VirtualKeyboardType\<enum_LineEdit_VirtualKeyboardType\>\`        :ref:\`virtual_keyboard_type\<class_LineEdit_property_virtual_keyboard_type\>\`                                                   `0`{.docutils .literal}
  ------------------------------------------------------------------------ --------------------------------------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                :ref:\`apply_ime\<class_LineEdit_method_apply_ime\>\`()
  \|void\|                                :ref:\`cancel_ime\<class_LineEdit_method_cancel_ime\>\`()
  \|void\|                                :ref:\`clear\<class_LineEdit_method_clear\>\`()
  \|void\|                                :ref:\`delete_char_at_caret\<class_LineEdit_method_delete_char_at_caret\>\`()
  \|void\|                                :ref:\`delete_text\<class_LineEdit_method_delete_text\>\`(from_column: :ref:\`int\<class_int\>\`, to_column: :ref:\`int\<class_int\>\`)
  \|void\|                                :ref:\`deselect\<class_LineEdit_method_deselect\>\`()
  \|void\|                                :ref:\`edit\<class_LineEdit_method_edit\>\`(hide_focus: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`PopupMenu\<class_PopupMenu\>\`   :ref:\`get_menu\<class_LineEdit_method_get_menu\>\`() \|const\|
  :ref:\`int\<class_int\>\`               :ref:\`get_next_composite_character_column\<class_LineEdit_method_get_next_composite_character_column\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`               :ref:\`get_previous_composite_character_column\<class_LineEdit_method_get_previous_composite_character_column\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`           :ref:\`get_scroll_offset\<class_LineEdit_method_get_scroll_offset\>\`() \|const\|
  :ref:\`String\<class_String\>\`         :ref:\`get_selected_text\<class_LineEdit_method_get_selected_text\>\`()
  :ref:\`int\<class_int\>\`               :ref:\`get_selection_from_column\<class_LineEdit_method_get_selection_from_column\>\`() \|const\|
  :ref:\`int\<class_int\>\`               :ref:\`get_selection_to_column\<class_LineEdit_method_get_selection_to_column\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`             :ref:\`has_ime_text\<class_LineEdit_method_has_ime_text\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`             :ref:\`has_redo\<class_LineEdit_method_has_redo\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`             :ref:\`has_selection\<class_LineEdit_method_has_selection\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`             :ref:\`has_undo\<class_LineEdit_method_has_undo\>\`() \|const\|
  \|void\|                                :ref:\`insert_text_at_caret\<class_LineEdit_method_insert_text_at_caret\>\`(text: :ref:\`String\<class_String\>\`)
  :ref:\`bool\<class_bool\>\`             :ref:\`is_editing\<class_LineEdit_method_is_editing\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`             :ref:\`is_menu_visible\<class_LineEdit_method_is_menu_visible\>\`() \|const\|
  \|void\|                                :ref:\`menu_option\<class_LineEdit_method_menu_option\>\`(option: :ref:\`int\<class_int\>\`)
  \|void\|                                :ref:\`select\<class_LineEdit_method_select\>\`(from: :ref:\`int\<class_int\>\` = 0, to: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                :ref:\`select_all\<class_LineEdit_method_select_all\>\`()
  \|void\|                                :ref:\`unedit\<class_LineEdit_method_unedit\>\`()
  --------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- ---------------------------------------------------------------------------------------------- -------------------------------------------------------
  :ref:\`Color\<class_Color\>\`           :ref:\`caret_color\<class_LineEdit_theme_color_caret_color\>\`                                 `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`clear_button_color\<class_LineEdit_theme_color_clear_button_color\>\`                   `Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`clear_button_color_pressed\<class_LineEdit_theme_color_clear_button_color_pressed\>\`   `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_color\<class_LineEdit_theme_color_font_color\>\`                                   `Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_outline_color\<class_LineEdit_theme_color_font_outline_color\>\`                   `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_placeholder_color\<class_LineEdit_theme_color_font_placeholder_color\>\`           `Color(0.875, 0.875, 0.875, 0.6)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_selected_color\<class_LineEdit_theme_color_font_selected_color\>\`                 `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_uneditable_color\<class_LineEdit_theme_color_font_uneditable_color\>\`             `Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`selection_color\<class_LineEdit_theme_color_selection_color\>\`                         `Color(0.5, 0.5, 0.5, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`caret_width\<class_LineEdit_theme_constant_caret_width\>\`                              `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`minimum_character_width\<class_LineEdit_theme_constant_minimum_character_width\>\`      `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`outline_size\<class_LineEdit_theme_constant_outline_size\>\`                            `0`{.docutils .literal}
  :ref:\`Font\<class_Font\>\`             :ref:\`font\<class_LineEdit_theme_font_font\>\`                                                 
  :ref:\`int\<class_int\>\`               :ref:\`font_size\<class_LineEdit_theme_font_size_font_size\>\`                                  
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`clear\<class_LineEdit_theme_icon_clear\>\`                                               
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`focus\<class_LineEdit_theme_style_focus\>\`                                              
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`normal\<class_LineEdit_theme_style_normal\>\`                                            
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`read_only\<class_LineEdit_theme_style_read_only\>\`                                      
  --------------------------------------- ---------------------------------------------------------------------------------------------- -------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**editing_toggled**(toggled_on: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_LineEdit_signal_editing_toggled\>\`

Emitted when the **LineEdit** switches in or out of edit mode.

------------------------------------------------------------------------

**text_change_rejected**(rejected_substring:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_LineEdit_signal_text_change_rejected\>\`

Emitted when appending text that overflows the
:ref:\`max_length\<class_LineEdit_property_max_length\>\`. The appended
text is truncated to fit
:ref:\`max_length\<class_LineEdit_property_max_length\>\`, and the part
that couldn\'t fit is passed as the `rejected_substring`{.docutils
.literal} argument.

------------------------------------------------------------------------

**text_changed**(new_text: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_LineEdit_signal_text_changed\>\`

Emitted when the text changes.

------------------------------------------------------------------------

**text_submitted**(new_text: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_LineEdit_signal_text_submitted\>\`

Emitted when the user presses the `ui_text_submit`{.docutils .literal}
action (by default: :kbd:\`Enter\` or :kbd:\`Kp Enter\`) while the
**LineEdit** has focus.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **MenuItems**: :ref:\`🔗\<enum_LineEdit_MenuItems\>\`

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_CUT** =
`0`{.docutils .literal}

Cuts (copies and clears) the selected text.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_COPY** =
`1`{.docutils .literal}

Copies the selected text.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_PASTE** =
`2`{.docutils .literal}

Pastes the clipboard text over the selected text (or at the caret\'s
position).

Non-printable escape characters are automatically stripped from the OS
clipboard via
:ref:\`String.strip_escapes()\<class_String_method_strip_escapes\>\`.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_CLEAR** =
`3`{.docutils .literal}

Erases the whole **LineEdit** text.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_SELECT_ALL** =
`4`{.docutils .literal}

Selects the whole **LineEdit** text.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_UNDO** =
`5`{.docutils .literal}

Undoes the previous action.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_REDO** =
`6`{.docutils .literal}

Reverse the last undo action.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_SUBMENU_TEXT_DIR**
= `7`{.docutils .literal}

ID of \"Text Writing Direction\" submenu.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_DIR_INHERITED** =
`8`{.docutils .literal}

Sets text direction to inherited.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_DIR_AUTO** =
`9`{.docutils .literal}

Sets text direction to automatic.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_DIR_LTR** =
`10`{.docutils .literal}

Sets text direction to left-to-right.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_DIR_RTL** =
`11`{.docutils .literal}

Sets text direction to right-to-left.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_DISPLAY_UCC** =
`12`{.docutils .literal}

Toggles control character display.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\`
**MENU_SUBMENU_INSERT_UCC** = `13`{.docutils .literal}

ID of \"Insert Control Character\" submenu.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_INSERT_LRM** =
`14`{.docutils .literal}

Inserts left-to-right mark (LRM) character.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_INSERT_RLM** =
`15`{.docutils .literal}

Inserts right-to-left mark (RLM) character.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_INSERT_LRE** =
`16`{.docutils .literal}

Inserts start of left-to-right embedding (LRE) character.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_INSERT_RLE** =
`17`{.docutils .literal}

Inserts start of right-to-left embedding (RLE) character.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_INSERT_LRO** =
`18`{.docutils .literal}

Inserts start of left-to-right override (LRO) character.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_INSERT_RLO** =
`19`{.docutils .literal}

Inserts start of right-to-left override (RLO) character.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_INSERT_PDF** =
`20`{.docutils .literal}

Inserts pop direction formatting (PDF) character.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_INSERT_ALM** =
`21`{.docutils .literal}

Inserts Arabic letter mark (ALM) character.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_INSERT_LRI** =
`22`{.docutils .literal}

Inserts left-to-right isolate (LRI) character.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_INSERT_RLI** =
`23`{.docutils .literal}

Inserts right-to-left isolate (RLI) character.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_INSERT_FSI** =
`24`{.docutils .literal}

Inserts first strong isolate (FSI) character.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_INSERT_PDI** =
`25`{.docutils .literal}

Inserts pop direction isolate (PDI) character.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_INSERT_ZWJ** =
`26`{.docutils .literal}

Inserts zero width joiner (ZWJ) character.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_INSERT_ZWNJ** =
`27`{.docutils .literal}

Inserts zero width non-joiner (ZWNJ) character.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_INSERT_WJ** =
`28`{.docutils .literal}

Inserts word joiner (WJ) character.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_INSERT_SHY** =
`29`{.docutils .literal}

Inserts soft hyphen (SHY) character.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_EMOJI_AND_SYMBOL**
= `30`{.docutils .literal}

Opens system emoji and symbol picker.

:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` **MENU_MAX** =
`31`{.docutils .literal}

Represents the size of the :ref:\`MenuItems\<enum_LineEdit_MenuItems\>\`
enum.

------------------------------------------------------------------------

enum **VirtualKeyboardType**:
:ref:\`🔗\<enum_LineEdit_VirtualKeyboardType\>\`

:ref:\`VirtualKeyboardType\<enum_LineEdit_VirtualKeyboardType\>\`
**KEYBOARD_TYPE_DEFAULT** = `0`{.docutils .literal}

Default text virtual keyboard.

:ref:\`VirtualKeyboardType\<enum_LineEdit_VirtualKeyboardType\>\`
**KEYBOARD_TYPE_MULTILINE** = `1`{.docutils .literal}

Multiline virtual keyboard.

:ref:\`VirtualKeyboardType\<enum_LineEdit_VirtualKeyboardType\>\`
**KEYBOARD_TYPE_NUMBER** = `2`{.docutils .literal}

Virtual number keypad, useful for PIN entry.

:ref:\`VirtualKeyboardType\<enum_LineEdit_VirtualKeyboardType\>\`
**KEYBOARD_TYPE_NUMBER_DECIMAL** = `3`{.docutils .literal}

Virtual number keypad, useful for entering fractional numbers.

:ref:\`VirtualKeyboardType\<enum_LineEdit_VirtualKeyboardType\>\`
**KEYBOARD_TYPE_PHONE** = `4`{.docutils .literal}

Virtual phone number keypad.

:ref:\`VirtualKeyboardType\<enum_LineEdit_VirtualKeyboardType\>\`
**KEYBOARD_TYPE_EMAIL_ADDRESS** = `5`{.docutils .literal}

Virtual keyboard with additional keys to assist with typing email
addresses.

:ref:\`VirtualKeyboardType\<enum_LineEdit_VirtualKeyboardType\>\`
**KEYBOARD_TYPE_PASSWORD** = `6`{.docutils .literal}

Virtual keyboard for entering a password. On most platforms, this should
disable autocomplete and autocapitalization.

**Note:** This is not supported on Web. Instead, this behaves
identically to
:ref:\`KEYBOARD_TYPE_DEFAULT\<class_LineEdit_constant_KEYBOARD_TYPE_DEFAULT\>\`.

:ref:\`VirtualKeyboardType\<enum_LineEdit_VirtualKeyboardType\>\`
**KEYBOARD_TYPE_URL** = `7`{.docutils .literal}

Virtual keyboard with additional keys to assist with typing URLs.

------------------------------------------------------------------------

enum **ExpandMode**: :ref:\`🔗\<enum_LineEdit_ExpandMode\>\`

:ref:\`ExpandMode\<enum_LineEdit_ExpandMode\>\`
**EXPAND_MODE_ORIGINAL_SIZE** = `0`{.docutils .literal}

Use the original size for the right icon.

:ref:\`ExpandMode\<enum_LineEdit_ExpandMode\>\`
**EXPAND_MODE_FIT_TO_TEXT** = `1`{.docutils .literal}

Scale the right icon\'s size to match the size of the text.

:ref:\`ExpandMode\<enum_LineEdit_ExpandMode\>\`
**EXPAND_MODE_FIT_TO_LINE_EDIT** = `2`{.docutils .literal}

Scale the right icon to fit the LineEdit.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
**alignment** = `0`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_alignment\>\`

- \|void\| **set_horizontal_alignment**(value:
  :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`)
- :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
  **get_horizontal_alignment**()

The text\'s horizontal alignment.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**backspace_deletes_composite_character_enabled** = `false`{.docutils
.literal}
:ref:\`🔗\<class_LineEdit_property_backspace_deletes_composite_character_enabled\>\`

- \|void\| **set_backspace_deletes_composite_character_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\`
  **is_backspace_deletes_composite_character_enabled**()

If `true`{.docutils .literal} and
:ref:\`caret_mid_grapheme\<class_LineEdit_property_caret_mid_grapheme\>\`
is `false`{.docutils .literal}, backspace deletes an entire composite
character such as ❤️‍🩹, instead of deleting part of the composite
character.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **caret_blink** = `false`{.docutils
.literal} :ref:\`🔗\<class_LineEdit_property_caret_blink\>\`

- \|void\| **set_caret_blink_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_caret_blink_enabled**()

If `true`{.docutils .literal}, makes the caret blink.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **caret_blink_interval** =
`0.65`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_caret_blink_interval\>\`

- \|void\| **set_caret_blink_interval**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_caret_blink_interval**()

The interval at which the caret blinks (in seconds).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **caret_column** = `0`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_caret_column\>\`

- \|void\| **set_caret_column**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_caret_column**()

The caret\'s column position inside the **LineEdit**. When set, the text
may scroll to accommodate it.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **caret_force_displayed** =
`false`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_caret_force_displayed\>\`

- \|void\| **set_caret_force_displayed**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_caret_force_displayed**()

If `true`{.docutils .literal}, the **LineEdit** will always show the
caret, even if not editing or focus is lost.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **caret_mid_grapheme** = `false`{.docutils
.literal} :ref:\`🔗\<class_LineEdit_property_caret_mid_grapheme\>\`

- \|void\| **set_caret_mid_grapheme_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_caret_mid_grapheme_enabled**()

Allow moving caret, selecting and removing the individual composite
character components.

**Note:** :kbd:\`Backspace\` is always removing individual composite
character components.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **clear_button_enabled** = `false`{.docutils
.literal} :ref:\`🔗\<class_LineEdit_property_clear_button_enabled\>\`

- \|void\| **set_clear_button_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_clear_button_enabled**()

If `true`{.docutils .literal}, the **LineEdit** will show a clear button
if :ref:\`text\<class_LineEdit_property_text\>\` is not empty, which can
be used to clear the text quickly.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **context_menu_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_LineEdit_property_context_menu_enabled\>\`

- \|void\| **set_context_menu_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_context_menu_enabled**()

If `true`{.docutils .literal}, the context menu will appear when
right-clicked.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **deselect_on_focus_loss_enabled** =
`true`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_deselect_on_focus_loss_enabled\>\`

- \|void\| **set_deselect_on_focus_loss_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_deselect_on_focus_loss_enabled**()

If `true`{.docutils .literal}, the selected text will be deselected when
focus is lost.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **drag_and_drop_selection_enabled** =
`true`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_drag_and_drop_selection_enabled\>\`

- \|void\| **set_drag_and_drop_selection_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_drag_and_drop_selection_enabled**()

If `true`{.docutils .literal}, allow drag and drop of selected text.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **draw_control_chars** = `false`{.docutils
.literal} :ref:\`🔗\<class_LineEdit_property_draw_control_chars\>\`

- \|void\| **set_draw_control_chars**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_draw_control_chars**()

If `true`{.docutils .literal}, control characters are displayed.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **editable** = `true`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_editable\>\`

- \|void\| **set_editable**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_editable**()

If `false`{.docutils .literal}, existing text cannot be modified and new
text cannot be added.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **emoji_menu_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_LineEdit_property_emoji_menu_enabled\>\`

- \|void\| **set_emoji_menu_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_emoji_menu_enabled**()

If `true`{.docutils .literal}, \"Emoji and Symbols\" menu is enabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **expand_to_text_length** =
`false`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_expand_to_text_length\>\`

- \|void\| **set_expand_to_text_length_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_expand_to_text_length_enabled**()

If `true`{.docutils .literal}, the **LineEdit** width will increase to
stay longer than the :ref:\`text\<class_LineEdit_property_text\>\`. It
will **not** compress if the
:ref:\`text\<class_LineEdit_property_text\>\` is shortened.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **flat** = `false`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_flat\>\`

- \|void\| **set_flat**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_flat**()

If `true`{.docutils .literal}, the **LineEdit** doesn\'t display
decoration.

------------------------------------------------------------------------

:ref:\`ExpandMode\<enum_LineEdit_ExpandMode\>\` **icon_expand_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_icon_expand_mode\>\`

- \|void\| **set_icon_expand_mode**(value:
  :ref:\`ExpandMode\<enum_LineEdit_ExpandMode\>\`)
- :ref:\`ExpandMode\<enum_LineEdit_ExpandMode\>\`
  **get_icon_expand_mode**()

Define the scaling behavior of the
:ref:\`right_icon\<class_LineEdit_property_right_icon\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **keep_editing_on_text_submit** =
`false`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_keep_editing_on_text_submit\>\`

- \|void\| **set_keep_editing_on_text_submit**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_editing_kept_on_text_submit**()

If `true`{.docutils .literal}, the **LineEdit** will not exit edit mode
when text is submitted by pressing `ui_text_submit`{.docutils .literal}
action (by default: :kbd:\`Enter\` or :kbd:\`Kp Enter\`).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **language** = `""`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_language\>\`

- \|void\| **set_language**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_language**()

Language code used for line-breaking and text shaping algorithms. If
left empty, the current locale is used instead.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_length** = `0`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_max_length\>\`

- \|void\| **set_max_length**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max_length**()

Maximum number of characters that can be entered inside the
**LineEdit**. If `0`{.docutils .literal}, there is no limit.

When a limit is defined, characters that would exceed
:ref:\`max_length\<class_LineEdit_property_max_length\>\` are truncated.
This happens both for existing
:ref:\`text\<class_LineEdit_property_text\>\` contents when setting the
max length, or for new text inserted in the **LineEdit**, including
pasting.

If any input text is truncated, the
:ref:\`text_change_rejected\<class_LineEdit_signal_text_change_rejected\>\`
signal is emitted with the truncated substring as a parameter:

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **middle_mouse_paste_enabled** =
`true`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_middle_mouse_paste_enabled\>\`

- \|void\| **set_middle_mouse_paste_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_middle_mouse_paste_enabled**()

If `false`{.docutils .literal}, using middle mouse button to paste
clipboard will be disabled.

**Note:** This method is only implemented on Linux.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **placeholder_text** = `""`{.docutils
.literal} :ref:\`🔗\<class_LineEdit_property_placeholder_text\>\`

- \|void\| **set_placeholder**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_placeholder**()

Text shown when the **LineEdit** is empty. It is **not** the
**LineEdit**\'s default value (see
:ref:\`text\<class_LineEdit_property_text\>\`).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **right_icon**
:ref:\`🔗\<class_LineEdit_property_right_icon\>\`

- \|void\| **set_right_icon**(value:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_right_icon**()

Sets the icon that will appear in the right end of the **LineEdit** if
there\'s no :ref:\`text\<class_LineEdit_property_text\>\`, or always, if
:ref:\`clear_button_enabled\<class_LineEdit_property_clear_button_enabled\>\`
is set to `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **right_icon_scale** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_LineEdit_property_right_icon_scale\>\`

- \|void\| **set_right_icon_scale**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_right_icon_scale**()

Scale ratio of the icon when
:ref:\`icon_expand_mode\<class_LineEdit_property_icon_expand_mode\>\` is
set to
:ref:\`EXPAND_MODE_FIT_TO_LINE_EDIT\<class_LineEdit_constant_EXPAND_MODE_FIT_TO_LINE_EDIT\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **secret** = `false`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_secret\>\`

- \|void\| **set_secret**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_secret**()

If `true`{.docutils .literal}, every character is replaced with the
secret character (see
:ref:\`secret_character\<class_LineEdit_property_secret_character\>\`).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **secret_character** = `"•"`{.docutils
.literal} :ref:\`🔗\<class_LineEdit_property_secret_character\>\`

- \|void\| **set_secret_character**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_secret_character**()

The character to use to mask secret input. Only a single character can
be used as the secret character. If it is longer than one character,
only the first one will be used. If it is empty, a space will be used
instead.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **select_all_on_focus** = `false`{.docutils
.literal} :ref:\`🔗\<class_LineEdit_property_select_all_on_focus\>\`

- \|void\| **set_select_all_on_focus**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_select_all_on_focus**()

If `true`{.docutils .literal}, the **LineEdit** will select the whole
text when it gains focus.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **selecting_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_LineEdit_property_selecting_enabled\>\`

- \|void\| **set_selecting_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_selecting_enabled**()

If `false`{.docutils .literal}, it\'s impossible to select the text
using mouse nor keyboard.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shortcut_keys_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_LineEdit_property_shortcut_keys_enabled\>\`

- \|void\| **set_shortcut_keys_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_shortcut_keys_enabled**()

If `true`{.docutils .literal}, shortcut keys for context menu items are
enabled, even if the context menu is disabled.

------------------------------------------------------------------------

:ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`
**structured_text_bidi_override** = `0`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_structured_text_bidi_override\>\`

- \|void\| **set_structured_text_bidi_override**(value:
  :ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`)
- :ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`
  **get_structured_text_bidi_override**()

Set BiDi algorithm override for the structured text.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **structured_text_bidi_override_options**
= `[]`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_structured_text_bidi_override_options\>\`

- \|void\| **set_structured_text_bidi_override_options**(value:
  :ref:\`Array\<class_Array\>\`)
- :ref:\`Array\<class_Array\>\`
  **get_structured_text_bidi_override_options**()

Set additional options for BiDi override.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **text** = `""`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_text\>\`

- \|void\| **set_text**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_text**()

String value of the **LineEdit**.

**Note:** Changing text using this property won\'t emit the
:ref:\`text_changed\<class_LineEdit_signal_text_changed\>\` signal.

------------------------------------------------------------------------

:ref:\`TextDirection\<enum_Control_TextDirection\>\` **text_direction**
= `0`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_text_direction\>\`

- \|void\| **set_text_direction**(value:
  :ref:\`TextDirection\<enum_Control_TextDirection\>\`)
- :ref:\`TextDirection\<enum_Control_TextDirection\>\`
  **get_text_direction**()

Base text writing direction.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **virtual_keyboard_enabled** =
`true`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_virtual_keyboard_enabled\>\`

- \|void\| **set_virtual_keyboard_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_virtual_keyboard_enabled**()

If `true`{.docutils .literal}, the native virtual keyboard is enabled on
platforms that support it.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **virtual_keyboard_show_on_focus** =
`true`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_virtual_keyboard_show_on_focus\>\`

- \|void\| **set_virtual_keyboard_show_on_focus**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_virtual_keyboard_show_on_focus**()

If `true`{.docutils .literal}, the native virtual keyboard is shown on
focus events on platforms that support it.

------------------------------------------------------------------------

:ref:\`VirtualKeyboardType\<enum_LineEdit_VirtualKeyboardType\>\`
**virtual_keyboard_type** = `0`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_property_virtual_keyboard_type\>\`

- \|void\| **set_virtual_keyboard_type**(value:
  :ref:\`VirtualKeyboardType\<enum_LineEdit_VirtualKeyboardType\>\`)
- :ref:\`VirtualKeyboardType\<enum_LineEdit_VirtualKeyboardType\>\`
  **get_virtual_keyboard_type**()

Specifies the type of virtual keyboard to show.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **apply_ime**() :ref:\`🔗\<class_LineEdit_method_apply_ime\>\`

Applies text from the [Input Method
Editor](https://en.wikipedia.org/wiki/Input_method){.reference
.external} (IME) and closes the IME if it is open.

------------------------------------------------------------------------

\|void\| **cancel_ime**()
:ref:\`🔗\<class_LineEdit_method_cancel_ime\>\`

Closes the [Input Method
Editor](https://en.wikipedia.org/wiki/Input_method){.reference
.external} (IME) if it is open. Any text in the IME will be lost.

------------------------------------------------------------------------

\|void\| **clear**() :ref:\`🔗\<class_LineEdit_method_clear\>\`

Erases the **LineEdit**\'s
:ref:\`text\<class_LineEdit_property_text\>\`.

------------------------------------------------------------------------

\|void\| **delete_char_at_caret**()
:ref:\`🔗\<class_LineEdit_method_delete_char_at_caret\>\`

Deletes one character at the caret\'s current position (equivalent to
pressing :kbd:\`Delete\`).

------------------------------------------------------------------------

\|void\| **delete_text**(from_column: :ref:\`int\<class_int\>\`,
to_column: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_LineEdit_method_delete_text\>\`

Deletes a section of the :ref:\`text\<class_LineEdit_property_text\>\`
going from position `from_column`{.docutils .literal} to
`to_column`{.docutils .literal}. Both parameters should be within the
text\'s length.

------------------------------------------------------------------------

\|void\| **deselect**() :ref:\`🔗\<class_LineEdit_method_deselect\>\`

Clears the current selection.

------------------------------------------------------------------------

\|void\| **edit**(hide_focus: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_LineEdit_method_edit\>\`

Allows entering edit mode whether the **LineEdit** is focused or not. If
`hide_focus`{.docutils .literal} is `true`{.docutils .literal}, the
focused state will not be shown (see
:ref:\`Control.grab_focus()\<class_Control_method_grab_focus\>\`).

See also
:ref:\`keep_editing_on_text_submit\<class_LineEdit_property_keep_editing_on_text_submit\>\`.

------------------------------------------------------------------------

:ref:\`PopupMenu\<class_PopupMenu\>\` **get_menu**() \|const\|
:ref:\`🔗\<class_LineEdit_method_get_menu\>\`

Returns the :ref:\`PopupMenu\<class_PopupMenu\>\` of this **LineEdit**.
By default, this menu is displayed when right-clicking on the
**LineEdit**.

You can add custom menu items or remove standard ones. Make sure your
IDs don\'t conflict with the standard ones (see
:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\`). For example:

**Warning:** This is a required internal node, removing and freeing it
may cause a crash. If you wish to hide it or any of its children, use
their :ref:\`Window.visible\<class_Window_property_visible\>\` property.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**get_next_composite_character_column**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_LineEdit_method_get_next_composite_character_column\>\`

Returns the correct column at the end of a composite character like ❤️‍🩹
(mending heart; Unicode: `U+2764 U+FE0F U+200D U+1FA79`{.docutils
.literal}) which is comprised of more than one Unicode code point, if
the caret is at the start of the composite character. Also returns the
correct column with the caret at mid grapheme and for non-composite
characters.

**Note:** To check at caret location use
[`get_next_composite_character_column(get_caret_column())`{.docutils
.literal}](.pre)

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**get_previous_composite_character_column**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_LineEdit_method_get_previous_composite_character_column\>\`

Returns the correct column at the start of a composite character like ❤️‍🩹
(mending heart; Unicode: `U+2764 U+FE0F U+200D U+1FA79`{.docutils
.literal}) which is comprised of more than one Unicode code point, if
the caret is at the end of the composite character. Also returns the
correct column with the caret at mid grapheme and for non-composite
characters.

**Note:** To check at caret location use
[`get_previous_composite_character_column(get_caret_column())`{.docutils
.literal}](.pre)

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_scroll_offset**() \|const\|
:ref:\`🔗\<class_LineEdit_method_get_scroll_offset\>\`

Returns the scroll offset due to
:ref:\`caret_column\<class_LineEdit_property_caret_column\>\`, as a
number of characters.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_selected_text**()
:ref:\`🔗\<class_LineEdit_method_get_selected_text\>\`

Returns the text inside the selection.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_selection_from_column**() \|const\|
:ref:\`🔗\<class_LineEdit_method_get_selection_from_column\>\`

Returns the selection begin column.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_selection_to_column**() \|const\|
:ref:\`🔗\<class_LineEdit_method_get_selection_to_column\>\`

Returns the selection end column.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_ime_text**() \|const\|
:ref:\`🔗\<class_LineEdit_method_has_ime_text\>\`

Returns `true`{.docutils .literal} if the user has text in the [Input
Method Editor](https://en.wikipedia.org/wiki/Input_method){.reference
.external} (IME).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_redo**() \|const\|
:ref:\`🔗\<class_LineEdit_method_has_redo\>\`

Returns `true`{.docutils .literal} if a \"redo\" action is available.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_selection**() \|const\|
:ref:\`🔗\<class_LineEdit_method_has_selection\>\`

Returns `true`{.docutils .literal} if the user has selected text.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_undo**() \|const\|
:ref:\`🔗\<class_LineEdit_method_has_undo\>\`

Returns `true`{.docutils .literal} if an \"undo\" action is available.

------------------------------------------------------------------------

\|void\| **insert_text_at_caret**(text: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_LineEdit_method_insert_text_at_caret\>\`

Inserts `text`{.docutils .literal} at the caret. If the resulting value
is longer than
:ref:\`max_length\<class_LineEdit_property_max_length\>\`, nothing
happens.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_editing**() \|const\|
:ref:\`🔗\<class_LineEdit_method_is_editing\>\`

Returns whether the **LineEdit** is being edited.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_menu_visible**() \|const\|
:ref:\`🔗\<class_LineEdit_method_is_menu_visible\>\`

Returns whether the menu is visible. Use this instead of
[`get_menu().visible`{.docutils .literal}](.pre) to improve performance
(so the creation of the menu is avoided).

------------------------------------------------------------------------

\|void\| **menu_option**(option: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_LineEdit_method_menu_option\>\`

Executes a given action as defined in the
:ref:\`MenuItems\<enum_LineEdit_MenuItems\>\` enum.

------------------------------------------------------------------------

\|void\| **select**(from: :ref:\`int\<class_int\>\` = 0, to:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_LineEdit_method_select\>\`

Selects characters inside **LineEdit** between `from`{.docutils
.literal} and `to`{.docutils .literal}. By default, `from`{.docutils
.literal} is at the beginning and `to`{.docutils .literal} at the end.

------------------------------------------------------------------------

\|void\| **select_all**()
:ref:\`🔗\<class_LineEdit_method_select_all\>\`

Selects the whole :ref:\`String\<class_String\>\`.

------------------------------------------------------------------------

\|void\| **unedit**() :ref:\`🔗\<class_LineEdit_method_unedit\>\`

Allows exiting edit mode while preserving focus.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Color\<class_Color\>\` **caret_color** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_theme_color_caret_color\>\`

Color of the **LineEdit**\'s caret (text cursor). This can be set to a
fully transparent color to hide the caret entirely.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **clear_button_color** =
`Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_theme_color_clear_button_color\>\`

Color used as default tint for the clear button.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **clear_button_color_pressed** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_theme_color_clear_button_color_pressed\>\`

Color used for the clear button when it\'s pressed.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_color** =
`Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_theme_color_font_color\>\`

Default font color.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_outline_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_theme_color_font_outline_color\>\`

The tint of text outline of the **LineEdit**.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_placeholder_color** =
`Color(0.875, 0.875, 0.875, 0.6)`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_theme_color_font_placeholder_color\>\`

Font color for
:ref:\`placeholder_text\<class_LineEdit_property_placeholder_text\>\`.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_selected_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_theme_color_font_selected_color\>\`

Font color for selected text (inside the selection rectangle).

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_uneditable_color** =
`Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_theme_color_font_uneditable_color\>\`

Font color when editing is disabled.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **selection_color** =
`Color(0.5, 0.5, 0.5, 1)`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_theme_color_selection_color\>\`

Color of the selection rectangle.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **caret_width** = `1`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_theme_constant_caret_width\>\`

The caret\'s width in pixels. Greater values can be used to improve
accessibility by ensuring the caret is easily visible, or to ensure
consistency with a large font size.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **minimum_character_width** = `4`{.docutils
.literal}
:ref:\`🔗\<class_LineEdit_theme_constant_minimum_character_width\>\`

Minimum horizontal space for the text (not counting the clear button and
content margins). This value is measured in count of \'M\' characters
(i.e. this number of \'M\' characters can be displayed without
scrolling).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **outline_size** = `0`{.docutils .literal}
:ref:\`🔗\<class_LineEdit_theme_constant_outline_size\>\`

The size of the text outline.

**Note:** If using a font with
:ref:\`FontFile.multichannel_signed_distance_field\<class_FontFile_property_multichannel_signed_distance_field\>\`
enabled, its
:ref:\`FontFile.msdf_pixel_range\<class_FontFile_property_msdf_pixel_range\>\`
must be set to at least *twice* the value of
:ref:\`outline_size\<class_LineEdit_theme_constant_outline_size\>\` for
outline rendering to look correct. Otherwise, the outline may appear to
be cut off earlier than intended.

------------------------------------------------------------------------

:ref:\`Font\<class_Font\>\` **font**
:ref:\`🔗\<class_LineEdit_theme_font_font\>\`

Font used for the text.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_size**
:ref:\`🔗\<class_LineEdit_theme_font_size_font_size\>\`

Font size of the **LineEdit**\'s text.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **clear**
:ref:\`🔗\<class_LineEdit_theme_icon_clear\>\`

Texture for the clear button. See
:ref:\`clear_button_enabled\<class_LineEdit_property_clear_button_enabled\>\`.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **focus**
:ref:\`🔗\<class_LineEdit_theme_style_focus\>\`

Background used when **LineEdit** has GUI focus. The
:ref:\`focus\<class_LineEdit_theme_style_focus\>\`
:ref:\`StyleBox\<class_StyleBox\>\` is displayed *over* the base
:ref:\`StyleBox\<class_StyleBox\>\`, so a partially transparent
:ref:\`StyleBox\<class_StyleBox\>\` should be used to ensure the base
:ref:\`StyleBox\<class_StyleBox\>\` remains visible. A
:ref:\`StyleBox\<class_StyleBox\>\` that represents an outline or an
underline works well for this purpose. To disable the focus visual
effect, assign a :ref:\`StyleBoxEmpty\<class_StyleBoxEmpty\>\` resource.
Note that disabling the focus visual effect will harm
keyboard/controller navigation usability, so this is not recommended for
accessibility reasons.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **normal**
:ref:\`🔗\<class_LineEdit_theme_style_normal\>\`

Default background for the **LineEdit**.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **read_only**
:ref:\`🔗\<class_LineEdit_theme_style_read_only\>\`

Background used when **LineEdit** is in read-only mode
(:ref:\`editable\<class_LineEdit_property_editable\>\` is set to
`false`{.docutils .literal}).
:::
::::::::::::
:::::::::::::
