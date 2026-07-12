::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#displayserver .section}
[]{#class-displayserver}

# DisplayServer

**Inherits:** :ref:\`Object\<class_Object\>\`

A server interface for low-level window management.

::: {#description .classref-introduction-group .section}
## Description

**DisplayServer** handles everything related to window management. It is
separated from :ref:\`OS\<class_OS\>\` as a single operating system may
support multiple display servers.

**Headless mode:** Starting the engine with the [`--headless`{.docutils
.literal}](.pre) :doc:\`command line argument
\<../tutorials/editor/command_line_tutorial\>\` disables all rendering
and window management functions. Most functions from **DisplayServer**
will return dummy values in this case.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`RID\<class_RID\>\`                                                        :ref:\`accessibility_create_element\<class_DisplayServer_method_accessibility_create_element\>\`(window_id: :ref:\`int\<class_int\>\`, role: :ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`)
  :ref:\`RID\<class_RID\>\`                                                        :ref:\`accessibility_create_sub_element\<class_DisplayServer_method_accessibility_create_sub_element\>\`(parent_rid: :ref:\`RID\<class_RID\>\`, role: :ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`, insert_pos: :ref:\`int\<class_int\>\` = -1)
  :ref:\`RID\<class_RID\>\`                                                        :ref:\`accessibility_create_sub_text_edit_elements\<class_DisplayServer_method_accessibility_create_sub_text_edit_elements\>\`(parent_rid: :ref:\`RID\<class_RID\>\`, shaped_text: :ref:\`RID\<class_RID\>\`, min_height: :ref:\`float\<class_float\>\`, insert_pos: :ref:\`int\<class_int\>\` = -1, is_last_line: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`Variant\<class_Variant\>\`                                                :ref:\`accessibility_element_get_meta\<class_DisplayServer_method_accessibility_element_get_meta\>\`(id: :ref:\`RID\<class_RID\>\`) \|const\|
  \|void\|                                                                         :ref:\`accessibility_element_set_meta\<class_DisplayServer_method_accessibility_element_set_meta\>\`(id: :ref:\`RID\<class_RID\>\`, meta: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                                         :ref:\`accessibility_free_element\<class_DisplayServer_method_accessibility_free_element\>\`(id: :ref:\`RID\<class_RID\>\`)
  :ref:\`RID\<class_RID\>\`                                                        :ref:\`accessibility_get_window_root\<class_DisplayServer_method_accessibility_get_window_root\>\`(window_id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`accessibility_has_element\<class_DisplayServer_method_accessibility_has_element\>\`(id: :ref:\`RID\<class_RID\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`accessibility_screen_reader_active\<class_DisplayServer_method_accessibility_screen_reader_active\>\`() \|const\|
  \|void\|                                                                         :ref:\`accessibility_set_window_focused\<class_DisplayServer_method_accessibility_set_window_focused\>\`(window_id: :ref:\`int\<class_int\>\`, focused: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                         :ref:\`accessibility_set_window_rect\<class_DisplayServer_method_accessibility_set_window_rect\>\`(window_id: :ref:\`int\<class_int\>\`, rect_out: :ref:\`Rect2\<class_Rect2\>\`, rect_in: :ref:\`Rect2\<class_Rect2\>\`)
  :ref:\`int\<class_int\>\`                                                        :ref:\`accessibility_should_increase_contrast\<class_DisplayServer_method_accessibility_should_increase_contrast\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`accessibility_should_reduce_animation\<class_DisplayServer_method_accessibility_should_reduce_animation\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`accessibility_should_reduce_transparency\<class_DisplayServer_method_accessibility_should_reduce_transparency\>\`() \|const\|
  \|void\|                                                                         :ref:\`accessibility_update_add_action\<class_DisplayServer_method_accessibility_update_add_action\>\`(id: :ref:\`RID\<class_RID\>\`, action: :ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`, callable: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_add_child\<class_DisplayServer_method_accessibility_update_add_child\>\`(id: :ref:\`RID\<class_RID\>\`, child_id: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_add_custom_action\<class_DisplayServer_method_accessibility_update_add_custom_action\>\`(id: :ref:\`RID\<class_RID\>\`, action_id: :ref:\`int\<class_int\>\`, action_description: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_add_related_controls\<class_DisplayServer_method_accessibility_update_add_related_controls\>\`(id: :ref:\`RID\<class_RID\>\`, related_id: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_add_related_described_by\<class_DisplayServer_method_accessibility_update_add_related_described_by\>\`(id: :ref:\`RID\<class_RID\>\`, related_id: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_add_related_details\<class_DisplayServer_method_accessibility_update_add_related_details\>\`(id: :ref:\`RID\<class_RID\>\`, related_id: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_add_related_flow_to\<class_DisplayServer_method_accessibility_update_add_related_flow_to\>\`(id: :ref:\`RID\<class_RID\>\`, related_id: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_add_related_labeled_by\<class_DisplayServer_method_accessibility_update_add_related_labeled_by\>\`(id: :ref:\`RID\<class_RID\>\`, related_id: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_add_related_radio_group\<class_DisplayServer_method_accessibility_update_add_related_radio_group\>\`(id: :ref:\`RID\<class_RID\>\`, related_id: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_active_descendant\<class_DisplayServer_method_accessibility_update_set_active_descendant\>\`(id: :ref:\`RID\<class_RID\>\`, other_id: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_background_color\<class_DisplayServer_method_accessibility_update_set_background_color\>\`(id: :ref:\`RID\<class_RID\>\`, color: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_bounds\<class_DisplayServer_method_accessibility_update_set_bounds\>\`(id: :ref:\`RID\<class_RID\>\`, p_rect: :ref:\`Rect2\<class_Rect2\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_checked\<class_DisplayServer_method_accessibility_update_set_checked\>\`(id: :ref:\`RID\<class_RID\>\`, checekd: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_classname\<class_DisplayServer_method_accessibility_update_set_classname\>\`(id: :ref:\`RID\<class_RID\>\`, classname: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_color_value\<class_DisplayServer_method_accessibility_update_set_color_value\>\`(id: :ref:\`RID\<class_RID\>\`, color: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_description\<class_DisplayServer_method_accessibility_update_set_description\>\`(id: :ref:\`RID\<class_RID\>\`, description: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_error_message\<class_DisplayServer_method_accessibility_update_set_error_message\>\`(id: :ref:\`RID\<class_RID\>\`, other_id: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_extra_info\<class_DisplayServer_method_accessibility_update_set_extra_info\>\`(id: :ref:\`RID\<class_RID\>\`, name: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_flag\<class_DisplayServer_method_accessibility_update_set_flag\>\`(id: :ref:\`RID\<class_RID\>\`, flag: :ref:\`AccessibilityFlags\<enum_DisplayServer_AccessibilityFlags\>\`, value: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_focus\<class_DisplayServer_method_accessibility_update_set_focus\>\`(id: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_foreground_color\<class_DisplayServer_method_accessibility_update_set_foreground_color\>\`(id: :ref:\`RID\<class_RID\>\`, color: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_in_page_link_target\<class_DisplayServer_method_accessibility_update_set_in_page_link_target\>\`(id: :ref:\`RID\<class_RID\>\`, other_id: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_language\<class_DisplayServer_method_accessibility_update_set_language\>\`(id: :ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_list_item_count\<class_DisplayServer_method_accessibility_update_set_list_item_count\>\`(id: :ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_list_item_expanded\<class_DisplayServer_method_accessibility_update_set_list_item_expanded\>\`(id: :ref:\`RID\<class_RID\>\`, expanded: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_list_item_index\<class_DisplayServer_method_accessibility_update_set_list_item_index\>\`(id: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_list_item_level\<class_DisplayServer_method_accessibility_update_set_list_item_level\>\`(id: :ref:\`RID\<class_RID\>\`, level: :ref:\`int\<class_int\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_list_item_selected\<class_DisplayServer_method_accessibility_update_set_list_item_selected\>\`(id: :ref:\`RID\<class_RID\>\`, selected: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_list_orientation\<class_DisplayServer_method_accessibility_update_set_list_orientation\>\`(id: :ref:\`RID\<class_RID\>\`, vertical: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_live\<class_DisplayServer_method_accessibility_update_set_live\>\`(id: :ref:\`RID\<class_RID\>\`, live: :ref:\`AccessibilityLiveMode\<enum_DisplayServer_AccessibilityLiveMode\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_member_of\<class_DisplayServer_method_accessibility_update_set_member_of\>\`(id: :ref:\`RID\<class_RID\>\`, group_id: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_name\<class_DisplayServer_method_accessibility_update_set_name\>\`(id: :ref:\`RID\<class_RID\>\`, name: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_next_on_line\<class_DisplayServer_method_accessibility_update_set_next_on_line\>\`(id: :ref:\`RID\<class_RID\>\`, other_id: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_num_jump\<class_DisplayServer_method_accessibility_update_set_num_jump\>\`(id: :ref:\`RID\<class_RID\>\`, jump: :ref:\`float\<class_float\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_num_range\<class_DisplayServer_method_accessibility_update_set_num_range\>\`(id: :ref:\`RID\<class_RID\>\`, min: :ref:\`float\<class_float\>\`, max: :ref:\`float\<class_float\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_num_step\<class_DisplayServer_method_accessibility_update_set_num_step\>\`(id: :ref:\`RID\<class_RID\>\`, step: :ref:\`float\<class_float\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_num_value\<class_DisplayServer_method_accessibility_update_set_num_value\>\`(id: :ref:\`RID\<class_RID\>\`, position: :ref:\`float\<class_float\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_placeholder\<class_DisplayServer_method_accessibility_update_set_placeholder\>\`(id: :ref:\`RID\<class_RID\>\`, placeholder: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_popup_type\<class_DisplayServer_method_accessibility_update_set_popup_type\>\`(id: :ref:\`RID\<class_RID\>\`, popup: :ref:\`AccessibilityPopupType\<enum_DisplayServer_AccessibilityPopupType\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_previous_on_line\<class_DisplayServer_method_accessibility_update_set_previous_on_line\>\`(id: :ref:\`RID\<class_RID\>\`, other_id: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_role\<class_DisplayServer_method_accessibility_update_set_role\>\`(id: :ref:\`RID\<class_RID\>\`, role: :ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_role_description\<class_DisplayServer_method_accessibility_update_set_role_description\>\`(id: :ref:\`RID\<class_RID\>\`, description: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_scroll_x\<class_DisplayServer_method_accessibility_update_set_scroll_x\>\`(id: :ref:\`RID\<class_RID\>\`, position: :ref:\`float\<class_float\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_scroll_x_range\<class_DisplayServer_method_accessibility_update_set_scroll_x_range\>\`(id: :ref:\`RID\<class_RID\>\`, min: :ref:\`float\<class_float\>\`, max: :ref:\`float\<class_float\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_scroll_y\<class_DisplayServer_method_accessibility_update_set_scroll_y\>\`(id: :ref:\`RID\<class_RID\>\`, position: :ref:\`float\<class_float\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_scroll_y_range\<class_DisplayServer_method_accessibility_update_set_scroll_y_range\>\`(id: :ref:\`RID\<class_RID\>\`, min: :ref:\`float\<class_float\>\`, max: :ref:\`float\<class_float\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_shortcut\<class_DisplayServer_method_accessibility_update_set_shortcut\>\`(id: :ref:\`RID\<class_RID\>\`, shortcut: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_state_description\<class_DisplayServer_method_accessibility_update_set_state_description\>\`(id: :ref:\`RID\<class_RID\>\`, description: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_table_cell_position\<class_DisplayServer_method_accessibility_update_set_table_cell_position\>\`(id: :ref:\`RID\<class_RID\>\`, row_index: :ref:\`int\<class_int\>\`, column_index: :ref:\`int\<class_int\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_table_cell_span\<class_DisplayServer_method_accessibility_update_set_table_cell_span\>\`(id: :ref:\`RID\<class_RID\>\`, row_span: :ref:\`int\<class_int\>\`, column_span: :ref:\`int\<class_int\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_table_column_count\<class_DisplayServer_method_accessibility_update_set_table_column_count\>\`(id: :ref:\`RID\<class_RID\>\`, count: :ref:\`int\<class_int\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_table_column_index\<class_DisplayServer_method_accessibility_update_set_table_column_index\>\`(id: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_table_row_count\<class_DisplayServer_method_accessibility_update_set_table_row_count\>\`(id: :ref:\`RID\<class_RID\>\`, count: :ref:\`int\<class_int\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_table_row_index\<class_DisplayServer_method_accessibility_update_set_table_row_index\>\`(id: :ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_text_align\<class_DisplayServer_method_accessibility_update_set_text_align\>\`(id: :ref:\`RID\<class_RID\>\`, align: :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_text_decorations\<class_DisplayServer_method_accessibility_update_set_text_decorations\>\`(id: :ref:\`RID\<class_RID\>\`, underline: :ref:\`bool\<class_bool\>\`, strikethrough: :ref:\`bool\<class_bool\>\`, overline: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_text_orientation\<class_DisplayServer_method_accessibility_update_set_text_orientation\>\`(id: :ref:\`RID\<class_RID\>\`, vertical: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_text_selection\<class_DisplayServer_method_accessibility_update_set_text_selection\>\`(id: :ref:\`RID\<class_RID\>\`, text_start_id: :ref:\`RID\<class_RID\>\`, start_char: :ref:\`int\<class_int\>\`, text_end_id: :ref:\`RID\<class_RID\>\`, end_char: :ref:\`int\<class_int\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_tooltip\<class_DisplayServer_method_accessibility_update_set_tooltip\>\`(id: :ref:\`RID\<class_RID\>\`, tooltip: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_transform\<class_DisplayServer_method_accessibility_update_set_transform\>\`(id: :ref:\`RID\<class_RID\>\`, transform: :ref:\`Transform2D\<class_Transform2D\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_url\<class_DisplayServer_method_accessibility_update_set_url\>\`(id: :ref:\`RID\<class_RID\>\`, url: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`accessibility_update_set_value\<class_DisplayServer_method_accessibility_update_set_value\>\`(id: :ref:\`RID\<class_RID\>\`, value: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`beep\<class_DisplayServer_method_beep\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                                  :ref:\`clipboard_get\<class_DisplayServer_method_clipboard_get\>\`() \|const\|
  :ref:\`Image\<class_Image\>\`                                                    :ref:\`clipboard_get_image\<class_DisplayServer_method_clipboard_get_image\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                                  :ref:\`clipboard_get_primary\<class_DisplayServer_method_clipboard_get_primary\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`clipboard_has\<class_DisplayServer_method_clipboard_has\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`clipboard_has_image\<class_DisplayServer_method_clipboard_has_image\>\`() \|const\|
  \|void\|                                                                         :ref:\`clipboard_set\<class_DisplayServer_method_clipboard_set\>\`(clipboard: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`clipboard_set_primary\<class_DisplayServer_method_clipboard_set_primary\>\`(clipboard_primary: :ref:\`String\<class_String\>\`)
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`color_picker\<class_DisplayServer_method_color_picker\>\`(callback: :ref:\`Callable\<class_Callable\>\`)
  :ref:\`int\<class_int\>\`                                                        :ref:\`create_status_indicator\<class_DisplayServer_method_create_status_indicator\>\`(icon: :ref:\`Texture2D\<class_Texture2D\>\`, tooltip: :ref:\`String\<class_String\>\`, callback: :ref:\`Callable\<class_Callable\>\`)
  :ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\`                           :ref:\`cursor_get_shape\<class_DisplayServer_method_cursor_get_shape\>\`() \|const\|
  \|void\|                                                                         :ref:\`cursor_set_custom_image\<class_DisplayServer_method_cursor_set_custom_image\>\`(cursor: :ref:\`Resource\<class_Resource\>\`, shape: :ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\` = 0, hotspot: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
  \|void\|                                                                         :ref:\`cursor_set_shape\<class_DisplayServer_method_cursor_set_shape\>\`(shape: :ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\`)
  \|void\|                                                                         :ref:\`delete_status_indicator\<class_DisplayServer_method_delete_status_indicator\>\`(id: :ref:\`int\<class_int\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                       :ref:\`dialog_input_text\<class_DisplayServer_method_dialog_input_text\>\`(title: :ref:\`String\<class_String\>\`, description: :ref:\`String\<class_String\>\`, existing_text: :ref:\`String\<class_String\>\`, callback: :ref:\`Callable\<class_Callable\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                       :ref:\`dialog_show\<class_DisplayServer_method_dialog_show\>\`(title: :ref:\`String\<class_String\>\`, description: :ref:\`String\<class_String\>\`, buttons: :ref:\`PackedStringArray\<class_PackedStringArray\>\`, callback: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                                                         :ref:\`enable_for_stealing_focus\<class_DisplayServer_method_enable_for_stealing_focus\>\`(process_id: :ref:\`int\<class_int\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                       :ref:\`file_dialog_show\<class_DisplayServer_method_file_dialog_show\>\`(title: :ref:\`String\<class_String\>\`, current_directory: :ref:\`String\<class_String\>\`, filename: :ref:\`String\<class_String\>\`, show_hidden: :ref:\`bool\<class_bool\>\`, mode: :ref:\`FileDialogMode\<enum_DisplayServer_FileDialogMode\>\`, filters: :ref:\`PackedStringArray\<class_PackedStringArray\>\`, callback: :ref:\`Callable\<class_Callable\>\`, parent_window_id: :ref:\`int\<class_int\>\` = 0)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                       :ref:\`file_dialog_with_options_show\<class_DisplayServer_method_file_dialog_with_options_show\>\`(title: :ref:\`String\<class_String\>\`, current_directory: :ref:\`String\<class_String\>\`, root: :ref:\`String\<class_String\>\`, filename: :ref:\`String\<class_String\>\`, show_hidden: :ref:\`bool\<class_bool\>\`, mode: :ref:\`FileDialogMode\<enum_DisplayServer_FileDialogMode\>\`, filters: :ref:\`PackedStringArray\<class_PackedStringArray\>\`, options: :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\], callback: :ref:\`Callable\<class_Callable\>\`, parent_window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`force_process_and_drop_events\<class_DisplayServer_method_force_process_and_drop_events\>\`()
  :ref:\`Color\<class_Color\>\`                                                    :ref:\`get_accent_color\<class_DisplayServer_method_get_accent_color\>\`() \|const\|
  :ref:\`Color\<class_Color\>\`                                                    :ref:\`get_base_color\<class_DisplayServer_method_get_base_color\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Rect2\<class_Rect2\>\`\]                   :ref:\`get_display_cutouts\<class_DisplayServer_method_get_display_cutouts\>\`() \|const\|
  :ref:\`Rect2i\<class_Rect2i\>\`                                                  :ref:\`get_display_safe_area\<class_DisplayServer_method_get_display_safe_area\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`get_keyboard_focus_screen\<class_DisplayServer_method_get_keyboard_focus_screen\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                                  :ref:\`get_name\<class_DisplayServer_method_get_name\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`get_primary_screen\<class_DisplayServer_method_get_primary_screen\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`get_screen_count\<class_DisplayServer_method_get_screen_count\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`get_screen_from_rect\<class_DisplayServer_method_get_screen_from_rect\>\`(rect: :ref:\`Rect2\<class_Rect2\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`get_swap_cancel_ok\<class_DisplayServer_method_get_swap_cancel_ok\>\`()
  :ref:\`int\<class_int\>\`                                                        :ref:\`get_window_at_screen_position\<class_DisplayServer_method_get_window_at_screen_position\>\`(position: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                              :ref:\`get_window_list\<class_DisplayServer_method_get_window_list\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`global_menu_add_check_item\<class_DisplayServer_method_global_menu_add_check_item\>\`(menu_root: :ref:\`String\<class_String\>\`, label: :ref:\`String\<class_String\>\`, callback: :ref:\`Callable\<class_Callable\>\` = Callable(), key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag: :ref:\`Variant\<class_Variant\>\` = null, accelerator: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                                                        :ref:\`global_menu_add_icon_check_item\<class_DisplayServer_method_global_menu_add_icon_check_item\>\`(menu_root: :ref:\`String\<class_String\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`, label: :ref:\`String\<class_String\>\`, callback: :ref:\`Callable\<class_Callable\>\` = Callable(), key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag: :ref:\`Variant\<class_Variant\>\` = null, accelerator: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                                                        :ref:\`global_menu_add_icon_item\<class_DisplayServer_method_global_menu_add_icon_item\>\`(menu_root: :ref:\`String\<class_String\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`, label: :ref:\`String\<class_String\>\`, callback: :ref:\`Callable\<class_Callable\>\` = Callable(), key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag: :ref:\`Variant\<class_Variant\>\` = null, accelerator: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                                                        :ref:\`global_menu_add_icon_radio_check_item\<class_DisplayServer_method_global_menu_add_icon_radio_check_item\>\`(menu_root: :ref:\`String\<class_String\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`, label: :ref:\`String\<class_String\>\`, callback: :ref:\`Callable\<class_Callable\>\` = Callable(), key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag: :ref:\`Variant\<class_Variant\>\` = null, accelerator: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                                                        :ref:\`global_menu_add_item\<class_DisplayServer_method_global_menu_add_item\>\`(menu_root: :ref:\`String\<class_String\>\`, label: :ref:\`String\<class_String\>\`, callback: :ref:\`Callable\<class_Callable\>\` = Callable(), key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag: :ref:\`Variant\<class_Variant\>\` = null, accelerator: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                                                        :ref:\`global_menu_add_multistate_item\<class_DisplayServer_method_global_menu_add_multistate_item\>\`(menu_root: :ref:\`String\<class_String\>\`, label: :ref:\`String\<class_String\>\`, max_states: :ref:\`int\<class_int\>\`, default_state: :ref:\`int\<class_int\>\`, callback: :ref:\`Callable\<class_Callable\>\` = Callable(), key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag: :ref:\`Variant\<class_Variant\>\` = null, accelerator: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                                                        :ref:\`global_menu_add_radio_check_item\<class_DisplayServer_method_global_menu_add_radio_check_item\>\`(menu_root: :ref:\`String\<class_String\>\`, label: :ref:\`String\<class_String\>\`, callback: :ref:\`Callable\<class_Callable\>\` = Callable(), key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag: :ref:\`Variant\<class_Variant\>\` = null, accelerator: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                                                        :ref:\`global_menu_add_separator\<class_DisplayServer_method_global_menu_add_separator\>\`(menu_root: :ref:\`String\<class_String\>\`, index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                                                        :ref:\`global_menu_add_submenu_item\<class_DisplayServer_method_global_menu_add_submenu_item\>\`(menu_root: :ref:\`String\<class_String\>\`, label: :ref:\`String\<class_String\>\`, submenu: :ref:\`String\<class_String\>\`, index: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                                         :ref:\`global_menu_clear\<class_DisplayServer_method_global_menu_clear\>\`(menu_root: :ref:\`String\<class_String\>\`)
  :ref:\`Key\<enum_@GlobalScope_Key\>\`                                           :ref:\`global_menu_get_item_accelerator\<class_DisplayServer_method_global_menu_get_item_accelerator\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Callable\<class_Callable\>\`                                              :ref:\`global_menu_get_item_callback\<class_DisplayServer_method_global_menu_get_item_callback\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`global_menu_get_item_count\<class_DisplayServer_method_global_menu_get_item_count\>\`(menu_root: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`                                            :ref:\`global_menu_get_item_icon\<class_DisplayServer_method_global_menu_get_item_icon\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`global_menu_get_item_indentation_level\<class_DisplayServer_method_global_menu_get_item_indentation_level\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`global_menu_get_item_index_from_tag\<class_DisplayServer_method_global_menu_get_item_index_from_tag\>\`(menu_root: :ref:\`String\<class_String\>\`, tag: :ref:\`Variant\<class_Variant\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`global_menu_get_item_index_from_text\<class_DisplayServer_method_global_menu_get_item_index_from_text\>\`(menu_root: :ref:\`String\<class_String\>\`, text: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`Callable\<class_Callable\>\`                                              :ref:\`global_menu_get_item_key_callback\<class_DisplayServer_method_global_menu_get_item_key_callback\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`global_menu_get_item_max_states\<class_DisplayServer_method_global_menu_get_item_max_states\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`global_menu_get_item_state\<class_DisplayServer_method_global_menu_get_item_state\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                                  :ref:\`global_menu_get_item_submenu\<class_DisplayServer_method_global_menu_get_item_submenu\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                                :ref:\`global_menu_get_item_tag\<class_DisplayServer_method_global_menu_get_item_tag\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                                  :ref:\`global_menu_get_item_text\<class_DisplayServer_method_global_menu_get_item_text\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                                  :ref:\`global_menu_get_item_tooltip\<class_DisplayServer_method_global_menu_get_item_tooltip\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                          :ref:\`global_menu_get_system_menu_roots\<class_DisplayServer_method_global_menu_get_system_menu_roots\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`global_menu_is_item_checkable\<class_DisplayServer_method_global_menu_is_item_checkable\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`global_menu_is_item_checked\<class_DisplayServer_method_global_menu_is_item_checked\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`global_menu_is_item_disabled\<class_DisplayServer_method_global_menu_is_item_disabled\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`global_menu_is_item_hidden\<class_DisplayServer_method_global_menu_is_item_hidden\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`global_menu_is_item_radio_checkable\<class_DisplayServer_method_global_menu_is_item_radio_checkable\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                                         :ref:\`global_menu_remove_item\<class_DisplayServer_method_global_menu_remove_item\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_item_accelerator\<class_DisplayServer_method_global_menu_set_item_accelerator\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, keycode: :ref:\`Key\<enum_@GlobalScope_Key\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_item_callback\<class_DisplayServer_method_global_menu_set_item_callback\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, callback: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_item_checkable\<class_DisplayServer_method_global_menu_set_item_checkable\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, checkable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_item_checked\<class_DisplayServer_method_global_menu_set_item_checked\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, checked: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_item_disabled\<class_DisplayServer_method_global_menu_set_item_disabled\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, disabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_item_hidden\<class_DisplayServer_method_global_menu_set_item_hidden\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, hidden: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_item_hover_callbacks\<class_DisplayServer_method_global_menu_set_item_hover_callbacks\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, callback: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_item_icon\<class_DisplayServer_method_global_menu_set_item_icon\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_item_indentation_level\<class_DisplayServer_method_global_menu_set_item_indentation_level\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, level: :ref:\`int\<class_int\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_item_key_callback\<class_DisplayServer_method_global_menu_set_item_key_callback\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, key_callback: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_item_max_states\<class_DisplayServer_method_global_menu_set_item_max_states\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, max_states: :ref:\`int\<class_int\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_item_radio_checkable\<class_DisplayServer_method_global_menu_set_item_radio_checkable\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, checkable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_item_state\<class_DisplayServer_method_global_menu_set_item_state\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, state: :ref:\`int\<class_int\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_item_submenu\<class_DisplayServer_method_global_menu_set_item_submenu\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, submenu: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_item_tag\<class_DisplayServer_method_global_menu_set_item_tag\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, tag: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_item_text\<class_DisplayServer_method_global_menu_set_item_text\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, text: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_item_tooltip\<class_DisplayServer_method_global_menu_set_item_tooltip\>\`(menu_root: :ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, tooltip: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`global_menu_set_popup_callbacks\<class_DisplayServer_method_global_menu_set_popup_callbacks\>\`(menu_root: :ref:\`String\<class_String\>\`, open_callback: :ref:\`Callable\<class_Callable\>\`, close_callback: :ref:\`Callable\<class_Callable\>\`)
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`has_additional_outputs\<class_DisplayServer_method_has_additional_outputs\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`has_feature\<class_DisplayServer_method_has_feature\>\`(feature: :ref:\`Feature\<enum_DisplayServer_Feature\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`has_hardware_keyboard\<class_DisplayServer_method_has_hardware_keyboard\>\`() \|const\|
  \|void\|                                                                         :ref:\`help_set_search_callbacks\<class_DisplayServer_method_help_set_search_callbacks\>\`(search_callback: :ref:\`Callable\<class_Callable\>\`, action_callback: :ref:\`Callable\<class_Callable\>\`)
  :ref:\`Vector2i\<class_Vector2i\>\`                                              :ref:\`ime_get_selection\<class_DisplayServer_method_ime_get_selection\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                                  :ref:\`ime_get_text\<class_DisplayServer_method_ime_get_text\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`is_dark_mode\<class_DisplayServer_method_is_dark_mode\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`is_dark_mode_supported\<class_DisplayServer_method_is_dark_mode_supported\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`is_touchscreen_available\<class_DisplayServer_method_is_touchscreen_available\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`is_window_transparency_available\<class_DisplayServer_method_is_window_transparency_available\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`keyboard_get_current_layout\<class_DisplayServer_method_keyboard_get_current_layout\>\`() \|const\|
  :ref:\`Key\<enum_@GlobalScope_Key\>\`                                           :ref:\`keyboard_get_keycode_from_physical\<class_DisplayServer_method_keyboard_get_keycode_from_physical\>\`(keycode: :ref:\`Key\<enum_@GlobalScope_Key\>\`) \|const\|
  :ref:\`Key\<enum_@GlobalScope_Key\>\`                                           :ref:\`keyboard_get_label_from_physical\<class_DisplayServer_method_keyboard_get_label_from_physical\>\`(keycode: :ref:\`Key\<enum_@GlobalScope_Key\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`keyboard_get_layout_count\<class_DisplayServer_method_keyboard_get_layout_count\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                                  :ref:\`keyboard_get_layout_language\<class_DisplayServer_method_keyboard_get_layout_language\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                                  :ref:\`keyboard_get_layout_name\<class_DisplayServer_method_keyboard_get_layout_name\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                                         :ref:\`keyboard_set_current_layout\<class_DisplayServer_method_keyboard_set_current_layout\>\`(index: :ref:\`int\<class_int\>\`)
  \|bitfield\|\[:ref:\`MouseButtonMask\<enum_@GlobalScope_MouseButtonMask\>\`\]   :ref:\`mouse_get_button_state\<class_DisplayServer_method_mouse_get_button_state\>\`() \|const\|
  :ref:\`MouseMode\<enum_DisplayServer_MouseMode\>\`                               :ref:\`mouse_get_mode\<class_DisplayServer_method_mouse_get_mode\>\`() \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                              :ref:\`mouse_get_position\<class_DisplayServer_method_mouse_get_position\>\`() \|const\|
  \|void\|                                                                         :ref:\`mouse_set_mode\<class_DisplayServer_method_mouse_set_mode\>\`(mouse_mode: :ref:\`MouseMode\<enum_DisplayServer_MouseMode\>\`)
  \|void\|                                                                         :ref:\`process_events\<class_DisplayServer_method_process_events\>\`()
  \|void\|                                                                         :ref:\`register_additional_output\<class_DisplayServer_method_register_additional_output\>\`(object: :ref:\`Object\<class_Object\>\`)
  :ref:\`int\<class_int\>\`                                                        :ref:\`screen_get_dpi\<class_DisplayServer_method_screen_get_dpi\>\`(screen: :ref:\`int\<class_int\>\` = -1) \|const\|
  :ref:\`Image\<class_Image\>\`                                                    :ref:\`screen_get_image\<class_DisplayServer_method_screen_get_image\>\`(screen: :ref:\`int\<class_int\>\` = -1) \|const\|
  :ref:\`Image\<class_Image\>\`                                                    :ref:\`screen_get_image_rect\<class_DisplayServer_method_screen_get_image_rect\>\`(rect: :ref:\`Rect2i\<class_Rect2i\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                                    :ref:\`screen_get_max_scale\<class_DisplayServer_method_screen_get_max_scale\>\`() \|const\|
  :ref:\`ScreenOrientation\<enum_DisplayServer_ScreenOrientation\>\`               :ref:\`screen_get_orientation\<class_DisplayServer_method_screen_get_orientation\>\`(screen: :ref:\`int\<class_int\>\` = -1) \|const\|
  :ref:\`Color\<class_Color\>\`                                                    :ref:\`screen_get_pixel\<class_DisplayServer_method_screen_get_pixel\>\`(position: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                              :ref:\`screen_get_position\<class_DisplayServer_method_screen_get_position\>\`(screen: :ref:\`int\<class_int\>\` = -1) \|const\|
  :ref:\`float\<class_float\>\`                                                    :ref:\`screen_get_refresh_rate\<class_DisplayServer_method_screen_get_refresh_rate\>\`(screen: :ref:\`int\<class_int\>\` = -1) \|const\|
  :ref:\`float\<class_float\>\`                                                    :ref:\`screen_get_scale\<class_DisplayServer_method_screen_get_scale\>\`(screen: :ref:\`int\<class_int\>\` = -1) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                              :ref:\`screen_get_size\<class_DisplayServer_method_screen_get_size\>\`(screen: :ref:\`int\<class_int\>\` = -1) \|const\|
  :ref:\`Rect2i\<class_Rect2i\>\`                                                  :ref:\`screen_get_usable_rect\<class_DisplayServer_method_screen_get_usable_rect\>\`(screen: :ref:\`int\<class_int\>\` = -1) \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`screen_is_kept_on\<class_DisplayServer_method_screen_is_kept_on\>\`() \|const\|
  \|void\|                                                                         :ref:\`screen_set_keep_on\<class_DisplayServer_method_screen_set_keep_on\>\`(enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                         :ref:\`screen_set_orientation\<class_DisplayServer_method_screen_set_orientation\>\`(orientation: :ref:\`ScreenOrientation\<enum_DisplayServer_ScreenOrientation\>\`, screen: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                                         :ref:\`set_hardware_keyboard_connection_change_callback\<class_DisplayServer_method_set_hardware_keyboard_connection_change_callback\>\`(callable: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                                                         :ref:\`set_icon\<class_DisplayServer_method_set_icon\>\`(image: :ref:\`Image\<class_Image\>\`)
  \|void\|                                                                         :ref:\`set_native_icon\<class_DisplayServer_method_set_native_icon\>\`(filename: :ref:\`String\<class_String\>\`)
  \|void\|                                                                         :ref:\`set_system_theme_change_callback\<class_DisplayServer_method_set_system_theme_change_callback\>\`(callable: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                                                         :ref:\`show_emoji_and_symbol_picker\<class_DisplayServer_method_show_emoji_and_symbol_picker\>\`() \|const\|
  :ref:\`Rect2\<class_Rect2\>\`                                                    :ref:\`status_indicator_get_rect\<class_DisplayServer_method_status_indicator_get_rect\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                                         :ref:\`status_indicator_set_callback\<class_DisplayServer_method_status_indicator_set_callback\>\`(id: :ref:\`int\<class_int\>\`, callback: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                                                         :ref:\`status_indicator_set_icon\<class_DisplayServer_method_status_indicator_set_icon\>\`(id: :ref:\`int\<class_int\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`)
  \|void\|                                                                         :ref:\`status_indicator_set_menu\<class_DisplayServer_method_status_indicator_set_menu\>\`(id: :ref:\`int\<class_int\>\`, menu_rid: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                         :ref:\`status_indicator_set_tooltip\<class_DisplayServer_method_status_indicator_set_tooltip\>\`(id: :ref:\`int\<class_int\>\`, tooltip: :ref:\`String\<class_String\>\`)
  :ref:\`String\<class_String\>\`                                                  :ref:\`tablet_get_current_driver\<class_DisplayServer_method_tablet_get_current_driver\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`tablet_get_driver_count\<class_DisplayServer_method_tablet_get_driver_count\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                                  :ref:\`tablet_get_driver_name\<class_DisplayServer_method_tablet_get_driver_name\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                                         :ref:\`tablet_set_current_driver\<class_DisplayServer_method_tablet_set_current_driver\>\`(name: :ref:\`String\<class_String\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]         :ref:\`tts_get_voices\<class_DisplayServer_method_tts_get_voices\>\`() \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                            :ref:\`tts_get_voices_for_language\<class_DisplayServer_method_tts_get_voices_for_language\>\`(language: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`tts_is_paused\<class_DisplayServer_method_tts_is_paused\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`tts_is_speaking\<class_DisplayServer_method_tts_is_speaking\>\`() \|const\|
  \|void\|                                                                         :ref:\`tts_pause\<class_DisplayServer_method_tts_pause\>\`()
  \|void\|                                                                         :ref:\`tts_resume\<class_DisplayServer_method_tts_resume\>\`()
  \|void\|                                                                         :ref:\`tts_set_utterance_callback\<class_DisplayServer_method_tts_set_utterance_callback\>\`(event: :ref:\`TTSUtteranceEvent\<enum_DisplayServer_TTSUtteranceEvent\>\`, callable: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                                                         :ref:\`tts_speak\<class_DisplayServer_method_tts_speak\>\`(text: :ref:\`String\<class_String\>\`, voice: :ref:\`String\<class_String\>\`, volume: :ref:\`int\<class_int\>\` = 50, pitch: :ref:\`float\<class_float\>\` = 1.0, rate: :ref:\`float\<class_float\>\` = 1.0, utterance_id: :ref:\`int\<class_int\>\` = 0, interrupt: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                                         :ref:\`tts_stop\<class_DisplayServer_method_tts_stop\>\`()
  \|void\|                                                                         :ref:\`unregister_additional_output\<class_DisplayServer_method_unregister_additional_output\>\`(object: :ref:\`Object\<class_Object\>\`)
  :ref:\`int\<class_int\>\`                                                        :ref:\`virtual_keyboard_get_height\<class_DisplayServer_method_virtual_keyboard_get_height\>\`() \|const\|
  \|void\|                                                                         :ref:\`virtual_keyboard_hide\<class_DisplayServer_method_virtual_keyboard_hide\>\`()
  \|void\|                                                                         :ref:\`virtual_keyboard_show\<class_DisplayServer_method_virtual_keyboard_show\>\`(existing_text: :ref:\`String\<class_String\>\`, position: :ref:\`Rect2\<class_Rect2\>\` = Rect2(0, 0, 0, 0), type: :ref:\`VirtualKeyboardType\<enum_DisplayServer_VirtualKeyboardType\>\` = 0, max_length: :ref:\`int\<class_int\>\` = -1, cursor_start: :ref:\`int\<class_int\>\` = -1, cursor_end: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                                         :ref:\`warp_mouse\<class_DisplayServer_method_warp_mouse\>\`(position: :ref:\`Vector2i\<class_Vector2i\>\`)
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`window_can_draw\<class_DisplayServer_method_window_can_draw\>\`(window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`window_get_active_popup\<class_DisplayServer_method_window_get_active_popup\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`window_get_attached_instance_id\<class_DisplayServer_method_window_get_attached_instance_id\>\`(window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`window_get_current_screen\<class_DisplayServer_method_window_get_current_screen\>\`(window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`window_get_flag\<class_DisplayServer_method_window_get_flag\>\`(flag: :ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`, window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                              :ref:\`window_get_max_size\<class_DisplayServer_method_window_get_max_size\>\`(window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                              :ref:\`window_get_min_size\<class_DisplayServer_method_window_get_min_size\>\`(window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`WindowMode\<enum_DisplayServer_WindowMode\>\`                             :ref:\`window_get_mode\<class_DisplayServer_method_window_get_mode\>\`(window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`int\<class_int\>\`                                                        :ref:\`window_get_native_handle\<class_DisplayServer_method_window_get_native_handle\>\`(handle_type: :ref:\`HandleType\<enum_DisplayServer_HandleType\>\`, window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Rect2i\<class_Rect2i\>\`                                                  :ref:\`window_get_popup_safe_rect\<class_DisplayServer_method_window_get_popup_safe_rect\>\`(window: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                              :ref:\`window_get_position\<class_DisplayServer_method_window_get_position\>\`(window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                              :ref:\`window_get_position_with_decorations\<class_DisplayServer_method_window_get_position_with_decorations\>\`(window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Vector3i\<class_Vector3i\>\`                                              :ref:\`window_get_safe_title_margins\<class_DisplayServer_method_window_get_safe_title_margins\>\`(window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                              :ref:\`window_get_size\<class_DisplayServer_method_window_get_size\>\`(window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                              :ref:\`window_get_size_with_decorations\<class_DisplayServer_method_window_get_size_with_decorations\>\`(window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                              :ref:\`window_get_title_size\<class_DisplayServer_method_window_get_title_size\>\`(title: :ref:\`String\<class_String\>\`, window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`VSyncMode\<enum_DisplayServer_VSyncMode\>\`                               :ref:\`window_get_vsync_mode\<class_DisplayServer_method_window_get_vsync_mode\>\`(window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`window_is_focused\<class_DisplayServer_method_window_is_focused\>\`(window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`window_is_maximize_allowed\<class_DisplayServer_method_window_is_maximize_allowed\>\`(window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`window_maximize_on_title_dbl_click\<class_DisplayServer_method_window_maximize_on_title_dbl_click\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                      :ref:\`window_minimize_on_title_dbl_click\<class_DisplayServer_method_window_minimize_on_title_dbl_click\>\`() \|const\|
  \|void\|                                                                         :ref:\`window_move_to_foreground\<class_DisplayServer_method_window_move_to_foreground\>\`(window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_request_attention\<class_DisplayServer_method_window_request_attention\>\`(window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_color\<class_DisplayServer_method_window_set_color\>\`(color: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                                         :ref:\`window_set_current_screen\<class_DisplayServer_method_window_set_current_screen\>\`(screen: :ref:\`int\<class_int\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_drop_files_callback\<class_DisplayServer_method_window_set_drop_files_callback\>\`(callback: :ref:\`Callable\<class_Callable\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_exclusive\<class_DisplayServer_method_window_set_exclusive\>\`(window_id: :ref:\`int\<class_int\>\`, exclusive: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                         :ref:\`window_set_flag\<class_DisplayServer_method_window_set_flag\>\`(flag: :ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`, enabled: :ref:\`bool\<class_bool\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_ime_active\<class_DisplayServer_method_window_set_ime_active\>\`(active: :ref:\`bool\<class_bool\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_ime_position\<class_DisplayServer_method_window_set_ime_position\>\`(position: :ref:\`Vector2i\<class_Vector2i\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_input_event_callback\<class_DisplayServer_method_window_set_input_event_callback\>\`(callback: :ref:\`Callable\<class_Callable\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_input_text_callback\<class_DisplayServer_method_window_set_input_text_callback\>\`(callback: :ref:\`Callable\<class_Callable\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_max_size\<class_DisplayServer_method_window_set_max_size\>\`(max_size: :ref:\`Vector2i\<class_Vector2i\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_min_size\<class_DisplayServer_method_window_set_min_size\>\`(min_size: :ref:\`Vector2i\<class_Vector2i\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_mode\<class_DisplayServer_method_window_set_mode\>\`(mode: :ref:\`WindowMode\<enum_DisplayServer_WindowMode\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_mouse_passthrough\<class_DisplayServer_method_window_set_mouse_passthrough\>\`(region: :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_popup_safe_rect\<class_DisplayServer_method_window_set_popup_safe_rect\>\`(window: :ref:\`int\<class_int\>\`, rect: :ref:\`Rect2i\<class_Rect2i\>\`)
  \|void\|                                                                         :ref:\`window_set_position\<class_DisplayServer_method_window_set_position\>\`(position: :ref:\`Vector2i\<class_Vector2i\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_rect_changed_callback\<class_DisplayServer_method_window_set_rect_changed_callback\>\`(callback: :ref:\`Callable\<class_Callable\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_size\<class_DisplayServer_method_window_set_size\>\`(size: :ref:\`Vector2i\<class_Vector2i\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_title\<class_DisplayServer_method_window_set_title\>\`(title: :ref:\`String\<class_String\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_transient\<class_DisplayServer_method_window_set_transient\>\`(window_id: :ref:\`int\<class_int\>\`, parent_window_id: :ref:\`int\<class_int\>\`)
  \|void\|                                                                         :ref:\`window_set_vsync_mode\<class_DisplayServer_method_window_set_vsync_mode\>\`(vsync_mode: :ref:\`VSyncMode\<enum_DisplayServer_VSyncMode\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_window_buttons_offset\<class_DisplayServer_method_window_set_window_buttons_offset\>\`(offset: :ref:\`Vector2i\<class_Vector2i\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_set_window_event_callback\<class_DisplayServer_method_window_set_window_event_callback\>\`(callback: :ref:\`Callable\<class_Callable\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_start_drag\<class_DisplayServer_method_window_start_drag\>\`(window_id: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                                                         :ref:\`window_start_resize\<class_DisplayServer_method_window_start_resize\>\`(edge: :ref:\`WindowResizeEdge\<enum_DisplayServer_WindowResizeEdge\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
  -------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Feature**: :ref:\`🔗\<enum_DisplayServer_Feature\>\`

:ref:\`Feature\<enum_DisplayServer_Feature\>\` **FEATURE_GLOBAL_MENU** =
`0`{.docutils .literal}

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Display server supports global menu. This allows the application to
display its menu items in the operating system\'s top bar. **macOS**

:ref:\`Feature\<enum_DisplayServer_Feature\>\` **FEATURE_SUBWINDOWS** =
`1`{.docutils .literal}

Display server supports multiple windows that can be moved outside of
the main window. **Windows, macOS, Linux (X11)**

:ref:\`Feature\<enum_DisplayServer_Feature\>\` **FEATURE_TOUCHSCREEN** =
`2`{.docutils .literal}

Display server supports touchscreen input. **Windows, Linux (X11),
Android, iOS, Web**

:ref:\`Feature\<enum_DisplayServer_Feature\>\` **FEATURE_MOUSE** =
`3`{.docutils .literal}

Display server supports mouse input. **Windows, macOS, Linux
(X11/Wayland), Android, Web**

:ref:\`Feature\<enum_DisplayServer_Feature\>\` **FEATURE_MOUSE_WARP** =
`4`{.docutils .literal}

Display server supports warping mouse coordinates to keep the mouse
cursor constrained within an area, but looping when one of the edges is
reached. **Windows, macOS, Linux (X11/Wayland)**

:ref:\`Feature\<enum_DisplayServer_Feature\>\` **FEATURE_CLIPBOARD** =
`5`{.docutils .literal}

Display server supports setting and getting clipboard data. See also
:ref:\`FEATURE_CLIPBOARD_PRIMARY\<class_DisplayServer_constant_FEATURE_CLIPBOARD_PRIMARY\>\`.
**Windows, macOS, Linux (X11/Wayland), Android, iOS, Web**

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_VIRTUAL_KEYBOARD** = `6`{.docutils .literal}

Display server supports popping up a virtual keyboard when requested to
input text without a physical keyboard. **Android, iOS, Web**

:ref:\`Feature\<enum_DisplayServer_Feature\>\` **FEATURE_CURSOR_SHAPE**
= `7`{.docutils .literal}

Display server supports setting the mouse cursor shape to be different
from the default. **Windows, macOS, Linux (X11/Wayland), Android, Web**

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_CUSTOM_CURSOR_SHAPE** = `8`{.docutils .literal}

Display server supports setting the mouse cursor shape to a custom
image. **Windows, macOS, Linux (X11/Wayland), Web**

:ref:\`Feature\<enum_DisplayServer_Feature\>\` **FEATURE_NATIVE_DIALOG**
= `9`{.docutils .literal}

Display server supports spawning text dialogs using the operating
system\'s native look-and-feel. See
:ref:\`dialog_show()\<class_DisplayServer_method_dialog_show\>\`.
**Windows, macOS**

:ref:\`Feature\<enum_DisplayServer_Feature\>\` **FEATURE_IME** =
`10`{.docutils .literal}

Display server supports [Input Method
Editor](https://en.wikipedia.org/wiki/Input_method){.reference
.external}, which is commonly used for inputting Chinese/Japanese/Korean
text. This is handled by the operating system, rather than by Godot.
**Windows, macOS, Linux (X11)**

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_WINDOW_TRANSPARENCY** = `11`{.docutils .literal}

Display server supports windows can use per-pixel transparency to make
windows behind them partially or fully visible. **Windows, macOS, Linux
(X11/Wayland), Android**

:ref:\`Feature\<enum_DisplayServer_Feature\>\` **FEATURE_HIDPI** =
`12`{.docutils .literal}

Display server supports querying the operating system\'s display scale
factor. This allows automatically detecting the hiDPI display
*reliably*, instead of guessing based on the screen resolution and the
display\'s reported DPI (which might be unreliable due to broken monitor
EDID). **Windows, Linux (Wayland), macOS**

:ref:\`Feature\<enum_DisplayServer_Feature\>\` **FEATURE_ICON** =
`13`{.docutils .literal}

Display server supports changing the window icon (usually displayed in
the top-left corner). **Windows, macOS, Linux (X11/Wayland)**

**Note:** Use on Wayland requires the compositor to implement the
[xdg_toplevel_icon_v1](https://wayland.app/protocols/xdg-toplevel-icon-v1#xdg_toplevel_icon_v1){.reference
.external} protocol, which not all compositors do. See
[xdg_toplevel_icon_v1#compositor-support](https://wayland.app/protocols/xdg-toplevel-icon-v1#compositor-support){.reference
.external} for more information on individual compositor support.

:ref:\`Feature\<enum_DisplayServer_Feature\>\` **FEATURE_NATIVE_ICON** =
`14`{.docutils .literal}

Display server supports changing the window icon (usually displayed in
the top-left corner). **Windows, macOS**

:ref:\`Feature\<enum_DisplayServer_Feature\>\` **FEATURE_ORIENTATION** =
`15`{.docutils .literal}

Display server supports changing the screen orientation. **Android,
iOS**

:ref:\`Feature\<enum_DisplayServer_Feature\>\` **FEATURE_SWAP_BUFFERS**
= `16`{.docutils .literal}

Display server supports V-Sync status can be changed from the default
(which is forced to be enabled platforms not supporting this feature).
**Windows, macOS, Linux (X11/Wayland)**

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_CLIPBOARD_PRIMARY** = `18`{.docutils .literal}

Display server supports Primary clipboard can be used. This is a
different clipboard from
:ref:\`FEATURE_CLIPBOARD\<class_DisplayServer_constant_FEATURE_CLIPBOARD\>\`.
**Linux (X11/Wayland)**

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_TEXT_TO_SPEECH** = `19`{.docutils .literal}

Display server supports text-to-speech. See `tts_*`{.docutils .literal}
methods. **Windows, macOS, Linux (X11/Wayland), Android, iOS, Web**

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_EXTEND_TO_TITLE** = `20`{.docutils .literal}

Display server supports expanding window content to the title. See
:ref:\`WINDOW_FLAG_EXTEND_TO_TITLE\<class_DisplayServer_constant_WINDOW_FLAG_EXTEND_TO_TITLE\>\`.
**macOS**

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_SCREEN_CAPTURE** = `21`{.docutils .literal}

Display server supports reading screen pixels. See
:ref:\`screen_get_pixel()\<class_DisplayServer_method_screen_get_pixel\>\`.

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_STATUS_INDICATOR** = `22`{.docutils .literal}

Display server supports application status indicators.

:ref:\`Feature\<enum_DisplayServer_Feature\>\` **FEATURE_NATIVE_HELP** =
`23`{.docutils .literal}

Display server supports native help system search callbacks. See
:ref:\`help_set_search_callbacks()\<class_DisplayServer_method_help_set_search_callbacks\>\`.

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_NATIVE_DIALOG_INPUT** = `24`{.docutils .literal}

Display server supports spawning text input dialogs using the operating
system\'s native look-and-feel. See
:ref:\`dialog_input_text()\<class_DisplayServer_method_dialog_input_text\>\`.
**Windows, macOS**

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_NATIVE_DIALOG_FILE** = `25`{.docutils .literal}

Display server supports spawning dialogs for selecting files or
directories using the operating system\'s native look-and-feel. See
:ref:\`file_dialog_show()\<class_DisplayServer_method_file_dialog_show\>\`.
**Windows, macOS, Linux (X11/Wayland), Android**

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_NATIVE_DIALOG_FILE_EXTRA** = `26`{.docutils .literal}

The display server supports all features of
:ref:\`FEATURE_NATIVE_DIALOG_FILE\<class_DisplayServer_constant_FEATURE_NATIVE_DIALOG_FILE\>\`,
with the added functionality of Options and native dialog file access to
[`res://`{.docutils .literal}](.pre) and [`user://`{.docutils
.literal}](.pre) paths. See
:ref:\`file_dialog_show()\<class_DisplayServer_method_file_dialog_show\>\`
and
:ref:\`file_dialog_with_options_show()\<class_DisplayServer_method_file_dialog_with_options_show\>\`.
**Windows, macOS, Linux (X11/Wayland)**

:ref:\`Feature\<enum_DisplayServer_Feature\>\` **FEATURE_WINDOW_DRAG** =
`27`{.docutils .literal}

The display server supports initiating window drag and resize operations
on demand. See
:ref:\`window_start_drag()\<class_DisplayServer_method_window_start_drag\>\`
and
:ref:\`window_start_resize()\<class_DisplayServer_method_window_start_resize\>\`.

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_SCREEN_EXCLUDE_FROM_CAPTURE** = `28`{.docutils .literal}

Display server supports
:ref:\`WINDOW_FLAG_EXCLUDE_FROM_CAPTURE\<class_DisplayServer_constant_WINDOW_FLAG_EXCLUDE_FROM_CAPTURE\>\`
window flag. **Windows, macOS**

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_WINDOW_EMBEDDING** = `29`{.docutils .literal}

Display server supports embedding a window from another process.
**Windows, Linux (X11), macOS**

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_NATIVE_DIALOG_FILE_MIME** = `30`{.docutils .literal}

Native file selection dialog supports MIME types as filters.

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_EMOJI_AND_SYMBOL_PICKER** = `31`{.docutils .literal}

Display server supports system emoji and symbol picker. **Windows,
macOS**

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_NATIVE_COLOR_PICKER** = `32`{.docutils .literal}

Display server supports native color picker. **Linux (X11/Wayland)**

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_SELF_FITTING_WINDOWS** = `33`{.docutils .literal}

Display server automatically fits popups according to the screen
boundaries. Window nodes should not attempt to do that themselves.

:ref:\`Feature\<enum_DisplayServer_Feature\>\`
**FEATURE_ACCESSIBILITY_SCREEN_READER** = `34`{.docutils .literal}

Display server supports interaction with screen reader or Braille
display. **Linux (X11/Wayland), macOS, Windows**

------------------------------------------------------------------------

enum **AccessibilityRole**:
:ref:\`🔗\<enum_DisplayServer_AccessibilityRole\>\`

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_UNKNOWN** = `0`{.docutils .literal}

Unknown or custom role.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_DEFAULT_BUTTON** = `1`{.docutils .literal}

Default dialog button element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_AUDIO** = `2`{.docutils .literal}

Audio player element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_VIDEO** = `3`{.docutils .literal}

Video player element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_STATIC_TEXT** = `4`{.docutils .literal}

Non-editable text label.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_CONTAINER** = `5`{.docutils .literal}

Container element. Elements with this role are used for internal
structure and ignored by screen readers.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_PANEL** = `6`{.docutils .literal}

Panel container element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_BUTTON** = `7`{.docutils .literal}

Button element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_LINK** = `8`{.docutils .literal}

Link element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_CHECK_BOX** = `9`{.docutils .literal}

Check box element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_RADIO_BUTTON** = `10`{.docutils .literal}

Radio button element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_CHECK_BUTTON** = `11`{.docutils .literal}

Check button element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_SCROLL_BAR** = `12`{.docutils .literal}

Scroll bar element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_SCROLL_VIEW** = `13`{.docutils .literal}

Scroll container element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_SPLITTER** = `14`{.docutils .literal}

Container splitter handle element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_SLIDER** = `15`{.docutils .literal}

Slider element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_SPIN_BUTTON** = `16`{.docutils .literal}

Spin box element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_PROGRESS_INDICATOR** = `17`{.docutils .literal}

Progress indicator element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_TEXT_FIELD** = `18`{.docutils .literal}

Editable text field element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_MULTILINE_TEXT_FIELD** = `19`{.docutils .literal}

Multiline editable text field element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_COLOR_PICKER** = `20`{.docutils .literal}

Color picker element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_TABLE** = `21`{.docutils .literal}

Table element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_CELL** = `22`{.docutils .literal}

Table/tree cell element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_ROW** = `23`{.docutils .literal}

Table/tree row element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_ROW_GROUP** = `24`{.docutils .literal}

Table/tree row group element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_ROW_HEADER** = `25`{.docutils .literal}

Table/tree row header element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_COLUMN_HEADER** = `26`{.docutils .literal}

Table/tree column header element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_TREE** = `27`{.docutils .literal}

Tree view element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_TREE_ITEM** = `28`{.docutils .literal}

Tree view item element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_LIST** = `29`{.docutils .literal}

List element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_LIST_ITEM** = `30`{.docutils .literal}

List item element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_LIST_BOX** = `31`{.docutils .literal}

List view element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_LIST_BOX_OPTION** = `32`{.docutils .literal}

List view item element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_TAB_BAR** = `33`{.docutils .literal}

Tab bar element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_TAB** = `34`{.docutils .literal}

Tab bar item element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_TAB_PANEL** = `35`{.docutils .literal}

Tab panel element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_MENU_BAR** = `36`{.docutils .literal}

Menu bar element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_MENU** = `37`{.docutils .literal}

Popup menu element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_MENU_ITEM** = `38`{.docutils .literal}

Popup menu item element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_MENU_ITEM_CHECK_BOX** = `39`{.docutils .literal}

Popup menu check button item element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_MENU_ITEM_RADIO** = `40`{.docutils .literal}

Popup menu radio button item element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_IMAGE** = `41`{.docutils .literal}

Image element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_WINDOW** = `42`{.docutils .literal}

Window element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_TITLE_BAR** = `43`{.docutils .literal}

Embedded window title bar element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_DIALOG** = `44`{.docutils .literal}

Dialog window element.

:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`
**ROLE_TOOLTIP** = `45`{.docutils .literal}

