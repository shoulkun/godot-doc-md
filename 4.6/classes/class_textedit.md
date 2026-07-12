::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#textedit .section}
[]{#class-textedit}

# TextEdit

**Inherits:** :ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`CodeEdit\<class_CodeEdit\>\`

A multiline text editor.

::: {#description .classref-introduction-group .section}
## Description

A multiline text editor. It also has limited facilities for editing
code, such as syntax highlighting support. For more advanced facilities
for editing code, see :ref:\`CodeEdit\<class_CodeEdit\>\`.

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

**Note:** Most viewport, caret, and edit methods contain a
`caret_index`{.docutils .literal} argument for
:ref:\`caret_multiple\<class_TextEdit_property_caret_multiple\>\`
support. The argument should be one of the following: [`-1`{.docutils
.literal}](.pre) for all carets, `0`{.docutils .literal} for the main
caret, or greater than `0`{.docutils .literal} for secondary carets in
the order they were created.

**Note:** When holding down :kbd:\`Alt\`, the vertical scroll wheel will
scroll 5 times as fast as it would normally do. This also works in the
Godot script editor.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------
  :ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\`                   :ref:\`autowrap_mode\<class_TextEdit_property_autowrap_mode\>\`                                                                   `3`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`backspace_deletes_composite_character_enabled\<class_TextEdit_property_backspace_deletes_composite_character_enabled\>\`   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`caret_blink\<class_TextEdit_property_caret_blink\>\`                                                                       `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                           :ref:\`caret_blink_interval\<class_TextEdit_property_caret_blink_interval\>\`                                                     `0.65`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`caret_draw_when_editable_disabled\<class_TextEdit_property_caret_draw_when_editable_disabled\>\`                           `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`caret_mid_grapheme\<class_TextEdit_property_caret_mid_grapheme\>\`                                                         `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`caret_move_on_right_click\<class_TextEdit_property_caret_move_on_right_click\>\`                                           `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`caret_multiple\<class_TextEdit_property_caret_multiple\>\`                                                                 `true`{.docutils .literal}
  :ref:\`CaretType\<enum_TextEdit_CaretType\>\`                           :ref:\`caret_type\<class_TextEdit_property_caret_type\>\`                                                                         `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`context_menu_enabled\<class_TextEdit_property_context_menu_enabled\>\`                                                     `true`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                         :ref:\`custom_word_separators\<class_TextEdit_property_custom_word_separators\>\`                                                 `""`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`deselect_on_focus_loss_enabled\<class_TextEdit_property_deselect_on_focus_loss_enabled\>\`                                 `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`drag_and_drop_selection_enabled\<class_TextEdit_property_drag_and_drop_selection_enabled\>\`                               `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`draw_control_chars\<class_TextEdit_property_draw_control_chars\>\`                                                         `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`draw_spaces\<class_TextEdit_property_draw_spaces\>\`                                                                       `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`draw_tabs\<class_TextEdit_property_draw_tabs\>\`                                                                           `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`editable\<class_TextEdit_property_editable\>\`                                                                             `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`emoji_menu_enabled\<class_TextEdit_property_emoji_menu_enabled\>\`                                                         `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`empty_selection_clipboard_enabled\<class_TextEdit_property_empty_selection_clipboard_enabled\>\`                           `true`{.docutils .literal}
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`                            focus_mode                                                                                                                        `2`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_focus_mode\>\`)
  :ref:\`bool\<class_bool\>\`                                             :ref:\`highlight_all_occurrences\<class_TextEdit_property_highlight_all_occurrences\>\`                                           `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`highlight_current_line\<class_TextEdit_property_highlight_current_line\>\`                                                 `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`indent_wrapped_lines\<class_TextEdit_property_indent_wrapped_lines\>\`                                                     `false`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                         :ref:\`language\<class_TextEdit_property_language\>\`                                                                             `""`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`middle_mouse_paste_enabled\<class_TextEdit_property_middle_mouse_paste_enabled\>\`                                         `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`minimap_draw\<class_TextEdit_property_minimap_draw\>\`                                                                     `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                               :ref:\`minimap_width\<class_TextEdit_property_minimap_width\>\`                                                                   `80`{.docutils .literal}
  :ref:\`CursorShape\<enum_Control_CursorShape\>\`                        mouse_default_cursor_shape                                                                                                        `1`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_mouse_default_cursor_shape\>\`)
  :ref:\`String\<class_String\>\`                                         :ref:\`placeholder_text\<class_TextEdit_property_placeholder_text\>\`                                                             `""`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`scroll_fit_content_height\<class_TextEdit_property_scroll_fit_content_height\>\`                                           `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`scroll_fit_content_width\<class_TextEdit_property_scroll_fit_content_width\>\`                                             `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                               :ref:\`scroll_horizontal\<class_TextEdit_property_scroll_horizontal\>\`                                                           `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`scroll_past_end_of_file\<class_TextEdit_property_scroll_past_end_of_file\>\`                                               `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`scroll_smooth\<class_TextEdit_property_scroll_smooth\>\`                                                                   `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                           :ref:\`scroll_v_scroll_speed\<class_TextEdit_property_scroll_v_scroll_speed\>\`                                                   `80.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                           :ref:\`scroll_vertical\<class_TextEdit_property_scroll_vertical\>\`                                                               `0.0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`selecting_enabled\<class_TextEdit_property_selecting_enabled\>\`                                                           `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`shortcut_keys_enabled\<class_TextEdit_property_shortcut_keys_enabled\>\`                                                   `true`{.docutils .literal}
  :ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`   :ref:\`structured_text_bidi_override\<class_TextEdit_property_structured_text_bidi_override\>\`                                   `0`{.docutils .literal}
  :ref:\`Array\<class_Array\>\`                                           :ref:\`structured_text_bidi_override_options\<class_TextEdit_property_structured_text_bidi_override_options\>\`                   `[]`{.docutils .literal}
  :ref:\`SyntaxHighlighter\<class_SyntaxHighlighter\>\`                   :ref:\`syntax_highlighter\<class_TextEdit_property_syntax_highlighter\>\`                                                          
  :ref:\`bool\<class_bool\>\`                                             :ref:\`tab_input_mode\<class_TextEdit_property_tab_input_mode\>\`                                                                 `true`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                         :ref:\`text\<class_TextEdit_property_text\>\`                                                                                     `""`{.docutils .literal}
  :ref:\`TextDirection\<enum_Control_TextDirection\>\`                    :ref:\`text_direction\<class_TextEdit_property_text_direction\>\`                                                                 `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`use_custom_word_separators\<class_TextEdit_property_use_custom_word_separators\>\`                                         `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`use_default_word_separators\<class_TextEdit_property_use_default_word_separators\>\`                                       `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`virtual_keyboard_enabled\<class_TextEdit_property_virtual_keyboard_enabled\>\`                                             `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                             :ref:\`virtual_keyboard_show_on_focus\<class_TextEdit_property_virtual_keyboard_show_on_focus\>\`                                 `true`{.docutils .literal}
  :ref:\`LineWrappingMode\<enum_TextEdit_LineWrappingMode\>\`             :ref:\`wrap_mode\<class_TextEdit_property_wrap_mode\>\`                                                                           `0`{.docutils .literal}
  ----------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                               :ref:\`_backspace\<class_TextEdit_private_method__backspace\>\`(caret_index: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                               :ref:\`_copy\<class_TextEdit_private_method__copy\>\`(caret_index: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                               :ref:\`_cut\<class_TextEdit_private_method__cut\>\`(caret_index: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                               :ref:\`_handle_unicode_input\<class_TextEdit_private_method__handle_unicode_input\>\`(unicode_char: :ref:\`int\<class_int\>\`, caret_index: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                               :ref:\`_paste\<class_TextEdit_private_method__paste\>\`(caret_index: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                               :ref:\`_paste_primary_clipboard\<class_TextEdit_private_method__paste_primary_clipboard\>\`(caret_index: :ref:\`int\<class_int\>\`) \|virtual\|
  :ref:\`int\<class_int\>\`                                              :ref:\`add_caret\<class_TextEdit_method_add_caret\>\`(line: :ref:\`int\<class_int\>\`, column: :ref:\`int\<class_int\>\`)
  \|void\|                                                               :ref:\`add_caret_at_carets\<class_TextEdit_method_add_caret_at_carets\>\`(below: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                               :ref:\`add_gutter\<class_TextEdit_method_add_gutter\>\`(at: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                               :ref:\`add_selection_for_next_occurrence\<class_TextEdit_method_add_selection_for_next_occurrence\>\`()
  \|void\|                                                               :ref:\`adjust_carets_after_edit\<class_TextEdit_method_adjust_carets_after_edit\>\`(caret: :ref:\`int\<class_int\>\`, from_line: :ref:\`int\<class_int\>\`, from_col: :ref:\`int\<class_int\>\`, to_line: :ref:\`int\<class_int\>\`, to_col: :ref:\`int\<class_int\>\`)
  \|void\|                                                               :ref:\`adjust_viewport_to_caret\<class_TextEdit_method_adjust_viewport_to_caret\>\`(caret_index: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                               :ref:\`apply_ime\<class_TextEdit_method_apply_ime\>\`()
  \|void\|                                                               :ref:\`backspace\<class_TextEdit_method_backspace\>\`(caret_index: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                               :ref:\`begin_complex_operation\<class_TextEdit_method_begin_complex_operation\>\`()
  \|void\|                                                               :ref:\`begin_multicaret_edit\<class_TextEdit_method_begin_multicaret_edit\>\`()
  \|void\|                                                               :ref:\`cancel_ime\<class_TextEdit_method_cancel_ime\>\`()
  \|void\|                                                               :ref:\`center_viewport_to_caret\<class_TextEdit_method_center_viewport_to_caret\>\`(caret_index: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                               :ref:\`clear\<class_TextEdit_method_clear\>\`()
  \|void\|                                                               :ref:\`clear_undo_history\<class_TextEdit_method_clear_undo_history\>\`()
  \|void\|                                                               :ref:\`collapse_carets\<class_TextEdit_method_collapse_carets\>\`(from_line: :ref:\`int\<class_int\>\`, from_column: :ref:\`int\<class_int\>\`, to_line: :ref:\`int\<class_int\>\`, to_column: :ref:\`int\<class_int\>\`, inclusive: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                               :ref:\`copy\<class_TextEdit_method_copy\>\`(caret_index: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                               :ref:\`cut\<class_TextEdit_method_cut\>\`(caret_index: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                               :ref:\`delete_selection\<class_TextEdit_method_delete_selection\>\`(caret_index: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                               :ref:\`deselect\<class_TextEdit_method_deselect\>\`(caret_index: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                               :ref:\`end_action\<class_TextEdit_method_end_action\>\`()
  \|void\|                                                               :ref:\`end_complex_operation\<class_TextEdit_method_end_complex_operation\>\`()
  \|void\|                                                               :ref:\`end_multicaret_edit\<class_TextEdit_method_end_multicaret_edit\>\`()
  :ref:\`int\<class_int\>\`                                              :ref:\`get_caret_column\<class_TextEdit_method_get_caret_column\>\`(caret_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_caret_count\<class_TextEdit_method_get_caret_count\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                      :ref:\`get_caret_draw_pos\<class_TextEdit_method_get_caret_draw_pos\>\`(caret_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                    :ref:\`get_caret_index_edit_order\<class_TextEdit_method_get_caret_index_edit_order\>\`()
  :ref:\`int\<class_int\>\`                                              :ref:\`get_caret_line\<class_TextEdit_method_get_caret_line\>\`(caret_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_caret_wrap_index\<class_TextEdit_method_get_caret_wrap_index\>\`(caret_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_first_non_whitespace_column\<class_TextEdit_method_get_first_non_whitespace_column\>\`(line: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_first_visible_line\<class_TextEdit_method_get_first_visible_line\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_gutter_count\<class_TextEdit_method_get_gutter_count\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                        :ref:\`get_gutter_name\<class_TextEdit_method_get_gutter_name\>\`(gutter: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`GutterType\<enum_TextEdit_GutterType\>\`                        :ref:\`get_gutter_type\<class_TextEdit_method_get_gutter_type\>\`(gutter: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_gutter_width\<class_TextEdit_method_get_gutter_width\>\`(gutter: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`HScrollBar\<class_HScrollBar\>\`                                :ref:\`get_h_scroll_bar\<class_TextEdit_method_get_h_scroll_bar\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_indent_level\<class_TextEdit_method_get_indent_level\>\`(line: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_last_full_visible_line\<class_TextEdit_method_get_last_full_visible_line\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_last_full_visible_line_wrap_index\<class_TextEdit_method_get_last_full_visible_line_wrap_index\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_last_unhidden_line\<class_TextEdit_method_get_last_unhidden_line\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                        :ref:\`get_line\<class_TextEdit_method_get_line\>\`(line: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Color\<class_Color\>\`                                          :ref:\`get_line_background_color\<class_TextEdit_method_get_line_background_color\>\`(line: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                    :ref:\`get_line_column_at_pos\<class_TextEdit_method_get_line_column_at_pos\>\`(position: :ref:\`Vector2i\<class_Vector2i\>\`, clamp_line: :ref:\`bool\<class_bool\>\` = true, clamp_column: :ref:\`bool\<class_bool\>\` = true) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_line_count\<class_TextEdit_method_get_line_count\>\`() \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`                                  :ref:\`get_line_gutter_icon\<class_TextEdit_method_get_line_gutter_icon\>\`(line: :ref:\`int\<class_int\>\`, gutter: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Color\<class_Color\>\`                                          :ref:\`get_line_gutter_item_color\<class_TextEdit_method_get_line_gutter_item_color\>\`(line: :ref:\`int\<class_int\>\`, gutter: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                      :ref:\`get_line_gutter_metadata\<class_TextEdit_method_get_line_gutter_metadata\>\`(line: :ref:\`int\<class_int\>\`, gutter: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                        :ref:\`get_line_gutter_text\<class_TextEdit_method_get_line_gutter_text\>\`(line: :ref:\`int\<class_int\>\`, gutter: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_line_height\<class_TextEdit_method_get_line_height\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]   :ref:\`get_line_ranges_from_carets\<class_TextEdit_method_get_line_ranges_from_carets\>\`(only_selections: :ref:\`bool\<class_bool\>\` = false, merge_adjacent: :ref:\`bool\<class_bool\>\` = true) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_line_width\<class_TextEdit_method_get_line_width\>\`(line: :ref:\`int\<class_int\>\`, wrap_index: :ref:\`int\<class_int\>\` = -1) \|const\|
  :ref:\`String\<class_String\>\`                                        :ref:\`get_line_with_ime\<class_TextEdit_method_get_line_with_ime\>\`(line: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_line_wrap_count\<class_TextEdit_method_get_line_wrap_count\>\`(line: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_line_wrap_index_at_column\<class_TextEdit_method_get_line_wrap_index_at_column\>\`(line: :ref:\`int\<class_int\>\`, column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                  :ref:\`get_line_wrapped_text\<class_TextEdit_method_get_line_wrapped_text\>\`(line: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                      :ref:\`get_local_mouse_pos\<class_TextEdit_method_get_local_mouse_pos\>\`() \|const\|
  :ref:\`PopupMenu\<class_PopupMenu\>\`                                  :ref:\`get_menu\<class_TextEdit_method_get_menu\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_minimap_line_at_pos\<class_TextEdit_method_get_minimap_line_at_pos\>\`(position: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_minimap_visible_lines\<class_TextEdit_method_get_minimap_visible_lines\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_next_composite_character_column\<class_TextEdit_method_get_next_composite_character_column\>\`(line: :ref:\`int\<class_int\>\`, column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                    :ref:\`get_next_visible_line_index_offset_from\<class_TextEdit_method_get_next_visible_line_index_offset_from\>\`(line: :ref:\`int\<class_int\>\`, wrap_index: :ref:\`int\<class_int\>\`, visible_amount: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_next_visible_line_offset_from\<class_TextEdit_method_get_next_visible_line_offset_from\>\`(line: :ref:\`int\<class_int\>\`, visible_amount: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                    :ref:\`get_pos_at_line_column\<class_TextEdit_method_get_pos_at_line_column\>\`(line: :ref:\`int\<class_int\>\`, column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_previous_composite_character_column\<class_TextEdit_method_get_previous_composite_character_column\>\`(line: :ref:\`int\<class_int\>\`, column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Rect2i\<class_Rect2i\>\`                                        :ref:\`get_rect_at_line_column\<class_TextEdit_method_get_rect_at_line_column\>\`(line: :ref:\`int\<class_int\>\`, column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_saved_version\<class_TextEdit_method_get_saved_version\>\`() \|const\|
  :ref:\`float\<class_float\>\`                                          :ref:\`get_scroll_pos_for_line\<class_TextEdit_method_get_scroll_pos_for_line\>\`(line: :ref:\`int\<class_int\>\`, wrap_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`String\<class_String\>\`                                        :ref:\`get_selected_text\<class_TextEdit_method_get_selected_text\>\`(caret_index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                                              :ref:\`get_selection_at_line_column\<class_TextEdit_method_get_selection_at_line_column\>\`(line: :ref:\`int\<class_int\>\`, column: :ref:\`int\<class_int\>\`, include_edges: :ref:\`bool\<class_bool\>\` = true, only_selections: :ref:\`bool\<class_bool\>\` = true) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_selection_column\<class_TextEdit_method_get_selection_column\>\`(caret_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_selection_from_column\<class_TextEdit_method_get_selection_from_column\>\`(caret_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_selection_from_line\<class_TextEdit_method_get_selection_from_line\>\`(caret_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_selection_line\<class_TextEdit_method_get_selection_line\>\`(caret_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`SelectionMode\<enum_TextEdit_SelectionMode\>\`                  :ref:\`get_selection_mode\<class_TextEdit_method_get_selection_mode\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_selection_origin_column\<class_TextEdit_method_get_selection_origin_column\>\`(caret_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_selection_origin_line\<class_TextEdit_method_get_selection_origin_line\>\`(caret_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_selection_to_column\<class_TextEdit_method_get_selection_to_column\>\`(caret_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_selection_to_line\<class_TextEdit_method_get_selection_to_line\>\`(caret_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                    :ref:\`get_sorted_carets\<class_TextEdit_method_get_sorted_carets\>\`(include_ignored_carets: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_tab_size\<class_TextEdit_method_get_tab_size\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_total_gutter_width\<class_TextEdit_method_get_total_gutter_width\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_total_visible_line_count\<class_TextEdit_method_get_total_visible_line_count\>\`() \|const\|
  :ref:\`VScrollBar\<class_VScrollBar\>\`                                :ref:\`get_v_scroll_bar\<class_TextEdit_method_get_v_scroll_bar\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_version\<class_TextEdit_method_get_version\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_visible_line_count\<class_TextEdit_method_get_visible_line_count\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_visible_line_count_in_range\<class_TextEdit_method_get_visible_line_count_in_range\>\`(from_line: :ref:\`int\<class_int\>\`, to_line: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                        :ref:\`get_word_at_pos\<class_TextEdit_method_get_word_at_pos\>\`(position: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                        :ref:\`get_word_under_caret\<class_TextEdit_method_get_word_under_caret\>\`(caret_index: :ref:\`int\<class_int\>\` = -1) \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`has_ime_text\<class_TextEdit_method_has_ime_text\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`has_redo\<class_TextEdit_method_has_redo\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`has_selection\<class_TextEdit_method_has_selection\>\`(caret_index: :ref:\`int\<class_int\>\` = -1) \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`has_undo\<class_TextEdit_method_has_undo\>\`() \|const\|
  \|void\|                                                               :ref:\`insert_line_at\<class_TextEdit_method_insert_line_at\>\`(line: :ref:\`int\<class_int\>\`, text: :ref:\`String\<class_String\>\`)
  \|void\|                                                               :ref:\`insert_text\<class_TextEdit_method_insert_text\>\`(text: :ref:\`String\<class_String\>\`, line: :ref:\`int\<class_int\>\`, column: :ref:\`int\<class_int\>\`, before_selection_begin: :ref:\`bool\<class_bool\>\` = true, before_selection_end: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                               :ref:\`insert_text_at_caret\<class_TextEdit_method_insert_text_at_caret\>\`(text: :ref:\`String\<class_String\>\`, caret_index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`bool\<class_bool\>\`                                            :ref:\`is_caret_after_selection_origin\<class_TextEdit_method_is_caret_after_selection_origin\>\`(caret_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`is_caret_visible\<class_TextEdit_method_is_caret_visible\>\`(caret_index: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`is_dragging_cursor\<class_TextEdit_method_is_dragging_cursor\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`is_gutter_clickable\<class_TextEdit_method_is_gutter_clickable\>\`(gutter: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`is_gutter_drawn\<class_TextEdit_method_is_gutter_drawn\>\`(gutter: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`is_gutter_overwritable\<class_TextEdit_method_is_gutter_overwritable\>\`(gutter: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`is_in_mulitcaret_edit\<class_TextEdit_method_is_in_mulitcaret_edit\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`is_line_gutter_clickable\<class_TextEdit_method_is_line_gutter_clickable\>\`(line: :ref:\`int\<class_int\>\`, gutter: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`is_line_wrapped\<class_TextEdit_method_is_line_wrapped\>\`(line: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`is_menu_visible\<class_TextEdit_method_is_menu_visible\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`is_mouse_over_selection\<class_TextEdit_method_is_mouse_over_selection\>\`(edges: :ref:\`bool\<class_bool\>\`, caret_index: :ref:\`int\<class_int\>\` = -1) \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`is_overtype_mode_enabled\<class_TextEdit_method_is_overtype_mode_enabled\>\`() \|const\|
  \|void\|                                                               :ref:\`menu_option\<class_TextEdit_method_menu_option\>\`(option: :ref:\`int\<class_int\>\`)
  \|void\|                                                               :ref:\`merge_gutters\<class_TextEdit_method_merge_gutters\>\`(from_line: :ref:\`int\<class_int\>\`, to_line: :ref:\`int\<class_int\>\`)
  \|void\|                                                               :ref:\`merge_overlapping_carets\<class_TextEdit_method_merge_overlapping_carets\>\`()
  :ref:\`bool\<class_bool\>\`                                            :ref:\`multicaret_edit_ignore_caret\<class_TextEdit_method_multicaret_edit_ignore_caret\>\`(caret_index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                               :ref:\`paste\<class_TextEdit_method_paste\>\`(caret_index: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                               :ref:\`paste_primary_clipboard\<class_TextEdit_method_paste_primary_clipboard\>\`(caret_index: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                               :ref:\`redo\<class_TextEdit_method_redo\>\`()
  \|void\|                                                               :ref:\`remove_caret\<class_TextEdit_method_remove_caret\>\`(caret: :ref:\`int\<class_int\>\`)
  \|void\|                                                               :ref:\`remove_gutter\<class_TextEdit_method_remove_gutter\>\`(gutter: :ref:\`int\<class_int\>\`)
  \|void\|                                                               :ref:\`remove_line_at\<class_TextEdit_method_remove_line_at\>\`(line: :ref:\`int\<class_int\>\`, move_carets_down: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                                                               :ref:\`remove_secondary_carets\<class_TextEdit_method_remove_secondary_carets\>\`()
  \|void\|                                                               :ref:\`remove_text\<class_TextEdit_method_remove_text\>\`(from_line: :ref:\`int\<class_int\>\`, from_column: :ref:\`int\<class_int\>\`, to_line: :ref:\`int\<class_int\>\`, to_column: :ref:\`int\<class_int\>\`)
  :ref:\`Vector2i\<class_Vector2i\>\`                                    :ref:\`search\<class_TextEdit_method_search\>\`(text: :ref:\`String\<class_String\>\`, flags: :ref:\`int\<class_int\>\`, from_line: :ref:\`int\<class_int\>\`, from_column: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                               :ref:\`select\<class_TextEdit_method_select\>\`(origin_line: :ref:\`int\<class_int\>\`, origin_column: :ref:\`int\<class_int\>\`, caret_line: :ref:\`int\<class_int\>\`, caret_column: :ref:\`int\<class_int\>\`, caret_index: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                               :ref:\`select_all\<class_TextEdit_method_select_all\>\`()
  \|void\|                                                               :ref:\`select_word_under_caret\<class_TextEdit_method_select_word_under_caret\>\`(caret_index: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                               :ref:\`set_caret_column\<class_TextEdit_method_set_caret_column\>\`(column: :ref:\`int\<class_int\>\`, adjust_viewport: :ref:\`bool\<class_bool\>\` = true, caret_index: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                               :ref:\`set_caret_line\<class_TextEdit_method_set_caret_line\>\`(line: :ref:\`int\<class_int\>\`, adjust_viewport: :ref:\`bool\<class_bool\>\` = true, can_be_hidden: :ref:\`bool\<class_bool\>\` = true, wrap_index: :ref:\`int\<class_int\>\` = 0, caret_index: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                               :ref:\`set_gutter_clickable\<class_TextEdit_method_set_gutter_clickable\>\`(gutter: :ref:\`int\<class_int\>\`, clickable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                               :ref:\`set_gutter_custom_draw\<class_TextEdit_method_set_gutter_custom_draw\>\`(column: :ref:\`int\<class_int\>\`, draw_callback: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                                               :ref:\`set_gutter_draw\<class_TextEdit_method_set_gutter_draw\>\`(gutter: :ref:\`int\<class_int\>\`, draw: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                               :ref:\`set_gutter_name\<class_TextEdit_method_set_gutter_name\>\`(gutter: :ref:\`int\<class_int\>\`, name: :ref:\`String\<class_String\>\`)
  \|void\|                                                               :ref:\`set_gutter_overwritable\<class_TextEdit_method_set_gutter_overwritable\>\`(gutter: :ref:\`int\<class_int\>\`, overwritable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                               :ref:\`set_gutter_type\<class_TextEdit_method_set_gutter_type\>\`(gutter: :ref:\`int\<class_int\>\`, type: :ref:\`GutterType\<enum_TextEdit_GutterType\>\`)
  \|void\|                                                               :ref:\`set_gutter_width\<class_TextEdit_method_set_gutter_width\>\`(gutter: :ref:\`int\<class_int\>\`, width: :ref:\`int\<class_int\>\`)
  \|void\|                                                               :ref:\`set_line\<class_TextEdit_method_set_line\>\`(line: :ref:\`int\<class_int\>\`, new_text: :ref:\`String\<class_String\>\`)
  \|void\|                                                               :ref:\`set_line_as_center_visible\<class_TextEdit_method_set_line_as_center_visible\>\`(line: :ref:\`int\<class_int\>\`, wrap_index: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                               :ref:\`set_line_as_first_visible\<class_TextEdit_method_set_line_as_first_visible\>\`(line: :ref:\`int\<class_int\>\`, wrap_index: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                               :ref:\`set_line_as_last_visible\<class_TextEdit_method_set_line_as_last_visible\>\`(line: :ref:\`int\<class_int\>\`, wrap_index: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                               :ref:\`set_line_background_color\<class_TextEdit_method_set_line_background_color\>\`(line: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                               :ref:\`set_line_gutter_clickable\<class_TextEdit_method_set_line_gutter_clickable\>\`(line: :ref:\`int\<class_int\>\`, gutter: :ref:\`int\<class_int\>\`, clickable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                               :ref:\`set_line_gutter_icon\<class_TextEdit_method_set_line_gutter_icon\>\`(line: :ref:\`int\<class_int\>\`, gutter: :ref:\`int\<class_int\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`)
  \|void\|                                                               :ref:\`set_line_gutter_item_color\<class_TextEdit_method_set_line_gutter_item_color\>\`(line: :ref:\`int\<class_int\>\`, gutter: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                               :ref:\`set_line_gutter_metadata\<class_TextEdit_method_set_line_gutter_metadata\>\`(line: :ref:\`int\<class_int\>\`, gutter: :ref:\`int\<class_int\>\`, metadata: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                               :ref:\`set_line_gutter_text\<class_TextEdit_method_set_line_gutter_text\>\`(line: :ref:\`int\<class_int\>\`, gutter: :ref:\`int\<class_int\>\`, text: :ref:\`String\<class_String\>\`)
  \|void\|                                                               :ref:\`set_overtype_mode_enabled\<class_TextEdit_method_set_overtype_mode_enabled\>\`(enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                               :ref:\`set_search_flags\<class_TextEdit_method_set_search_flags\>\`(flags: :ref:\`int\<class_int\>\`)
  \|void\|                                                               :ref:\`set_search_text\<class_TextEdit_method_set_search_text\>\`(search_text: :ref:\`String\<class_String\>\`)
  \|void\|                                                               :ref:\`set_selection_mode\<class_TextEdit_method_set_selection_mode\>\`(mode: :ref:\`SelectionMode\<enum_TextEdit_SelectionMode\>\`)
  \|void\|                                                               :ref:\`set_selection_origin_column\<class_TextEdit_method_set_selection_origin_column\>\`(column: :ref:\`int\<class_int\>\`, caret_index: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                               :ref:\`set_selection_origin_line\<class_TextEdit_method_set_selection_origin_line\>\`(line: :ref:\`int\<class_int\>\`, can_be_hidden: :ref:\`bool\<class_bool\>\` = true, wrap_index: :ref:\`int\<class_int\>\` = -1, caret_index: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                               :ref:\`set_tab_size\<class_TextEdit_method_set_tab_size\>\`(size: :ref:\`int\<class_int\>\`)
  \|void\|                                                               :ref:\`set_tooltip_request_func\<class_TextEdit_method_set_tooltip_request_func\>\`(callback: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                                               :ref:\`skip_selection_for_next_occurrence\<class_TextEdit_method_skip_selection_for_next_occurrence\>\`()
  \|void\|                                                               :ref:\`start_action\<class_TextEdit_method_start_action\>\`(action: :ref:\`EditAction\<enum_TextEdit_EditAction\>\`)
  \|void\|                                                               :ref:\`swap_lines\<class_TextEdit_method_swap_lines\>\`(from_line: :ref:\`int\<class_int\>\`, to_line: :ref:\`int\<class_int\>\`)
  \|void\|                                                               :ref:\`tag_saved_version\<class_TextEdit_method_tag_saved_version\>\`()
  \|void\|                                                               :ref:\`undo\<class_TextEdit_method_undo\>\`()
  ---------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- ---------------------------------------------------------------------------------------------- -------------------------------------------------------
  :ref:\`Color\<class_Color\>\`           :ref:\`background_color\<class_TextEdit_theme_color_background_color\>\`                       `Color(0, 0, 0, 0)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`caret_background_color\<class_TextEdit_theme_color_caret_background_color\>\`           `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`caret_color\<class_TextEdit_theme_color_caret_color\>\`                                 `Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`current_line_color\<class_TextEdit_theme_color_current_line_color\>\`                   `Color(0.25, 0.25, 0.26, 0.8)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_color\<class_TextEdit_theme_color_font_color\>\`                                   `Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_outline_color\<class_TextEdit_theme_color_font_outline_color\>\`                   `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_placeholder_color\<class_TextEdit_theme_color_font_placeholder_color\>\`           `Color(0.875, 0.875, 0.875, 0.6)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_readonly_color\<class_TextEdit_theme_color_font_readonly_color\>\`                 `Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_selected_color\<class_TextEdit_theme_color_font_selected_color\>\`                 `Color(0, 0, 0, 0)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`search_result_border_color\<class_TextEdit_theme_color_search_result_border_color\>\`   `Color(0.3, 0.3, 0.3, 0.4)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`search_result_color\<class_TextEdit_theme_color_search_result_color\>\`                 `Color(0.3, 0.3, 0.3, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`selection_color\<class_TextEdit_theme_color_selection_color\>\`                         `Color(0.5, 0.5, 0.5, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`word_highlighted_color\<class_TextEdit_theme_color_word_highlighted_color\>\`           `Color(0.5, 0.5, 0.5, 0.25)`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`caret_width\<class_TextEdit_theme_constant_caret_width\>\`                              `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`line_spacing\<class_TextEdit_theme_constant_line_spacing\>\`                            `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`outline_size\<class_TextEdit_theme_constant_outline_size\>\`                            `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`wrap_offset\<class_TextEdit_theme_constant_wrap_offset\>\`                              `10`{.docutils .literal}
  :ref:\`Font\<class_Font\>\`             :ref:\`font\<class_TextEdit_theme_font_font\>\`                                                 
  :ref:\`int\<class_int\>\`               :ref:\`font_size\<class_TextEdit_theme_font_size_font_size\>\`                                  
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`space\<class_TextEdit_theme_icon_space\>\`                                               
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`tab\<class_TextEdit_theme_icon_tab\>\`                                                   
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`focus\<class_TextEdit_theme_style_focus\>\`                                              
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`normal\<class_TextEdit_theme_style_normal\>\`                                            
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`read_only\<class_TextEdit_theme_style_read_only\>\`                                      
  --------------------------------------- ---------------------------------------------------------------------------------------------- -------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**caret_changed**() :ref:\`🔗\<class_TextEdit_signal_caret_changed\>\`

Emitted when any caret changes position.

------------------------------------------------------------------------

**gutter_added**() :ref:\`🔗\<class_TextEdit_signal_gutter_added\>\`

Emitted when a gutter is added.

------------------------------------------------------------------------

**gutter_clicked**(line: :ref:\`int\<class_int\>\`, gutter:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextEdit_signal_gutter_clicked\>\`

Emitted when a gutter is clicked.

------------------------------------------------------------------------

**gutter_removed**() :ref:\`🔗\<class_TextEdit_signal_gutter_removed\>\`

Emitted when a gutter is removed.

------------------------------------------------------------------------

**lines_edited_from**(from_line: :ref:\`int\<class_int\>\`, to_line:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextEdit_signal_lines_edited_from\>\`

Emitted immediately when the text changes.

When text is added `from_line`{.docutils .literal} will be less than
`to_line`{.docutils .literal}. On a remove `to_line`{.docutils .literal}
will be less than `from_line`{.docutils .literal}.

------------------------------------------------------------------------

**text_changed**() :ref:\`🔗\<class_TextEdit_signal_text_changed\>\`

Emitted when the text changes.

------------------------------------------------------------------------

**text_set**() :ref:\`🔗\<class_TextEdit_signal_text_set\>\`

Emitted when :ref:\`clear()\<class_TextEdit_method_clear\>\` is called
or :ref:\`text\<class_TextEdit_property_text\>\` is set.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **MenuItems**: :ref:\`🔗\<enum_TextEdit_MenuItems\>\`

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_CUT** =
`0`{.docutils .literal}

Cuts (copies and clears) the selected text.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_COPY** =
`1`{.docutils .literal}

Copies the selected text.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_PASTE** =
`2`{.docutils .literal}

Pastes the clipboard text over the selected text (or at the cursor\'s
position).

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_CLEAR** =
`3`{.docutils .literal}

Erases the whole **TextEdit** text.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_SELECT_ALL** =
`4`{.docutils .literal}

Selects the whole **TextEdit** text.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_UNDO** =
`5`{.docutils .literal}

Undoes the previous action.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_REDO** =
`6`{.docutils .literal}

Redoes the previous action.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_SUBMENU_TEXT_DIR**
= `7`{.docutils .literal}

ID of \"Text Writing Direction\" submenu.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_DIR_INHERITED** =
`8`{.docutils .literal}

Sets text direction to inherited.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_DIR_AUTO** =
`9`{.docutils .literal}

Sets text direction to automatic.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_DIR_LTR** =
`10`{.docutils .literal}

Sets text direction to left-to-right.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_DIR_RTL** =
`11`{.docutils .literal}

Sets text direction to right-to-left.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_DISPLAY_UCC** =
`12`{.docutils .literal}

Toggles control character display.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\`
**MENU_SUBMENU_INSERT_UCC** = `13`{.docutils .literal}

ID of \"Insert Control Character\" submenu.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_INSERT_LRM** =
`14`{.docutils .literal}

Inserts left-to-right mark (LRM) character.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_INSERT_RLM** =
`15`{.docutils .literal}

Inserts right-to-left mark (RLM) character.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_INSERT_LRE** =
`16`{.docutils .literal}

Inserts start of left-to-right embedding (LRE) character.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_INSERT_RLE** =
`17`{.docutils .literal}

Inserts start of right-to-left embedding (RLE) character.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_INSERT_LRO** =
`18`{.docutils .literal}

Inserts start of left-to-right override (LRO) character.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_INSERT_RLO** =
`19`{.docutils .literal}

Inserts start of right-to-left override (RLO) character.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_INSERT_PDF** =
`20`{.docutils .literal}

Inserts pop direction formatting (PDF) character.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_INSERT_ALM** =
`21`{.docutils .literal}

Inserts Arabic letter mark (ALM) character.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_INSERT_LRI** =
`22`{.docutils .literal}

Inserts left-to-right isolate (LRI) character.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_INSERT_RLI** =
`23`{.docutils .literal}

Inserts right-to-left isolate (RLI) character.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_INSERT_FSI** =
`24`{.docutils .literal}

Inserts first strong isolate (FSI) character.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_INSERT_PDI** =
`25`{.docutils .literal}

Inserts pop direction isolate (PDI) character.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_INSERT_ZWJ** =
`26`{.docutils .literal}

Inserts zero width joiner (ZWJ) character.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_INSERT_ZWNJ** =
`27`{.docutils .literal}

Inserts zero width non-joiner (ZWNJ) character.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_INSERT_WJ** =
`28`{.docutils .literal}

Inserts word joiner (WJ) character.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_INSERT_SHY** =
`29`{.docutils .literal}

Inserts soft hyphen (SHY) character.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_EMOJI_AND_SYMBOL**
= `30`{.docutils .literal}

Opens system emoji and symbol picker.

:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` **MENU_MAX** =
`31`{.docutils .literal}

Represents the size of the :ref:\`MenuItems\<enum_TextEdit_MenuItems\>\`
enum.

------------------------------------------------------------------------

enum **EditAction**: :ref:\`🔗\<enum_TextEdit_EditAction\>\`

:ref:\`EditAction\<enum_TextEdit_EditAction\>\` **ACTION_NONE** =
`0`{.docutils .literal}

No current action.

:ref:\`EditAction\<enum_TextEdit_EditAction\>\` **ACTION_TYPING** =
`1`{.docutils .literal}

A typing action.

:ref:\`EditAction\<enum_TextEdit_EditAction\>\` **ACTION_BACKSPACE** =
`2`{.docutils .literal}

A backwards delete action.

:ref:\`EditAction\<enum_TextEdit_EditAction\>\` **ACTION_DELETE** =
`3`{.docutils .literal}

A forward delete action.

------------------------------------------------------------------------

enum **SearchFlags**: :ref:\`🔗\<enum_TextEdit_SearchFlags\>\`

:ref:\`SearchFlags\<enum_TextEdit_SearchFlags\>\` **SEARCH_MATCH_CASE**
= `1`{.docutils .literal}

Match case when searching.

:ref:\`SearchFlags\<enum_TextEdit_SearchFlags\>\` **SEARCH_WHOLE_WORDS**
= `2`{.docutils .literal}

Match whole words when searching.

:ref:\`SearchFlags\<enum_TextEdit_SearchFlags\>\` **SEARCH_BACKWARDS** =
`4`{.docutils .literal}

Search from end to beginning.

------------------------------------------------------------------------

enum **CaretType**: :ref:\`🔗\<enum_TextEdit_CaretType\>\`

:ref:\`CaretType\<enum_TextEdit_CaretType\>\` **CARET_TYPE_LINE** =
`0`{.docutils .literal}

Vertical line caret.

:ref:\`CaretType\<enum_TextEdit_CaretType\>\` **CARET_TYPE_BLOCK** =
`1`{.docutils .literal}

Block caret.

------------------------------------------------------------------------

enum **SelectionMode**: :ref:\`🔗\<enum_TextEdit_SelectionMode\>\`

:ref:\`SelectionMode\<enum_TextEdit_SelectionMode\>\`
**SELECTION_MODE_NONE** = `0`{.docutils .literal}

Not selecting.

:ref:\`SelectionMode\<enum_TextEdit_SelectionMode\>\`
**SELECTION_MODE_SHIFT** = `1`{.docutils .literal}

Select as if `shift`{.docutils .literal} is pressed.

:ref:\`SelectionMode\<enum_TextEdit_SelectionMode\>\`
**SELECTION_MODE_POINTER** = `2`{.docutils .literal}

Select single characters as if the user single clicked.

:ref:\`SelectionMode\<enum_TextEdit_SelectionMode\>\`
**SELECTION_MODE_WORD** = `3`{.docutils .literal}

Select whole words as if the user double clicked.

:ref:\`SelectionMode\<enum_TextEdit_SelectionMode\>\`
**SELECTION_MODE_LINE** = `4`{.docutils .literal}

Select whole lines as if the user triple clicked.

------------------------------------------------------------------------

enum **LineWrappingMode**: :ref:\`🔗\<enum_TextEdit_LineWrappingMode\>\`

:ref:\`LineWrappingMode\<enum_TextEdit_LineWrappingMode\>\`
**LINE_WRAPPING_NONE** = `0`{.docutils .literal}

Line wrapping is disabled.

:ref:\`LineWrappingMode\<enum_TextEdit_LineWrappingMode\>\`
**LINE_WRAPPING_BOUNDARY** = `1`{.docutils .literal}

Line wrapping occurs at the control boundary, beyond what would normally
be visible.

------------------------------------------------------------------------

enum **GutterType**: :ref:\`🔗\<enum_TextEdit_GutterType\>\`

:ref:\`GutterType\<enum_TextEdit_GutterType\>\` **GUTTER_TYPE_STRING** =
`0`{.docutils .literal}

When a gutter is set to string using
:ref:\`set_gutter_type()\<class_TextEdit_method_set_gutter_type\>\`, it
is used to contain text set via the
:ref:\`set_line_gutter_text()\<class_TextEdit_method_set_line_gutter_text\>\`
method.

:ref:\`GutterType\<enum_TextEdit_GutterType\>\` **GUTTER_TYPE_ICON** =
`1`{.docutils .literal}

When a gutter is set to icon using
:ref:\`set_gutter_type()\<class_TextEdit_method_set_gutter_type\>\`, it
is used to contain an icon set via the
:ref:\`set_line_gutter_icon()\<class_TextEdit_method_set_line_gutter_icon\>\`
method.

:ref:\`GutterType\<enum_TextEdit_GutterType\>\` **GUTTER_TYPE_CUSTOM** =
`2`{.docutils .literal}

When a gutter is set to custom using
:ref:\`set_gutter_type()\<class_TextEdit_method_set_gutter_type\>\`, it
is used to contain custom visuals controlled by a callback method set
via the
:ref:\`set_gutter_custom_draw()\<class_TextEdit_method_set_gutter_custom_draw\>\`
method.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\` **autowrap_mode**
= `3`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_autowrap_mode\>\`

- \|void\| **set_autowrap_mode**(value:
  :ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\`)
- :ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\`
  **get_autowrap_mode**()

If :ref:\`wrap_mode\<class_TextEdit_property_wrap_mode\>\` is set to
:ref:\`LINE_WRAPPING_BOUNDARY\<class_TextEdit_constant_LINE_WRAPPING_BOUNDARY\>\`,
sets text wrapping mode.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**backspace_deletes_composite_character_enabled** = `false`{.docutils
.literal}
:ref:\`🔗\<class_TextEdit_property_backspace_deletes_composite_character_enabled\>\`

- \|void\| **set_backspace_deletes_composite_character_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\`
  **is_backspace_deletes_composite_character_enabled**()

If `true`{.docutils .literal} and
:ref:\`caret_mid_grapheme\<class_TextEdit_property_caret_mid_grapheme\>\`
is `false`{.docutils .literal}, backspace deletes an entire composite
character such as ❤️‍🩹, instead of deleting part of the composite
character.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **caret_blink** = `false`{.docutils
.literal} :ref:\`🔗\<class_TextEdit_property_caret_blink\>\`

- \|void\| **set_caret_blink_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_caret_blink_enabled**()

If `true`{.docutils .literal}, makes the caret blink.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **caret_blink_interval** =
`0.65`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_caret_blink_interval\>\`

- \|void\| **set_caret_blink_interval**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_caret_blink_interval**()

The interval at which the caret blinks (in seconds).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **caret_draw_when_editable_disabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_caret_draw_when_editable_disabled\>\`

- \|void\| **set_draw_caret_when_editable_disabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\`
  **is_drawing_caret_when_editable_disabled**()

If `true`{.docutils .literal}, caret will be visible when
:ref:\`editable\<class_TextEdit_property_editable\>\` is disabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **caret_mid_grapheme** = `false`{.docutils
.literal} :ref:\`🔗\<class_TextEdit_property_caret_mid_grapheme\>\`

- \|void\| **set_caret_mid_grapheme_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_caret_mid_grapheme_enabled**()

Allow moving caret, selecting and removing the individual composite
character components.

**Note:** :kbd:\`Backspace\` is always removing individual composite
character components.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **caret_move_on_right_click** =
`true`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_caret_move_on_right_click\>\`

- \|void\| **set_move_caret_on_right_click_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_move_caret_on_right_click_enabled**()

If `true`{.docutils .literal}, a right-click moves the caret at the
mouse position before displaying the context menu.

If `false`{.docutils .literal}, the context menu ignores mouse location.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **caret_multiple** = `true`{.docutils
.literal} :ref:\`🔗\<class_TextEdit_property_caret_multiple\>\`

- \|void\| **set_multiple_carets_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_multiple_carets_enabled**()

If `true`{.docutils .literal}, multiple carets are allowed.
Left-clicking with :kbd:\`Alt\` adds a new caret. See
:ref:\`add_caret()\<class_TextEdit_method_add_caret\>\` and
:ref:\`get_caret_count()\<class_TextEdit_method_get_caret_count\>\`.

------------------------------------------------------------------------

:ref:\`CaretType\<enum_TextEdit_CaretType\>\` **caret_type** =
`0`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_caret_type\>\`

- \|void\| **set_caret_type**(value:
  :ref:\`CaretType\<enum_TextEdit_CaretType\>\`)
- :ref:\`CaretType\<enum_TextEdit_CaretType\>\` **get_caret_type**()

Set the type of caret to draw.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **context_menu_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_TextEdit_property_context_menu_enabled\>\`

- \|void\| **set_context_menu_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_context_menu_enabled**()

If `true`{.docutils .literal}, a right-click displays the context menu.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **custom_word_separators** =
`""`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_custom_word_separators\>\`

- \|void\| **set_custom_word_separators**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_custom_word_separators**()

The characters to consider as word delimiters if
:ref:\`use_custom_word_separators\<class_TextEdit_property_use_custom_word_separators\>\`
is `true`{.docutils .literal}. The characters should be defined without
separation, for example `#_!`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **deselect_on_focus_loss_enabled** =
`true`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_deselect_on_focus_loss_enabled\>\`

- \|void\| **set_deselect_on_focus_loss_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_deselect_on_focus_loss_enabled**()

If `true`{.docutils .literal}, the selected text will be deselected when
focus is lost.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **drag_and_drop_selection_enabled** =
`true`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_drag_and_drop_selection_enabled\>\`

- \|void\| **set_drag_and_drop_selection_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_drag_and_drop_selection_enabled**()

If `true`{.docutils .literal}, allow drag and drop of selected text.
Text can still be dropped from other sources.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **draw_control_chars** = `false`{.docutils
.literal} :ref:\`🔗\<class_TextEdit_property_draw_control_chars\>\`

- \|void\| **set_draw_control_chars**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_draw_control_chars**()

If `true`{.docutils .literal}, control characters are displayed.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **draw_spaces** = `false`{.docutils
.literal} :ref:\`🔗\<class_TextEdit_property_draw_spaces\>\`

- \|void\| **set_draw_spaces**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_drawing_spaces**()

If `true`{.docutils .literal}, the \"space\" character will have a
visible representation.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **draw_tabs** = `false`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_draw_tabs\>\`

- \|void\| **set_draw_tabs**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_drawing_tabs**()

If `true`{.docutils .literal}, the \"tab\" character will have a visible
representation.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **editable** = `true`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_editable\>\`

- \|void\| **set_editable**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_editable**()

If `false`{.docutils .literal}, existing text cannot be modified and new
text cannot be added.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **emoji_menu_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_TextEdit_property_emoji_menu_enabled\>\`

- \|void\| **set_emoji_menu_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_emoji_menu_enabled**()

If `true`{.docutils .literal}, \"Emoji and Symbols\" menu is enabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **empty_selection_clipboard_enabled** =
`true`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_empty_selection_clipboard_enabled\>\`

- \|void\| **set_empty_selection_clipboard_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_empty_selection_clipboard_enabled**()

If `true`{.docutils .literal}, copying or cutting without a selection is
performed on all lines with a caret. Otherwise, copy and cut require a
selection.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **highlight_all_occurrences** =
`false`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_highlight_all_occurrences\>\`

- \|void\| **set_highlight_all_occurrences**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_highlight_all_occurrences_enabled**()

If `true`{.docutils .literal}, all occurrences of the selected text will
be highlighted.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **highlight_current_line** =
`false`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_highlight_current_line\>\`

- \|void\| **set_highlight_current_line**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_highlight_current_line_enabled**()

If `true`{.docutils .literal}, the line containing the cursor is
highlighted.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **indent_wrapped_lines** = `false`{.docutils
.literal} :ref:\`🔗\<class_TextEdit_property_indent_wrapped_lines\>\`

- \|void\| **set_indent_wrapped_lines**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_indent_wrapped_lines**()

If `true`{.docutils .literal}, all wrapped lines are indented to the
same amount as the unwrapped line.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **language** = `""`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_language\>\`

- \|void\| **set_language**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_language**()

Language code used for line-breaking and text shaping algorithms. If
left empty, the current locale is used instead.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **middle_mouse_paste_enabled** =
`true`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_middle_mouse_paste_enabled\>\`

- \|void\| **set_middle_mouse_paste_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_middle_mouse_paste_enabled**()

If `false`{.docutils .literal}, using middle mouse button to paste
clipboard will be disabled.

**Note:** This method is only implemented on Linux.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **minimap_draw** = `false`{.docutils
.literal} :ref:\`🔗\<class_TextEdit_property_minimap_draw\>\`

- \|void\| **set_draw_minimap**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_drawing_minimap**()

If `true`{.docutils .literal}, a minimap is shown, providing an outline
of your source code. The minimap uses a fixed-width text size.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **minimap_width** = `80`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_minimap_width\>\`

- \|void\| **set_minimap_width**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_minimap_width**()

The width, in pixels, of the minimap.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **placeholder_text** = `""`{.docutils
.literal} :ref:\`🔗\<class_TextEdit_property_placeholder_text\>\`

- \|void\| **set_placeholder**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_placeholder**()

Text shown when the **TextEdit** is empty. It is **not** the
**TextEdit**\'s default value (see
:ref:\`text\<class_TextEdit_property_text\>\`).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **scroll_fit_content_height** =
`false`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_scroll_fit_content_height\>\`

- \|void\| **set_fit_content_height_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_fit_content_height_enabled**()

If `true`{.docutils .literal}, **TextEdit** will disable vertical scroll
and fit minimum height to the number of visible lines. When both this
property and
:ref:\`scroll_fit_content_width\<class_TextEdit_property_scroll_fit_content_width\>\`
are `true`{.docutils .literal}, no scrollbars will be displayed.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **scroll_fit_content_width** =
`false`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_scroll_fit_content_width\>\`

- \|void\| **set_fit_content_width_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_fit_content_width_enabled**()

If `true`{.docutils .literal}, **TextEdit** will disable horizontal
scroll and fit minimum width to the widest line in the text. When both
this property and
:ref:\`scroll_fit_content_height\<class_TextEdit_property_scroll_fit_content_height\>\`
are `true`{.docutils .literal}, no scrollbars will be displayed.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **scroll_horizontal** = `0`{.docutils
.literal} :ref:\`🔗\<class_TextEdit_property_scroll_horizontal\>\`

- \|void\| **set_h_scroll**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_h_scroll**()

If there is a horizontal scrollbar, this determines the current
horizontal scroll value in pixels.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **scroll_past_end_of_file** =
`false`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_scroll_past_end_of_file\>\`

- \|void\| **set_scroll_past_end_of_file_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_scroll_past_end_of_file_enabled**()

Allow scrolling past the last line into \"virtual\" space.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **scroll_smooth** = `false`{.docutils
.literal} :ref:\`🔗\<class_TextEdit_property_scroll_smooth\>\`

- \|void\| **set_smooth_scroll_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_smooth_scroll_enabled**()

Scroll smoothly over the text rather than jumping to the next location.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **scroll_v_scroll_speed** =
`80.0`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_scroll_v_scroll_speed\>\`

- \|void\| **set_v_scroll_speed**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_v_scroll_speed**()

Sets the scroll speed with the minimap or when
:ref:\`scroll_smooth\<class_TextEdit_property_scroll_smooth\>\` is
enabled.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **scroll_vertical** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_TextEdit_property_scroll_vertical\>\`

- \|void\| **set_v_scroll**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_v_scroll**()

If there is a vertical scrollbar, this determines the current vertical
scroll value in line numbers, starting at 0 for the top line.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **selecting_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_TextEdit_property_selecting_enabled\>\`

- \|void\| **set_selecting_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_selecting_enabled**()

If `true`{.docutils .literal}, text can be selected.

If `false`{.docutils .literal}, text can not be selected by the user or
by the :ref:\`select()\<class_TextEdit_method_select\>\` or
:ref:\`select_all()\<class_TextEdit_method_select_all\>\` methods.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shortcut_keys_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_TextEdit_property_shortcut_keys_enabled\>\`

- \|void\| **set_shortcut_keys_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_shortcut_keys_enabled**()

If `true`{.docutils .literal}, shortcut keys for context menu items are
enabled, even if the context menu is disabled.

------------------------------------------------------------------------

:ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`
**structured_text_bidi_override** = `0`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_structured_text_bidi_override\>\`

- \|void\| **set_structured_text_bidi_override**(value:
  :ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`)
- :ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`
  **get_structured_text_bidi_override**()

Set BiDi algorithm override for the structured text.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **structured_text_bidi_override_options**
= `[]`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_structured_text_bidi_override_options\>\`

- \|void\| **set_structured_text_bidi_override_options**(value:
  :ref:\`Array\<class_Array\>\`)
- :ref:\`Array\<class_Array\>\`
  **get_structured_text_bidi_override_options**()

Set additional options for BiDi override.

------------------------------------------------------------------------

:ref:\`SyntaxHighlighter\<class_SyntaxHighlighter\>\`
**syntax_highlighter**
:ref:\`🔗\<class_TextEdit_property_syntax_highlighter\>\`

- \|void\| **set_syntax_highlighter**(value:
  :ref:\`SyntaxHighlighter\<class_SyntaxHighlighter\>\`)
- :ref:\`SyntaxHighlighter\<class_SyntaxHighlighter\>\`
  **get_syntax_highlighter**()

The syntax highlighter to use.

**Note:** A :ref:\`SyntaxHighlighter\<class_SyntaxHighlighter\>\`
instance should not be used across multiple **TextEdit** nodes.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **tab_input_mode** = `true`{.docutils
.literal} :ref:\`🔗\<class_TextEdit_property_tab_input_mode\>\`

- \|void\| **set_tab_input_mode**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_tab_input_mode**()

If `true`{.docutils .literal},
:ref:\`ProjectSettings.input/ui_text_indent\<class_ProjectSettings_property_input/ui_text_indent\>\`
input `Tab`{.docutils .literal} character, otherwise it moves keyboard
focus to the next :ref:\`Control\<class_Control\>\` in the scene.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **text** = `""`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_text\>\`

- \|void\| **set_text**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_text**()

String value of the **TextEdit**.

------------------------------------------------------------------------

:ref:\`TextDirection\<enum_Control_TextDirection\>\` **text_direction**
= `0`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_text_direction\>\`

- \|void\| **set_text_direction**(value:
  :ref:\`TextDirection\<enum_Control_TextDirection\>\`)
- :ref:\`TextDirection\<enum_Control_TextDirection\>\`
  **get_text_direction**()

Base text writing direction.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_custom_word_separators** =
`false`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_use_custom_word_separators\>\`

- \|void\| **set_use_custom_word_separators**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_custom_word_separators_enabled**()

If `false`{.docutils .literal}, using :kbd:\`Ctrl + Left\` or
:kbd:\`Ctrl + Right\` (:kbd:\`Cmd + Left\` or :kbd:\`Cmd + Right\` on
macOS) bindings will use the behavior of
:ref:\`use_default_word_separators\<class_TextEdit_property_use_default_word_separators\>\`.
If `true`{.docutils .literal}, it will also stop the caret if a
character within
:ref:\`custom_word_separators\<class_TextEdit_property_custom_word_separators\>\`
is detected. Useful for subword moving. This behavior also will be
applied to the behavior of text selection.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_default_word_separators** =
`true`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_use_default_word_separators\>\`

- \|void\| **set_use_default_word_separators**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_default_word_separators_enabled**()

If `false`{.docutils .literal}, using :kbd:\`Ctrl + Left\` or
:kbd:\`Ctrl + Right\` (:kbd:\`Cmd + Left\` or :kbd:\`Cmd + Right\` on
macOS) bindings will stop moving caret only if a space or punctuation is
detected. If `true`{.docutils .literal}, it will also stop the caret if
a character is part of [`` !"#$%&'()*+,-./:;<=>?@[\]^`{|}~ ``{.docutils
.literal}]{.pre}, the Unicode General Punctuation table, or the Unicode
CJK Punctuation table. Useful for subword moving. This behavior also
will be applied to the behavior of text selection.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **virtual_keyboard_enabled** =
`true`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_virtual_keyboard_enabled\>\`

- \|void\| **set_virtual_keyboard_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_virtual_keyboard_enabled**()

If `true`{.docutils .literal}, the native virtual keyboard is enabled on
platforms that support it.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **virtual_keyboard_show_on_focus** =
`true`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_virtual_keyboard_show_on_focus\>\`

- \|void\| **set_virtual_keyboard_show_on_focus**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_virtual_keyboard_show_on_focus**()

If `true`{.docutils .literal}, the native virtual keyboard is shown on
focus events on platforms that support it.

------------------------------------------------------------------------

:ref:\`LineWrappingMode\<enum_TextEdit_LineWrappingMode\>\`
**wrap_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_property_wrap_mode\>\`

- \|void\| **set_line_wrapping_mode**(value:
  :ref:\`LineWrappingMode\<enum_TextEdit_LineWrappingMode\>\`)
- :ref:\`LineWrappingMode\<enum_TextEdit_LineWrappingMode\>\`
  **get_line_wrapping_mode**()

Sets the line wrapping mode to use.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_backspace**(caret_index: :ref:\`int\<class_int\>\`)
\|virtual\| :ref:\`🔗\<class_TextEdit_private_method__backspace\>\`

Override this method to define what happens when the user presses the
backspace key.

------------------------------------------------------------------------

\|void\| **_copy**(caret_index: :ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_TextEdit_private_method__copy\>\`

Override this method to define what happens when the user performs a
copy operation.

------------------------------------------------------------------------

\|void\| **_cut**(caret_index: :ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_TextEdit_private_method__cut\>\`

Override this method to define what happens when the user performs a cut
operation.

------------------------------------------------------------------------

\|void\| **_handle_unicode_input**(unicode_char:
:ref:\`int\<class_int\>\`, caret_index: :ref:\`int\<class_int\>\`)
\|virtual\|
:ref:\`🔗\<class_TextEdit_private_method__handle_unicode_input\>\`

Override this method to define what happens when the user types in the
provided key `unicode_char`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **_paste**(caret_index: :ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_TextEdit_private_method__paste\>\`

Override this method to define what happens when the user performs a
paste operation.

------------------------------------------------------------------------

\|void\| **_paste_primary_clipboard**(caret_index:
:ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_TextEdit_private_method__paste_primary_clipboard\>\`

Override this method to define what happens when the user performs a
paste operation with middle mouse button.

**Note:** This method is only implemented on Linux.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **add_caret**(line: :ref:\`int\<class_int\>\`,
column: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextEdit_method_add_caret\>\`

Adds a new caret at the given location. Returns the index of the new
caret, or [`-1`{.docutils .literal}](.pre) if the location is invalid.

------------------------------------------------------------------------

\|void\| **add_caret_at_carets**(below: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TextEdit_method_add_caret_at_carets\>\`

Adds an additional caret above or below every caret. If
`below`{.docutils .literal} is `true`{.docutils .literal} the new caret
will be added below and above otherwise.

------------------------------------------------------------------------

\|void\| **add_gutter**(at: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_TextEdit_method_add_gutter\>\`

Register a new gutter to this **TextEdit**. Use `at`{.docutils .literal}
to have a specific gutter order. A value of [`-1`{.docutils
.literal}](.pre) appends the gutter to the right.

------------------------------------------------------------------------

\|void\| **add_selection_for_next_occurrence**()
:ref:\`🔗\<class_TextEdit_method_add_selection_for_next_occurrence\>\`

Adds a selection and a caret for the next occurrence of the current
selection. If there is no active selection, selects word under caret.

------------------------------------------------------------------------

\|void\| **adjust_carets_after_edit**(caret: :ref:\`int\<class_int\>\`,
from_line: :ref:\`int\<class_int\>\`, from_col:
:ref:\`int\<class_int\>\`, to_line: :ref:\`int\<class_int\>\`, to_col:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextEdit_method_adjust_carets_after_edit\>\`

**Deprecated:** No longer necessary since methods now adjust carets
themselves.

This method does nothing.

------------------------------------------------------------------------

\|void\| **adjust_viewport_to_caret**(caret_index:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_TextEdit_method_adjust_viewport_to_caret\>\`

Adjust the viewport so the caret is visible.

------------------------------------------------------------------------

\|void\| **apply_ime**() :ref:\`🔗\<class_TextEdit_method_apply_ime\>\`

Applies text from the [Input Method
Editor](https://en.wikipedia.org/wiki/Input_method){.reference
.external} (IME) to each caret and closes the IME if it is open.

------------------------------------------------------------------------

\|void\| **backspace**(caret_index: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_TextEdit_method_backspace\>\`

Called when the user presses the backspace key. Can be overridden with
:ref:\`_backspace()\<class_TextEdit_private_method__backspace\>\`.

------------------------------------------------------------------------

\|void\| **begin_complex_operation**()
:ref:\`🔗\<class_TextEdit_method_begin_complex_operation\>\`

Starts a multipart edit. All edits will be treated as one action until
:ref:\`end_complex_operation()\<class_TextEdit_method_end_complex_operation\>\`
is called.

------------------------------------------------------------------------

\|void\| **begin_multicaret_edit**()
:ref:\`🔗\<class_TextEdit_method_begin_multicaret_edit\>\`

Starts an edit for multiple carets. The edit must be ended with
:ref:\`end_multicaret_edit()\<class_TextEdit_method_end_multicaret_edit\>\`.
Multicaret edits can be used to edit text at multiple carets and delay
merging the carets until the end, so the caret indexes aren\'t affected
immediately.
:ref:\`begin_multicaret_edit()\<class_TextEdit_method_begin_multicaret_edit\>\`
and
:ref:\`end_multicaret_edit()\<class_TextEdit_method_end_multicaret_edit\>\`
can be nested, and the merge will happen at the last
:ref:\`end_multicaret_edit()\<class_TextEdit_method_end_multicaret_edit\>\`.

``` literal-block