Tooltip element.

------------------------------------------------------------------------

enum **AccessibilityPopupType**:
:ref:\`🔗\<enum_DisplayServer_AccessibilityPopupType\>\`

:ref:\`AccessibilityPopupType\<enum_DisplayServer_AccessibilityPopupType\>\`
**POPUP_MENU** = `0`{.docutils .literal}

Popup menu.

:ref:\`AccessibilityPopupType\<enum_DisplayServer_AccessibilityPopupType\>\`
**POPUP_LIST** = `1`{.docutils .literal}

Popup list.

:ref:\`AccessibilityPopupType\<enum_DisplayServer_AccessibilityPopupType\>\`
**POPUP_TREE** = `2`{.docutils .literal}

Popup tree view.

:ref:\`AccessibilityPopupType\<enum_DisplayServer_AccessibilityPopupType\>\`
**POPUP_DIALOG** = `3`{.docutils .literal}

Popup dialog.

------------------------------------------------------------------------

enum **AccessibilityFlags**:
:ref:\`🔗\<enum_DisplayServer_AccessibilityFlags\>\`

:ref:\`AccessibilityFlags\<enum_DisplayServer_AccessibilityFlags\>\`
**FLAG_HIDDEN** = `0`{.docutils .literal}

Element is hidden for accessibility tools.

:ref:\`AccessibilityFlags\<enum_DisplayServer_AccessibilityFlags\>\`
**FLAG_MULTISELECTABLE** = `1`{.docutils .literal}

Element supports multiple item selection.

:ref:\`AccessibilityFlags\<enum_DisplayServer_AccessibilityFlags\>\`
**FLAG_REQUIRED** = `2`{.docutils .literal}

Element require user input.

:ref:\`AccessibilityFlags\<enum_DisplayServer_AccessibilityFlags\>\`
**FLAG_VISITED** = `3`{.docutils .literal}

Element is a visited link.

:ref:\`AccessibilityFlags\<enum_DisplayServer_AccessibilityFlags\>\`
**FLAG_BUSY** = `4`{.docutils .literal}

Element content is not ready (e.g. loading).

:ref:\`AccessibilityFlags\<enum_DisplayServer_AccessibilityFlags\>\`
**FLAG_MODAL** = `5`{.docutils .literal}

Element is modal window.

:ref:\`AccessibilityFlags\<enum_DisplayServer_AccessibilityFlags\>\`
**FLAG_TOUCH_PASSTHROUGH** = `6`{.docutils .literal}

Element allows touches to be passed through when a screen reader is in
touch exploration mode.

:ref:\`AccessibilityFlags\<enum_DisplayServer_AccessibilityFlags\>\`
**FLAG_READONLY** = `7`{.docutils .literal}

Element is text field with selectable but read-only text.

:ref:\`AccessibilityFlags\<enum_DisplayServer_AccessibilityFlags\>\`
**FLAG_DISABLED** = `8`{.docutils .literal}

Element is disabled.

:ref:\`AccessibilityFlags\<enum_DisplayServer_AccessibilityFlags\>\`
**FLAG_CLIPS_CHILDREN** = `9`{.docutils .literal}

Element clips children.

------------------------------------------------------------------------

enum **AccessibilityAction**:
:ref:\`🔗\<enum_DisplayServer_AccessibilityAction\>\`

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_CLICK** = `0`{.docutils .literal}

Single click action, callback argument is not set.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_FOCUS** = `1`{.docutils .literal}

Focus action, callback argument is not set.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_BLUR** = `2`{.docutils .literal}

Blur action, callback argument is not set.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_COLLAPSE** = `3`{.docutils .literal}

Collapse action, callback argument is not set.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_EXPAND** = `4`{.docutils .literal}

Expand action, callback argument is not set.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_DECREMENT** = `5`{.docutils .literal}

Decrement action, callback argument is not set.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_INCREMENT** = `6`{.docutils .literal}

Increment action, callback argument is not set.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_HIDE_TOOLTIP** = `7`{.docutils .literal}

Hide tooltip action, callback argument is not set.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_SHOW_TOOLTIP** = `8`{.docutils .literal}

Show tooltip action, callback argument is not set.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_SET_TEXT_SELECTION** = `9`{.docutils .literal}

Set text selection action, callback argument is set to
:ref:\`Dictionary\<class_Dictionary\>\` with the following keys:

- `"start_element"`{.docutils .literal} accessibility element of the
  selection start.
- `"start_char"`{.docutils .literal} character offset relative to the
  accessibility element of the selection start.
- `"end_element"`{.docutils .literal} accessibility element of the
  selection end.
- `"end_char"`{.docutils .literal} character offset relative to the
  accessibility element of the selection end.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_REPLACE_SELECTED_TEXT** = `10`{.docutils .literal}

Replace text action, callback argument is set to
:ref:\`String\<class_String\>\` with the replacement text.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_SCROLL_BACKWARD** = `11`{.docutils .literal}

Scroll backward action, callback argument is not set.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_SCROLL_DOWN** = `12`{.docutils .literal}

Scroll down action, callback argument is set to
:ref:\`AccessibilityScrollUnit\<enum_DisplayServer_AccessibilityScrollUnit\>\`.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_SCROLL_FORWARD** = `13`{.docutils .literal}

Scroll forward action, callback argument is not set.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_SCROLL_LEFT** = `14`{.docutils .literal}

Scroll left action, callback argument is set to
:ref:\`AccessibilityScrollUnit\<enum_DisplayServer_AccessibilityScrollUnit\>\`.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_SCROLL_RIGHT** = `15`{.docutils .literal}

Scroll right action, callback argument is set to
:ref:\`AccessibilityScrollUnit\<enum_DisplayServer_AccessibilityScrollUnit\>\`.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_SCROLL_UP** = `16`{.docutils .literal}

Scroll up action, callback argument is set to
:ref:\`AccessibilityScrollUnit\<enum_DisplayServer_AccessibilityScrollUnit\>\`.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_SCROLL_INTO_VIEW** = `17`{.docutils .literal}

Scroll into view action, callback argument is set to
:ref:\`AccessibilityScrollHint\<enum_DisplayServer_AccessibilityScrollHint\>\`.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_SCROLL_TO_POINT** = `18`{.docutils .literal}

Scroll to point action, callback argument is set to
:ref:\`Vector2\<class_Vector2\>\` with the relative point coordinates.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_SET_SCROLL_OFFSET** = `19`{.docutils .literal}

Set scroll offset action, callback argument is set to
:ref:\`Vector2\<class_Vector2\>\` with the scroll offset.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_SET_VALUE** = `20`{.docutils .literal}

Set value action, callback argument is set to
:ref:\`String\<class_String\>\` or number with the new value.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_SHOW_CONTEXT_MENU** = `21`{.docutils .literal}

Show context menu action, callback argument is not set.

:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`
**ACTION_CUSTOM** = `22`{.docutils .literal}

Custom action, callback argument is set to the integer action ID.

------------------------------------------------------------------------

enum **AccessibilityLiveMode**:
:ref:\`🔗\<enum_DisplayServer_AccessibilityLiveMode\>\`

:ref:\`AccessibilityLiveMode\<enum_DisplayServer_AccessibilityLiveMode\>\`
**LIVE_OFF** = `0`{.docutils .literal}

Indicates that updates to the live region should not be presented.

:ref:\`AccessibilityLiveMode\<enum_DisplayServer_AccessibilityLiveMode\>\`
**LIVE_POLITE** = `1`{.docutils .literal}

Indicates that updates to the live region should be presented at the
next opportunity (for example at the end of speaking the current
sentence).

:ref:\`AccessibilityLiveMode\<enum_DisplayServer_AccessibilityLiveMode\>\`
**LIVE_ASSERTIVE** = `2`{.docutils .literal}

Indicates that updates to the live region have the highest priority and
should be presented immediately.

------------------------------------------------------------------------

enum **AccessibilityScrollUnit**:
:ref:\`🔗\<enum_DisplayServer_AccessibilityScrollUnit\>\`

:ref:\`AccessibilityScrollUnit\<enum_DisplayServer_AccessibilityScrollUnit\>\`
**SCROLL_UNIT_ITEM** = `0`{.docutils .literal}

The amount by which to scroll. A single item of a list, line of text.

:ref:\`AccessibilityScrollUnit\<enum_DisplayServer_AccessibilityScrollUnit\>\`
**SCROLL_UNIT_PAGE** = `1`{.docutils .literal}

The amount by which to scroll. A single page.

------------------------------------------------------------------------

enum **AccessibilityScrollHint**:
:ref:\`🔗\<enum_DisplayServer_AccessibilityScrollHint\>\`

:ref:\`AccessibilityScrollHint\<enum_DisplayServer_AccessibilityScrollHint\>\`
**SCROLL_HINT_TOP_LEFT** = `0`{.docutils .literal}

A preferred position for the node scrolled into view. Top-left edge of
the scroll container.

:ref:\`AccessibilityScrollHint\<enum_DisplayServer_AccessibilityScrollHint\>\`
**SCROLL_HINT_BOTTOM_RIGHT** = `1`{.docutils .literal}

A preferred position for the node scrolled into view. Bottom-right edge
of the scroll container.

:ref:\`AccessibilityScrollHint\<enum_DisplayServer_AccessibilityScrollHint\>\`
**SCROLL_HINT_TOP_EDGE** = `2`{.docutils .literal}

A preferred position for the node scrolled into view. Top edge of the
scroll container.

:ref:\`AccessibilityScrollHint\<enum_DisplayServer_AccessibilityScrollHint\>\`
**SCROLL_HINT_BOTTOM_EDGE** = `3`{.docutils .literal}

A preferred position for the node scrolled into view. Bottom edge of the
scroll container.

:ref:\`AccessibilityScrollHint\<enum_DisplayServer_AccessibilityScrollHint\>\`
**SCROLL_HINT_LEFT_EDGE** = `4`{.docutils .literal}

A preferred position for the node scrolled into view. Left edge of the
scroll container.

:ref:\`AccessibilityScrollHint\<enum_DisplayServer_AccessibilityScrollHint\>\`
**SCROLL_HINT_RIGHT_EDGE** = `5`{.docutils .literal}

A preferred position for the node scrolled into view. Right edge of the
scroll container.

------------------------------------------------------------------------

enum **MouseMode**: :ref:\`🔗\<enum_DisplayServer_MouseMode\>\`

:ref:\`MouseMode\<enum_DisplayServer_MouseMode\>\`
**MOUSE_MODE_VISIBLE** = `0`{.docutils .literal}

Makes the mouse cursor visible if it is hidden.

:ref:\`MouseMode\<enum_DisplayServer_MouseMode\>\` **MOUSE_MODE_HIDDEN**
= `1`{.docutils .literal}

Makes the mouse cursor hidden if it is visible.

:ref:\`MouseMode\<enum_DisplayServer_MouseMode\>\`
**MOUSE_MODE_CAPTURED** = `2`{.docutils .literal}

Captures the mouse. The mouse will be hidden and its position locked at
the center of the window manager\'s window.

**Note:** If you want to process the mouse\'s movement in this mode, you
need to use
:ref:\`InputEventMouseMotion.relative\<class_InputEventMouseMotion_property_relative\>\`.

:ref:\`MouseMode\<enum_DisplayServer_MouseMode\>\`
**MOUSE_MODE_CONFINED** = `3`{.docutils .literal}

Confines the mouse cursor to the game window, and make it visible.

:ref:\`MouseMode\<enum_DisplayServer_MouseMode\>\`
**MOUSE_MODE_CONFINED_HIDDEN** = `4`{.docutils .literal}

Confines the mouse cursor to the game window, and make it hidden.

:ref:\`MouseMode\<enum_DisplayServer_MouseMode\>\` **MOUSE_MODE_MAX** =
`5`{.docutils .literal}

Max value of the :ref:\`MouseMode\<enum_DisplayServer_MouseMode\>\`.

------------------------------------------------------------------------

enum **ScreenOrientation**:
:ref:\`🔗\<enum_DisplayServer_ScreenOrientation\>\`

:ref:\`ScreenOrientation\<enum_DisplayServer_ScreenOrientation\>\`
**SCREEN_LANDSCAPE** = `0`{.docutils .literal}

Default landscape orientation.

:ref:\`ScreenOrientation\<enum_DisplayServer_ScreenOrientation\>\`
**SCREEN_PORTRAIT** = `1`{.docutils .literal}

Default portrait orientation.

:ref:\`ScreenOrientation\<enum_DisplayServer_ScreenOrientation\>\`
**SCREEN_REVERSE_LANDSCAPE** = `2`{.docutils .literal}

Reverse landscape orientation (upside down).

:ref:\`ScreenOrientation\<enum_DisplayServer_ScreenOrientation\>\`
**SCREEN_REVERSE_PORTRAIT** = `3`{.docutils .literal}

Reverse portrait orientation (upside down).

:ref:\`ScreenOrientation\<enum_DisplayServer_ScreenOrientation\>\`
**SCREEN_SENSOR_LANDSCAPE** = `4`{.docutils .literal}

Automatic landscape orientation (default or reverse depending on
sensor).

:ref:\`ScreenOrientation\<enum_DisplayServer_ScreenOrientation\>\`
**SCREEN_SENSOR_PORTRAIT** = `5`{.docutils .literal}

Automatic portrait orientation (default or reverse depending on sensor).

:ref:\`ScreenOrientation\<enum_DisplayServer_ScreenOrientation\>\`
**SCREEN_SENSOR** = `6`{.docutils .literal}

Automatic landscape or portrait orientation (default or reverse
depending on sensor).

------------------------------------------------------------------------

enum **VirtualKeyboardType**:
:ref:\`🔗\<enum_DisplayServer_VirtualKeyboardType\>\`

:ref:\`VirtualKeyboardType\<enum_DisplayServer_VirtualKeyboardType\>\`
**KEYBOARD_TYPE_DEFAULT** = `0`{.docutils .literal}

Default text virtual keyboard.

:ref:\`VirtualKeyboardType\<enum_DisplayServer_VirtualKeyboardType\>\`
**KEYBOARD_TYPE_MULTILINE** = `1`{.docutils .literal}

Multiline virtual keyboard.

:ref:\`VirtualKeyboardType\<enum_DisplayServer_VirtualKeyboardType\>\`
**KEYBOARD_TYPE_NUMBER** = `2`{.docutils .literal}

Virtual number keypad, useful for PIN entry.

:ref:\`VirtualKeyboardType\<enum_DisplayServer_VirtualKeyboardType\>\`
**KEYBOARD_TYPE_NUMBER_DECIMAL** = `3`{.docutils .literal}

Virtual number keypad, useful for entering fractional numbers.

:ref:\`VirtualKeyboardType\<enum_DisplayServer_VirtualKeyboardType\>\`
**KEYBOARD_TYPE_PHONE** = `4`{.docutils .literal}

Virtual phone number keypad.

:ref:\`VirtualKeyboardType\<enum_DisplayServer_VirtualKeyboardType\>\`
**KEYBOARD_TYPE_EMAIL_ADDRESS** = `5`{.docutils .literal}

Virtual keyboard with additional keys to assist with typing email
addresses.

:ref:\`VirtualKeyboardType\<enum_DisplayServer_VirtualKeyboardType\>\`
**KEYBOARD_TYPE_PASSWORD** = `6`{.docutils .literal}

Virtual keyboard for entering a password. On most platforms, this should
disable autocomplete and autocapitalization.

**Note:** This is not supported on Web. Instead, this behaves
identically to
:ref:\`KEYBOARD_TYPE_DEFAULT\<class_DisplayServer_constant_KEYBOARD_TYPE_DEFAULT\>\`.

:ref:\`VirtualKeyboardType\<enum_DisplayServer_VirtualKeyboardType\>\`
**KEYBOARD_TYPE_URL** = `7`{.docutils .literal}

Virtual keyboard with additional keys to assist with typing URLs.

------------------------------------------------------------------------

enum **CursorShape**: :ref:\`🔗\<enum_DisplayServer_CursorShape\>\`

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\` **CURSOR_ARROW**
= `0`{.docutils .literal}

Arrow cursor shape. This is the default when not pointing anything that
overrides the mouse cursor, such as a
:ref:\`LineEdit\<class_LineEdit\>\` or
:ref:\`TextEdit\<class_TextEdit\>\`.

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\` **CURSOR_IBEAM**
= `1`{.docutils .literal}

I-beam cursor shape. This is used by default when hovering a control
that accepts text input, such as :ref:\`LineEdit\<class_LineEdit\>\` or
:ref:\`TextEdit\<class_TextEdit\>\`.

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\`
**CURSOR_POINTING_HAND** = `2`{.docutils .literal}

Pointing hand cursor shape. This is used by default when hovering a
:ref:\`LinkButton\<class_LinkButton\>\` or a URL tag in a
:ref:\`RichTextLabel\<class_RichTextLabel\>\`.

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\` **CURSOR_CROSS**
= `3`{.docutils .literal}

Crosshair cursor. This is intended to be displayed when the user needs
precise aim over an element, such as a rectangle selection tool or a
color picker.

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\` **CURSOR_WAIT** =
`4`{.docutils .literal}

Wait cursor. On most cursor themes, this displays a spinning icon
*besides* the arrow. Intended to be used for non-blocking operations
(when the user can do something else at the moment). See also
:ref:\`CURSOR_BUSY\<class_DisplayServer_constant_CURSOR_BUSY\>\`.

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\` **CURSOR_BUSY** =
`5`{.docutils .literal}

Wait cursor. On most cursor themes, this *replaces* the arrow with a
spinning icon. Intended to be used for blocking operations (when the
user can\'t do anything else at the moment). See also
:ref:\`CURSOR_WAIT\<class_DisplayServer_constant_CURSOR_WAIT\>\`.

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\` **CURSOR_DRAG** =
`6`{.docutils .literal}

Dragging hand cursor. This is displayed during drag-and-drop operations.
See also
:ref:\`CURSOR_CAN_DROP\<class_DisplayServer_constant_CURSOR_CAN_DROP\>\`.

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\`
**CURSOR_CAN_DROP** = `7`{.docutils .literal}

\"Can drop\" cursor. This is displayed during drag-and-drop operations
if hovering over a :ref:\`Control\<class_Control\>\` that can accept the
drag-and-drop event. On most cursor themes, this displays a dragging
hand with an arrow symbol besides it. See also
:ref:\`CURSOR_DRAG\<class_DisplayServer_constant_CURSOR_DRAG\>\`.

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\`
**CURSOR_FORBIDDEN** = `8`{.docutils .literal}

Forbidden cursor. This is displayed during drag-and-drop operations if
the hovered :ref:\`Control\<class_Control\>\` can\'t accept the
drag-and-drop event.

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\` **CURSOR_VSIZE**
= `9`{.docutils .literal}

Vertical resize cursor. Intended to be displayed when the hovered
:ref:\`Control\<class_Control\>\` can be vertically resized using the
mouse. See also
:ref:\`CURSOR_VSPLIT\<class_DisplayServer_constant_CURSOR_VSPLIT\>\`.

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\` **CURSOR_HSIZE**
= `10`{.docutils .literal}

Horizontal resize cursor. Intended to be displayed when the hovered
:ref:\`Control\<class_Control\>\` can be horizontally resized using the
mouse. See also
:ref:\`CURSOR_HSPLIT\<class_DisplayServer_constant_CURSOR_HSPLIT\>\`.

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\`
**CURSOR_BDIAGSIZE** = `11`{.docutils .literal}

Secondary diagonal resize cursor (top-right/bottom-left). Intended to be
displayed when the hovered :ref:\`Control\<class_Control\>\` can be
resized on both axes at once using the mouse.

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\`
**CURSOR_FDIAGSIZE** = `12`{.docutils .literal}

Main diagonal resize cursor (top-left/bottom-right). Intended to be
displayed when the hovered :ref:\`Control\<class_Control\>\` can be
resized on both axes at once using the mouse.

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\` **CURSOR_MOVE** =
`13`{.docutils .literal}

Move cursor. Intended to be displayed when the hovered
:ref:\`Control\<class_Control\>\` can be moved using the mouse.

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\` **CURSOR_VSPLIT**
= `14`{.docutils .literal}

Vertical split cursor. This is displayed when hovering a
:ref:\`Control\<class_Control\>\` with splits that can be vertically
resized using the mouse, such as
:ref:\`VSplitContainer\<class_VSplitContainer\>\`. On some cursor
themes, this cursor may have the same appearance as
:ref:\`CURSOR_VSIZE\<class_DisplayServer_constant_CURSOR_VSIZE\>\`.

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\` **CURSOR_HSPLIT**
= `15`{.docutils .literal}

Horizontal split cursor. This is displayed when hovering a
:ref:\`Control\<class_Control\>\` with splits that can be horizontally
resized using the mouse, such as
:ref:\`HSplitContainer\<class_HSplitContainer\>\`. On some cursor
themes, this cursor may have the same appearance as
:ref:\`CURSOR_HSIZE\<class_DisplayServer_constant_CURSOR_HSIZE\>\`.

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\` **CURSOR_HELP** =
`16`{.docutils .literal}

Help cursor. On most cursor themes, this displays a question mark icon
instead of the mouse cursor. Intended to be used when the user has
requested help on the next element that will be clicked.

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\` **CURSOR_MAX** =
`17`{.docutils .literal}

Represents the size of the
:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\` enum.

------------------------------------------------------------------------

enum **FileDialogMode**:
:ref:\`🔗\<enum_DisplayServer_FileDialogMode\>\`

:ref:\`FileDialogMode\<enum_DisplayServer_FileDialogMode\>\`
**FILE_DIALOG_MODE_OPEN_FILE** = `0`{.docutils .literal}

The native file dialog allows selecting one, and only one file.

:ref:\`FileDialogMode\<enum_DisplayServer_FileDialogMode\>\`
**FILE_DIALOG_MODE_OPEN_FILES** = `1`{.docutils .literal}

The native file dialog allows selecting multiple files.

:ref:\`FileDialogMode\<enum_DisplayServer_FileDialogMode\>\`
**FILE_DIALOG_MODE_OPEN_DIR** = `2`{.docutils .literal}

The native file dialog only allows selecting a directory, disallowing
the selection of any file.

:ref:\`FileDialogMode\<enum_DisplayServer_FileDialogMode\>\`
**FILE_DIALOG_MODE_OPEN_ANY** = `3`{.docutils .literal}

The native file dialog allows selecting one file or directory.

:ref:\`FileDialogMode\<enum_DisplayServer_FileDialogMode\>\`
**FILE_DIALOG_MODE_SAVE_FILE** = `4`{.docutils .literal}

The native file dialog will warn when a file exists.

------------------------------------------------------------------------

enum **WindowMode**: :ref:\`🔗\<enum_DisplayServer_WindowMode\>\`

:ref:\`WindowMode\<enum_DisplayServer_WindowMode\>\`
**WINDOW_MODE_WINDOWED** = `0`{.docutils .literal}

Windowed mode, i.e. :ref:\`Window\<class_Window\>\` doesn\'t occupy the
whole screen (unless set to the size of the screen).

:ref:\`WindowMode\<enum_DisplayServer_WindowMode\>\`
**WINDOW_MODE_MINIMIZED** = `1`{.docutils .literal}

Minimized window mode, i.e. :ref:\`Window\<class_Window\>\` is not
visible and available on window manager\'s window list. Normally happens
when the minimize button is pressed.

:ref:\`WindowMode\<enum_DisplayServer_WindowMode\>\`
**WINDOW_MODE_MAXIMIZED** = `2`{.docutils .literal}

Maximized window mode, i.e. :ref:\`Window\<class_Window\>\` will occupy
whole screen area except task bar and still display its borders.
Normally happens when the maximize button is pressed.

:ref:\`WindowMode\<enum_DisplayServer_WindowMode\>\`
**WINDOW_MODE_FULLSCREEN** = `3`{.docutils .literal}

Full screen mode with full multi-window support.

Full screen window covers the entire display area of a screen and has no
decorations. The display\'s video mode is not changed.

**On Android:** This enables immersive mode.

**On macOS:** A new desktop is used to display the running project.

**Note:** Regardless of the platform, enabling full screen will change
the window size to match the monitor\'s size. Therefore, make sure your
project supports :doc:\`multiple resolutions
\<../tutorials/rendering/multiple_resolutions\>\` when enabling full
screen mode.

:ref:\`WindowMode\<enum_DisplayServer_WindowMode\>\`
**WINDOW_MODE_EXCLUSIVE_FULLSCREEN** = `4`{.docutils .literal}

A single window full screen mode. This mode has less overhead, but only
one window can be open on a given screen at a time (opening a child
window or application switching will trigger a full screen transition).

Full screen window covers the entire display area of a screen and has no
border or decorations. The display\'s video mode is not changed.

**Note:** This mode might not work with screen recording software.

**On Android:** This enables immersive mode.

**On Windows:** Depending on video driver, full screen transition might
cause screens to go black for a moment.

**On macOS:** A new desktop is used to display the running project.
Exclusive full screen mode prevents Dock and Menu from showing up when
the mouse pointer is hovering the edge of the screen.

**On Linux (X11):** Exclusive full screen mode bypasses compositor.

**On Linux (Wayland):** Equivalent to
:ref:\`WINDOW_MODE_FULLSCREEN\<class_DisplayServer_constant_WINDOW_MODE_FULLSCREEN\>\`.

**Note:** Regardless of the platform, enabling full screen will change
the window size to match the monitor\'s size. Therefore, make sure your
project supports :doc:\`multiple resolutions
\<../tutorials/rendering/multiple_resolutions\>\` when enabling full
screen mode.

------------------------------------------------------------------------

enum **WindowFlags**: :ref:\`🔗\<enum_DisplayServer_WindowFlags\>\`

:ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`
**WINDOW_FLAG_RESIZE_DISABLED** = `0`{.docutils .literal}