begin_complex_operation()
begin_multicaret_edit()
for i in range(get_caret_count()):
    if multicaret_edit_ignore_caret(i):
        continue
    # Logic here.
end_multicaret_edit()
end_complex_operation()
```

------------------------------------------------------------------------

\|void\| **cancel_ime**()
:ref:\`🔗\<class_TextEdit_method_cancel_ime\>\`

Closes the [Input Method
Editor](https://en.wikipedia.org/wiki/Input_method){.reference
.external} (IME) if it is open. Any text in the IME will be lost.

------------------------------------------------------------------------

\|void\| **center_viewport_to_caret**(caret_index:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_TextEdit_method_center_viewport_to_caret\>\`

Centers the viewport on the line the editing caret is at. This also
resets the
:ref:\`scroll_horizontal\<class_TextEdit_property_scroll_horizontal\>\`
value to `0`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **clear**() :ref:\`🔗\<class_TextEdit_method_clear\>\`

Performs a full reset of **TextEdit**, including undo history.

------------------------------------------------------------------------

\|void\| **clear_undo_history**()
:ref:\`🔗\<class_TextEdit_method_clear_undo_history\>\`

Clears the undo history.

------------------------------------------------------------------------

\|void\| **collapse_carets**(from_line: :ref:\`int\<class_int\>\`,
from_column: :ref:\`int\<class_int\>\`, to_line:
:ref:\`int\<class_int\>\`, to_column: :ref:\`int\<class_int\>\`,
inclusive: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_TextEdit_method_collapse_carets\>\`

Collapse all carets in the given range to the `from_line`{.docutils
.literal} and `from_column`{.docutils .literal} position.

`inclusive`{.docutils .literal} applies to both ends.

If
:ref:\`is_in_mulitcaret_edit()\<class_TextEdit_method_is_in_mulitcaret_edit\>\`
is `true`{.docutils .literal}, carets that are collapsed will be
`true`{.docutils .literal} for
:ref:\`multicaret_edit_ignore_caret()\<class_TextEdit_method_multicaret_edit_ignore_caret\>\`.

:ref:\`merge_overlapping_carets()\<class_TextEdit_method_merge_overlapping_carets\>\`
will be called if any carets were collapsed.

------------------------------------------------------------------------

\|void\| **copy**(caret_index: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_TextEdit_method_copy\>\`

Copies the current text selection. Can be overridden with
:ref:\`_copy()\<class_TextEdit_private_method__copy\>\`.

------------------------------------------------------------------------

\|void\| **cut**(caret_index: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_TextEdit_method_cut\>\`

Cut\'s the current selection. Can be overridden with
:ref:\`_cut()\<class_TextEdit_private_method__cut\>\`.

------------------------------------------------------------------------

\|void\| **delete_selection**(caret_index: :ref:\`int\<class_int\>\` =
-1) :ref:\`🔗\<class_TextEdit_method_delete_selection\>\`

Deletes the selected text.

------------------------------------------------------------------------

\|void\| **deselect**(caret_index: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_TextEdit_method_deselect\>\`

Deselects the current selection.

------------------------------------------------------------------------

\|void\| **end_action**()
:ref:\`🔗\<class_TextEdit_method_end_action\>\`

Marks the end of steps in the current action started with
:ref:\`start_action()\<class_TextEdit_method_start_action\>\`.

------------------------------------------------------------------------

\|void\| **end_complex_operation**()
:ref:\`🔗\<class_TextEdit_method_end_complex_operation\>\`

Ends a multipart edit, started with
:ref:\`begin_complex_operation()\<class_TextEdit_method_begin_complex_operation\>\`.
If called outside a complex operation, the current operation is pushed
onto the undo/redo stack.

------------------------------------------------------------------------

\|void\| **end_multicaret_edit**()
:ref:\`🔗\<class_TextEdit_method_end_multicaret_edit\>\`

Ends an edit for multiple carets, that was started with
:ref:\`begin_multicaret_edit()\<class_TextEdit_method_begin_multicaret_edit\>\`.
If this was the last
:ref:\`end_multicaret_edit()\<class_TextEdit_method_end_multicaret_edit\>\`
and
:ref:\`merge_overlapping_carets()\<class_TextEdit_method_merge_overlapping_carets\>\`
was called, carets will be merged.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_caret_column**(caret_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_caret_column\>\`

Returns the column the editing caret is at.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_caret_count**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_caret_count\>\`

Returns the number of carets in this **TextEdit**.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_caret_draw_pos**(caret_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_caret_draw_pos\>\`

Returns the caret pixel draw position.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**get_caret_index_edit_order**()
:ref:\`🔗\<class_TextEdit_method_get_caret_index_edit_order\>\`

**Deprecated:** Carets no longer need to be edited in any specific
order. If the carets need to be sorted, use
:ref:\`get_sorted_carets()\<class_TextEdit_method_get_sorted_carets\>\`
instead.

Returns a list of caret indexes in their edit order, this done from
bottom to top. Edit order refers to the way actions such as
:ref:\`insert_text_at_caret()\<class_TextEdit_method_insert_text_at_caret\>\`
are applied.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_caret_line**(caret_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_caret_line\>\`

Returns the line the editing caret is on.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_caret_wrap_index**(caret_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_caret_wrap_index\>\`

Returns the wrap index the editing caret is on.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_first_non_whitespace_column**(line:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_first_non_whitespace_column\>\`

Returns the first column containing a non-whitespace character on the
given line. If there is only whitespace, returns the number of
characters.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_first_visible_line**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_first_visible_line\>\`

Returns the first visible line.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_gutter_count**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_gutter_count\>\`

Returns the number of gutters registered.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_gutter_name**(gutter:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_gutter_name\>\`

Returns the name of the gutter at the given index.

------------------------------------------------------------------------

:ref:\`GutterType\<enum_TextEdit_GutterType\>\`
**get_gutter_type**(gutter: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_gutter_type\>\`

Returns the type of the gutter at the given index. Gutters can contain
icons, text, or custom visuals.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_gutter_width**(gutter:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_gutter_width\>\`

Returns the width of the gutter at the given index.

------------------------------------------------------------------------

:ref:\`HScrollBar\<class_HScrollBar\>\` **get_h_scroll_bar**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_h_scroll_bar\>\`

Returns the :ref:\`HScrollBar\<class_HScrollBar\>\` used by
**TextEdit**.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_indent_level**(line:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_indent_level\>\`

Returns the indent level of the given line. This is the number of spaces
and tabs at the beginning of the line, with the tabs taking the tab size
into account (see
:ref:\`get_tab_size()\<class_TextEdit_method_get_tab_size\>\`).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_last_full_visible_line**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_last_full_visible_line\>\`

Returns the last visible line. Use
:ref:\`get_last_full_visible_line_wrap_index()\<class_TextEdit_method_get_last_full_visible_line_wrap_index\>\`
for the wrap index.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_last_full_visible_line_wrap_index**()
\|const\|
:ref:\`🔗\<class_TextEdit_method_get_last_full_visible_line_wrap_index\>\`

Returns the last visible wrap index of the last visible line.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_last_unhidden_line**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_last_unhidden_line\>\`

Returns the last unhidden line in the entire **TextEdit**.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_line**(line:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_line\>\`

Returns the text of a specific line.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_line_background_color**(line:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_line_background_color\>\`

Returns the custom background color of the given line. If no color is
set, returns `Color(0, 0, 0, 0)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **get_line_column_at_pos**(position:
:ref:\`Vector2i\<class_Vector2i\>\`, clamp_line:
:ref:\`bool\<class_bool\>\` = true, clamp_column:
:ref:\`bool\<class_bool\>\` = true) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_line_column_at_pos\>\`

Returns the line and column at the given position. In the returned
vector, `x`{.docutils .literal} is the column and `y`{.docutils
.literal} is the line.

If `clamp_line`{.docutils .literal} is `false`{.docutils .literal} and
`position`{.docutils .literal} is below the last line,
[`Vector2i(-1,`{.docutils .literal}](.pre)` `{.docutils
.literal}[`-1)`{.docutils .literal}](.pre) is returned.

If `clamp_column`{.docutils .literal} is `false`{.docutils .literal} and
`position`{.docutils .literal} is outside the column range of the line,
[`Vector2i(-1,`{.docutils .literal}](.pre)` `{.docutils
.literal}[`-1)`{.docutils .literal}](.pre) is returned.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_line_count**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_line_count\>\`

Returns the number of lines in the text.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_line_gutter_icon**(line:
:ref:\`int\<class_int\>\`, gutter: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_line_gutter_icon\>\`

Returns the icon currently in `gutter`{.docutils .literal} at
`line`{.docutils .literal}. This only works when the gutter type is
:ref:\`GUTTER_TYPE_ICON\<class_TextEdit_constant_GUTTER_TYPE_ICON\>\`
(see
:ref:\`set_gutter_type()\<class_TextEdit_method_set_gutter_type\>\`).

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_line_gutter_item_color**(line:
:ref:\`int\<class_int\>\`, gutter: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_line_gutter_item_color\>\`

Returns the color currently in `gutter`{.docutils .literal} at
`line`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_line_gutter_metadata**(line:
:ref:\`int\<class_int\>\`, gutter: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_line_gutter_metadata\>\`

Returns the metadata currently in `gutter`{.docutils .literal} at
`line`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_line_gutter_text**(line:
:ref:\`int\<class_int\>\`, gutter: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_line_gutter_text\>\`

Returns the text currently in `gutter`{.docutils .literal} at
`line`{.docutils .literal}. This only works when the gutter type is
:ref:\`GUTTER_TYPE_STRING\<class_TextEdit_constant_GUTTER_TYPE_STRING\>\`
(see
:ref:\`set_gutter_type()\<class_TextEdit_method_set_gutter_type\>\`).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_line_height**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_line_height\>\`

Returns the maximum value of the line height among all lines.

**Note:** The return value is influenced by
:ref:\`line_spacing\<class_TextEdit_theme_constant_line_spacing\>\` and
:ref:\`font_size\<class_TextEdit_theme_font_size_font_size\>\`. And it
will not be less than `1`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]
**get_line_ranges_from_carets**(only_selections:
:ref:\`bool\<class_bool\>\` = false, merge_adjacent:
:ref:\`bool\<class_bool\>\` = true) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_line_ranges_from_carets\>\`

Returns an :ref:\`Array\<class_Array\>\` of line ranges where
`x`{.docutils .literal} is the first line and `y`{.docutils .literal} is
the last line. All lines within these ranges will have a caret on them
or be part of a selection. Each line will only be part of one line
range, even if it has multiple carets on it.

If a selection\'s end column
(:ref:\`get_selection_to_column()\<class_TextEdit_method_get_selection_to_column\>\`)
is at column `0`{.docutils .literal}, that line will not be included. If
a selection begins on the line after another selection ends and
`merge_adjacent`{.docutils .literal} is `true`{.docutils .literal}, or
they begin and end on the same line, one line range will include both
selections.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_line_width**(line:
:ref:\`int\<class_int\>\`, wrap_index: :ref:\`int\<class_int\>\` = -1)
\|const\| :ref:\`🔗\<class_TextEdit_method_get_line_width\>\`

Returns the width in pixels of the `wrap_index`{.docutils .literal} on
`line`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_line_with_ime**(line:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_line_with_ime\>\`

Returns line text as it is currently displayed, including IME
composition string.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_line_wrap_count**(line:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_line_wrap_count\>\`

Returns the number of times the given line is wrapped.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_line_wrap_index_at_column**(line:
:ref:\`int\<class_int\>\`, column: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_line_wrap_index_at_column\>\`

Returns the wrap index of the given column on the given line. This
ranges from `0`{.docutils .literal} to
:ref:\`get_line_wrap_count()\<class_TextEdit_method_get_line_wrap_count\>\`.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_line_wrapped_text**(line: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_line_wrapped_text\>\`

Returns an array of :ref:\`String\<class_String\>\`s representing each
wrapped index.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_local_mouse_pos**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_local_mouse_pos\>\`

Returns the local mouse position adjusted for the text direction.

------------------------------------------------------------------------

:ref:\`PopupMenu\<class_PopupMenu\>\` **get_menu**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_menu\>\`

Returns the :ref:\`PopupMenu\<class_PopupMenu\>\` of this **TextEdit**.
By default, this menu is displayed when right-clicking on the
**TextEdit**.

You can add custom menu items or remove standard ones. Make sure your
IDs don\'t conflict with the standard ones (see
:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\`). For example:

**Warning:** This is a required internal node, removing and freeing it
may cause a crash. If you wish to hide it or any of its children, use
their :ref:\`Window.visible\<class_Window_property_visible\>\` property.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_minimap_line_at_pos**(position:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_minimap_line_at_pos\>\`

Returns the equivalent minimap line at `position`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_minimap_visible_lines**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_minimap_visible_lines\>\`

Returns the number of lines that may be drawn on the minimap.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_next_composite_character_column**(line:
:ref:\`int\<class_int\>\`, column: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_next_composite_character_column\>\`

Returns the correct column at the end of a composite character like ❤️‍🩹
(mending heart; Unicode: `U+2764 U+FE0F U+200D U+1FA79`{.docutils
.literal}) which is comprised of more than one Unicode code point, if
the caret is at the start of the composite character. Also returns the
correct column with the caret at mid grapheme and for non-composite
characters.

**Note:** To check at caret location use
[`get_next_composite_character_column(get_caret_line(),`{.docutils
.literal}](.pre)` `{.docutils .literal}[`get_caret_column())`{.docutils
.literal}](.pre)

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\`
**get_next_visible_line_index_offset_from**(line:
:ref:\`int\<class_int\>\`, wrap_index: :ref:\`int\<class_int\>\`,
visible_amount: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_next_visible_line_index_offset_from\>\`

Similar to
:ref:\`get_next_visible_line_offset_from()\<class_TextEdit_method_get_next_visible_line_offset_from\>\`,
but takes into account the line wrap indexes. In the returned vector,
`x`{.docutils .literal} is the line, `y`{.docutils .literal} is the wrap
index.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_next_visible_line_offset_from**(line:
:ref:\`int\<class_int\>\`, visible_amount: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_TextEdit_method_get_next_visible_line_offset_from\>\`

Returns the count to the next visible line from `line`{.docutils
.literal} to `line + visible_amount`{.docutils .literal}. Can also count
backwards. For example if a **TextEdit** has 5 lines with lines 2 and 3
hidden, calling this with `line = 1, visible_amount = 1`{.docutils
.literal} would return 3.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **get_pos_at_line_column**(line:
:ref:\`int\<class_int\>\`, column: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_pos_at_line_column\>\`

Returns the local position for the given `line`{.docutils .literal} and
`column`{.docutils .literal}. If `x`{.docutils .literal} or
`y`{.docutils .literal} of the returned vector equal [`-1`{.docutils
.literal}](.pre), the position is outside of the viewable area of the
control.

**Note:** The Y position corresponds to the bottom side of the line. Use
:ref:\`get_rect_at_line_column()\<class_TextEdit_method_get_rect_at_line_column\>\`
to get the top side position.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**get_previous_composite_character_column**(line:
:ref:\`int\<class_int\>\`, column: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_previous_composite_character_column\>\`

Returns the correct column at the start of a composite character like ❤️‍🩹
(mending heart; Unicode: `U+2764 U+FE0F U+200D U+1FA79`{.docutils
.literal}) which is comprised of more than one Unicode code point, if
the caret is at the end of the composite character. Also returns the
correct column with the caret at mid grapheme and for non-composite
characters.

**Note:** To check at caret location use
[`get_previous_composite_character_column(get_caret_line(),`{.docutils
.literal}](.pre)` `{.docutils .literal}[`get_caret_column())`{.docutils
.literal}](.pre)

------------------------------------------------------------------------

:ref:\`Rect2i\<class_Rect2i\>\` **get_rect_at_line_column**(line:
:ref:\`int\<class_int\>\`, column: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_rect_at_line_column\>\`

Returns the local position and size for the grapheme at the given
`line`{.docutils .literal} and `column`{.docutils .literal}. If
`x`{.docutils .literal} or `y`{.docutils .literal} position of the
returned rect equal [`-1`{.docutils .literal}](.pre), the position is
outside of the viewable area of the control.

**Note:** The Y position of the returned rect corresponds to the top
side of the line, unlike
:ref:\`get_pos_at_line_column()\<class_TextEdit_method_get_pos_at_line_column\>\`
which returns the bottom side.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_saved_version**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_saved_version\>\`

Returns the last tagged saved version from
:ref:\`tag_saved_version()\<class_TextEdit_method_tag_saved_version\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_scroll_pos_for_line**(line:
:ref:\`int\<class_int\>\`, wrap_index: :ref:\`int\<class_int\>\` = 0)
\|const\| :ref:\`🔗\<class_TextEdit_method_get_scroll_pos_for_line\>\`

Returns the scroll position for `wrap_index`{.docutils .literal} of
`line`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_selected_text**(caret_index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_TextEdit_method_get_selected_text\>\`

Returns the text inside the selection of a caret, or all the carets if
`caret_index`{.docutils .literal} is its default value [`-1`{.docutils
.literal}](.pre).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_selection_at_line_column**(line:
:ref:\`int\<class_int\>\`, column: :ref:\`int\<class_int\>\`,
include_edges: :ref:\`bool\<class_bool\>\` = true, only_selections:
:ref:\`bool\<class_bool\>\` = true) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_selection_at_line_column\>\`

Returns the caret index of the selection at the given `line`{.docutils
.literal} and `column`{.docutils .literal}, or [`-1`{.docutils
.literal}](.pre) if there is none.

If `include_edges`{.docutils .literal} is `false`{.docutils .literal},
the position must be inside the selection and not at either end. If
`only_selections`{.docutils .literal} is `false`{.docutils .literal},
carets without a selection will also be considered.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_selection_column**(caret_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_selection_column\>\`

**Deprecated:** Use
:ref:\`get_selection_origin_column()\<class_TextEdit_method_get_selection_origin_column\>\`
instead.

Returns the original start column of the selection.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_selection_from_column**(caret_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_selection_from_column\>\`

Returns the selection begin column. Returns the caret column if there is
no selection.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_selection_from_line**(caret_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_selection_from_line\>\`

Returns the selection begin line. Returns the caret line if there is no
selection.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_selection_line**(caret_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_selection_line\>\`

**Deprecated:** Use
:ref:\`get_selection_origin_line()\<class_TextEdit_method_get_selection_origin_line\>\`
instead.

Returns the original start line of the selection.

------------------------------------------------------------------------

:ref:\`SelectionMode\<enum_TextEdit_SelectionMode\>\`
**get_selection_mode**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_selection_mode\>\`

Returns the current selection mode.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_selection_origin_column**(caret_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_selection_origin_column\>\`

Returns the origin column of the selection. This is the opposite end
from the caret.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_selection_origin_line**(caret_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_selection_origin_line\>\`

Returns the origin line of the selection. This is the opposite end from
the caret.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_selection_to_column**(caret_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_selection_to_column\>\`

Returns the selection end column. Returns the caret column if there is
no selection.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_selection_to_line**(caret_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_selection_to_line\>\`

Returns the selection end line. Returns the caret line if there is no
selection.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**get_sorted_carets**(include_ignored_carets:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_sorted_carets\>\`

Returns the carets sorted by selection beginning from lowest line and
column to highest (from top to bottom of text).

If `include_ignored_carets`{.docutils .literal} is `false`{.docutils
.literal}, carets from
:ref:\`multicaret_edit_ignore_caret()\<class_TextEdit_method_multicaret_edit_ignore_caret\>\`
will be ignored.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_tab_size**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_tab_size\>\`

Returns the **TextEdit**\'s\' tab size.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_total_gutter_width**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_total_gutter_width\>\`

Returns the total width of all gutters and internal padding.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_total_visible_line_count**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_total_visible_line_count\>\`

Returns the total number of lines in the text. This includes wrapped
lines and excludes folded lines. If
:ref:\`wrap_mode\<class_TextEdit_property_wrap_mode\>\` is set to
:ref:\`LINE_WRAPPING_NONE\<class_TextEdit_constant_LINE_WRAPPING_NONE\>\`
and no lines are folded (see
:ref:\`CodeEdit.is_line_folded()\<class_CodeEdit_method_is_line_folded\>\`)
then this is equivalent to
:ref:\`get_line_count()\<class_TextEdit_method_get_line_count\>\`. See
:ref:\`get_visible_line_count_in_range()\<class_TextEdit_method_get_visible_line_count_in_range\>\`
for a limited range of lines.

------------------------------------------------------------------------

:ref:\`VScrollBar\<class_VScrollBar\>\` **get_v_scroll_bar**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_v_scroll_bar\>\`

Returns the :ref:\`VScrollBar\<class_VScrollBar\>\` of the **TextEdit**.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_version**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_version\>\`

Returns the current version of the **TextEdit**. The version is a count
of recorded operations by the undo/redo history.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_visible_line_count**() \|const\|
:ref:\`🔗\<class_TextEdit_method_get_visible_line_count\>\`

Returns the number of lines that can visually fit, rounded down, based
on this control\'s height.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_visible_line_count_in_range**(from_line:
:ref:\`int\<class_int\>\`, to_line: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_visible_line_count_in_range\>\`

Returns the total number of lines between `from_line`{.docutils
.literal} and `to_line`{.docutils .literal} (inclusive) in the text.
This includes wrapped lines and excludes folded lines. If the range
covers all lines it is equivalent to
:ref:\`get_total_visible_line_count()\<class_TextEdit_method_get_total_visible_line_count\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_word_at_pos**(position:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_word_at_pos\>\`

Returns the word at `position`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_word_under_caret**(caret_index:
:ref:\`int\<class_int\>\` = -1) \|const\|
:ref:\`🔗\<class_TextEdit_method_get_word_under_caret\>\`

Returns a :ref:\`String\<class_String\>\` text with the word under the
caret\'s location.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_ime_text**() \|const\|
:ref:\`🔗\<class_TextEdit_method_has_ime_text\>\`

Returns `true`{.docutils .literal} if the user has text in the [Input
Method Editor](https://en.wikipedia.org/wiki/Input_method){.reference
.external} (IME).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_redo**() \|const\|
:ref:\`🔗\<class_TextEdit_method_has_redo\>\`

Returns `true`{.docutils .literal} if a \"redo\" action is available.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_selection**(caret_index:
:ref:\`int\<class_int\>\` = -1) \|const\|
:ref:\`🔗\<class_TextEdit_method_has_selection\>\`

Returns `true`{.docutils .literal} if the user has selected text.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_undo**() \|const\|
:ref:\`🔗\<class_TextEdit_method_has_undo\>\`

Returns `true`{.docutils .literal} if an \"undo\" action is available.

------------------------------------------------------------------------

\|void\| **insert_line_at**(line: :ref:\`int\<class_int\>\`, text:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TextEdit_method_insert_line_at\>\`

Inserts a new line with `text`{.docutils .literal} at `line`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **insert_text**(text: :ref:\`String\<class_String\>\`, line:
:ref:\`int\<class_int\>\`, column: :ref:\`int\<class_int\>\`,
before_selection_begin: :ref:\`bool\<class_bool\>\` = true,
before_selection_end: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_TextEdit_method_insert_text\>\`

Inserts the `text`{.docutils .literal} at `line`{.docutils .literal} and
`column`{.docutils .literal}.

If `before_selection_begin`{.docutils .literal} is `true`{.docutils
.literal}, carets and selections that begin at `line`{.docutils
.literal} and `column`{.docutils .literal} will moved to the end of the
inserted text, along with all carets after it.

If `before_selection_end`{.docutils .literal} is `true`{.docutils
.literal}, selections that end at `line`{.docutils .literal} and
`column`{.docutils .literal} will be extended to the end of the inserted
text. These parameters can be used to insert text inside of or outside
of selections.

------------------------------------------------------------------------

\|void\| **insert_text_at_caret**(text: :ref:\`String\<class_String\>\`,
caret_index: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_TextEdit_method_insert_text_at_caret\>\`

Insert the specified text at the caret position.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**is_caret_after_selection_origin**(caret_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_TextEdit_method_is_caret_after_selection_origin\>\`

Returns `true`{.docutils .literal} if the caret of the selection is
after the selection origin. This can be used to determine the direction
of the selection.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_caret_visible**(caret_index:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_TextEdit_method_is_caret_visible\>\`

Returns `true`{.docutils .literal} if the caret is visible,
`false`{.docutils .literal} otherwise. A caret will be considered hidden
if it is outside the scrollable area when scrolling is enabled.

**Note:**
:ref:\`is_caret_visible()\<class_TextEdit_method_is_caret_visible\>\`
does not account for a caret being off-screen if it is still within the
scrollable area. It will return `true`{.docutils .literal} even if the
caret is off-screen as long as it meets **TextEdit**\'s own conditions
for being visible. This includes uses of
:ref:\`scroll_fit_content_width\<class_TextEdit_property_scroll_fit_content_width\>\`
and
:ref:\`scroll_fit_content_height\<class_TextEdit_property_scroll_fit_content_height\>\`
that cause the **TextEdit** to expand beyond the viewport\'s bounds.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_dragging_cursor**() \|const\|
:ref:\`🔗\<class_TextEdit_method_is_dragging_cursor\>\`

Returns `true`{.docutils .literal} if the user is dragging their mouse
for scrolling, selecting, or text dragging.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_gutter_clickable**(gutter:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_is_gutter_clickable\>\`

Returns `true`{.docutils .literal} if the gutter at the given index is
clickable. See
:ref:\`set_gutter_clickable()\<class_TextEdit_method_set_gutter_clickable\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_gutter_drawn**(gutter:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_is_gutter_drawn\>\`

Returns `true`{.docutils .literal} if the gutter at the given index is
currently drawn. See
:ref:\`set_gutter_draw()\<class_TextEdit_method_set_gutter_draw\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_gutter_overwritable**(gutter:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_is_gutter_overwritable\>\`

Returns `true`{.docutils .literal} if the gutter at the given index is
overwritable. See
:ref:\`set_gutter_overwritable()\<class_TextEdit_method_set_gutter_overwritable\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_in_mulitcaret_edit**() \|const\|
:ref:\`🔗\<class_TextEdit_method_is_in_mulitcaret_edit\>\`

Returns `true`{.docutils .literal} if a
:ref:\`begin_multicaret_edit()\<class_TextEdit_method_begin_multicaret_edit\>\`
has been called and
:ref:\`end_multicaret_edit()\<class_TextEdit_method_end_multicaret_edit\>\`
has not yet been called.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_line_gutter_clickable**(line:
:ref:\`int\<class_int\>\`, gutter: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_is_line_gutter_clickable\>\`

Returns `true`{.docutils .literal} if the gutter at the given index on
the given line is clickable. See
:ref:\`set_line_gutter_clickable()\<class_TextEdit_method_set_line_gutter_clickable\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_line_wrapped**(line:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_is_line_wrapped\>\`

Returns if the given line is wrapped.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_menu_visible**() \|const\|
:ref:\`🔗\<class_TextEdit_method_is_menu_visible\>\`

Returns `true`{.docutils .literal} if the menu is visible. Use this
instead of [`get_menu().visible`{.docutils .literal}](.pre) to improve
performance (so the creation of the menu is avoided). See
:ref:\`get_menu()\<class_TextEdit_method_get_menu\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_mouse_over_selection**(edges:
:ref:\`bool\<class_bool\>\`, caret_index: :ref:\`int\<class_int\>\` =
-1) \|const\|
:ref:\`🔗\<class_TextEdit_method_is_mouse_over_selection\>\`

Returns `true`{.docutils .literal} if the mouse is over a selection. If
`edges`{.docutils .literal} is `true`{.docutils .literal}, the edges are
considered part of the selection.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_overtype_mode_enabled**() \|const\|
:ref:\`🔗\<class_TextEdit_method_is_overtype_mode_enabled\>\`

Returns `true`{.docutils .literal} if overtype mode is enabled. See
:ref:\`set_overtype_mode_enabled()\<class_TextEdit_method_set_overtype_mode_enabled\>\`.

------------------------------------------------------------------------

\|void\| **menu_option**(option: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextEdit_method_menu_option\>\`

Executes a given action as defined in the
:ref:\`MenuItems\<enum_TextEdit_MenuItems\>\` enum.

------------------------------------------------------------------------

\|void\| **merge_gutters**(from_line: :ref:\`int\<class_int\>\`,
to_line: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextEdit_method_merge_gutters\>\`

Merge the gutters from `from_line`{.docutils .literal} into
`to_line`{.docutils .literal}. Only overwritable gutters will be copied.
See
:ref:\`set_gutter_overwritable()\<class_TextEdit_method_set_gutter_overwritable\>\`.

------------------------------------------------------------------------

\|void\| **merge_overlapping_carets**()
:ref:\`🔗\<class_TextEdit_method_merge_overlapping_carets\>\`

Merges any overlapping carets. Will favor the newest caret, or the caret
with a selection.

If
:ref:\`is_in_mulitcaret_edit()\<class_TextEdit_method_is_in_mulitcaret_edit\>\`
is `true`{.docutils .literal}, the merge will be queued to happen at the
end of the multicaret edit. See
:ref:\`begin_multicaret_edit()\<class_TextEdit_method_begin_multicaret_edit\>\`
and
:ref:\`end_multicaret_edit()\<class_TextEdit_method_end_multicaret_edit\>\`.

**Note:** This is not called when a caret changes position but after
certain actions, so it is possible to get into a state where carets
overlap.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**multicaret_edit_ignore_caret**(caret_index: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_TextEdit_method_multicaret_edit_ignore_caret\>\`

Returns `true`{.docutils .literal} if the given `caret_index`{.docutils
.literal} should be ignored as part of a multicaret edit. See
:ref:\`begin_multicaret_edit()\<class_TextEdit_method_begin_multicaret_edit\>\`
and
:ref:\`end_multicaret_edit()\<class_TextEdit_method_end_multicaret_edit\>\`.
Carets that should be ignored are ones that were part of removed text
and will likely be merged at the end of the edit, or carets that were
added during the edit.

It is recommended to `continue`{.docutils .literal} within a loop
iterating on multiple carets if a caret should be ignored.

------------------------------------------------------------------------

\|void\| **paste**(caret_index: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_TextEdit_method_paste\>\`

Paste at the current location. Can be overridden with
:ref:\`_paste()\<class_TextEdit_private_method__paste\>\`.

------------------------------------------------------------------------

\|void\| **paste_primary_clipboard**(caret_index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_TextEdit_method_paste_primary_clipboard\>\`

Pastes the primary clipboard.

------------------------------------------------------------------------

\|void\| **redo**() :ref:\`🔗\<class_TextEdit_method_redo\>\`

Perform redo operation.

------------------------------------------------------------------------

\|void\| **remove_caret**(caret: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextEdit_method_remove_caret\>\`

Removes the given caret index.

**Note:** This can result in adjustment of all other caret indices.

------------------------------------------------------------------------

\|void\| **remove_gutter**(gutter: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextEdit_method_remove_gutter\>\`

Removes the gutter at the given index.

------------------------------------------------------------------------

\|void\| **remove_line_at**(line: :ref:\`int\<class_int\>\`,
move_carets_down: :ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_TextEdit_method_remove_line_at\>\`

Removes the line of text at `line`{.docutils .literal}. Carets on this
line will attempt to match their previous visual x position.

If `move_carets_down`{.docutils .literal} is `true`{.docutils .literal}
carets will move to the next line down, otherwise carets will move up.

------------------------------------------------------------------------

\|void\| **remove_secondary_carets**()
:ref:\`🔗\<class_TextEdit_method_remove_secondary_carets\>\`

Removes all additional carets.

------------------------------------------------------------------------

\|void\| **remove_text**(from_line: :ref:\`int\<class_int\>\`,
from_column: :ref:\`int\<class_int\>\`, to_line:
:ref:\`int\<class_int\>\`, to_column: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextEdit_method_remove_text\>\`

Removes text between the given positions.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **search**(text:
:ref:\`String\<class_String\>\`, flags: :ref:\`int\<class_int\>\`,
from_line: :ref:\`int\<class_int\>\`, from_column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TextEdit_method_search\>\`

Perform a search inside the text. Search flags can be specified in the
:ref:\`SearchFlags\<enum_TextEdit_SearchFlags\>\` enum.

In the returned vector, `x`{.docutils .literal} is the column,
`y`{.docutils .literal} is the line. If no results are found, both are
equal to [`-1`{.docutils .literal}](.pre).

------------------------------------------------------------------------

\|void\| **select**(origin_line: :ref:\`int\<class_int\>\`,
origin_column: :ref:\`int\<class_int\>\`, caret_line:
:ref:\`int\<class_int\>\`, caret_column: :ref:\`int\<class_int\>\`,
caret_index: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_TextEdit_method_select\>\`

Selects text from `origin_line`{.docutils .literal} and
`origin_column`{.docutils .literal} to `caret_line`{.docutils .literal}
and `caret_column`{.docutils .literal} for the given
`caret_index`{.docutils .literal}. This moves the selection origin and
the caret. If the positions are the same, the selection will be
deselected.

If
:ref:\`selecting_enabled\<class_TextEdit_property_selecting_enabled\>\`
is `false`{.docutils .literal}, no selection will occur.

**Note:** If supporting multiple carets this will not check for any
overlap. See
:ref:\`merge_overlapping_carets()\<class_TextEdit_method_merge_overlapping_carets\>\`.

------------------------------------------------------------------------

\|void\| **select_all**()
:ref:\`🔗\<class_TextEdit_method_select_all\>\`

Select all the text.

If
:ref:\`selecting_enabled\<class_TextEdit_property_selecting_enabled\>\`
is `false`{.docutils .literal}, no selection will occur.

------------------------------------------------------------------------

\|void\| **select_word_under_caret**(caret_index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_TextEdit_method_select_word_under_caret\>\`

Selects the word under the caret.

------------------------------------------------------------------------

\|void\| **set_caret_column**(column: :ref:\`int\<class_int\>\`,
adjust_viewport: :ref:\`bool\<class_bool\>\` = true, caret_index:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_TextEdit_method_set_caret_column\>\`

Moves the caret to the specified `column`{.docutils .literal} index.

If `adjust_viewport`{.docutils .literal} is `true`{.docutils .literal},
the viewport will center at the caret position after the move occurs.

**Note:** If supporting multiple carets this will not check for any
overlap. See
:ref:\`merge_overlapping_carets()\<class_TextEdit_method_merge_overlapping_carets\>\`.

------------------------------------------------------------------------

\|void\| **set_caret_line**(line: :ref:\`int\<class_int\>\`,
adjust_viewport: :ref:\`bool\<class_bool\>\` = true, can_be_hidden:
:ref:\`bool\<class_bool\>\` = true, wrap_index:
:ref:\`int\<class_int\>\` = 0, caret_index: :ref:\`int\<class_int\>\` =
0) :ref:\`🔗\<class_TextEdit_method_set_caret_line\>\`

Moves the caret to the specified `line`{.docutils .literal} index. The
caret column will be moved to the same visual position it was at the
last time
:ref:\`set_caret_column()\<class_TextEdit_method_set_caret_column\>\`
was called, or clamped to the end of the line.

If `adjust_viewport`{.docutils .literal} is `true`{.docutils .literal},
the viewport will center at the caret position after the move occurs.

If `can_be_hidden`{.docutils .literal} is `true`{.docutils .literal},
the specified `line`{.docutils .literal} can be hidden.

If `wrap_index`{.docutils .literal} is [`-1`{.docutils .literal}](.pre),
the caret column will be clamped to the `line`{.docutils .literal}\'s
length. If `wrap_index`{.docutils .literal} is greater than
[`-1`{.docutils .literal}](.pre), the column will be moved to attempt to
match the visual x position on the line\'s `wrap_index`{.docutils
.literal} to the position from the last time
:ref:\`set_caret_column()\<class_TextEdit_method_set_caret_column\>\`
was called.

**Note:** If supporting multiple carets this will not check for any
overlap. See
:ref:\`merge_overlapping_carets()\<class_TextEdit_method_merge_overlapping_carets\>\`.

------------------------------------------------------------------------

\|void\| **set_gutter_clickable**(gutter: :ref:\`int\<class_int\>\`,
clickable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TextEdit_method_set_gutter_clickable\>\`

If `true`{.docutils .literal}, the mouse cursor will change to a
pointing hand
(:ref:\`Control.CURSOR_POINTING_HAND\<class_Control_constant_CURSOR_POINTING_HAND\>\`)
when hovering over the gutter at the given index. See
:ref:\`is_gutter_clickable()\<class_TextEdit_method_is_gutter_clickable\>\`
and
:ref:\`set_line_gutter_clickable()\<class_TextEdit_method_set_line_gutter_clickable\>\`.

------------------------------------------------------------------------

\|void\| **set_gutter_custom_draw**(column: :ref:\`int\<class_int\>\`,
draw_callback: :ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_TextEdit_method_set_gutter_custom_draw\>\`

Set a custom draw callback for the gutter at the given index.
`draw_callback`{.docutils .literal} must take the following arguments: A
line index :ref:\`int\<class_int\>\`, a gutter index
:ref:\`int\<class_int\>\`, and an area :ref:\`Rect2\<class_Rect2\>\`.
This callback only works when the gutter type is
:ref:\`GUTTER_TYPE_CUSTOM\<class_TextEdit_constant_GUTTER_TYPE_CUSTOM\>\`
(see
:ref:\`set_gutter_type()\<class_TextEdit_method_set_gutter_type\>\`).

------------------------------------------------------------------------

\|void\| **set_gutter_draw**(gutter: :ref:\`int\<class_int\>\`, draw:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TextEdit_method_set_gutter_draw\>\`

If `true`{.docutils .literal}, the gutter at the given index is drawn.
The gutter type
(:ref:\`set_gutter_type()\<class_TextEdit_method_set_gutter_type\>\`)
determines how it is drawn. See
:ref:\`is_gutter_drawn()\<class_TextEdit_method_is_gutter_drawn\>\`.

------------------------------------------------------------------------

\|void\| **set_gutter_name**(gutter: :ref:\`int\<class_int\>\`, name:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TextEdit_method_set_gutter_name\>\`

Sets the name of the gutter at the given index.

------------------------------------------------------------------------

\|void\| **set_gutter_overwritable**(gutter: :ref:\`int\<class_int\>\`,
overwritable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TextEdit_method_set_gutter_overwritable\>\`

If `true`{.docutils .literal}, the line data of the gutter at the given
index can be overridden when using
:ref:\`merge_gutters()\<class_TextEdit_method_merge_gutters\>\`. See
:ref:\`is_gutter_overwritable()\<class_TextEdit_method_is_gutter_overwritable\>\`.

------------------------------------------------------------------------

\|void\| **set_gutter_type**(gutter: :ref:\`int\<class_int\>\`, type:
:ref:\`GutterType\<enum_TextEdit_GutterType\>\`)
:ref:\`🔗\<class_TextEdit_method_set_gutter_type\>\`

Sets the type of gutter at the given index. Gutters can contain icons,
text, or custom visuals.

------------------------------------------------------------------------

\|void\| **set_gutter_width**(gutter: :ref:\`int\<class_int\>\`, width:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextEdit_method_set_gutter_width\>\`

Set the width of the gutter at the given index.

------------------------------------------------------------------------

\|void\| **set_line**(line: :ref:\`int\<class_int\>\`, new_text:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TextEdit_method_set_line\>\`

Sets the text for a specific `line`{.docutils .literal}.

Carets on the line will attempt to keep their visual x position.

------------------------------------------------------------------------

\|void\| **set_line_as_center_visible**(line: :ref:\`int\<class_int\>\`,
wrap_index: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_TextEdit_method_set_line_as_center_visible\>\`

Positions the `wrap_index`{.docutils .literal} of `line`{.docutils
.literal} at the center of the viewport.

------------------------------------------------------------------------

\|void\| **set_line_as_first_visible**(line: :ref:\`int\<class_int\>\`,
wrap_index: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_TextEdit_method_set_line_as_first_visible\>\`

Positions the `wrap_index`{.docutils .literal} of `line`{.docutils
.literal} at the top of the viewport.

------------------------------------------------------------------------

\|void\| **set_line_as_last_visible**(line: :ref:\`int\<class_int\>\`,
wrap_index: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_TextEdit_method_set_line_as_last_visible\>\`

Positions the `wrap_index`{.docutils .literal} of `line`{.docutils
.literal} at the bottom of the viewport.

------------------------------------------------------------------------

\|void\| **set_line_background_color**(line: :ref:\`int\<class_int\>\`,
color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_TextEdit_method_set_line_background_color\>\`

Sets the custom background color of the given line. If transparent, this
color is applied on top of the default background color (See
:ref:\`background_color\<class_TextEdit_theme_color_background_color\>\`).
If set to `Color(0, 0, 0, 0)`{.docutils .literal}, no additional color
is applied.

------------------------------------------------------------------------

\|void\| **set_line_gutter_clickable**(line: :ref:\`int\<class_int\>\`,
gutter: :ref:\`int\<class_int\>\`, clickable:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TextEdit_method_set_line_gutter_clickable\>\`

If `clickable`{.docutils .literal} is `true`{.docutils .literal}, makes
the `gutter`{.docutils .literal} on the given `line`{.docutils .literal}
clickable. This is like
:ref:\`set_gutter_clickable()\<class_TextEdit_method_set_gutter_clickable\>\`,
but for a single line. If
:ref:\`is_gutter_clickable()\<class_TextEdit_method_is_gutter_clickable\>\`
is `true`{.docutils .literal}, this will not have any effect. See
:ref:\`is_line_gutter_clickable()\<class_TextEdit_method_is_line_gutter_clickable\>\`
and :ref:\`gutter_clicked\<class_TextEdit_signal_gutter_clicked\>\`.

------------------------------------------------------------------------

\|void\| **set_line_gutter_icon**(line: :ref:\`int\<class_int\>\`,
gutter: :ref:\`int\<class_int\>\`, icon:
:ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_TextEdit_method_set_line_gutter_icon\>\`

Sets the icon for `gutter`{.docutils .literal} on `line`{.docutils
.literal} to `icon`{.docutils .literal}. This only works when the gutter
type is
:ref:\`GUTTER_TYPE_ICON\<class_TextEdit_constant_GUTTER_TYPE_ICON\>\`
(see
:ref:\`set_gutter_type()\<class_TextEdit_method_set_gutter_type\>\`).

------------------------------------------------------------------------

\|void\| **set_line_gutter_item_color**(line: :ref:\`int\<class_int\>\`,
gutter: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_TextEdit_method_set_line_gutter_item_color\>\`

Sets the color for `gutter`{.docutils .literal} on `line`{.docutils
.literal} to `color`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_line_gutter_metadata**(line: :ref:\`int\<class_int\>\`,
gutter: :ref:\`int\<class_int\>\`, metadata:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_TextEdit_method_set_line_gutter_metadata\>\`

Sets the metadata for `gutter`{.docutils .literal} on `line`{.docutils
.literal} to `metadata`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_line_gutter_text**(line: :ref:\`int\<class_int\>\`,
gutter: :ref:\`int\<class_int\>\`, text:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TextEdit_method_set_line_gutter_text\>\`

Sets the text for `gutter`{.docutils .literal} on `line`{.docutils
.literal} to `text`{.docutils .literal}. This only works when the gutter
type is
:ref:\`GUTTER_TYPE_STRING\<class_TextEdit_constant_GUTTER_TYPE_STRING\>\`
(see
:ref:\`set_gutter_type()\<class_TextEdit_method_set_gutter_type\>\`).

------------------------------------------------------------------------

\|void\| **set_overtype_mode_enabled**(enabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TextEdit_method_set_overtype_mode_enabled\>\`

If `true`{.docutils .literal}, enables overtype mode. In this mode,
typing overrides existing text instead of inserting text. The
:ref:\`ProjectSettings.input/ui_text_toggle_insert_mode\<class_ProjectSettings_property_input/ui_text_toggle_insert_mode\>\`
action toggles overtype mode. See
:ref:\`is_overtype_mode_enabled()\<class_TextEdit_method_is_overtype_mode_enabled\>\`.

------------------------------------------------------------------------

\|void\| **set_search_flags**(flags: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextEdit_method_set_search_flags\>\`

Sets the search `flags`{.docutils .literal}. This is used with
:ref:\`set_search_text()\<class_TextEdit_method_set_search_text\>\` to
highlight occurrences of the searched text. Search flags can be
specified from the :ref:\`SearchFlags\<enum_TextEdit_SearchFlags\>\`
enum.

------------------------------------------------------------------------

\|void\| **set_search_text**(search_text:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TextEdit_method_set_search_text\>\`

Sets the search text. See
:ref:\`set_search_flags()\<class_TextEdit_method_set_search_flags\>\`.

------------------------------------------------------------------------

\|void\| **set_selection_mode**(mode:
:ref:\`SelectionMode\<enum_TextEdit_SelectionMode\>\`)
:ref:\`🔗\<class_TextEdit_method_set_selection_mode\>\`

Sets the current selection mode.

------------------------------------------------------------------------

\|void\| **set_selection_origin_column**(column:
:ref:\`int\<class_int\>\`, caret_index: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_TextEdit_method_set_selection_origin_column\>\`

Sets the selection origin column to the `column`{.docutils .literal} for
the given `caret_index`{.docutils .literal}. If the selection origin is
moved to the caret position, the selection will deselect.

------------------------------------------------------------------------

\|void\| **set_selection_origin_line**(line: :ref:\`int\<class_int\>\`,
can_be_hidden: :ref:\`bool\<class_bool\>\` = true, wrap_index:
:ref:\`int\<class_int\>\` = -1, caret_index: :ref:\`int\<class_int\>\` =
0) :ref:\`🔗\<class_TextEdit_method_set_selection_origin_line\>\`

Sets the selection origin line to the `line`{.docutils .literal} for the
given `caret_index`{.docutils .literal}. If the selection origin is
moved to the caret position, the selection will deselect.

If `can_be_hidden`{.docutils .literal} is `false`{.docutils .literal},
The line will be set to the nearest unhidden line below or above.

If `wrap_index`{.docutils .literal} is [`-1`{.docutils .literal}](.pre),
the selection origin column will be clamped to the `line`{.docutils
.literal}\'s length. If `wrap_index`{.docutils .literal} is greater than
[`-1`{.docutils .literal}](.pre), the column will be moved to attempt to
match the visual x position on the line\'s `wrap_index`{.docutils
.literal} to the position from the last time
:ref:\`set_selection_origin_column()\<class_TextEdit_method_set_selection_origin_column\>\`
or :ref:\`select()\<class_TextEdit_method_select\>\` was called.

------------------------------------------------------------------------

\|void\| **set_tab_size**(size: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextEdit_method_set_tab_size\>\`

Sets the tab size for the **TextEdit** to use.

------------------------------------------------------------------------

\|void\| **set_tooltip_request_func**(callback:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_TextEdit_method_set_tooltip_request_func\>\`

Provide custom tooltip text. The callback method must take the following
args: `hovered_word: String`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **skip_selection_for_next_occurrence**()
:ref:\`🔗\<class_TextEdit_method_skip_selection_for_next_occurrence\>\`

Moves a selection and a caret for the next occurrence of the current
selection. If there is no active selection, moves to the next occurrence
of the word under caret.

------------------------------------------------------------------------

\|void\| **start_action**(action:
:ref:\`EditAction\<enum_TextEdit_EditAction\>\`)
:ref:\`🔗\<class_TextEdit_method_start_action\>\`

Starts an action, will end the current action if `action`{.docutils
.literal} is different.

An action will also end after a call to
:ref:\`end_action()\<class_TextEdit_method_end_action\>\`, after
:ref:\`ProjectSettings.gui/timers/text_edit_idle_detect_sec\<class_ProjectSettings_property_gui/timers/text_edit_idle_detect_sec\>\`
is triggered or a new undoable step outside the
:ref:\`start_action()\<class_TextEdit_method_start_action\>\` and
:ref:\`end_action()\<class_TextEdit_method_end_action\>\` calls.

------------------------------------------------------------------------

\|void\| **swap_lines**(from_line: :ref:\`int\<class_int\>\`, to_line:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TextEdit_method_swap_lines\>\`

Swaps the two lines. Carets will be swapped with the lines.

------------------------------------------------------------------------

\|void\| **tag_saved_version**()
:ref:\`🔗\<class_TextEdit_method_tag_saved_version\>\`

Tag the current version as saved.

------------------------------------------------------------------------

\|void\| **undo**() :ref:\`🔗\<class_TextEdit_method_undo\>\`

Perform undo operation.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Color\<class_Color\>\` **background_color** =
`Color(0, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_theme_color_background_color\>\`

Sets the background :ref:\`Color\<class_Color\>\` of this **TextEdit**.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **caret_background_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_theme_color_caret_background_color\>\`

:ref:\`Color\<class_Color\>\` of the text behind the caret when using a
block caret.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **caret_color** =
`Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_theme_color_caret_color\>\`

:ref:\`Color\<class_Color\>\` of the caret. This can be set to a fully
transparent color to hide the caret entirely.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **current_line_color** =
`Color(0.25, 0.25, 0.26, 0.8)`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_theme_color_current_line_color\>\`

Background :ref:\`Color\<class_Color\>\` of the line containing the
caret.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_color** =
`Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_theme_color_font_color\>\`

Sets the font :ref:\`Color\<class_Color\>\`.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_outline_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_theme_color_font_outline_color\>\`

The tint of text outline of the **TextEdit**.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_placeholder_color** =
`Color(0.875, 0.875, 0.875, 0.6)`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_theme_color_font_placeholder_color\>\`

Font color for
:ref:\`placeholder_text\<class_TextEdit_property_placeholder_text\>\`.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_readonly_color** =
`Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_theme_color_font_readonly_color\>\`

Sets the font :ref:\`Color\<class_Color\>\` when
:ref:\`editable\<class_TextEdit_property_editable\>\` is disabled.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_selected_color** =
`Color(0, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_theme_color_font_selected_color\>\`

Sets the :ref:\`Color\<class_Color\>\` of the selected text. If equal to
`Color(0, 0, 0, 0)`{.docutils .literal}, it will be ignored.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **search_result_border_color** =
`Color(0.3, 0.3, 0.3, 0.4)`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_theme_color_search_result_border_color\>\`

:ref:\`Color\<class_Color\>\` of the border around text that matches the
search query.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **search_result_color** =
`Color(0.3, 0.3, 0.3, 1)`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_theme_color_search_result_color\>\`

:ref:\`Color\<class_Color\>\` behind the text that matches the search
query.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **selection_color** =
`Color(0.5, 0.5, 0.5, 1)`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_theme_color_selection_color\>\`

Sets the highlight :ref:\`Color\<class_Color\>\` of text selections.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **word_highlighted_color** =
`Color(0.5, 0.5, 0.5, 0.25)`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_theme_color_word_highlighted_color\>\`

Sets the highlight :ref:\`Color\<class_Color\>\` of multiple
occurrences.
:ref:\`highlight_all_occurrences\<class_TextEdit_property_highlight_all_occurrences\>\`
has to be enabled.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **caret_width** = `1`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_theme_constant_caret_width\>\`

The caret\'s width in pixels. Greater values can be used to improve
accessibility by ensuring the caret is easily visible, or to ensure
consistency with a large font size. If set to `0`{.docutils .literal} or
lower, the caret width is automatically set to 1 pixel and multiplied by
the display scaling factor.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **line_spacing** = `4`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_theme_constant_line_spacing\>\`

Additional vertical spacing between lines (in pixels), spacing is added
to line descent. This value can be negative.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **outline_size** = `0`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_theme_constant_outline_size\>\`

The size of the text outline.

**Note:** If using a font with
:ref:\`FontFile.multichannel_signed_distance_field\<class_FontFile_property_multichannel_signed_distance_field\>\`
enabled, its
:ref:\`FontFile.msdf_pixel_range\<class_FontFile_property_msdf_pixel_range\>\`
must be set to at least *twice* the value of
:ref:\`outline_size\<class_TextEdit_theme_constant_outline_size\>\` for
outline rendering to look correct. Otherwise, the outline may appear to
be cut off earlier than intended.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **wrap_offset** = `10`{.docutils .literal}
:ref:\`🔗\<class_TextEdit_theme_constant_wrap_offset\>\`

Sets an additional margin for line wrapping width.

------------------------------------------------------------------------

:ref:\`Font\<class_Font\>\` **font**
:ref:\`🔗\<class_TextEdit_theme_font_font\>\`

Sets the default :ref:\`Font\<class_Font\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_size**
:ref:\`🔗\<class_TextEdit_theme_font_size_font_size\>\`

Sets default font size.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **space**
:ref:\`🔗\<class_TextEdit_theme_icon_space\>\`

Sets a custom :ref:\`Texture2D\<class_Texture2D\>\` for space text
characters.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **tab**
:ref:\`🔗\<class_TextEdit_theme_icon_tab\>\`

Sets a custom :ref:\`Texture2D\<class_Texture2D\>\` for tab text
characters.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **focus**
:ref:\`🔗\<class_TextEdit_theme_style_focus\>\`

Sets the :ref:\`StyleBox\<class_StyleBox\>\` when in focus. The
:ref:\`focus\<class_TextEdit_theme_style_focus\>\`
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
:ref:\`🔗\<class_TextEdit_theme_style_normal\>\`

Sets the :ref:\`StyleBox\<class_StyleBox\>\` of this **TextEdit**.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **read_only**
:ref:\`🔗\<class_TextEdit_theme_style_read_only\>\`

Sets the :ref:\`StyleBox\<class_StyleBox\>\` of this **TextEdit** when
:ref:\`editable\<class_TextEdit_property_editable\>\` is disabled.
:::
::::::::::::
:::::::::::::