The window can\'t be resized by dragging its resize grip. It\'s still
possible to resize the window using
:ref:\`window_set_size()\<class_DisplayServer_method_window_set_size\>\`.
This flag is ignored for full screen windows.

:ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`
**WINDOW_FLAG_BORDERLESS** = `1`{.docutils .literal}

The window do not have native title bar and other decorations. This flag
is ignored for full-screen windows.

:ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`
**WINDOW_FLAG_ALWAYS_ON_TOP** = `2`{.docutils .literal}

The window is floating on top of all other windows. This flag is ignored
for full-screen windows.

:ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`
**WINDOW_FLAG_TRANSPARENT** = `3`{.docutils .literal}

The window background can be transparent.

**Note:** This flag has no effect if
:ref:\`is_window_transparency_available()\<class_DisplayServer_method_is_window_transparency_available\>\`
returns `false`{.docutils .literal}.

**Note:** Transparency support is implemented on Linux (X11/Wayland),
macOS, and Windows, but availability might vary depending on GPU driver,
display manager, and compositor capabilities.

**Note:** Transparency support is implemented on Android, but can only
be enabled via
:ref:\`ProjectSettings.display/window/per_pixel_transparency/allowed\<class_ProjectSettings_property_display/window/per_pixel_transparency/allowed\>\`.
This flag has no effect on Android.

:ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`
**WINDOW_FLAG_NO_FOCUS** = `4`{.docutils .literal}

The window can\'t be focused. No-focus window will ignore all input,
except mouse clicks.

:ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`
**WINDOW_FLAG_POPUP** = `5`{.docutils .literal}

Window is part of menu or :ref:\`OptionButton\<class_OptionButton\>\`
dropdown. This flag can\'t be changed when the window is visible. An
active popup window will exclusively receive all input, without stealing
focus from its parent. Popup windows are automatically closed when uses
click outside it, or when an application is switched. Popup window must
have transient parent set (see
:ref:\`window_set_transient()\<class_DisplayServer_method_window_set_transient\>\`).

:ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`
**WINDOW_FLAG_EXTEND_TO_TITLE** = `6`{.docutils .literal}

Window content is expanded to the full size of the window. Unlike
borderless window, the frame is left intact and can be used to resize
the window, title bar is transparent, but have minimize/maximize/close
buttons.

Use
:ref:\`window_set_window_buttons_offset()\<class_DisplayServer_method_window_set_window_buttons_offset\>\`
to adjust minimize/maximize/close buttons offset.

Use
:ref:\`window_get_safe_title_margins()\<class_DisplayServer_method_window_get_safe_title_margins\>\`
to determine area under the title bar that is not covered by
decorations.

**Note:** This flag is implemented only on macOS.

:ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`
**WINDOW_FLAG_MOUSE_PASSTHROUGH** = `7`{.docutils .literal}

All mouse events are passed to the underlying window of the same
application.

:ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`
**WINDOW_FLAG_SHARP_CORNERS** = `8`{.docutils .literal}

Window style is overridden, forcing sharp corners.

**Note:** This flag is implemented only on Windows (11).

:ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`
**WINDOW_FLAG_EXCLUDE_FROM_CAPTURE** = `9`{.docutils .literal}

Window is excluded from screenshots taken by
:ref:\`screen_get_image()\<class_DisplayServer_method_screen_get_image\>\`,
:ref:\`screen_get_image_rect()\<class_DisplayServer_method_screen_get_image_rect\>\`,
and
:ref:\`screen_get_pixel()\<class_DisplayServer_method_screen_get_pixel\>\`.

**Note:** This flag is implemented on macOS and Windows (10, 20H1).

**Note:** Setting this flag will prevent standard screenshot methods
from capturing a window image, but does **NOT** guarantee that other
apps won\'t be able to capture an image. It should not be used as a DRM
or security measure.

:ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`
**WINDOW_FLAG_POPUP_WM_HINT** = `10`{.docutils .literal}

Signals the window manager that this window is supposed to be an
implementation-defined \"popup\" (usually a floating, borderless,
untileable and immovable child window).

:ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`
**WINDOW_FLAG_MINIMIZE_DISABLED** = `11`{.docutils .literal}

Window minimize button is disabled.

**Note:** This flag is implemented on macOS and Windows.

:ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`
**WINDOW_FLAG_MAXIMIZE_DISABLED** = `12`{.docutils .literal}

Window maximize button is disabled.

**Note:** This flag is implemented on macOS and Windows.

:ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`
**WINDOW_FLAG_MAX** = `13`{.docutils .literal}

Represents the size of the
:ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\` enum.

------------------------------------------------------------------------

enum **WindowEvent**: :ref:\`🔗\<enum_DisplayServer_WindowEvent\>\`

:ref:\`WindowEvent\<enum_DisplayServer_WindowEvent\>\`
**WINDOW_EVENT_MOUSE_ENTER** = `0`{.docutils .literal}

Sent when the mouse pointer enters the window.

:ref:\`WindowEvent\<enum_DisplayServer_WindowEvent\>\`
**WINDOW_EVENT_MOUSE_EXIT** = `1`{.docutils .literal}

Sent when the mouse pointer exits the window.

:ref:\`WindowEvent\<enum_DisplayServer_WindowEvent\>\`
**WINDOW_EVENT_FOCUS_IN** = `2`{.docutils .literal}

Sent when the window grabs focus.

:ref:\`WindowEvent\<enum_DisplayServer_WindowEvent\>\`
**WINDOW_EVENT_FOCUS_OUT** = `3`{.docutils .literal}

Sent when the window loses focus.

:ref:\`WindowEvent\<enum_DisplayServer_WindowEvent\>\`
**WINDOW_EVENT_CLOSE_REQUEST** = `4`{.docutils .literal}

Sent when the user has attempted to close the window (e.g. close button
is pressed).

:ref:\`WindowEvent\<enum_DisplayServer_WindowEvent\>\`
**WINDOW_EVENT_GO_BACK_REQUEST** = `5`{.docutils .literal}

Sent when the device \"Back\" button is pressed.

**Note:** This event is implemented only on Android.

:ref:\`WindowEvent\<enum_DisplayServer_WindowEvent\>\`
**WINDOW_EVENT_DPI_CHANGE** = `6`{.docutils .literal}

Sent when the window is moved to the display with different DPI, or
display DPI is changed.

**Note:** This flag is implemented only on macOS and Linux (Wayland).

:ref:\`WindowEvent\<enum_DisplayServer_WindowEvent\>\`
**WINDOW_EVENT_TITLEBAR_CHANGE** = `7`{.docutils .literal}

Sent when the window title bar decoration is changed (e.g.
:ref:\`WINDOW_FLAG_EXTEND_TO_TITLE\<class_DisplayServer_constant_WINDOW_FLAG_EXTEND_TO_TITLE\>\`
is set or window entered/exited full screen mode).

**Note:** This flag is implemented only on macOS.

:ref:\`WindowEvent\<enum_DisplayServer_WindowEvent\>\`
**WINDOW_EVENT_FORCE_CLOSE** = `8`{.docutils .literal}

Sent when the window has been forcibly closed by the display server. The
window will immediately hide and clean any internal rendering
references.

**Note:** This flag is implemented only on Linux (Wayland).

------------------------------------------------------------------------

enum **WindowResizeEdge**:
:ref:\`🔗\<enum_DisplayServer_WindowResizeEdge\>\`

:ref:\`WindowResizeEdge\<enum_DisplayServer_WindowResizeEdge\>\`
**WINDOW_EDGE_TOP_LEFT** = `0`{.docutils .literal}

Top-left edge of a window.

:ref:\`WindowResizeEdge\<enum_DisplayServer_WindowResizeEdge\>\`
**WINDOW_EDGE_TOP** = `1`{.docutils .literal}

Top edge of a window.

:ref:\`WindowResizeEdge\<enum_DisplayServer_WindowResizeEdge\>\`
**WINDOW_EDGE_TOP_RIGHT** = `2`{.docutils .literal}

Top-right edge of a window.

:ref:\`WindowResizeEdge\<enum_DisplayServer_WindowResizeEdge\>\`
**WINDOW_EDGE_LEFT** = `3`{.docutils .literal}

Left edge of a window.

:ref:\`WindowResizeEdge\<enum_DisplayServer_WindowResizeEdge\>\`
**WINDOW_EDGE_RIGHT** = `4`{.docutils .literal}

Right edge of a window.

:ref:\`WindowResizeEdge\<enum_DisplayServer_WindowResizeEdge\>\`
**WINDOW_EDGE_BOTTOM_LEFT** = `5`{.docutils .literal}

Bottom-left edge of a window.

:ref:\`WindowResizeEdge\<enum_DisplayServer_WindowResizeEdge\>\`
**WINDOW_EDGE_BOTTOM** = `6`{.docutils .literal}

Bottom edge of a window.

:ref:\`WindowResizeEdge\<enum_DisplayServer_WindowResizeEdge\>\`
**WINDOW_EDGE_BOTTOM_RIGHT** = `7`{.docutils .literal}

Bottom-right edge of a window.

:ref:\`WindowResizeEdge\<enum_DisplayServer_WindowResizeEdge\>\`
**WINDOW_EDGE_MAX** = `8`{.docutils .literal}

Represents the size of the
:ref:\`WindowResizeEdge\<enum_DisplayServer_WindowResizeEdge\>\` enum.

------------------------------------------------------------------------

enum **VSyncMode**: :ref:\`🔗\<enum_DisplayServer_VSyncMode\>\`

:ref:\`VSyncMode\<enum_DisplayServer_VSyncMode\>\` **VSYNC_DISABLED** =
`0`{.docutils .literal}

No vertical synchronization, which means the engine will display frames
as fast as possible (tearing may be visible). Framerate is unlimited
(regardless of
:ref:\`Engine.max_fps\<class_Engine_property_max_fps\>\`).

:ref:\`VSyncMode\<enum_DisplayServer_VSyncMode\>\` **VSYNC_ENABLED** =
`1`{.docutils .literal}

Default vertical synchronization mode, the image is displayed only on
vertical blanking intervals (no tearing is visible). Framerate is
limited by the monitor refresh rate (regardless of
:ref:\`Engine.max_fps\<class_Engine_property_max_fps\>\`).

:ref:\`VSyncMode\<enum_DisplayServer_VSyncMode\>\` **VSYNC_ADAPTIVE** =
`2`{.docutils .literal}

Behaves like
:ref:\`VSYNC_DISABLED\<class_DisplayServer_constant_VSYNC_DISABLED\>\`
when the framerate drops below the screen\'s refresh rate to reduce
stuttering (tearing may be visible). Otherwise, vertical synchronization
is enabled to avoid tearing. Framerate is limited by the monitor refresh
rate (regardless of
:ref:\`Engine.max_fps\<class_Engine_property_max_fps\>\`). Behaves like
:ref:\`VSYNC_ENABLED\<class_DisplayServer_constant_VSYNC_ENABLED\>\`
when using the Compatibility rendering method.

:ref:\`VSyncMode\<enum_DisplayServer_VSyncMode\>\` **VSYNC_MAILBOX** =
`3`{.docutils .literal}

Displays the most recent image in the queue on vertical blanking
intervals, while rendering to the other images (no tearing is visible).
Framerate is unlimited (regardless of
:ref:\`Engine.max_fps\<class_Engine_property_max_fps\>\`).

Although not guaranteed, the images can be rendered as fast as possible,
which may reduce input lag (also called \"Fast\" V-Sync mode).
:ref:\`VSYNC_MAILBOX\<class_DisplayServer_constant_VSYNC_MAILBOX\>\`
works best when at least twice as many frames as the display refresh
rate are rendered. Behaves like
:ref:\`VSYNC_ENABLED\<class_DisplayServer_constant_VSYNC_ENABLED\>\`
when using the Compatibility rendering method.

------------------------------------------------------------------------

enum **HandleType**: :ref:\`🔗\<enum_DisplayServer_HandleType\>\`

:ref:\`HandleType\<enum_DisplayServer_HandleType\>\` **DISPLAY_HANDLE**
= `0`{.docutils .literal}

Display handle:

- Linux (X11): [`X11::Display*`{.docutils .literal}](.pre) for the
  display.
- Linux (Wayland): `wl_display`{.docutils .literal} for the display.
- Android: `EGLDisplay`{.docutils .literal} for the display.

:ref:\`HandleType\<enum_DisplayServer_HandleType\>\` **WINDOW_HANDLE** =
`1`{.docutils .literal}

Window handle:

- Windows: `HWND`{.docutils .literal} for the window.
- Linux (X11): [`X11::Window*`{.docutils .literal}](.pre) for the
  window.
- Linux (Wayland): `wl_surface`{.docutils .literal} for the window.
- macOS: `NSWindow*`{.docutils .literal} for the window.
- iOS: `UIViewController*`{.docutils .literal} for the view controller.
- Android: `jObject`{.docutils .literal} for the activity.

:ref:\`HandleType\<enum_DisplayServer_HandleType\>\` **WINDOW_VIEW** =
`2`{.docutils .literal}

Window view:

- Windows: `HDC`{.docutils .literal} for the window (only with the
  Compatibility renderer).
- macOS: `NSView*`{.docutils .literal} for the window main view.
- iOS: `UIView*`{.docutils .literal} for the window main view.

:ref:\`HandleType\<enum_DisplayServer_HandleType\>\` **OPENGL_CONTEXT**
= `3`{.docutils .literal}

OpenGL context (only with the Compatibility renderer):

- Windows: `HGLRC`{.docutils .literal} for the window (native GL), or
  `EGLContext`{.docutils .literal} for the window (ANGLE).
- Linux (X11): `GLXContext*`{.docutils .literal} for the window.
- Linux (Wayland): `EGLContext`{.docutils .literal} for the window.
- macOS: `NSOpenGLContext*`{.docutils .literal} for the window (native
  GL), or `EGLContext`{.docutils .literal} for the window (ANGLE).
- Android: `EGLContext`{.docutils .literal} for the window.

:ref:\`HandleType\<enum_DisplayServer_HandleType\>\` **EGL_DISPLAY** =
`4`{.docutils .literal}

- Windows: `EGLDisplay`{.docutils .literal} for the window (ANGLE).
- macOS: `EGLDisplay`{.docutils .literal} for the window (ANGLE).
- Linux (Wayland): `EGLDisplay`{.docutils .literal} for the window.

:ref:\`HandleType\<enum_DisplayServer_HandleType\>\` **EGL_CONFIG** =
`5`{.docutils .literal}

- Windows: `EGLConfig`{.docutils .literal} for the window (ANGLE).
- macOS: `EGLConfig`{.docutils .literal} for the window (ANGLE).
- Linux (Wayland): `EGLConfig`{.docutils .literal} for the window.

------------------------------------------------------------------------

enum **TTSUtteranceEvent**:
:ref:\`🔗\<enum_DisplayServer_TTSUtteranceEvent\>\`

:ref:\`TTSUtteranceEvent\<enum_DisplayServer_TTSUtteranceEvent\>\`
**TTS_UTTERANCE_STARTED** = `0`{.docutils .literal}

Utterance has begun to be spoken.

:ref:\`TTSUtteranceEvent\<enum_DisplayServer_TTSUtteranceEvent\>\`
**TTS_UTTERANCE_ENDED** = `1`{.docutils .literal}

Utterance was successfully finished.

:ref:\`TTSUtteranceEvent\<enum_DisplayServer_TTSUtteranceEvent\>\`
**TTS_UTTERANCE_CANCELED** = `2`{.docutils .literal}

Utterance was canceled, or TTS service was unable to process it.

:ref:\`TTSUtteranceEvent\<enum_DisplayServer_TTSUtteranceEvent\>\`
**TTS_UTTERANCE_BOUNDARY** = `3`{.docutils .literal}

Utterance reached a word or sentence boundary.
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**INVALID_SCREEN** = [`-1`{.docutils .literal}](.pre)
:ref:\`🔗\<class_DisplayServer_constant_INVALID_SCREEN\>\`

The ID that refers to a screen that does not exist. This is returned by
some **DisplayServer** methods if no screen matches the requested
result.

**SCREEN_WITH_MOUSE_FOCUS** = [`-4`{.docutils .literal}](.pre)
:ref:\`🔗\<class_DisplayServer_constant_SCREEN_WITH_MOUSE_FOCUS\>\`

Represents the screen containing the mouse pointer.

**Note:** On Android, iOS, Web, and Linux (Wayland), this constant
always represents the screen at index `0`{.docutils .literal}.

**SCREEN_WITH_KEYBOARD_FOCUS** = [`-3`{.docutils .literal}](.pre)
:ref:\`🔗\<class_DisplayServer_constant_SCREEN_WITH_KEYBOARD_FOCUS\>\`

Represents the screen containing the window with the keyboard focus.

**Note:** On Android, iOS, Web, and Linux (Wayland), this constant
always represents the screen at index `0`{.docutils .literal}.

**SCREEN_PRIMARY** = [`-2`{.docutils .literal}](.pre)
:ref:\`🔗\<class_DisplayServer_constant_SCREEN_PRIMARY\>\`

Represents the primary screen.

**Note:** On Android, iOS, Web, and Linux (Wayland), this constant
always represents the screen at index `0`{.docutils .literal}.

**SCREEN_OF_MAIN_WINDOW** = [`-1`{.docutils .literal}](.pre)
:ref:\`🔗\<class_DisplayServer_constant_SCREEN_OF_MAIN_WINDOW\>\`

Represents the screen where the main window is located. This is usually
the default value in functions that allow specifying one of several
screens.

**Note:** On Android, iOS, Web, and Linux (Wayland), this constant
always represents the screen at index `0`{.docutils .literal}.

**MAIN_WINDOW_ID** = `0`{.docutils .literal}
:ref:\`🔗\<class_DisplayServer_constant_MAIN_WINDOW_ID\>\`

The ID of the main window spawned by the engine, which can be passed to
methods expecting a `window_id`{.docutils .literal}.

**INVALID_WINDOW_ID** = [`-1`{.docutils .literal}](.pre)
:ref:\`🔗\<class_DisplayServer_constant_INVALID_WINDOW_ID\>\`

The ID that refers to a nonexistent window. This is returned by some
**DisplayServer** methods if no window matches the requested result.

**INVALID_INDICATOR_ID** = [`-1`{.docutils .literal}](.pre)
:ref:\`🔗\<class_DisplayServer_constant_INVALID_INDICATOR_ID\>\`

The ID that refers to a nonexistent application status indicator.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`RID\<class_RID\>\` **accessibility_create_element**(window_id:
:ref:\`int\<class_int\>\`, role:
:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_create_element\>\`

Creates a new, empty accessibility element resource.

**Note:** An accessibility element is created and freed automatically
for each :ref:\`Node\<class_Node\>\`. In general, this function should
not be called manually.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\`
**accessibility_create_sub_element**(parent_rid:
:ref:\`RID\<class_RID\>\`, role:
:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`,
insert_pos: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_DisplayServer_method_accessibility_create_sub_element\>\`

Creates a new, empty accessibility sub-element resource. Sub-elements
can be used to provide accessibility information for objects which are
not :ref:\`Node\<class_Node\>\`s, such as list items, table cells, or
menu items. Sub-elements are freed automatically when the parent element
is freed, or can be freed early using the
:ref:\`accessibility_free_element()\<class_DisplayServer_method_accessibility_free_element\>\`
method.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\`
**accessibility_create_sub_text_edit_elements**(parent_rid:
:ref:\`RID\<class_RID\>\`, shaped_text: :ref:\`RID\<class_RID\>\`,
min_height: :ref:\`float\<class_float\>\`, insert_pos:
:ref:\`int\<class_int\>\` = -1, is_last_line:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_DisplayServer_method_accessibility_create_sub_text_edit_elements\>\`

Creates a new, empty accessibility sub-element from the shaped text
buffer. Sub-elements are freed automatically when the parent element is
freed, or can be freed early using the
:ref:\`accessibility_free_element()\<class_DisplayServer_method_accessibility_free_element\>\`
method.

If `is_last_line`{.docutils .literal} is `true`{.docutils .literal}, no
trailing newline is appended to the text content. Set to
`true`{.docutils .literal} for the last line in multi-line text fields
and for single-line text fields.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **accessibility_element_get_meta**(id:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_accessibility_element_get_meta\>\`

Returns the metadata of the accessibility element `id`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **accessibility_element_set_meta**(id:
:ref:\`RID\<class_RID\>\`, meta: :ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_element_set_meta\>\`

Sets the metadata of the accessibility element `id`{.docutils .literal}
to `meta`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **accessibility_free_element**(id: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_free_element\>\`

Frees the accessibility element `id`{.docutils .literal} created by
:ref:\`accessibility_create_element()\<class_DisplayServer_method_accessibility_create_element\>\`,
:ref:\`accessibility_create_sub_element()\<class_DisplayServer_method_accessibility_create_sub_element\>\`,
or
:ref:\`accessibility_create_sub_text_edit_elements()\<class_DisplayServer_method_accessibility_create_sub_text_edit_elements\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **accessibility_get_window_root**(window_id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_accessibility_get_window_root\>\`

Returns the main accessibility element of the OS native window.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **accessibility_has_element**(id:
:ref:\`RID\<class_RID\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_accessibility_has_element\>\`

Returns `true`{.docutils .literal} if `id`{.docutils .literal} is a
valid accessibility element.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **accessibility_screen_reader_active**()
\|const\|
:ref:\`🔗\<class_DisplayServer_method_accessibility_screen_reader_active\>\`

Returns `1`{.docutils .literal} if a screen reader, Braille display or
other assistive app is active, `0`{.docutils .literal} otherwise.
Returns [`-1`{.docutils .literal}](.pre) if status is unknown.

**Note:** This method is implemented on Linux, macOS, and Windows.

**Note:** Accessibility debugging tools, such as Accessibility Insights
for Windows, Accessibility Inspector (macOS), or AT-SPI Browser
(Linux/BSD), do not count as assistive apps and will not affect this
value. To test your project with these tools, set
:ref:\`ProjectSettings.accessibility/general/accessibility_support\<class_ProjectSettings_property_accessibility/general/accessibility_support\>\`
to `1`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **accessibility_set_window_focused**(window_id:
:ref:\`int\<class_int\>\`, focused: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_set_window_focused\>\`

Sets the window focused state for assistive apps.

**Note:** This method is implemented on Linux, macOS, and Windows.

**Note:** Advanced users only! :ref:\`Window\<class_Window\>\` objects
call this method automatically.

------------------------------------------------------------------------

\|void\| **accessibility_set_window_rect**(window_id:
:ref:\`int\<class_int\>\`, rect_out: :ref:\`Rect2\<class_Rect2\>\`,
rect_in: :ref:\`Rect2\<class_Rect2\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_set_window_rect\>\`

Sets window outer (with decorations) and inner (without decorations)
bounds for assistive apps.

**Note:** This method is implemented on Linux, macOS, and Windows.

**Note:** Advanced users only! :ref:\`Window\<class_Window\>\` objects
call this method automatically.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **accessibility_should_increase_contrast**()
\|const\|
:ref:\`🔗\<class_DisplayServer_method_accessibility_should_increase_contrast\>\`

Returns `1`{.docutils .literal} if a high-contrast user interface theme
should be used, `0`{.docutils .literal} otherwise. Returns
[`-1`{.docutils .literal}](.pre) if status is unknown.

**Note:** This method is implemented on Linux (X11/Wayland, GNOME),
macOS, and Windows.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **accessibility_should_reduce_animation**()
\|const\|
:ref:\`🔗\<class_DisplayServer_method_accessibility_should_reduce_animation\>\`

Returns `1`{.docutils .literal} if flashing, blinking, and other moving
content that can cause seizures in users with photosensitive epilepsy
should be disabled, `0`{.docutils .literal} otherwise. Returns
[`-1`{.docutils .literal}](.pre) if status is unknown.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **accessibility_should_reduce_transparency**()
\|const\|
:ref:\`🔗\<class_DisplayServer_method_accessibility_should_reduce_transparency\>\`

Returns `1`{.docutils .literal} if background images, transparency, and
other features that can reduce the contrast between the foreground and
background should be disabled, `0`{.docutils .literal} otherwise.
Returns [`-1`{.docutils .literal}](.pre) if status is unknown.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **accessibility_update_add_action**(id:
:ref:\`RID\<class_RID\>\`, action:
:ref:\`AccessibilityAction\<enum_DisplayServer_AccessibilityAction\>\`,
callable: :ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_add_action\>\`

Adds a callback for the accessibility action (action which can be
performed by using a special screen reader command or buttons on the
Braille display), and marks this action as supported. The action
callback receives one :ref:\`Variant\<class_Variant\>\` argument, which
value depends on action type.

------------------------------------------------------------------------

\|void\| **accessibility_update_add_child**(id:
:ref:\`RID\<class_RID\>\`, child_id: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_add_child\>\`

Adds a child accessibility element.

**Note:** :ref:\`Node\<class_Node\>\` children and sub-elements are
added to the child list automatically.

------------------------------------------------------------------------

\|void\| **accessibility_update_add_custom_action**(id:
:ref:\`RID\<class_RID\>\`, action_id: :ref:\`int\<class_int\>\`,
action_description: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_add_custom_action\>\`

Adds support for a custom accessibility action. `action_id`{.docutils
.literal} is passed as an argument to the callback of
:ref:\`ACTION_CUSTOM\<class_DisplayServer_constant_ACTION_CUSTOM\>\`
action.

------------------------------------------------------------------------

\|void\| **accessibility_update_add_related_controls**(id:
:ref:\`RID\<class_RID\>\`, related_id: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_add_related_controls\>\`

Adds an element that is controlled by this element.

------------------------------------------------------------------------

\|void\| **accessibility_update_add_related_described_by**(id:
:ref:\`RID\<class_RID\>\`, related_id: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_add_related_described_by\>\`

Adds an element that describes this element.

------------------------------------------------------------------------

\|void\| **accessibility_update_add_related_details**(id:
:ref:\`RID\<class_RID\>\`, related_id: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_add_related_details\>\`

Adds an element that details this element.

------------------------------------------------------------------------

\|void\| **accessibility_update_add_related_flow_to**(id:
:ref:\`RID\<class_RID\>\`, related_id: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_add_related_flow_to\>\`

Adds an element that this element flow into.

------------------------------------------------------------------------

\|void\| **accessibility_update_add_related_labeled_by**(id:
:ref:\`RID\<class_RID\>\`, related_id: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_add_related_labeled_by\>\`

Adds an element that labels this element.

------------------------------------------------------------------------

\|void\| **accessibility_update_add_related_radio_group**(id:
:ref:\`RID\<class_RID\>\`, related_id: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_add_related_radio_group\>\`

Adds an element that is part of the same radio group.

**Note:** This method should be called on each element of the group,
using all other elements as `related_id`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_active_descendant**(id:
:ref:\`RID\<class_RID\>\`, other_id: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_active_descendant\>\`

Adds an element that is an active descendant of this element.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_background_color**(id:
:ref:\`RID\<class_RID\>\`, color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_background_color\>\`

Sets element background color.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_bounds**(id:
:ref:\`RID\<class_RID\>\`, p_rect: :ref:\`Rect2\<class_Rect2\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_bounds\>\`

Sets element bounding box, relative to the node position.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_checked**(id:
:ref:\`RID\<class_RID\>\`, checekd: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_checked\>\`

Sets element checked state.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_classname**(id:
:ref:\`RID\<class_RID\>\`, classname: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_classname\>\`

Sets element class name.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_color_value**(id:
:ref:\`RID\<class_RID\>\`, color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_color_value\>\`

Sets element color value.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_description**(id:
:ref:\`RID\<class_RID\>\`, description: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_description\>\`

Sets element accessibility description.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_error_message**(id:
:ref:\`RID\<class_RID\>\`, other_id: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_error_message\>\`

Sets an element which contains an error message for this element.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_extra_info**(id:
:ref:\`RID\<class_RID\>\`, name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_extra_info\>\`

Sets element accessibility extra information added to the element name.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_flag**(id:
:ref:\`RID\<class_RID\>\`, flag:
:ref:\`AccessibilityFlags\<enum_DisplayServer_AccessibilityFlags\>\`,
value: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_flag\>\`

Sets element flag.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_focus**(id:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_focus\>\`

Sets currently focused element.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_foreground_color**(id:
:ref:\`RID\<class_RID\>\`, color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_foreground_color\>\`

Sets element foreground color.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_in_page_link_target**(id:
:ref:\`RID\<class_RID\>\`, other_id: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_in_page_link_target\>\`

Sets target element for the link.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_language**(id:
:ref:\`RID\<class_RID\>\`, language: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_language\>\`

Sets element text language.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_list_item_count**(id:
:ref:\`RID\<class_RID\>\`, size: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_list_item_count\>\`

Sets number of items in the list.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_list_item_expanded**(id:
:ref:\`RID\<class_RID\>\`, expanded: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_list_item_expanded\>\`

Sets list/tree item expanded status.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_list_item_index**(id:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_list_item_index\>\`

Sets the position of the element in the list.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_list_item_level**(id:
:ref:\`RID\<class_RID\>\`, level: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_list_item_level\>\`

Sets the hierarchical level of the element in the list.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_list_item_selected**(id:
:ref:\`RID\<class_RID\>\`, selected: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_list_item_selected\>\`

Sets list/tree item selected status.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_list_orientation**(id:
:ref:\`RID\<class_RID\>\`, vertical: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_list_orientation\>\`

Sets the orientation of the list elements.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_live**(id:
:ref:\`RID\<class_RID\>\`, live:
:ref:\`AccessibilityLiveMode\<enum_DisplayServer_AccessibilityLiveMode\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_live\>\`

Sets the priority of the live region updates.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_member_of**(id:
:ref:\`RID\<class_RID\>\`, group_id: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_member_of\>\`

Sets the element to be a member of the group.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_name**(id:
:ref:\`RID\<class_RID\>\`, name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_name\>\`

Sets element accessibility name.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_next_on_line**(id:
:ref:\`RID\<class_RID\>\`, other_id: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_next_on_line\>\`

Sets next element on the line.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_num_jump**(id:
:ref:\`RID\<class_RID\>\`, jump: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_num_jump\>\`

Sets numeric value jump.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_num_range**(id:
:ref:\`RID\<class_RID\>\`, min: :ref:\`float\<class_float\>\`, max:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_num_range\>\`

Sets numeric value range.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_num_step**(id:
:ref:\`RID\<class_RID\>\`, step: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_num_step\>\`

Sets numeric value step.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_num_value**(id:
:ref:\`RID\<class_RID\>\`, position: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_num_value\>\`

Sets numeric value.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_placeholder**(id:
:ref:\`RID\<class_RID\>\`, placeholder: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_placeholder\>\`

Sets placeholder text.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_popup_type**(id:
:ref:\`RID\<class_RID\>\`, popup:
:ref:\`AccessibilityPopupType\<enum_DisplayServer_AccessibilityPopupType\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_popup_type\>\`

Sets popup type for popup buttons.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_previous_on_line**(id:
:ref:\`RID\<class_RID\>\`, other_id: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_previous_on_line\>\`

Sets previous element on the line.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_role**(id:
:ref:\`RID\<class_RID\>\`, role:
:ref:\`AccessibilityRole\<enum_DisplayServer_AccessibilityRole\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_role\>\`

Sets element accessibility role.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_role_description**(id:
:ref:\`RID\<class_RID\>\`, description: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_role_description\>\`

Sets element accessibility role description text.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_scroll_x**(id:
:ref:\`RID\<class_RID\>\`, position: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_scroll_x\>\`

Sets scroll bar x position.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_scroll_x_range**(id:
:ref:\`RID\<class_RID\>\`, min: :ref:\`float\<class_float\>\`, max:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_scroll_x_range\>\`

Sets scroll bar x range.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_scroll_y**(id:
:ref:\`RID\<class_RID\>\`, position: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_scroll_y\>\`

Sets scroll bar y position.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_scroll_y_range**(id:
:ref:\`RID\<class_RID\>\`, min: :ref:\`float\<class_float\>\`, max:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_scroll_y_range\>\`

Sets scroll bar y range.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_shortcut**(id:
:ref:\`RID\<class_RID\>\`, shortcut: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_shortcut\>\`

Sets the list of keyboard shortcuts used by element.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_state_description**(id:
:ref:\`RID\<class_RID\>\`, description: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_state_description\>\`

Sets human-readable description of the current checked state.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_table_cell_position**(id:
:ref:\`RID\<class_RID\>\`, row_index: :ref:\`int\<class_int\>\`,
column_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_table_cell_position\>\`

Sets cell position in the table.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_table_cell_span**(id:
:ref:\`RID\<class_RID\>\`, row_span: :ref:\`int\<class_int\>\`,
column_span: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_table_cell_span\>\`

Sets cell row/column span.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_table_column_count**(id:
:ref:\`RID\<class_RID\>\`, count: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_table_column_count\>\`

Sets number of columns in the table.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_table_column_index**(id:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_table_column_index\>\`

Sets position of the column.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_table_row_count**(id:
:ref:\`RID\<class_RID\>\`, count: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_table_row_count\>\`

Sets number of rows in the table.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_table_row_index**(id:
:ref:\`RID\<class_RID\>\`, index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_table_row_index\>\`

Sets position of the row in the table.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_text_align**(id:
:ref:\`RID\<class_RID\>\`, align:
:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_text_align\>\`

Sets element text alignment.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_text_decorations**(id:
:ref:\`RID\<class_RID\>\`, underline: :ref:\`bool\<class_bool\>\`,
strikethrough: :ref:\`bool\<class_bool\>\`, overline:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_text_decorations\>\`

Sets text underline/overline/strikethrough.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_text_orientation**(id:
:ref:\`RID\<class_RID\>\`, vertical: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_text_orientation\>\`

Sets text orientation.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_text_selection**(id:
:ref:\`RID\<class_RID\>\`, text_start_id: :ref:\`RID\<class_RID\>\`,
start_char: :ref:\`int\<class_int\>\`, text_end_id:
:ref:\`RID\<class_RID\>\`, end_char: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_text_selection\>\`

Sets text selection to the text field. `text_start_id`{.docutils
.literal} and `text_end_id`{.docutils .literal} should be elements
created by
:ref:\`accessibility_create_sub_text_edit_elements()\<class_DisplayServer_method_accessibility_create_sub_text_edit_elements\>\`.
Character offsets are relative to the corresponding element.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_tooltip**(id:
:ref:\`RID\<class_RID\>\`, tooltip: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_tooltip\>\`

Sets tooltip text.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_transform**(id:
:ref:\`RID\<class_RID\>\`, transform:
:ref:\`Transform2D\<class_Transform2D\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_transform\>\`

Sets element 2D transform.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_url**(id: :ref:\`RID\<class_RID\>\`,
url: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_url\>\`

Sets link URL.

------------------------------------------------------------------------

\|void\| **accessibility_update_set_value**(id:
:ref:\`RID\<class_RID\>\`, value: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_accessibility_update_set_value\>\`

Sets element text value.

------------------------------------------------------------------------

\|void\| **beep**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_beep\>\`

Plays the beep sound from the operative system, if possible. Because it
comes from the OS, the beep sound will be audible even if the
application is muted. It may also be disabled for the entire OS by the
user.

**Note:** This method is implemented on macOS, Linux (X11/Wayland), and
Windows.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **clipboard_get**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_clipboard_get\>\`

Returns the user\'s clipboard as a string if possible.

------------------------------------------------------------------------

:ref:\`Image\<class_Image\>\` **clipboard_get_image**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_clipboard_get_image\>\`

Returns the user\'s clipboard as an image if possible.

**Note:** This method uses the copied pixel data, e.g. from an image
editing software or a web browser, not an image file copied from file
explorer.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **clipboard_get_primary**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_clipboard_get_primary\>\`

Returns the user\'s
[primary](https://unix.stackexchange.com/questions/139191/whats-the-difference-between-primary-selection-and-clipboard-buffer){.reference
.external} clipboard as a string if possible. This is the clipboard that
is set when the user selects text in any application, rather than when
pressing :kbd:\`Ctrl + C\`. The clipboard data can then be pasted by
clicking the middle mouse button in any application that supports the
primary clipboard mechanism.

**Note:** This method is only implemented on Linux (X11/Wayland).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **clipboard_has**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_clipboard_has\>\`

Returns `true`{.docutils .literal} if there is a text content on the
user\'s clipboard.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **clipboard_has_image**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_clipboard_has_image\>\`

Returns `true`{.docutils .literal} if there is an image content on the
user\'s clipboard.

------------------------------------------------------------------------

\|void\| **clipboard_set**(clipboard: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_clipboard_set\>\`

Sets the user\'s clipboard content to the given string.

------------------------------------------------------------------------

\|void\| **clipboard_set_primary**(clipboard_primary:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_clipboard_set_primary\>\`

Sets the user\'s
[primary](https://unix.stackexchange.com/questions/139191/whats-the-difference-between-primary-selection-and-clipboard-buffer){.reference
.external} clipboard content to the given string. This is the clipboard
that is set when the user selects text in any application, rather than
when pressing :kbd:\`Ctrl + C\`. The clipboard data can then be pasted
by clicking the middle mouse button in any application that supports the
primary clipboard mechanism.

**Note:** This method is only implemented on Linux (X11/Wayland).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **color_picker**(callback:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_DisplayServer_method_color_picker\>\`

Displays OS native color picker.

Callbacks have the following arguments:
`status: bool, color: Color`{.docutils .literal}.

**Note:** This method is implemented if the display server has the
:ref:\`FEATURE_NATIVE_COLOR_PICKER\<class_DisplayServer_constant_FEATURE_NATIVE_COLOR_PICKER\>\`
feature.

**Note:** This method is only implemented on Linux (X11/Wayland).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **create_status_indicator**(icon:
:ref:\`Texture2D\<class_Texture2D\>\`, tooltip:
:ref:\`String\<class_String\>\`, callback:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_DisplayServer_method_create_status_indicator\>\`

Creates a new application status indicator with the specified icon,
tooltip, and activation callback.

`callback`{.docutils .literal} should take two arguments: the pressed
mouse button (one of the
:ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\` constants) and
the click position in screen coordinates (a
:ref:\`Vector2i\<class_Vector2i\>\`).

------------------------------------------------------------------------

:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\`
**cursor_get_shape**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_cursor_get_shape\>\`

Returns the default mouse cursor shape set by
:ref:\`cursor_set_shape()\<class_DisplayServer_method_cursor_set_shape\>\`.

------------------------------------------------------------------------

\|void\| **cursor_set_custom_image**(cursor:
:ref:\`Resource\<class_Resource\>\`, shape:
:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\` = 0, hotspot:
:ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
:ref:\`🔗\<class_DisplayServer_method_cursor_set_custom_image\>\`

Sets a custom mouse cursor image for the given `shape`{.docutils
.literal}. This means the user\'s operating system and mouse cursor
theme will no longer influence the mouse cursor\'s appearance.

`cursor`{.docutils .literal} can be either a
:ref:\`Texture2D\<class_Texture2D\>\` or an
:ref:\`Image\<class_Image\>\`, and it should not be larger than 256×256
to display correctly. Optionally, `hotspot`{.docutils .literal} can be
set to offset the image\'s position relative to the click point. By
default, `hotspot`{.docutils .literal} is set to the top-left corner of
the image. See also
:ref:\`cursor_set_shape()\<class_DisplayServer_method_cursor_set_shape\>\`.

**Note:** On Web, calling this method every frame can cause the cursor
to flicker.

------------------------------------------------------------------------

\|void\| **cursor_set_shape**(shape:
:ref:\`CursorShape\<enum_DisplayServer_CursorShape\>\`)
:ref:\`🔗\<class_DisplayServer_method_cursor_set_shape\>\`

Sets the default mouse cursor shape. The cursor\'s appearance will vary
depending on the user\'s operating system and mouse cursor theme. See
also
:ref:\`cursor_get_shape()\<class_DisplayServer_method_cursor_get_shape\>\`
and
:ref:\`cursor_set_custom_image()\<class_DisplayServer_method_cursor_set_custom_image\>\`.

------------------------------------------------------------------------

\|void\| **delete_status_indicator**(id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_delete_status_indicator\>\`

Removes the application status indicator.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **dialog_input_text**(title:
:ref:\`String\<class_String\>\`, description:
:ref:\`String\<class_String\>\`, existing_text:
:ref:\`String\<class_String\>\`, callback:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_DisplayServer_method_dialog_input_text\>\`

Shows a text input dialog which uses the operating system\'s native
look-and-feel. `callback`{.docutils .literal} should accept a single
:ref:\`String\<class_String\>\` parameter which contains the text
field\'s contents.

**Note:** This method is implemented if the display server has the
:ref:\`FEATURE_NATIVE_DIALOG_INPUT\<class_DisplayServer_constant_FEATURE_NATIVE_DIALOG_INPUT\>\`
feature. Supported platforms include macOS, Windows, and Android.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **dialog_show**(title:
:ref:\`String\<class_String\>\`, description:
:ref:\`String\<class_String\>\`, buttons:
:ref:\`PackedStringArray\<class_PackedStringArray\>\`, callback:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_DisplayServer_method_dialog_show\>\`

Shows a text dialog which uses the operating system\'s native
look-and-feel. `callback`{.docutils .literal} should accept a single
:ref:\`int\<class_int\>\` parameter which corresponds to the index of
the pressed button.

**Note:** This method is implemented if the display server has the
:ref:\`FEATURE_NATIVE_DIALOG\<class_DisplayServer_constant_FEATURE_NATIVE_DIALOG\>\`
feature. Supported platforms include macOS, Windows, and Android.

------------------------------------------------------------------------

\|void\| **enable_for_stealing_focus**(process_id:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_enable_for_stealing_focus\>\`

Allows the `process_id`{.docutils .literal} PID to steal focus from this
window. In other words, this disables the operating system\'s focus
stealing protection for the specified PID.

**Note:** This method is implemented only on Windows.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **file_dialog_show**(title:
:ref:\`String\<class_String\>\`, current_directory:
:ref:\`String\<class_String\>\`, filename:
:ref:\`String\<class_String\>\`, show_hidden:
:ref:\`bool\<class_bool\>\`, mode:
:ref:\`FileDialogMode\<enum_DisplayServer_FileDialogMode\>\`, filters:
:ref:\`PackedStringArray\<class_PackedStringArray\>\`, callback:
:ref:\`Callable\<class_Callable\>\`, parent_window_id:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_file_dialog_show\>\`

Displays OS native dialog for selecting files or directories in the file
system.

Each filter string in the `filters`{.docutils .literal} array should be
formatted like this: [`*.png,*.jpg,*.jpeg;Image`{.docutils
.literal}](.pre)` Files;image/png,image/jpeg`{.docutils .literal}. The
description text of the filter is optional and can be omitted. It is
recommended to set both file extension and MIME type. See also
:ref:\`FileDialog.filters\<class_FileDialog_property_filters\>\`.

Callbacks have the following arguments:
`status: bool, selected_paths: PackedStringArray, selected_filter_index: int`{.docutils
.literal}. **On Android,** the third callback argument
(`selected_filter_index`{.docutils .literal}) is always `0`{.docutils
.literal}.

**Note:** This method is implemented if the display server has the
:ref:\`FEATURE_NATIVE_DIALOG_FILE\<class_DisplayServer_constant_FEATURE_NATIVE_DIALOG_FILE\>\`
feature. Supported platforms include Linux (X11/Wayland), Windows,
macOS, and Android (API level 29+).

**Note:** `current_directory`{.docutils .literal} might be ignored.

**Note:** Embedded file dialogs and Windows file dialogs support only
file extensions, while Android, Linux, and macOS file dialogs also
support MIME types.

**Note:** On Android and Linux, `show_hidden`{.docutils .literal} is
ignored.

**Note:** On Android and macOS, native file dialogs have no title.

**Note:** On macOS, sandboxed apps will save security-scoped bookmarks
to retain access to the opened folders across multiple sessions. Use
:ref:\`OS.get_granted_permissions()\<class_OS_method_get_granted_permissions\>\`
to get a list of saved bookmarks.

**Note:** On Android, this method uses the Android Storage Access
Framework (SAF).

The file picker returns a URI instead of a filesystem path. This URI can
be passed directly to :ref:\`FileAccess\<class_FileAccess\>\` to perform
read/write operations.

When using
:ref:\`FILE_DIALOG_MODE_OPEN_DIR\<class_DisplayServer_constant_FILE_DIALOG_MODE_OPEN_DIR\>\`,
it returns a tree URI that grants full access to the selected directory.
File operations inside this directory can be performed by passing a path
on the form `treeUri#relative/path/to/file`{.docutils .literal} to
:ref:\`FileAccess\<class_FileAccess\>\`.

To avoid opening the file picker again after each app restart, you can
take persistable URI permission as follows:

The persistable URI permission remains valid across app restarts as long
as the directory is not moved, renamed, or deleted.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**file_dialog_with_options_show**(title:
:ref:\`String\<class_String\>\`, current_directory:
:ref:\`String\<class_String\>\`, root: :ref:\`String\<class_String\>\`,
filename: :ref:\`String\<class_String\>\`, show_hidden:
:ref:\`bool\<class_bool\>\`, mode:
:ref:\`FileDialogMode\<enum_DisplayServer_FileDialogMode\>\`, filters:
:ref:\`PackedStringArray\<class_PackedStringArray\>\`, options:
:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\],
callback: :ref:\`Callable\<class_Callable\>\`, parent_window_id:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_file_dialog_with_options_show\>\`

Displays OS native dialog for selecting files or directories in the file
system with additional user selectable options.

Each filter string in the `filters`{.docutils .literal} array should be
formatted like this: [`*.png,*.jpg,*.jpeg;Image`{.docutils
.literal}](.pre)` Files;image/png,image/jpeg`{.docutils .literal}. The
description text of the filter is optional and can be omitted. It is
recommended to set both file extension and MIME type. See also
:ref:\`FileDialog.filters\<class_FileDialog_property_filters\>\`.

`options`{.docutils .literal} is array of
:ref:\`Dictionary\<class_Dictionary\>\`s with the following keys:

- `"name"`{.docutils .literal} - option\'s name
  :ref:\`String\<class_String\>\`.
- `"values"`{.docutils .literal} -
  :ref:\`PackedStringArray\<class_PackedStringArray\>\` of values. If
  empty, boolean option (check box) is used.
- `"default"`{.docutils .literal} - default selected option index
  (:ref:\`int\<class_int\>\`) or default boolean value
  (:ref:\`bool\<class_bool\>\`).

Callbacks have the following arguments:
`status: bool, selected_paths: PackedStringArray, selected_filter_index: int, selected_option: Dictionary`{.docutils
.literal}.

**Note:** This method is implemented if the display server has the
:ref:\`FEATURE_NATIVE_DIALOG_FILE_EXTRA\<class_DisplayServer_constant_FEATURE_NATIVE_DIALOG_FILE_EXTRA\>\`
feature. Supported platforms include Linux (X11/Wayland), Windows, and
macOS.

**Note:** `current_directory`{.docutils .literal} might be ignored.

**Note:** Embedded file dialogs and Windows file dialogs support only
file extensions, while Android, Linux, and macOS file dialogs also
support MIME types.

**Note:** On Linux (X11), `show_hidden`{.docutils .literal} is ignored.

**Note:** On macOS, native file dialogs have no title.

**Note:** On macOS, sandboxed apps will save security-scoped bookmarks
to retain access to the opened folders across multiple sessions. Use
:ref:\`OS.get_granted_permissions()\<class_OS_method_get_granted_permissions\>\`
to get a list of saved bookmarks.

------------------------------------------------------------------------

\|void\| **force_process_and_drop_events**()
:ref:\`🔗\<class_DisplayServer_method_force_process_and_drop_events\>\`

Forces window manager processing while ignoring all
:ref:\`InputEvent\<class_InputEvent\>\`s. See also
:ref:\`process_events()\<class_DisplayServer_method_process_events\>\`.

**Note:** This method is implemented on Windows and macOS.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_accent_color**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_get_accent_color\>\`

Returns OS theme accent color. Returns `Color(0, 0, 0, 0)`{.docutils
.literal}, if accent color is unknown.

**Note:** This method is implemented on macOS, Windows, Android, and
Linux (X11/Wayland).

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_base_color**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_get_base_color\>\`

Returns the OS theme base color (default control background). Returns
`Color(0, 0, 0, 0)`{.docutils .literal} if the base color is unknown.

**Note:** This method is implemented on macOS, Windows, and Android.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Rect2\<class_Rect2\>\`\]
**get_display_cutouts**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_get_display_cutouts\>\`

Returns an :ref:\`Array\<class_Array\>\` of
:ref:\`Rect2\<class_Rect2\>\`, each of which is the bounding rectangle
for a display cutout or notch. These are non-functional areas on
edge-to-edge screens used by cameras and sensors. Returns an empty array
if the device does not have cutouts. See also
:ref:\`get_display_safe_area()\<class_DisplayServer_method_get_display_safe_area\>\`.

**Note:** Currently only implemented on Android. Other platforms will
return an empty array even if they do have display cutouts or notches.

------------------------------------------------------------------------

:ref:\`Rect2i\<class_Rect2i\>\` **get_display_safe_area**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_get_display_safe_area\>\`

Returns the unobscured area of the display where interactive controls
should be rendered. See also
:ref:\`get_display_cutouts()\<class_DisplayServer_method_get_display_cutouts\>\`.

**Note:** Currently only implemented on Android and iOS. On other
platforms, `screen_get_usable_rect(SCREEN_OF_MAIN_WINDOW)`{.docutils
.literal} will be returned as a fallback. See also
:ref:\`screen_get_usable_rect()\<class_DisplayServer_method_screen_get_usable_rect\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_keyboard_focus_screen**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_get_keyboard_focus_screen\>\`

Returns the index of the screen containing the window with the keyboard
focus, or the primary screen if there\'s no focused window.

**Note:** This method is implemented on Linux/X11, macOS, and Windows.
On other platforms, this method always returns the primary screen.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_name**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_get_name\>\`

Returns the name of the **DisplayServer** currently in use. Most
operating systems only have a single **DisplayServer**, but Linux has
access to more than one **DisplayServer** (currently X11 and Wayland).

The names of built-in display servers are `Windows`{.docutils .literal},
`macOS`{.docutils .literal}, `X11`{.docutils .literal} (Linux),
`Wayland`{.docutils .literal} (Linux), `Android`{.docutils .literal},
`iOS`{.docutils .literal}, `web`{.docutils .literal} (HTML5), and
`headless`{.docutils .literal} (when started with the
[`--headless`{.docutils .literal}](.pre) :doc:\`command line argument
\<../tutorials/editor/command_line_tutorial\>\`).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_primary_screen**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_get_primary_screen\>\`

Returns the index of the primary screen.

**Note:** This method is implemented on Linux/X11, macOS, and Windows.
On other platforms, this method always returns `0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_screen_count**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_get_screen_count\>\`

Returns the number of displays available.

**Note:** This method is implemented on Linux (X11 and Wayland), macOS,
and Windows. On other platforms, this method always returns
`1`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_screen_from_rect**(rect:
:ref:\`Rect2\<class_Rect2\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_get_screen_from_rect\>\`

Returns the index of the screen that overlaps the most with the given
rectangle. Returns
:ref:\`INVALID_SCREEN\<class_DisplayServer_constant_INVALID_SCREEN\>\`
if the rectangle doesn\'t overlap with any screen or has no area.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_swap_cancel_ok**()
:ref:\`🔗\<class_DisplayServer_method_get_swap_cancel_ok\>\`

Returns `true`{.docutils .literal} if positions of **OK** and **Cancel**
buttons are swapped in dialogs. This is enabled by default on Windows to
follow interface conventions, and be toggled by changing
:ref:\`ProjectSettings.gui/common/swap_cancel_ok\<class_ProjectSettings_property_gui/common/swap_cancel_ok\>\`.

**Note:** This doesn\'t affect native dialogs such as the ones spawned
by :ref:\`dialog_show()\<class_DisplayServer_method_dialog_show\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_window_at_screen_position**(position:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_get_window_at_screen_position\>\`

Returns the ID of the window at the specified screen
`position`{.docutils .literal} (in pixels). On multi-monitor setups, the
screen position is relative to the virtual desktop area. On
multi-monitor setups with different screen resolutions or orientations,
the origin may be located outside any display like this:

``` {.code .text .literal-block}

* (0, 0)        +-------+
                |       |
+-------------+ |       |
|             | |       |
|             | |       |
+-------------+ +-------+
```

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**get_window_list**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_get_window_list\>\`

Returns the list of Godot window IDs belonging to this process.

**Note:** Native dialogs are not included in this list.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **global_menu_add_check_item**(menu_root:
:ref:\`String\<class_String\>\`, label: :ref:\`String\<class_String\>\`,
callback: :ref:\`Callable\<class_Callable\>\` = Callable(),
key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag:
:ref:\`Variant\<class_Variant\>\` = null, accelerator:
:ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_DisplayServer_method_global_menu_add_check_item\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Adds a new checkable item with text `label`{.docutils .literal} to the
global menu with ID `menu_root`{.docutils .literal}.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

An `accelerator`{.docutils .literal} can optionally be defined, which is
a keyboard shortcut that can be pressed to trigger the menu button even
if it\'s not currently open. The `accelerator`{.docutils .literal} is
generally a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`).

**Note:** The `callback`{.docutils .literal} and
`key_callback`{.docutils .literal} Callables need to accept exactly one
Variant parameter, the parameter passed to the Callables will be the
value passed to `tag`{.docutils .literal}.

**Note:** This method is implemented only on macOS.

**Supported system menu IDs:**

``` {.code .text .literal-block}

"_main" - Main menu (macOS).
"_dock" - Dock popup menu (macOS).
"_apple" - Apple menu (macOS, custom items added before "Services").
"_window" - Window menu (macOS, custom items added after "Bring All to Front").
"_help" - Help menu (macOS).
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **global_menu_add_icon_check_item**(menu_root:
:ref:\`String\<class_String\>\`, icon:
:ref:\`Texture2D\<class_Texture2D\>\`, label:
:ref:\`String\<class_String\>\`, callback:
:ref:\`Callable\<class_Callable\>\` = Callable(), key_callback:
:ref:\`Callable\<class_Callable\>\` = Callable(), tag:
:ref:\`Variant\<class_Variant\>\` = null, accelerator:
:ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_DisplayServer_method_global_menu_add_icon_check_item\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Adds a new checkable item with text `label`{.docutils .literal} and icon
`icon`{.docutils .literal} to the global menu with ID
`menu_root`{.docutils .literal}.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

An `accelerator`{.docutils .literal} can optionally be defined, which is
a keyboard shortcut that can be pressed to trigger the menu button even
if it\'s not currently open. The `accelerator`{.docutils .literal} is
generally a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`).

**Note:** The `callback`{.docutils .literal} and
`key_callback`{.docutils .literal} Callables need to accept exactly one
Variant parameter, the parameter passed to the Callables will be the
value passed to `tag`{.docutils .literal}.

**Note:** This method is implemented only on macOS.

**Supported system menu IDs:**

``` {.code .text .literal-block}

"_main" - Main menu (macOS).
"_dock" - Dock popup menu (macOS).
"_apple" - Apple menu (macOS, custom items added before "Services").
"_window" - Window menu (macOS, custom items added after "Bring All to Front").
"_help" - Help menu (macOS).
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **global_menu_add_icon_item**(menu_root:
:ref:\`String\<class_String\>\`, icon:
:ref:\`Texture2D\<class_Texture2D\>\`, label:
:ref:\`String\<class_String\>\`, callback:
:ref:\`Callable\<class_Callable\>\` = Callable(), key_callback:
:ref:\`Callable\<class_Callable\>\` = Callable(), tag:
:ref:\`Variant\<class_Variant\>\` = null, accelerator:
:ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_DisplayServer_method_global_menu_add_icon_item\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Adds a new item with text `label`{.docutils .literal} and icon
`icon`{.docutils .literal} to the global menu with ID
`menu_root`{.docutils .literal}.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

An `accelerator`{.docutils .literal} can optionally be defined, which is
a keyboard shortcut that can be pressed to trigger the menu button even
if it\'s not currently open. The `accelerator`{.docutils .literal} is
generally a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`).

**Note:** The `callback`{.docutils .literal} and
`key_callback`{.docutils .literal} Callables need to accept exactly one
Variant parameter, the parameter passed to the Callables will be the
value passed to `tag`{.docutils .literal}.

**Note:** This method is implemented only on macOS.

**Supported system menu IDs:**

``` {.code .text .literal-block}

"_main" - Main menu (macOS).
"_dock" - Dock popup menu (macOS).
"_apple" - Apple menu (macOS, custom items added before "Services").
"_window" - Window menu (macOS, custom items added after "Bring All to Front").
"_help" - Help menu (macOS).
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**global_menu_add_icon_radio_check_item**(menu_root:
:ref:\`String\<class_String\>\`, icon:
:ref:\`Texture2D\<class_Texture2D\>\`, label:
:ref:\`String\<class_String\>\`, callback:
:ref:\`Callable\<class_Callable\>\` = Callable(), key_callback:
:ref:\`Callable\<class_Callable\>\` = Callable(), tag:
:ref:\`Variant\<class_Variant\>\` = null, accelerator:
:ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_DisplayServer_method_global_menu_add_icon_radio_check_item\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Adds a new radio-checkable item with text `label`{.docutils .literal}
and icon `icon`{.docutils .literal} to the global menu with ID
`menu_root`{.docutils .literal}.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

An `accelerator`{.docutils .literal} can optionally be defined, which is
a keyboard shortcut that can be pressed to trigger the menu button even
if it\'s not currently open. The `accelerator`{.docutils .literal} is
generally a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`).

**Note:** Radio-checkable items just display a checkmark, but don\'t
have any built-in checking behavior and must be checked/unchecked
manually. See
:ref:\`global_menu_set_item_checked()\<class_DisplayServer_method_global_menu_set_item_checked\>\`
for more info on how to control it.

**Note:** The `callback`{.docutils .literal} and
`key_callback`{.docutils .literal} Callables need to accept exactly one
Variant parameter, the parameter passed to the Callables will be the
value passed to `tag`{.docutils .literal}.

**Note:** This method is implemented only on macOS.

**Supported system menu IDs:**

``` {.code .text .literal-block}

"_main" - Main menu (macOS).
"_dock" - Dock popup menu (macOS).
"_apple" - Apple menu (macOS, custom items added before "Services").
"_window" - Window menu (macOS, custom items added after "Bring All to Front").
"_help" - Help menu (macOS).
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **global_menu_add_item**(menu_root:
:ref:\`String\<class_String\>\`, label: :ref:\`String\<class_String\>\`,
callback: :ref:\`Callable\<class_Callable\>\` = Callable(),
key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag:
:ref:\`Variant\<class_Variant\>\` = null, accelerator:
:ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_DisplayServer_method_global_menu_add_item\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Adds a new item with text `label`{.docutils .literal} to the global menu
with ID `menu_root`{.docutils .literal}.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

An `accelerator`{.docutils .literal} can optionally be defined, which is
a keyboard shortcut that can be pressed to trigger the menu button even
if it\'s not currently open. The `accelerator`{.docutils .literal} is
generally a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`).

**Note:** The `callback`{.docutils .literal} and
`key_callback`{.docutils .literal} Callables need to accept exactly one
Variant parameter, the parameter passed to the Callables will be the
value passed to `tag`{.docutils .literal}.

**Note:** This method is implemented only on macOS.

**Supported system menu IDs:**

``` {.code .text .literal-block}

"_main" - Main menu (macOS).
"_dock" - Dock popup menu (macOS).
"_apple" - Apple menu (macOS, custom items added before "Services").
"_window" - Window menu (macOS, custom items added after "Bring All to Front").
"_help" - Help menu (macOS).
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **global_menu_add_multistate_item**(menu_root:
:ref:\`String\<class_String\>\`, label: :ref:\`String\<class_String\>\`,
max_states: :ref:\`int\<class_int\>\`, default_state:
:ref:\`int\<class_int\>\`, callback: :ref:\`Callable\<class_Callable\>\`
= Callable(), key_callback: :ref:\`Callable\<class_Callable\>\` =
Callable(), tag: :ref:\`Variant\<class_Variant\>\` = null, accelerator:
:ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_DisplayServer_method_global_menu_add_multistate_item\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Adds a new item with text `label`{.docutils .literal} to the global menu
with ID `menu_root`{.docutils .literal}.

Contrarily to normal binary items, multistate items can have more than
two states, as defined by `max_states`{.docutils .literal}. Each press
or activate of the item will increase the state by one. The default
value is defined by `default_state`{.docutils .literal}.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

An `accelerator`{.docutils .literal} can optionally be defined, which is
a keyboard shortcut that can be pressed to trigger the menu button even
if it\'s not currently open. The `accelerator`{.docutils .literal} is
generally a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`).

**Note:** By default, there\'s no indication of the current item state,
it should be changed manually.

**Note:** The `callback`{.docutils .literal} and
`key_callback`{.docutils .literal} Callables need to accept exactly one
Variant parameter, the parameter passed to the Callables will be the
value passed to `tag`{.docutils .literal}.

**Note:** This method is implemented only on macOS.

**Supported system menu IDs:**

``` {.code .text .literal-block}

"_main" - Main menu (macOS).
"_dock" - Dock popup menu (macOS).
"_apple" - Apple menu (macOS, custom items added before "Services").
"_window" - Window menu (macOS, custom items added after "Bring All to Front").
"_help" - Help menu (macOS).
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**global_menu_add_radio_check_item**(menu_root:
:ref:\`String\<class_String\>\`, label: :ref:\`String\<class_String\>\`,
callback: :ref:\`Callable\<class_Callable\>\` = Callable(),
key_callback: :ref:\`Callable\<class_Callable\>\` = Callable(), tag:
:ref:\`Variant\<class_Variant\>\` = null, accelerator:
:ref:\`Key\<enum_@GlobalScope_Key\>\` = 0, index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_DisplayServer_method_global_menu_add_radio_check_item\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Adds a new radio-checkable item with text `label`{.docutils .literal} to
the global menu with ID `menu_root`{.docutils .literal}.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

An `accelerator`{.docutils .literal} can optionally be defined, which is
a keyboard shortcut that can be pressed to trigger the menu button even
if it\'s not currently open. The `accelerator`{.docutils .literal} is
generally a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`).

**Note:** Radio-checkable items just display a checkmark, but don\'t
have any built-in checking behavior and must be checked/unchecked
manually. See
:ref:\`global_menu_set_item_checked()\<class_DisplayServer_method_global_menu_set_item_checked\>\`
for more info on how to control it.

**Note:** The `callback`{.docutils .literal} and
`key_callback`{.docutils .literal} Callables need to accept exactly one
Variant parameter, the parameter passed to the Callables will be the
value passed to `tag`{.docutils .literal}.

**Note:** This method is implemented only on macOS.

**Supported system menu IDs:**

``` {.code .text .literal-block}

"_main" - Main menu (macOS).
"_dock" - Dock popup menu (macOS).
"_apple" - Apple menu (macOS, custom items added before "Services").
"_window" - Window menu (macOS, custom items added after "Bring All to Front").
"_help" - Help menu (macOS).
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **global_menu_add_separator**(menu_root:
:ref:\`String\<class_String\>\`, index: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_DisplayServer_method_global_menu_add_separator\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Adds a separator between items to the global menu with ID
`menu_root`{.docutils .literal}. Separators also occupy an index.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

**Note:** This method is implemented only on macOS.

**Supported system menu IDs:**

``` {.code .text .literal-block}

"_main" - Main menu (macOS).
"_dock" - Dock popup menu (macOS).
"_apple" - Apple menu (macOS, custom items added before "Services").
"_window" - Window menu (macOS, custom items added after "Bring All to Front").
"_help" - Help menu (macOS).
```

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **global_menu_add_submenu_item**(menu_root:
:ref:\`String\<class_String\>\`, label: :ref:\`String\<class_String\>\`,
submenu: :ref:\`String\<class_String\>\`, index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_DisplayServer_method_global_menu_add_submenu_item\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Adds an item that will act as a submenu of the global menu
`menu_root`{.docutils .literal}. The `submenu`{.docutils .literal}
argument is the ID of the global menu root that will be shown when the
item is clicked.

Returns index of the inserted item, it\'s not guaranteed to be the same
as `index`{.docutils .literal} value.

**Note:** This method is implemented only on macOS.

**Supported system menu IDs:**

``` {.code .text .literal-block}

"_main" - Main menu (macOS).
"_dock" - Dock popup menu (macOS).
"_apple" - Apple menu (macOS, custom items added before "Services").
"_window" - Window menu (macOS, custom items added after "Bring All to Front").
"_help" - Help menu (macOS).
```

------------------------------------------------------------------------

\|void\| **global_menu_clear**(menu_root:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_clear\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Removes all items from the global menu with ID `menu_root`{.docutils
.literal}.

**Note:** This method is implemented only on macOS.

**Supported system menu IDs:**

``` {.code .text .literal-block}

"_main" - Main menu (macOS).
"_dock" - Dock popup menu (macOS).
"_apple" - Apple menu (macOS, custom items added before "Services").
"_window" - Window menu (macOS, custom items added after "Bring All to Front").
"_help" - Help menu (macOS).
```

------------------------------------------------------------------------

:ref:\`Key\<enum_@GlobalScope_Key\>\`
**global_menu_get_item_accelerator**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_get_item_accelerator\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns the accelerator of the item at index `idx`{.docutils .literal}.
Accelerators are special combinations of keys that activate the item, no
matter which control is focused.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`Callable\<class_Callable\>\`
**global_menu_get_item_callback**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_get_item_callback\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns the callback of the item at index `idx`{.docutils .literal}.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **global_menu_get_item_count**(menu_root:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_get_item_count\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns number of items in the global menu with ID `menu_root`{.docutils
.literal}.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\`
**global_menu_get_item_icon**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_get_item_icon\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns the icon of the item at index `idx`{.docutils .literal}.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**global_menu_get_item_indentation_level**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_get_item_indentation_level\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns the horizontal offset of the item at the given `idx`{.docutils
.literal}.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**global_menu_get_item_index_from_tag**(menu_root:
:ref:\`String\<class_String\>\`, tag: :ref:\`Variant\<class_Variant\>\`)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_get_item_index_from_tag\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns the index of the item with the specified `tag`{.docutils
.literal}. Indices are automatically assigned to each item by the
engine, and cannot be set manually.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**global_menu_get_item_index_from_text**(menu_root:
:ref:\`String\<class_String\>\`, text: :ref:\`String\<class_String\>\`)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_get_item_index_from_text\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns the index of the item with the specified `text`{.docutils
.literal}. Indices are automatically assigned to each item by the
engine, and cannot be set manually.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`Callable\<class_Callable\>\`
**global_menu_get_item_key_callback**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_get_item_key_callback\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns the callback of the item accelerator at index `idx`{.docutils
.literal}.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **global_menu_get_item_max_states**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_get_item_max_states\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns number of states of a multistate item. See
:ref:\`global_menu_add_multistate_item()\<class_DisplayServer_method_global_menu_add_multistate_item\>\`
for details.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **global_menu_get_item_state**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_get_item_state\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns the state of a multistate item. See
:ref:\`global_menu_add_multistate_item()\<class_DisplayServer_method_global_menu_add_multistate_item\>\`
for details.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\`
**global_menu_get_item_submenu**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_get_item_submenu\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns the submenu ID of the item at index `idx`{.docutils .literal}.
See
:ref:\`global_menu_add_submenu_item()\<class_DisplayServer_method_global_menu_add_submenu_item\>\`
for more info on how to add a submenu.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\`
**global_menu_get_item_tag**(menu_root: :ref:\`String\<class_String\>\`,
idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_get_item_tag\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns the metadata of the specified item, which might be of any type.
You can set it with
:ref:\`global_menu_set_item_tag()\<class_DisplayServer_method_global_menu_set_item_tag\>\`,
which provides a simple way of assigning context data to items.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **global_menu_get_item_text**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_get_item_text\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns the text of the item at index `idx`{.docutils .literal}.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\`
**global_menu_get_item_tooltip**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_get_item_tooltip\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns the tooltip associated with the specified index `idx`{.docutils
.literal}.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**global_menu_get_system_menu_roots**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_get_system_menu_roots\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns Dictionary of supported system menu IDs and names.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **global_menu_is_item_checkable**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_is_item_checkable\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns `true`{.docutils .literal} if the item at index `idx`{.docutils
.literal} is checkable in some way, i.e. if it has a checkbox or radio
button.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **global_menu_is_item_checked**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_is_item_checked\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns `true`{.docutils .literal} if the item at index `idx`{.docutils
.literal} is checked.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **global_menu_is_item_disabled**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_is_item_disabled\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns `true`{.docutils .literal} if the item at index `idx`{.docutils
.literal} is disabled. When it is disabled it can\'t be selected, or its
action invoked.

See
:ref:\`global_menu_set_item_disabled()\<class_DisplayServer_method_global_menu_set_item_disabled\>\`
for more info on how to disable an item.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **global_menu_is_item_hidden**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_is_item_hidden\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns `true`{.docutils .literal} if the item at index `idx`{.docutils
.literal} is hidden.

See
:ref:\`global_menu_set_item_hidden()\<class_DisplayServer_method_global_menu_set_item_hidden\>\`
for more info on how to hide an item.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**global_menu_is_item_radio_checkable**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_global_menu_is_item_radio_checkable\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Returns `true`{.docutils .literal} if the item at index `idx`{.docutils
.literal} has radio button-style checkability.

**Note:** This is purely cosmetic; you must add the logic for
checking/unchecking items in radio groups.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_remove_item**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_remove_item\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Removes the item at index `idx`{.docutils .literal} from the global menu
`menu_root`{.docutils .literal}.

**Note:** The indices of items after the removed item will be shifted by
one.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_set_item_accelerator**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`,
keycode: :ref:\`Key\<enum_@GlobalScope_Key\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_item_accelerator\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Sets the accelerator of the item at index `idx`{.docutils .literal}.
`keycode`{.docutils .literal} can be a single
:ref:\`Key\<enum_@GlobalScope_Key\>\`, or a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`).

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_set_item_callback**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`,
callback: :ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_item_callback\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Sets the callback of the item at index `idx`{.docutils .literal}.
Callback is emitted when an item is pressed.

**Note:** The `callback`{.docutils .literal} Callable needs to accept
exactly one Variant parameter, the parameter passed to the Callable will
be the value passed to the `tag`{.docutils .literal} parameter when the
menu item was created.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_set_item_checkable**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`,
checkable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_item_checkable\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Sets whether the item at index `idx`{.docutils .literal} has a checkbox.
If `false`{.docutils .literal}, sets the type of the item to plain text.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_set_item_checked**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`,
checked: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_item_checked\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Sets the checkstate status of the item at index `idx`{.docutils
.literal}.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_set_item_disabled**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`,
disabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_item_disabled\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Enables/disables the item at index `idx`{.docutils .literal}. When it is
disabled, it can\'t be selected and its action can\'t be invoked.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_set_item_hidden**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, hidden:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_item_hidden\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Hides/shows the item at index `idx`{.docutils .literal}. When it is
hidden, an item does not appear in a menu and its action cannot be
invoked.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_set_item_hover_callbacks**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`,
callback: :ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_item_hover_callbacks\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Sets the callback of the item at index `idx`{.docutils .literal}. The
callback is emitted when an item is hovered.

**Note:** The `callback`{.docutils .literal} Callable needs to accept
exactly one Variant parameter, the parameter passed to the Callable will
be the value passed to the `tag`{.docutils .literal} parameter when the
menu item was created.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_set_item_icon**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, icon:
:ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_item_icon\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Replaces the :ref:\`Texture2D\<class_Texture2D\>\` icon of the specified
`idx`{.docutils .literal}.

**Note:** This method is implemented only on macOS.

**Note:** This method is not supported by macOS \"_dock\" menu items.

------------------------------------------------------------------------

\|void\| **global_menu_set_item_indentation_level**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, level:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_item_indentation_level\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Sets the horizontal offset of the item at the given `idx`{.docutils
.literal}.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_set_item_key_callback**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`,
key_callback: :ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_item_key_callback\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Sets the callback of the item at index `idx`{.docutils .literal}.
Callback is emitted when its accelerator is activated.

**Note:** The `key_callback`{.docutils .literal} Callable needs to
accept exactly one Variant parameter, the parameter passed to the
Callable will be the value passed to the `tag`{.docutils .literal}
parameter when the menu item was created.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_set_item_max_states**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`,
max_states: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_item_max_states\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Sets number of state of a multistate item. See
:ref:\`global_menu_add_multistate_item()\<class_DisplayServer_method_global_menu_add_multistate_item\>\`
for details.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_set_item_radio_checkable**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`,
checkable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_item_radio_checkable\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Sets the type of the item at the specified index `idx`{.docutils
.literal} to radio button. If `false`{.docutils .literal}, sets the type
of the item to plain text.

**Note:** This is purely cosmetic; you must add the logic for
checking/unchecking items in radio groups.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_set_item_state**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, state:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_item_state\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Sets the state of a multistate item. See
:ref:\`global_menu_add_multistate_item()\<class_DisplayServer_method_global_menu_add_multistate_item\>\`
for details.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_set_item_submenu**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`,
submenu: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_item_submenu\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Sets the submenu of the item at index `idx`{.docutils .literal}. The
submenu is the ID of a global menu root that would be shown when the
item is clicked.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_set_item_tag**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, tag:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_item_tag\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Sets the metadata of an item, which may be of any type. You can later
get it with
:ref:\`global_menu_get_item_tag()\<class_DisplayServer_method_global_menu_get_item_tag\>\`,
which provides a simple way of assigning context data to items.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_set_item_text**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`, text:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_item_text\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Sets the text of the item at index `idx`{.docutils .literal}.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_set_item_tooltip**(menu_root:
:ref:\`String\<class_String\>\`, idx: :ref:\`int\<class_int\>\`,
tooltip: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_item_tooltip\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Sets the :ref:\`String\<class_String\>\` tooltip of the item at the
specified index `idx`{.docutils .literal}.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **global_menu_set_popup_callbacks**(menu_root:
:ref:\`String\<class_String\>\`, open_callback:
:ref:\`Callable\<class_Callable\>\`, close_callback:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_DisplayServer_method_global_menu_set_popup_callbacks\>\`

**Deprecated:** Use :ref:\`NativeMenu\<class_NativeMenu\>\` or
:ref:\`PopupMenu\<class_PopupMenu\>\` instead.

Registers callables to emit when the menu is respectively about to show
or closed. Callback methods should have zero arguments.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_additional_outputs**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_has_additional_outputs\>\`

Returns `true`{.docutils .literal} if any additional outputs have been
registered via
:ref:\`register_additional_output()\<class_DisplayServer_method_register_additional_output\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_feature**(feature:
:ref:\`Feature\<enum_DisplayServer_Feature\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_has_feature\>\`

Returns `true`{.docutils .literal} if the specified `feature`{.docutils
.literal} is supported by the current **DisplayServer**,
`false`{.docutils .literal} otherwise.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_hardware_keyboard**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_has_hardware_keyboard\>\`

Returns `true`{.docutils .literal} if a hardware keyboard is connected.

**Note:** This method is implemented on Android and iOS. On other
platforms, this method always returns `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **help_set_search_callbacks**(search_callback:
:ref:\`Callable\<class_Callable\>\`, action_callback:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_DisplayServer_method_help_set_search_callbacks\>\`

Sets native help system search callbacks.

`search_callback`{.docutils .literal} has the following arguments:
`String search_string, int result_limit`{.docutils .literal} and return
a :ref:\`Dictionary\<class_Dictionary\>\` with \"key, display name\"
pairs for the search results. Called when the user enters search terms
in the `Help`{.docutils .literal} menu.

`action_callback`{.docutils .literal} has the following arguments:
`String key`{.docutils .literal}. Called when the user selects a search
result in the `Help`{.docutils .literal} menu.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **ime_get_selection**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_ime_get_selection\>\`

Returns the text selection in the [Input Method
Editor](https://en.wikipedia.org/wiki/Input_method){.reference
.external} composition string, with the
:ref:\`Vector2i\<class_Vector2i\>\`\'s `x`{.docutils .literal} component
being the caret position and `y`{.docutils .literal} being the length of
the selection.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **ime_get_text**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_ime_get_text\>\`

Returns the composition string contained within the [Input Method
Editor](https://en.wikipedia.org/wiki/Input_method){.reference
.external} window.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_dark_mode**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_is_dark_mode\>\`

Returns `true`{.docutils .literal} if OS is using dark mode.

**Note:** This method is implemented on Android, iOS, macOS, Windows,
and Linux (X11/Wayland).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_dark_mode_supported**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_is_dark_mode_supported\>\`

Returns `true`{.docutils .literal} if OS supports dark mode.

**Note:** This method is implemented on Android, iOS, macOS, Windows,
and Linux (X11/Wayland).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_touchscreen_available**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_is_touchscreen_available\>\`

Returns `true`{.docutils .literal} if touch events are available
(Android or iOS), the capability is detected on the Web platform or if
:ref:\`ProjectSettings.input_devices/pointing/emulate_touch_from_mouse\<class_ProjectSettings_property_input_devices/pointing/emulate_touch_from_mouse\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_window_transparency_available**()
\|const\|
:ref:\`🔗\<class_DisplayServer_method_is_window_transparency_available\>\`

Returns `true`{.docutils .literal} if the window background can be made
transparent. This method returns `false`{.docutils .literal} if
:ref:\`ProjectSettings.display/window/per_pixel_transparency/allowed\<class_ProjectSettings_property_display/window/per_pixel_transparency/allowed\>\`
is set to `false`{.docutils .literal}, or if transparency is not
supported by the renderer or OS compositor.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **keyboard_get_current_layout**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_keyboard_get_current_layout\>\`

Returns active keyboard layout index.

**Note:** This method is implemented on Linux (X11/Wayland), macOS, and
Windows.

------------------------------------------------------------------------

:ref:\`Key\<enum_@GlobalScope_Key\>\`
**keyboard_get_keycode_from_physical**(keycode:
:ref:\`Key\<enum_@GlobalScope_Key\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_keyboard_get_keycode_from_physical\>\`

Converts a physical (US QWERTY) `keycode`{.docutils .literal} to one in
the active keyboard layout.

**Note:** This method is implemented on Linux (X11/Wayland), macOS and
Windows.

------------------------------------------------------------------------

:ref:\`Key\<enum_@GlobalScope_Key\>\`
**keyboard_get_label_from_physical**(keycode:
:ref:\`Key\<enum_@GlobalScope_Key\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_keyboard_get_label_from_physical\>\`

Converts a physical (US QWERTY) `keycode`{.docutils .literal} to
localized label printed on the key in the active keyboard layout.

**Note:** This method is implemented on Linux (X11/Wayland), macOS and
Windows.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **keyboard_get_layout_count**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_keyboard_get_layout_count\>\`

Returns the number of keyboard layouts.

**Note:** This method is implemented on Linux (X11/Wayland), macOS and
Windows.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **keyboard_get_layout_language**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_keyboard_get_layout_language\>\`

Returns the ISO-639/BCP-47 language code of the keyboard layout at
position `index`{.docutils .literal}.

**Note:** This method is implemented on Linux (X11/Wayland), macOS and
Windows.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **keyboard_get_layout_name**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_keyboard_get_layout_name\>\`

Returns the localized name of the keyboard layout at position
`index`{.docutils .literal}.

**Note:** This method is implemented on Linux (X11/Wayland), macOS and
Windows.

------------------------------------------------------------------------

\|void\| **keyboard_set_current_layout**(index:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_keyboard_set_current_layout\>\`

Sets the active keyboard layout.

**Note:** This method is implemented on Linux (X11/Wayland), macOS and
Windows.

------------------------------------------------------------------------

\|bitfield\|\[:ref:\`MouseButtonMask\<enum_@GlobalScope_MouseButtonMask\>\`\]
**mouse_get_button_state**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_mouse_get_button_state\>\`

Returns the current state of mouse buttons (whether each button is
pressed) as a bitmask. If multiple mouse buttons are pressed at the same
time, the bits are added together. Equivalent to
:ref:\`Input.get_mouse_button_mask()\<class_Input_method_get_mouse_button_mask\>\`.

------------------------------------------------------------------------

:ref:\`MouseMode\<enum_DisplayServer_MouseMode\>\` **mouse_get_mode**()
\|const\| :ref:\`🔗\<class_DisplayServer_method_mouse_get_mode\>\`

Returns the current mouse mode. See also
:ref:\`mouse_set_mode()\<class_DisplayServer_method_mouse_set_mode\>\`.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **mouse_get_position**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_mouse_get_position\>\`

Returns the mouse cursor\'s current position in screen coordinates.

------------------------------------------------------------------------

\|void\| **mouse_set_mode**(mouse_mode:
:ref:\`MouseMode\<enum_DisplayServer_MouseMode\>\`)
:ref:\`🔗\<class_DisplayServer_method_mouse_set_mode\>\`

Sets the current mouse mode. See also
:ref:\`mouse_get_mode()\<class_DisplayServer_method_mouse_get_mode\>\`.

------------------------------------------------------------------------

\|void\| **process_events**()
:ref:\`🔗\<class_DisplayServer_method_process_events\>\`

Perform window manager processing, including input flushing. See also
:ref:\`force_process_and_drop_events()\<class_DisplayServer_method_force_process_and_drop_events\>\`,
:ref:\`Input.flush_buffered_events()\<class_Input_method_flush_buffered_events\>\`
and
:ref:\`Input.use_accumulated_input\<class_Input_property_use_accumulated_input\>\`.

------------------------------------------------------------------------

\|void\| **register_additional_output**(object:
:ref:\`Object\<class_Object\>\`)
:ref:\`🔗\<class_DisplayServer_method_register_additional_output\>\`

Registers an :ref:\`Object\<class_Object\>\` which represents an
additional output that will be rendered too, beyond normal windows. The
:ref:\`Object\<class_Object\>\` is only used as an identifier, which can
be later passed to
:ref:\`unregister_additional_output()\<class_DisplayServer_method_unregister_additional_output\>\`.

This can be used to prevent Godot from skipping rendering when no normal
windows are visible.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **screen_get_dpi**(screen:
:ref:\`int\<class_int\>\` = -1) \|const\|
:ref:\`🔗\<class_DisplayServer_method_screen_get_dpi\>\`

Returns the dots per inch density of the specified screen. Returns
platform specific default value if `screen`{.docutils .literal} is
invalid.

**Note:** One of the following constants can be used as
`screen`{.docutils .literal}:
:ref:\`SCREEN_OF_MAIN_WINDOW\<class_DisplayServer_constant_SCREEN_OF_MAIN_WINDOW\>\`,
:ref:\`SCREEN_PRIMARY\<class_DisplayServer_constant_SCREEN_PRIMARY\>\`,
:ref:\`SCREEN_WITH_MOUSE_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_MOUSE_FOCUS\>\`,
or
:ref:\`SCREEN_WITH_KEYBOARD_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_KEYBOARD_FOCUS\>\`.

**Note:** On macOS, returned value is inaccurate if fractional display
scaling mode is used.

**Note:** On Android devices, the actual screen densities are grouped
into six generalized densities:

``` {.code .text .literal-block}

   ldpi - 120 dpi
   mdpi - 160 dpi
   hdpi - 240 dpi
  xhdpi - 320 dpi
 xxhdpi - 480 dpi
xxxhdpi - 640 dpi
```

**Note:** This method is implemented on Android, iOS, Linux
(X11/Wayland), macOS, Web, and Windows. On other platforms, this method
always returns `72`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Image\<class_Image\>\` **screen_get_image**(screen:
:ref:\`int\<class_int\>\` = -1) \|const\|
:ref:\`🔗\<class_DisplayServer_method_screen_get_image\>\`

Returns a screenshot of the `screen`{.docutils .literal}. Returns
`null`{.docutils .literal} if `screen`{.docutils .literal} is invalid or
the **DisplayServer** fails to capture screenshot.

**Note:** One of the following constants can be used as
`screen`{.docutils .literal}:
:ref:\`SCREEN_OF_MAIN_WINDOW\<class_DisplayServer_constant_SCREEN_OF_MAIN_WINDOW\>\`,
:ref:\`SCREEN_PRIMARY\<class_DisplayServer_constant_SCREEN_PRIMARY\>\`,
:ref:\`SCREEN_WITH_MOUSE_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_MOUSE_FOCUS\>\`,
or
:ref:\`SCREEN_WITH_KEYBOARD_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_KEYBOARD_FOCUS\>\`.

**Note:** This method is implemented on Linux (X11, excluding XWayland),
macOS, and Windows. On other platforms, this method always returns
`null`{.docutils .literal}.

**Note:** On macOS, this method requires the \"Screen Recording\"
permission. If permission is not granted, this method returns a
screenshot that will not include other application windows or OS
elements not related to the application.

------------------------------------------------------------------------

:ref:\`Image\<class_Image\>\` **screen_get_image_rect**(rect:
:ref:\`Rect2i\<class_Rect2i\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_screen_get_image_rect\>\`

Returns a screenshot of the screen region defined by `rect`{.docutils
.literal}. Returns `null`{.docutils .literal} if `rect`{.docutils
.literal} is outside screen bounds or the **DisplayServer** fails to
capture screenshot.

**Note:** This method is implemented on macOS and Windows. On other
platforms, this method always returns `null`{.docutils .literal}.

**Note:** On macOS, this method requires the \"Screen Recording\"
permission. If permission is not granted, this method returns a
screenshot that will not include other application windows or OS
elements not related to the application.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **screen_get_max_scale**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_screen_get_max_scale\>\`

Returns the greatest scale factor of all screens.

**Note:** On macOS returned value is `2.0`{.docutils .literal} if there
is at least one hiDPI (Retina) screen in the system, and `1.0`{.docutils
.literal} in all other cases.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`ScreenOrientation\<enum_DisplayServer_ScreenOrientation\>\`
**screen_get_orientation**(screen: :ref:\`int\<class_int\>\` = -1)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_screen_get_orientation\>\`

Returns the `screen`{.docutils .literal}\'s current orientation. See
also
:ref:\`screen_set_orientation()\<class_DisplayServer_method_screen_set_orientation\>\`.
Returns
:ref:\`SCREEN_LANDSCAPE\<class_DisplayServer_constant_SCREEN_LANDSCAPE\>\`
if `screen`{.docutils .literal} is invalid.

**Note:** One of the following constants can be used as
`screen`{.docutils .literal}:
:ref:\`SCREEN_OF_MAIN_WINDOW\<class_DisplayServer_constant_SCREEN_OF_MAIN_WINDOW\>\`,
:ref:\`SCREEN_PRIMARY\<class_DisplayServer_constant_SCREEN_PRIMARY\>\`,
:ref:\`SCREEN_WITH_MOUSE_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_MOUSE_FOCUS\>\`,
or
:ref:\`SCREEN_WITH_KEYBOARD_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_KEYBOARD_FOCUS\>\`.

**Note:** This method is implemented on Android and iOS. On other
platforms, this method always returns
:ref:\`SCREEN_LANDSCAPE\<class_DisplayServer_constant_SCREEN_LANDSCAPE\>\`.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **screen_get_pixel**(position:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_screen_get_pixel\>\`

Returns the color of the pixel at the given screen `position`{.docutils
.literal}. On multi-monitor setups, the screen position is relative to
the virtual desktop area.

**Note:** This method is implemented on Linux (X11, excluding XWayland),
macOS, and Windows. On other platforms, this method always returns
`Color(0, 0, 0, 1)`{.docutils .literal}.

**Note:** On macOS, this method requires the \"Screen Recording\"
permission. If permission is not granted, this method returns a color
from a screenshot that will not include other application windows or OS
elements not related to the application.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **screen_get_position**(screen:
:ref:\`int\<class_int\>\` = -1) \|const\|
:ref:\`🔗\<class_DisplayServer_method_screen_get_position\>\`

Returns the screen\'s top-left corner position in pixels. Returns
:ref:\`Vector2i.ZERO\<class_Vector2i_constant_ZERO\>\` if
`screen`{.docutils .literal} is invalid. On multi-monitor setups, the
screen position is relative to the virtual desktop area. On
multi-monitor setups with different screen resolutions or orientations,
the origin might be located outside any display like this:

``` {.code .text .literal-block}

* (0, 0)        +-------+
                |       |
+-------------+ |       |
|             | |       |
|             | |       |
+-------------+ +-------+
```

See also
:ref:\`screen_get_size()\<class_DisplayServer_method_screen_get_size\>\`.

**Note:** One of the following constants can be used as
`screen`{.docutils .literal}:
:ref:\`SCREEN_OF_MAIN_WINDOW\<class_DisplayServer_constant_SCREEN_OF_MAIN_WINDOW\>\`,
:ref:\`SCREEN_PRIMARY\<class_DisplayServer_constant_SCREEN_PRIMARY\>\`,
:ref:\`SCREEN_WITH_MOUSE_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_MOUSE_FOCUS\>\`,
or
:ref:\`SCREEN_WITH_KEYBOARD_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_KEYBOARD_FOCUS\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **screen_get_refresh_rate**(screen:
:ref:\`int\<class_int\>\` = -1) \|const\|
:ref:\`🔗\<class_DisplayServer_method_screen_get_refresh_rate\>\`

Returns the current refresh rate of the specified screen. When V-Sync is
enabled, this returns the maximum framerate the project can effectively
reach. Returns [`-1.0`{.docutils .literal}](.pre) if `screen`{.docutils
.literal} is invalid or the **DisplayServer** fails to find the refresh
rate for the specified screen.

To fallback to a default refresh rate if the method fails, try:

``` literal-block

var refresh_rate = DisplayServer.screen_get_refresh_rate()
if refresh_rate < 0:
    refresh_rate = 60.0
```

**Note:** One of the following constants can be used as
`screen`{.docutils .literal}:
:ref:\`SCREEN_OF_MAIN_WINDOW\<class_DisplayServer_constant_SCREEN_OF_MAIN_WINDOW\>\`,
:ref:\`SCREEN_PRIMARY\<class_DisplayServer_constant_SCREEN_PRIMARY\>\`,
:ref:\`SCREEN_WITH_MOUSE_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_MOUSE_FOCUS\>\`,
or
:ref:\`SCREEN_WITH_KEYBOARD_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_KEYBOARD_FOCUS\>\`.

**Note:** This method is implemented on Android, iOS, macOS, Linux (X11
and Wayland), and Windows. On other platforms, this method always
returns [`-1.0`{.docutils .literal}](.pre).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **screen_get_scale**(screen:
:ref:\`int\<class_int\>\` = -1) \|const\|
:ref:\`🔗\<class_DisplayServer_method_screen_get_scale\>\`

Returns the scale factor of the specified screen by index. Returns
`1.0`{.docutils .literal} if `screen`{.docutils .literal} is invalid.

**Note:** One of the following constants can be used as
`screen`{.docutils .literal}:
:ref:\`SCREEN_OF_MAIN_WINDOW\<class_DisplayServer_constant_SCREEN_OF_MAIN_WINDOW\>\`,
:ref:\`SCREEN_PRIMARY\<class_DisplayServer_constant_SCREEN_PRIMARY\>\`,
:ref:\`SCREEN_WITH_MOUSE_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_MOUSE_FOCUS\>\`,
or
:ref:\`SCREEN_WITH_KEYBOARD_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_KEYBOARD_FOCUS\>\`.

**Note:** On macOS, the returned value is `2.0`{.docutils .literal} for
hiDPI (Retina) screens, and `1.0`{.docutils .literal} for all other
cases.

**Note:** On Linux (Wayland), the returned value is accurate only when
`screen`{.docutils .literal} is
:ref:\`SCREEN_OF_MAIN_WINDOW\<class_DisplayServer_constant_SCREEN_OF_MAIN_WINDOW\>\`.
Due to API limitations, passing a direct index will return a rounded-up
integer, if the screen has a fractional scale (e.g. `1.25`{.docutils
.literal} would get rounded up to `2.0`{.docutils .literal}).

**Note:** This method is implemented on Android, iOS, Web, macOS, and
Linux (Wayland). On other platforms, this method always returns
`1.0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **screen_get_size**(screen:
:ref:\`int\<class_int\>\` = -1) \|const\|
:ref:\`🔗\<class_DisplayServer_method_screen_get_size\>\`

Returns the screen\'s size in pixels. See also
:ref:\`screen_get_position()\<class_DisplayServer_method_screen_get_position\>\`
and
:ref:\`screen_get_usable_rect()\<class_DisplayServer_method_screen_get_usable_rect\>\`.
Returns :ref:\`Vector2i.ZERO\<class_Vector2i_constant_ZERO\>\` if
`screen`{.docutils .literal} is invalid.

**Note:** One of the following constants can be used as
`screen`{.docutils .literal}:
:ref:\`SCREEN_OF_MAIN_WINDOW\<class_DisplayServer_constant_SCREEN_OF_MAIN_WINDOW\>\`,
:ref:\`SCREEN_PRIMARY\<class_DisplayServer_constant_SCREEN_PRIMARY\>\`,
:ref:\`SCREEN_WITH_MOUSE_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_MOUSE_FOCUS\>\`,
or
:ref:\`SCREEN_WITH_KEYBOARD_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_KEYBOARD_FOCUS\>\`.

------------------------------------------------------------------------

:ref:\`Rect2i\<class_Rect2i\>\` **screen_get_usable_rect**(screen:
:ref:\`int\<class_int\>\` = -1) \|const\|
:ref:\`🔗\<class_DisplayServer_method_screen_get_usable_rect\>\`

Returns the portion of the screen that is not obstructed by a status bar
in pixels. See also
:ref:\`screen_get_size()\<class_DisplayServer_method_screen_get_size\>\`.

**Note:** One of the following constants can be used as
`screen`{.docutils .literal}:
:ref:\`SCREEN_OF_MAIN_WINDOW\<class_DisplayServer_constant_SCREEN_OF_MAIN_WINDOW\>\`,
:ref:\`SCREEN_PRIMARY\<class_DisplayServer_constant_SCREEN_PRIMARY\>\`,
:ref:\`SCREEN_WITH_MOUSE_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_MOUSE_FOCUS\>\`,
or
:ref:\`SCREEN_WITH_KEYBOARD_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_KEYBOARD_FOCUS\>\`.

**Note:** This method is implemented on Linux/X11, macOS, and Windows.
On other platforms, this method always returns
`Rect2i(screen_get_position(screen), screen_get_size(screen))`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **screen_is_kept_on**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_screen_is_kept_on\>\`

Returns `true`{.docutils .literal} if the screen should never be turned
off by the operating system\'s power-saving measures. See also
:ref:\`screen_set_keep_on()\<class_DisplayServer_method_screen_set_keep_on\>\`.

------------------------------------------------------------------------

\|void\| **screen_set_keep_on**(enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_DisplayServer_method_screen_set_keep_on\>\`

Sets whether the screen should never be turned off by the operating
system\'s power-saving measures. See also
:ref:\`screen_is_kept_on()\<class_DisplayServer_method_screen_is_kept_on\>\`.

------------------------------------------------------------------------

\|void\| **screen_set_orientation**(orientation:
:ref:\`ScreenOrientation\<enum_DisplayServer_ScreenOrientation\>\`,
screen: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_DisplayServer_method_screen_set_orientation\>\`

Sets the `screen`{.docutils .literal}\'s `orientation`{.docutils
.literal}. See also
:ref:\`screen_get_orientation()\<class_DisplayServer_method_screen_get_orientation\>\`.

**Note:** One of the following constants can be used as
`screen`{.docutils .literal}:
:ref:\`SCREEN_OF_MAIN_WINDOW\<class_DisplayServer_constant_SCREEN_OF_MAIN_WINDOW\>\`,
:ref:\`SCREEN_PRIMARY\<class_DisplayServer_constant_SCREEN_PRIMARY\>\`,
:ref:\`SCREEN_WITH_MOUSE_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_MOUSE_FOCUS\>\`,
or
:ref:\`SCREEN_WITH_KEYBOARD_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_KEYBOARD_FOCUS\>\`.

**Note:** This method is implemented on Android and iOS.

**Note:** On iOS, this method has no effect if
:ref:\`ProjectSettings.display/window/handheld/orientation\<class_ProjectSettings_property_display/window/handheld/orientation\>\`
is not set to
:ref:\`SCREEN_SENSOR\<class_DisplayServer_constant_SCREEN_SENSOR\>\`.

------------------------------------------------------------------------

\|void\| **set_hardware_keyboard_connection_change_callback**(callable:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_DisplayServer_method_set_hardware_keyboard_connection_change_callback\>\`

Sets the callback that should be called when a hardware keyboard is
connected or disconnected. `callable`{.docutils .literal} should accept
a single :ref:\`bool\<class_bool\>\` argument indicating whether the
keyboard has been connected (`true`{.docutils .literal}) or disconnected
(`false`{.docutils .literal}).

**Note:** This method is only implemented on Android.

------------------------------------------------------------------------

\|void\| **set_icon**(image: :ref:\`Image\<class_Image\>\`)
:ref:\`🔗\<class_DisplayServer_method_set_icon\>\`

Sets the window icon (usually displayed in the top-left corner) with an
:ref:\`Image\<class_Image\>\`. To use icons in the operating system\'s
native format, use
:ref:\`set_native_icon()\<class_DisplayServer_method_set_native_icon\>\`
instead.

**Note:** Requires support for
:ref:\`FEATURE_ICON\<class_DisplayServer_constant_FEATURE_ICON\>\`.

------------------------------------------------------------------------

\|void\| **set_native_icon**(filename: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_set_native_icon\>\`

Sets the window icon (usually displayed in the top-left corner) in the
operating system\'s *native* format. The file at `filename`{.docutils
.literal} must be in `.ico`{.docutils .literal} format on Windows or
`.icns`{.docutils .literal} on macOS. By using specially crafted
`.ico`{.docutils .literal} or `.icns`{.docutils .literal} icons,
:ref:\`set_native_icon()\<class_DisplayServer_method_set_native_icon\>\`
allows specifying different icons depending on the size the icon is
displayed at. This size is determined by the operating system and user
preferences (including the display scale factor). To use icons in other
formats, use :ref:\`set_icon()\<class_DisplayServer_method_set_icon\>\`
instead.

**Note:** Requires support for
:ref:\`FEATURE_NATIVE_ICON\<class_DisplayServer_constant_FEATURE_NATIVE_ICON\>\`.

------------------------------------------------------------------------

\|void\| **set_system_theme_change_callback**(callable:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_DisplayServer_method_set_system_theme_change_callback\>\`

Sets the callback that should be called when the system\'s theme
settings are changed. `callable`{.docutils .literal} should accept zero
arguments.

**Note:** This method is implemented on Android, iOS, macOS, Windows,
and Linux (X11/Wayland).

------------------------------------------------------------------------

\|void\| **show_emoji_and_symbol_picker**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_show_emoji_and_symbol_picker\>\`

Opens system emoji and symbol picker.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **status_indicator_get_rect**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_status_indicator_get_rect\>\`

Returns the rectangle for the given status indicator `id`{.docutils
.literal} in screen coordinates. If the status indicator is not visible,
returns an empty :ref:\`Rect2\<class_Rect2\>\`.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **status_indicator_set_callback**(id:
:ref:\`int\<class_int\>\`, callback:
:ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_DisplayServer_method_status_indicator_set_callback\>\`

Sets the application status indicator activation callback.
`callback`{.docutils .literal} should take two arguments:
:ref:\`int\<class_int\>\` mouse button index (one of
:ref:\`MouseButton\<enum_@GlobalScope_MouseButton\>\` values) and
:ref:\`Vector2i\<class_Vector2i\>\` click position in screen
coordinates.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **status_indicator_set_icon**(id: :ref:\`int\<class_int\>\`,
icon: :ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_DisplayServer_method_status_indicator_set_icon\>\`

Sets the application status indicator icon.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **status_indicator_set_menu**(id: :ref:\`int\<class_int\>\`,
menu_rid: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_DisplayServer_method_status_indicator_set_menu\>\`

Sets the application status indicator native popup menu.

**Note:** On macOS, the menu is activated by any mouse button. Its
activation callback is *not* triggered.

**Note:** On Windows, the menu is activated by the right mouse button,
selecting the status icon and pressing :kbd:\`Shift + F10\`, or the
applications key. The menu\'s activation callback for the other mouse
buttons is still triggered.

**Note:** Native popup is only supported if
:ref:\`NativeMenu\<class_NativeMenu\>\` supports the
:ref:\`NativeMenu.FEATURE_POPUP_MENU\<class_NativeMenu_constant_FEATURE_POPUP_MENU\>\`
feature.

------------------------------------------------------------------------

\|void\| **status_indicator_set_tooltip**(id: :ref:\`int\<class_int\>\`,
tooltip: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_status_indicator_set_tooltip\>\`

Sets the application status indicator tooltip.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **tablet_get_current_driver**()
\|const\|
:ref:\`🔗\<class_DisplayServer_method_tablet_get_current_driver\>\`

Returns current active tablet driver name.

**Note:** This method is implemented only on Windows.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **tablet_get_driver_count**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_tablet_get_driver_count\>\`

Returns the total number of available tablet drivers.

**Note:** This method is implemented only on Windows.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **tablet_get_driver_name**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_tablet_get_driver_name\>\`

Returns the tablet driver name for the given index.

**Note:** This method is implemented only on Windows.

------------------------------------------------------------------------

\|void\| **tablet_set_current_driver**(name:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DisplayServer_method_tablet_set_current_driver\>\`

Set active tablet driver name.

Supported drivers:

- `winink`{.docutils .literal}: Windows Ink API, default.
- `wintab`{.docutils .literal}: Wacom Wintab API (compatible device
  driver required).
- `dummy`{.docutils .literal}: Dummy driver, tablet input is disabled.

**Note:** This method is implemented only on Windows.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**tts_get_voices**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_tts_get_voices\>\`

Returns an :ref:\`Array\<class_Array\>\` of voice information
dictionaries.

Each :ref:\`Dictionary\<class_Dictionary\>\` contains two
:ref:\`String\<class_String\>\` entries:

- `name`{.docutils .literal} is voice name.
- `id`{.docutils .literal} is voice identifier.
- `language`{.docutils .literal} is language code in
  `lang_Variant`{.docutils .literal} format. The `lang`{.docutils
  .literal} part is a 2 or 3-letter code based on the ISO-639 standard,
  in lowercase. The `Variant`{.docutils .literal} part is an
  engine-dependent string describing country, region or/and dialect.

Note that Godot depends on system libraries for text-to-speech
functionality. These libraries are installed by default on Windows and
macOS, but not on all Linux distributions. If they are not present, this
method will return an empty list. This applies to both Godot users on
Linux, as well as end-users on Linux running Godot games that use
text-to-speech.

**Note:** This method is implemented on Android, iOS, Web, Linux
(X11/Wayland), macOS, and Windows.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**tts_get_voices_for_language**(language:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_tts_get_voices_for_language\>\`

Returns a :ref:\`PackedStringArray\<class_PackedStringArray\>\` of voice
identifiers for the `language`{.docutils .literal}.

**Note:** This method is implemented on Android, iOS, Web, Linux
(X11/Wayland), macOS, and Windows.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **tts_is_paused**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_tts_is_paused\>\`

Returns `true`{.docutils .literal} if the synthesizer is in a paused
state.

**Note:** This method is implemented on Android, iOS, Web, Linux
(X11/Wayland), macOS, and Windows.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **tts_is_speaking**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_tts_is_speaking\>\`

Returns `true`{.docutils .literal} if the synthesizer is generating
speech, or have utterance waiting in the queue.

**Note:** This method is implemented on Android, iOS, Web, Linux
(X11/Wayland), macOS, and Windows.

------------------------------------------------------------------------

\|void\| **tts_pause**()
:ref:\`🔗\<class_DisplayServer_method_tts_pause\>\`

Puts the synthesizer into a paused state.

**Note:** This method is implemented on Android, iOS, Web, Linux
(X11/Wayland), macOS, and Windows.

------------------------------------------------------------------------

\|void\| **tts_resume**()
:ref:\`🔗\<class_DisplayServer_method_tts_resume\>\`

Resumes the synthesizer if it was paused.

**Note:** This method is implemented on Android, iOS, Web, Linux
(X11/Wayland), macOS, and Windows.

------------------------------------------------------------------------

\|void\| **tts_set_utterance_callback**(event:
:ref:\`TTSUtteranceEvent\<enum_DisplayServer_TTSUtteranceEvent\>\`,
callable: :ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_DisplayServer_method_tts_set_utterance_callback\>\`

Adds a callback, which is called when the utterance has started,
finished, canceled or reached a text boundary.

- :ref:\`TTS_UTTERANCE_STARTED\<class_DisplayServer_constant_TTS_UTTERANCE_STARTED\>\`,
  :ref:\`TTS_UTTERANCE_ENDED\<class_DisplayServer_constant_TTS_UTTERANCE_ENDED\>\`,
  and
  :ref:\`TTS_UTTERANCE_CANCELED\<class_DisplayServer_constant_TTS_UTTERANCE_CANCELED\>\`
  callable\'s method should take one :ref:\`int\<class_int\>\`
  parameter, the utterance ID.
- :ref:\`TTS_UTTERANCE_BOUNDARY\<class_DisplayServer_constant_TTS_UTTERANCE_BOUNDARY\>\`
  callable\'s method should take two :ref:\`int\<class_int\>\`
  parameters, the index of the character and the utterance ID.

**Note:** The granularity of the boundary callbacks is engine dependent.

**Note:** This method is implemented on Android, iOS, Web, Linux
(X11/Wayland), macOS, and Windows.

------------------------------------------------------------------------

\|void\| **tts_speak**(text: :ref:\`String\<class_String\>\`, voice:
:ref:\`String\<class_String\>\`, volume: :ref:\`int\<class_int\>\` = 50,
pitch: :ref:\`float\<class_float\>\` = 1.0, rate:
:ref:\`float\<class_float\>\` = 1.0, utterance_id:
:ref:\`int\<class_int\>\` = 0, interrupt: :ref:\`bool\<class_bool\>\` =
false) :ref:\`🔗\<class_DisplayServer_method_tts_speak\>\`

Adds an utterance to the queue. If `interrupt`{.docutils .literal} is
`true`{.docutils .literal}, the queue is cleared first.

- `voice`{.docutils .literal} identifier is one of the `"id"`{.docutils
  .literal} values returned by
  :ref:\`tts_get_voices()\<class_DisplayServer_method_tts_get_voices\>\`
  or one of the values returned by
  :ref:\`tts_get_voices_for_language()\<class_DisplayServer_method_tts_get_voices_for_language\>\`.
- `volume`{.docutils .literal} ranges from `0`{.docutils .literal}
  (lowest) to `100`{.docutils .literal} (highest).
- `pitch`{.docutils .literal} ranges from `0.0`{.docutils .literal}
  (lowest) to `2.0`{.docutils .literal} (highest), `1.0`{.docutils
  .literal} is default pitch for the current voice.
- `rate`{.docutils .literal} ranges from `0.1`{.docutils .literal}
  (lowest) to `10.0`{.docutils .literal} (highest), `1.0`{.docutils
  .literal} is a normal speaking rate. Other values act as a percentage
  relative.
- `utterance_id`{.docutils .literal} is passed as a parameter to the
  callback functions.

**Note:** On Windows and Linux (X11/Wayland), utterance `text`{.docutils
.literal} can use SSML markup. SSML support is engine and voice
dependent. If the engine does not support SSML, you should strip out all
XML markup before calling
:ref:\`tts_speak()\<class_DisplayServer_method_tts_speak\>\`.

**Note:** The granularity of pitch, rate, and volume is engine and voice
dependent. Values may be truncated.

**Note:** This method is implemented on Android, iOS, Web, Linux
(X11/Wayland), macOS, and Windows.

------------------------------------------------------------------------

\|void\| **tts_stop**()
:ref:\`🔗\<class_DisplayServer_method_tts_stop\>\`

Stops synthesis in progress and removes all utterances from the queue.

**Note:** This method is implemented on Android, iOS, Web, Linux
(X11/Wayland), macOS, and Windows.

------------------------------------------------------------------------

\|void\| **unregister_additional_output**(object:
:ref:\`Object\<class_Object\>\`)
:ref:\`🔗\<class_DisplayServer_method_unregister_additional_output\>\`

Unregisters an :ref:\`Object\<class_Object\>\` representing an
additional output, that was registered via
:ref:\`register_additional_output()\<class_DisplayServer_method_register_additional_output\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **virtual_keyboard_get_height**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_virtual_keyboard_get_height\>\`

Returns the on-screen keyboard\'s height in pixels. Returns
`0`{.docutils .literal} if there is no keyboard or if it is currently
hidden.

**Note:** On Android 7 and 8, the keyboard height may return
`0`{.docutils .literal} the first time the keyboard is opened in
non-immersive mode. This behavior does not occur in immersive mode.

------------------------------------------------------------------------

\|void\| **virtual_keyboard_hide**()
:ref:\`🔗\<class_DisplayServer_method_virtual_keyboard_hide\>\`

Hides the virtual keyboard if it is shown, does nothing otherwise.

------------------------------------------------------------------------

\|void\| **virtual_keyboard_show**(existing_text:
:ref:\`String\<class_String\>\`, position: :ref:\`Rect2\<class_Rect2\>\`
= Rect2(0, 0, 0, 0), type:
:ref:\`VirtualKeyboardType\<enum_DisplayServer_VirtualKeyboardType\>\` =
0, max_length: :ref:\`int\<class_int\>\` = -1, cursor_start:
:ref:\`int\<class_int\>\` = -1, cursor_end: :ref:\`int\<class_int\>\` =
-1) :ref:\`🔗\<class_DisplayServer_method_virtual_keyboard_show\>\`

Shows the virtual keyboard if the platform has one.

`existing_text`{.docutils .literal} parameter is useful for implementing
your own :ref:\`LineEdit\<class_LineEdit\>\` or
:ref:\`TextEdit\<class_TextEdit\>\`, as it tells the virtual keyboard
what text has already been typed (the virtual keyboard uses it for
auto-correct and predictions).

`position`{.docutils .literal} parameter is the screen space
:ref:\`Rect2\<class_Rect2\>\` of the edited text.

`type`{.docutils .literal} parameter allows configuring which type of
virtual keyboard to show.

`max_length`{.docutils .literal} limits the number of characters that
can be entered if different from [`-1`{.docutils .literal}](.pre).

`cursor_start`{.docutils .literal} can optionally define the current
text cursor position if `cursor_end`{.docutils .literal} is not set.

`cursor_start`{.docutils .literal} and `cursor_end`{.docutils .literal}
can optionally define the current text selection.

**Note:** This method is implemented on Android, iOS and Web.

------------------------------------------------------------------------

\|void\| **warp_mouse**(position: :ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_DisplayServer_method_warp_mouse\>\`

Sets the mouse cursor position to the given `position`{.docutils
.literal} relative to an origin at the upper left corner of the
currently focused game Window Manager window.

**Note:** :ref:\`warp_mouse()\<class_DisplayServer_method_warp_mouse\>\`
is only supported on Windows, macOS, and Linux (X11/Wayland). It has no
effect on Android, iOS, and Web.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **window_can_draw**(window_id:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_can_draw\>\`

Returns `true`{.docutils .literal} if anything can be drawn in the
window specified by `window_id`{.docutils .literal}, `false`{.docutils
.literal} otherwise. Using the [`--disable-render-loop`{.docutils
.literal}](.pre) command line argument or a headless build will return
`false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **window_get_active_popup**() \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_get_active_popup\>\`

Returns ID of the active popup window, or
:ref:\`INVALID_WINDOW_ID\<class_DisplayServer_constant_INVALID_WINDOW_ID\>\`
if there is none.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **window_get_attached_instance_id**(window_id:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_get_attached_instance_id\>\`

Returns the
:ref:\`Object.get_instance_id()\<class_Object_method_get_instance_id\>\`
of the :ref:\`Window\<class_Window\>\` the `window_id`{.docutils
.literal} is attached to.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **window_get_current_screen**(window_id:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_get_current_screen\>\`

Returns the screen the window specified by `window_id`{.docutils
.literal} is currently positioned on. If the screen overlaps multiple
displays, the screen where the window\'s center is located is returned.
See also
:ref:\`window_set_current_screen()\<class_DisplayServer_method_window_set_current_screen\>\`.
Returns
:ref:\`INVALID_SCREEN\<class_DisplayServer_constant_INVALID_SCREEN\>\`
if `window_id`{.docutils .literal} is invalid.

**Note:** This method is implemented on Linux/X11, macOS, and Windows.
On other platforms, this method always returns `0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **window_get_flag**(flag:
:ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`, window_id:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_get_flag\>\`

Returns the current value of the given window\'s `flag`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **window_get_max_size**(window_id:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_get_max_size\>\`

Returns the window\'s maximum size (in pixels). See also
:ref:\`window_set_max_size()\<class_DisplayServer_method_window_set_max_size\>\`.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **window_get_min_size**(window_id:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_get_min_size\>\`

Returns the window\'s minimum size (in pixels). See also
:ref:\`window_set_min_size()\<class_DisplayServer_method_window_set_min_size\>\`.

------------------------------------------------------------------------

:ref:\`WindowMode\<enum_DisplayServer_WindowMode\>\`
**window_get_mode**(window_id: :ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_get_mode\>\`

Returns the mode of the given window.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **window_get_native_handle**(handle_type:
:ref:\`HandleType\<enum_DisplayServer_HandleType\>\`, window_id:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_get_native_handle\>\`

Returns internal structure pointers for use in plugins.

**Note:** This method is implemented on Android, Linux (X11/Wayland),
macOS, and Windows.

------------------------------------------------------------------------

:ref:\`Rect2i\<class_Rect2i\>\` **window_get_popup_safe_rect**(window:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_get_popup_safe_rect\>\`

Returns the bounding box of control, or menu item that was used to open
the popup window, in the screen coordinate system.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **window_get_position**(window_id:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_get_position\>\`

Returns the position of the client area of the given window on the
screen.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\`
**window_get_position_with_decorations**(window_id:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_get_position_with_decorations\>\`

Returns the position of the given window on the screen including the
borders drawn by the operating system. See also
:ref:\`window_get_position()\<class_DisplayServer_method_window_get_position\>\`.

------------------------------------------------------------------------

:ref:\`Vector3i\<class_Vector3i\>\`
**window_get_safe_title_margins**(window_id: :ref:\`int\<class_int\>\` =
0) \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_get_safe_title_margins\>\`

Returns left margins (`x`{.docutils .literal}), right margins
(`y`{.docutils .literal}) and height (`z`{.docutils .literal}) of the
title that are safe to use (contains no buttons or other elements) when
:ref:\`WINDOW_FLAG_EXTEND_TO_TITLE\<class_DisplayServer_constant_WINDOW_FLAG_EXTEND_TO_TITLE\>\`
flag is set.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **window_get_size**(window_id:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_get_size\>\`

Returns the size of the window specified by `window_id`{.docutils
.literal} (in pixels), excluding the borders drawn by the operating
system. This is also called the \"client area\". See also
:ref:\`window_get_size_with_decorations()\<class_DisplayServer_method_window_get_size_with_decorations\>\`,
:ref:\`window_set_size()\<class_DisplayServer_method_window_set_size\>\`
and
:ref:\`window_get_position()\<class_DisplayServer_method_window_get_position\>\`.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\`
**window_get_size_with_decorations**(window_id:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_get_size_with_decorations\>\`

Returns the size of the window specified by `window_id`{.docutils
.literal} (in pixels), including the borders drawn by the operating
system. See also
:ref:\`window_get_size()\<class_DisplayServer_method_window_get_size\>\`.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **window_get_title_size**(title:
:ref:\`String\<class_String\>\`, window_id: :ref:\`int\<class_int\>\` =
0) \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_get_title_size\>\`

Returns the estimated window title bar size (including text and window
buttons) for the window specified by `window_id`{.docutils .literal} (in
pixels). This method does not change the window title.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

:ref:\`VSyncMode\<enum_DisplayServer_VSyncMode\>\`
**window_get_vsync_mode**(window_id: :ref:\`int\<class_int\>\` = 0)
\|const\|
:ref:\`🔗\<class_DisplayServer_method_window_get_vsync_mode\>\`

Returns the V-Sync mode of the given window.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **window_is_focused**(window_id:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_is_focused\>\`

Returns `true`{.docutils .literal} if the window specified by
`window_id`{.docutils .literal} is focused.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **window_is_maximize_allowed**(window_id:
:ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_DisplayServer_method_window_is_maximize_allowed\>\`

Returns `true`{.docutils .literal} if the given window can be maximized
(the maximize button is enabled).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **window_maximize_on_title_dbl_click**()
\|const\|
:ref:\`🔗\<class_DisplayServer_method_window_maximize_on_title_dbl_click\>\`

Returns `true`{.docutils .literal} if double-clicking on a window\'s
title should maximize it.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **window_minimize_on_title_dbl_click**()
\|const\|
:ref:\`🔗\<class_DisplayServer_method_window_minimize_on_title_dbl_click\>\`

Returns `true`{.docutils .literal} if double-clicking on a window\'s
title should minimize it.

**Note:** This method is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **window_move_to_foreground**(window_id:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_move_to_foreground\>\`

Moves the window specified by `window_id`{.docutils .literal} to the
foreground, so that it is visible over other windows.

------------------------------------------------------------------------

\|void\| **window_request_attention**(window_id:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_request_attention\>\`

Makes the window specified by `window_id`{.docutils .literal} request
attention, which is materialized by the window title and taskbar entry
blinking until the window is focused. This usually has no visible effect
if the window is currently focused. The exact behavior varies depending
on the operating system.

------------------------------------------------------------------------

\|void\| **window_set_color**(color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_DisplayServer_method_window_set_color\>\`

Sets the background color of the root window.

**Note:** This method is implemented only on Android.

------------------------------------------------------------------------

\|void\| **window_set_current_screen**(screen:
:ref:\`int\<class_int\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_current_screen\>\`

Moves the window specified by `window_id`{.docutils .literal} to the
specified `screen`{.docutils .literal}. See also
:ref:\`window_get_current_screen()\<class_DisplayServer_method_window_get_current_screen\>\`.

**Note:** One of the following constants can be used as
`screen`{.docutils .literal}:
:ref:\`SCREEN_OF_MAIN_WINDOW\<class_DisplayServer_constant_SCREEN_OF_MAIN_WINDOW\>\`,
:ref:\`SCREEN_PRIMARY\<class_DisplayServer_constant_SCREEN_PRIMARY\>\`,
:ref:\`SCREEN_WITH_MOUSE_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_MOUSE_FOCUS\>\`,
or
:ref:\`SCREEN_WITH_KEYBOARD_FOCUS\<class_DisplayServer_constant_SCREEN_WITH_KEYBOARD_FOCUS\>\`.

**Note:** This method is implemented on Linux/X11, macOS, and Windows.

------------------------------------------------------------------------

\|void\| **window_set_drop_files_callback**(callback:
:ref:\`Callable\<class_Callable\>\`, window_id:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_drop_files_callback\>\`

Sets the `callback`{.docutils .literal} that should be called when files
are dropped from the operating system\'s file manager to the window
specified by `window_id`{.docutils .literal}. `callback`{.docutils
.literal} should take one
:ref:\`PackedStringArray\<class_PackedStringArray\>\` argument, which is
the list of dropped files.

**Warning:** Advanced users only! Adding such a callback to a
:ref:\`Window\<class_Window\>\` node will override its default
implementation, which can introduce bugs.

**Note:** This method is implemented on Windows, macOS, Linux
(X11/Wayland), and Web.

------------------------------------------------------------------------

\|void\| **window_set_exclusive**(window_id: :ref:\`int\<class_int\>\`,
exclusive: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_DisplayServer_method_window_set_exclusive\>\`

If set to `true`{.docutils .literal}, this window will always stay on
top of its parent window, parent window will ignore input while this
window is opened.

**Note:** On macOS, exclusive windows are confined to the same space
(virtual desktop or screen) as the parent window.

**Note:** This method is implemented on macOS and Windows.

------------------------------------------------------------------------

\|void\| **window_set_flag**(flag:
:ref:\`WindowFlags\<enum_DisplayServer_WindowFlags\>\`, enabled:
:ref:\`bool\<class_bool\>\`, window_id: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_flag\>\`

Enables or disables the given window\'s given `flag`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **window_set_ime_active**(active: :ref:\`bool\<class_bool\>\`,
window_id: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_ime_active\>\`

Sets whether [Input Method
Editor](https://en.wikipedia.org/wiki/Input_method){.reference
.external} should be enabled for the window specified by
`window_id`{.docutils .literal}. See also
:ref:\`window_set_ime_position()\<class_DisplayServer_method_window_set_ime_position\>\`.

------------------------------------------------------------------------

\|void\| **window_set_ime_position**(position:
:ref:\`Vector2i\<class_Vector2i\>\`, window_id:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_ime_position\>\`

Sets the position of the [Input Method
Editor](https://en.wikipedia.org/wiki/Input_method){.reference
.external} popup for the specified `window_id`{.docutils .literal}. Only
effective if
:ref:\`window_set_ime_active()\<class_DisplayServer_method_window_set_ime_active\>\`
was set to `true`{.docutils .literal} for the specified
`window_id`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **window_set_input_event_callback**(callback:
:ref:\`Callable\<class_Callable\>\`, window_id:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_input_event_callback\>\`

Sets the `callback`{.docutils .literal} that should be called when any
:ref:\`InputEvent\<class_InputEvent\>\` is sent to the window specified
by `window_id`{.docutils .literal}.

**Warning:** Advanced users only! Adding such a callback to a
:ref:\`Window\<class_Window\>\` node will override its default
implementation, which can introduce bugs.

------------------------------------------------------------------------

\|void\| **window_set_input_text_callback**(callback:
:ref:\`Callable\<class_Callable\>\`, window_id:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_input_text_callback\>\`

Sets the `callback`{.docutils .literal} that should be called when text
is entered using the virtual keyboard to the window specified by
`window_id`{.docutils .literal}.

**Warning:** Advanced users only! Adding such a callback to a
:ref:\`Window\<class_Window\>\` node will override its default
implementation, which can introduce bugs.

------------------------------------------------------------------------

\|void\| **window_set_max_size**(max_size:
:ref:\`Vector2i\<class_Vector2i\>\`, window_id:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_max_size\>\`

Sets the maximum size of the window specified by `window_id`{.docutils
.literal} in pixels. Normally, the user will not be able to drag the
window to make it larger than the specified size. See also
:ref:\`window_get_max_size()\<class_DisplayServer_method_window_get_max_size\>\`.

**Note:** It\'s recommended to change this value using
:ref:\`Window.max_size\<class_Window_property_max_size\>\` instead.

**Note:** Using third-party tools, it is possible for users to disable
window geometry restrictions and therefore bypass this limit.

------------------------------------------------------------------------

\|void\| **window_set_min_size**(min_size:
:ref:\`Vector2i\<class_Vector2i\>\`, window_id:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_min_size\>\`

Sets the minimum size for the given window to `min_size`{.docutils
.literal} in pixels. Normally, the user will not be able to drag the
window to make it smaller than the specified size. See also
:ref:\`window_get_min_size()\<class_DisplayServer_method_window_get_min_size\>\`.

**Note:** It\'s recommended to change this value using
:ref:\`Window.min_size\<class_Window_property_min_size\>\` instead.

**Note:** By default, the main window has a minimum size of
`Vector2i(64, 64)`{.docutils .literal}. This prevents issues that can
arise when the window is resized to a near-zero size.

**Note:** Using third-party tools, it is possible for users to disable
window geometry restrictions and therefore bypass this limit.

------------------------------------------------------------------------

\|void\| **window_set_mode**(mode:
:ref:\`WindowMode\<enum_DisplayServer_WindowMode\>\`, window_id:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_mode\>\`

Sets window mode for the given window to `mode`{.docutils .literal}.

**Note:** On Android, setting it to
:ref:\`WINDOW_MODE_FULLSCREEN\<class_DisplayServer_constant_WINDOW_MODE_FULLSCREEN\>\`
or
:ref:\`WINDOW_MODE_EXCLUSIVE_FULLSCREEN\<class_DisplayServer_constant_WINDOW_MODE_EXCLUSIVE_FULLSCREEN\>\`
will enable immersive mode.

**Note:** Setting the window to full screen forcibly sets the borderless
flag to `true`{.docutils .literal}, so make sure to set it back to
`false`{.docutils .literal} when not wanted.

------------------------------------------------------------------------

\|void\| **window_set_mouse_passthrough**(region:
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`, window_id:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_mouse_passthrough\>\`

Sets a polygonal region of the window which accepts mouse events. Mouse
events outside the region will be passed through.

Passing an empty array will disable passthrough support (all mouse
events will be intercepted by the window, which is the default
behavior).

**Note:** On Windows, the portion of a window that lies outside the
region is not drawn, while on Linux (X11) and macOS it is.

**Note:** This method is implemented on Linux (X11), macOS and Windows.

------------------------------------------------------------------------

\|void\| **window_set_popup_safe_rect**(window:
:ref:\`int\<class_int\>\`, rect: :ref:\`Rect2i\<class_Rect2i\>\`)
:ref:\`🔗\<class_DisplayServer_method_window_set_popup_safe_rect\>\`

Sets the bounding box of control, or menu item that was used to open the
popup window, in the screen coordinate system. Clicking this area will
not auto-close this popup.

------------------------------------------------------------------------

\|void\| **window_set_position**(position:
:ref:\`Vector2i\<class_Vector2i\>\`, window_id:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_position\>\`

Sets the position of the given window to `position`{.docutils .literal}.
On multi-monitor setups, the screen position is relative to the virtual
desktop area. On multi-monitor setups with different screen resolutions
or orientations, the origin may be located outside any display like
this:

``` {.code .text .literal-block}

* (0, 0)        +-------+
                |       |
+-------------+ |       |
|             | |       |
|             | |       |
+-------------+ +-------+
```

See also
:ref:\`window_get_position()\<class_DisplayServer_method_window_get_position\>\`
and
:ref:\`window_set_size()\<class_DisplayServer_method_window_set_size\>\`.

**Note:** It\'s recommended to change this value using
:ref:\`Window.position\<class_Window_property_position\>\` instead.

**Note:** On Linux (Wayland): this method is a no-op.

------------------------------------------------------------------------

\|void\| **window_set_rect_changed_callback**(callback:
:ref:\`Callable\<class_Callable\>\`, window_id:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_rect_changed_callback\>\`

Sets the `callback`{.docutils .literal} that will be called when the
window specified by `window_id`{.docutils .literal} is moved or resized.

**Warning:** Advanced users only! Adding such a callback to a
:ref:\`Window\<class_Window\>\` node will override its default
implementation, which can introduce bugs.

------------------------------------------------------------------------

\|void\| **window_set_size**(size: :ref:\`Vector2i\<class_Vector2i\>\`,
window_id: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_size\>\`

Sets the size of the given window to `size`{.docutils .literal} (in
pixels). See also
:ref:\`window_get_size()\<class_DisplayServer_method_window_get_size\>\`
and
:ref:\`window_get_position()\<class_DisplayServer_method_window_get_position\>\`.

**Note:** It\'s recommended to change this value using
:ref:\`Window.size\<class_Window_property_size\>\` instead.

------------------------------------------------------------------------

\|void\| **window_set_title**(title: :ref:\`String\<class_String\>\`,
window_id: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_title\>\`

Sets the title of the given window to `title`{.docutils .literal}.

**Note:** It\'s recommended to change this value using
:ref:\`Window.title\<class_Window_property_title\>\` instead.

**Note:** Avoid changing the window title every frame, as this can cause
performance issues on certain window managers. Try to change the window
title only a few times per second at most.

------------------------------------------------------------------------

\|void\| **window_set_transient**(window_id: :ref:\`int\<class_int\>\`,
parent_window_id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_DisplayServer_method_window_set_transient\>\`

Sets window transient parent. Transient window will be destroyed with
its transient parent and will return focus to their parent when closed.
The transient window is displayed on top of a non-exclusive full-screen
parent window. Transient windows can\'t enter full-screen mode.

**Note:** It\'s recommended to change this value using
:ref:\`Window.transient\<class_Window_property_transient\>\` instead.

**Note:** The behavior might be different depending on the platform.

------------------------------------------------------------------------

\|void\| **window_set_vsync_mode**(vsync_mode:
:ref:\`VSyncMode\<enum_DisplayServer_VSyncMode\>\`, window_id:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_vsync_mode\>\`

Sets the V-Sync mode of the given window. See also
:ref:\`ProjectSettings.display/window/vsync/vsync_mode\<class_ProjectSettings_property_display/window/vsync/vsync_mode\>\`.

Depending on the platform and used renderer, the engine will fall back
to :ref:\`VSYNC_ENABLED\<class_DisplayServer_constant_VSYNC_ENABLED\>\`
if the desired mode is not supported.

**Note:** V-Sync modes other than
:ref:\`VSYNC_ENABLED\<class_DisplayServer_constant_VSYNC_ENABLED\>\` are
only supported in the Forward+ and Mobile rendering methods, not
Compatibility.

------------------------------------------------------------------------

\|void\| **window_set_window_buttons_offset**(offset:
:ref:\`Vector2i\<class_Vector2i\>\`, window_id:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_window_buttons_offset\>\`

When
:ref:\`WINDOW_FLAG_EXTEND_TO_TITLE\<class_DisplayServer_constant_WINDOW_FLAG_EXTEND_TO_TITLE\>\`
flag is set, set offset to the center of the first titlebar button.

**Note:** This flag is implemented only on macOS.

------------------------------------------------------------------------

\|void\| **window_set_window_event_callback**(callback:
:ref:\`Callable\<class_Callable\>\`, window_id:
:ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_set_window_event_callback\>\`

Sets the `callback`{.docutils .literal} that will be called when an
event occurs in the window specified by `window_id`{.docutils .literal}.

**Warning:** Advanced users only! Adding such a callback to a
:ref:\`Window\<class_Window\>\` node will override its default
implementation, which can introduce bugs.

------------------------------------------------------------------------

\|void\| **window_start_drag**(window_id: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_start_drag\>\`

Starts an interactive drag operation on the window with the given
`window_id`{.docutils .literal}, using the current mouse position. Call
this method when handling a mouse button being pressed to simulate a
pressed event on the window\'s title bar. Using this method allows the
window to participate in space switching, tiling, and other system
features.

**Note:** This method is implemented on Linux (X11/Wayland), macOS, and
Windows.

------------------------------------------------------------------------

\|void\| **window_start_resize**(edge:
:ref:\`WindowResizeEdge\<enum_DisplayServer_WindowResizeEdge\>\`,
window_id: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_DisplayServer_method_window_start_resize\>\`

Starts an interactive resize operation on the window with the given
`window_id`{.docutils .literal}, using the current mouse position. Call
this method when handling a mouse button being pressed to simulate a
pressed event on the window\'s edge.

**Note:** This method is implemented on Linux (X11/Wayland), macOS, and
Windows.
:::
::::::::
:::::::::
