::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#tree .section}
[]{#class-tree}

# Tree

**Inherits:** :ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A control used to show a set of internal
:ref:\`TreeItem\<class_TreeItem\>\`s in a hierarchical structure.

::: {#description .classref-introduction-group .section}
## Description

A control used to show a set of internal
:ref:\`TreeItem\<class_TreeItem\>\`s in a hierarchical structure. The
tree items can be selected, expanded and collapsed. The tree can have
multiple columns with custom controls like
:ref:\`LineEdit\<class_LineEdit\>\`s, buttons and popups. It can be
useful for structured displays and interactions.

Trees are built via code, using :ref:\`TreeItem\<class_TreeItem\>\`
objects to create the structure. They have a single root, but multiple
roots can be simulated with
:ref:\`hide_root\<class_Tree_property_hide_root\>\`:

To iterate over all the :ref:\`TreeItem\<class_TreeItem\>\` objects in a
**Tree** object, use
:ref:\`TreeItem.get_next()\<class_TreeItem_method_get_next\>\` and
:ref:\`TreeItem.get_first_child()\<class_TreeItem_method_get_first_child\>\`
after getting the root through
:ref:\`get_root()\<class_Tree_method_get_root\>\`. You can use
:ref:\`Object.free()\<class_Object_method_free\>\` on a
:ref:\`TreeItem\<class_TreeItem\>\` to remove it from the **Tree**.

**Incremental search:** Like :ref:\`ItemList\<class_ItemList\>\` and
:ref:\`PopupMenu\<class_PopupMenu\>\`, **Tree** supports searching
within the list while the control is focused. Press a key that matches
the first letter of an item\'s name to select the first item starting
with the given letter. After that point, there are two ways to perform
incremental search: 1) Press the same key again before the timeout
duration to select the next item starting with the same letter. 2) Press
letter keys that match the rest of the word before the timeout duration
to match to select the item in question directly. Both of these actions
will be reset to the beginning of the list if the timeout duration has
passed since the last keystroke was registered. You can adjust the
timeout duration by changing
:ref:\`ProjectSettings.gui/timers/incremental_search_max_interval_msec\<class_ProjectSettings_property_gui/timers/incremental_search_max_interval_msec\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------- ------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                           :ref:\`allow_reselect\<class_Tree_property_allow_reselect\>\`                         `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`allow_rmb_select\<class_Tree_property_allow_rmb_select\>\`                     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`allow_search\<class_Tree_property_allow_search\>\`                             `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`auto_tooltip\<class_Tree_property_auto_tooltip\>\`                             `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           clip_contents                                                                         `true`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_clip_contents\>\`)
  :ref:\`bool\<class_bool\>\`                           :ref:\`column_titles_visible\<class_Tree_property_column_titles_visible\>\`           `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                             :ref:\`columns\<class_Tree_property_columns\>\`                                       `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`                             :ref:\`drop_mode_flags\<class_Tree_property_drop_mode_flags\>\`                       `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`enable_drag_unfolding\<class_Tree_property_enable_drag_unfolding\>\`           `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`enable_recursive_folding\<class_Tree_property_enable_recursive_folding\>\`     `true`{.docutils .literal}
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`          focus_mode                                                                            `2`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_focus_mode\>\`)
  :ref:\`bool\<class_bool\>\`                           :ref:\`hide_folding\<class_Tree_property_hide_folding\>\`                             `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`hide_root\<class_Tree_property_hide_root\>\`                                   `false`{.docutils .literal}
  :ref:\`ScrollHintMode\<enum_Tree_ScrollHintMode\>\`   :ref:\`scroll_hint_mode\<class_Tree_property_scroll_hint_mode\>\`                     `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`scroll_horizontal_enabled\<class_Tree_property_scroll_horizontal_enabled\>\`   `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`scroll_vertical_enabled\<class_Tree_property_scroll_vertical_enabled\>\`       `true`{.docutils .literal}
  :ref:\`SelectMode\<enum_Tree_SelectMode\>\`           :ref:\`select_mode\<class_Tree_property_select_mode\>\`                               `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`tile_scroll_hint\<class_Tree_property_tile_scroll_hint\>\`                     `false`{.docutils .literal}
  ----------------------------------------------------- ------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------------ -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                 :ref:\`clear\<class_Tree_method_clear\>\`()
  :ref:\`TreeItem\<class_TreeItem\>\`                                      :ref:\`create_item\<class_Tree_method_create_item\>\`(parent: :ref:\`TreeItem\<class_TreeItem\>\` = null, index: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                                 :ref:\`deselect_all\<class_Tree_method_deselect_all\>\`()
  :ref:\`bool\<class_bool\>\`                                              :ref:\`edit_selected\<class_Tree_method_edit_selected\>\`(force_edit: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                                 :ref:\`ensure_cursor_is_visible\<class_Tree_method_ensure_cursor_is_visible\>\`()
  :ref:\`int\<class_int\>\`                                                :ref:\`get_button_id_at_position\<class_Tree_method_get_button_id_at_position\>\`(position: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                :ref:\`get_column_at_position\<class_Tree_method_get_column_at_position\>\`(position: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                :ref:\`get_column_expand_ratio\<class_Tree_method_get_column_expand_ratio\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                          :ref:\`get_column_title\<class_Tree_method_get_column_title\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`   :ref:\`get_column_title_alignment\<class_Tree_method_get_column_title_alignment\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`TextDirection\<enum_Control_TextDirection\>\`                     :ref:\`get_column_title_direction\<class_Tree_method_get_column_title_direction\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                          :ref:\`get_column_title_language\<class_Tree_method_get_column_title_language\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                          :ref:\`get_column_title_tooltip_text\<class_Tree_method_get_column_title_tooltip_text\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                :ref:\`get_column_width\<class_Tree_method_get_column_width\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Rect2\<class_Rect2\>\`                                            :ref:\`get_custom_popup_rect\<class_Tree_method_get_custom_popup_rect\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                :ref:\`get_drop_section_at_position\<class_Tree_method_get_drop_section_at_position\>\`(position: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`TreeItem\<class_TreeItem\>\`                                      :ref:\`get_edited\<class_Tree_method_get_edited\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                :ref:\`get_edited_column\<class_Tree_method_get_edited_column\>\`() \|const\|
  :ref:\`Rect2\<class_Rect2\>\`                                            :ref:\`get_item_area_rect\<class_Tree_method_get_item_area_rect\>\`(item: :ref:\`TreeItem\<class_TreeItem\>\`, column: :ref:\`int\<class_int\>\` = -1, button_index: :ref:\`int\<class_int\>\` = -1) \|const\|
  :ref:\`TreeItem\<class_TreeItem\>\`                                      :ref:\`get_item_at_position\<class_Tree_method_get_item_at_position\>\`(position: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`TreeItem\<class_TreeItem\>\`                                      :ref:\`get_next_selected\<class_Tree_method_get_next_selected\>\`(from: :ref:\`TreeItem\<class_TreeItem\>\`)
  :ref:\`int\<class_int\>\`                                                :ref:\`get_pressed_button\<class_Tree_method_get_pressed_button\>\`() \|const\|
  :ref:\`TreeItem\<class_TreeItem\>\`                                      :ref:\`get_root\<class_Tree_method_get_root\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                        :ref:\`get_scroll\<class_Tree_method_get_scroll\>\`() \|const\|
  :ref:\`TreeItem\<class_TreeItem\>\`                                      :ref:\`get_selected\<class_Tree_method_get_selected\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                                :ref:\`get_selected_column\<class_Tree_method_get_selected_column\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                              :ref:\`is_column_clipping_content\<class_Tree_method_is_column_clipping_content\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                              :ref:\`is_column_expanding\<class_Tree_method_is_column_expanding\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                                 :ref:\`scroll_to_item\<class_Tree_method_scroll_to_item\>\`(item: :ref:\`TreeItem\<class_TreeItem\>\`, center_on_item: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                                 :ref:\`set_column_clip_content\<class_Tree_method_set_column_clip_content\>\`(column: :ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                 :ref:\`set_column_custom_minimum_width\<class_Tree_method_set_column_custom_minimum_width\>\`(column: :ref:\`int\<class_int\>\`, min_width: :ref:\`int\<class_int\>\`)
  \|void\|                                                                 :ref:\`set_column_expand\<class_Tree_method_set_column_expand\>\`(column: :ref:\`int\<class_int\>\`, expand: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                 :ref:\`set_column_expand_ratio\<class_Tree_method_set_column_expand_ratio\>\`(column: :ref:\`int\<class_int\>\`, ratio: :ref:\`int\<class_int\>\`)
  \|void\|                                                                 :ref:\`set_column_title\<class_Tree_method_set_column_title\>\`(column: :ref:\`int\<class_int\>\`, title: :ref:\`String\<class_String\>\`)
  \|void\|                                                                 :ref:\`set_column_title_alignment\<class_Tree_method_set_column_title_alignment\>\`(column: :ref:\`int\<class_int\>\`, title_alignment: :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`)
  \|void\|                                                                 :ref:\`set_column_title_direction\<class_Tree_method_set_column_title_direction\>\`(column: :ref:\`int\<class_int\>\`, direction: :ref:\`TextDirection\<enum_Control_TextDirection\>\`)
  \|void\|                                                                 :ref:\`set_column_title_language\<class_Tree_method_set_column_title_language\>\`(column: :ref:\`int\<class_int\>\`, language: :ref:\`String\<class_String\>\`)
  \|void\|                                                                 :ref:\`set_column_title_tooltip_text\<class_Tree_method_set_column_title_tooltip_text\>\`(column: :ref:\`int\<class_int\>\`, tooltip_text: :ref:\`String\<class_String\>\`)
  \|void\|                                                                 :ref:\`set_selected\<class_Tree_method_set_selected\>\`(item: :ref:\`TreeItem\<class_TreeItem\>\`, column: :ref:\`int\<class_int\>\`)
  ------------------------------------------------------------------------ -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- ---------------------------------------------------------------------------------------------- -------------------------------------------------------
  :ref:\`Color\<class_Color\>\`           :ref:\`children_hl_line_color\<class_Tree_theme_color_children_hl_line_color\>\`               `Color(0.27, 0.27, 0.27, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`custom_button_font_highlight\<class_Tree_theme_color_custom_button_font_highlight\>\`   `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`drop_position_color\<class_Tree_theme_color_drop_position_color\>\`                     `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_color\<class_Tree_theme_color_font_color\>\`                                       `Color(0.7, 0.7, 0.7, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_disabled_color\<class_Tree_theme_color_font_disabled_color\>\`                     `Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_hovered_color\<class_Tree_theme_color_font_hovered_color\>\`                       `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_hovered_dimmed_color\<class_Tree_theme_color_font_hovered_dimmed_color\>\`         `Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_hovered_selected_color\<class_Tree_theme_color_font_hovered_selected_color\>\`     `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_outline_color\<class_Tree_theme_color_font_outline_color\>\`                       `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_selected_color\<class_Tree_theme_color_font_selected_color\>\`                     `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`guide_color\<class_Tree_theme_color_guide_color\>\`                                     `Color(0.7, 0.7, 0.7, 0.25)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`parent_hl_line_color\<class_Tree_theme_color_parent_hl_line_color\>\`                   `Color(0.27, 0.27, 0.27, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`relationship_line_color\<class_Tree_theme_color_relationship_line_color\>\`             `Color(0.27, 0.27, 0.27, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`scroll_hint_color\<class_Tree_theme_color_scroll_hint_color\>\`                         `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`title_button_color\<class_Tree_theme_color_title_button_color\>\`                       `Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`button_margin\<class_Tree_theme_constant_button_margin\>\`                              `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`check_h_separation\<class_Tree_theme_constant_check_h_separation\>\`                    `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`children_hl_line_width\<class_Tree_theme_constant_children_hl_line_width\>\`            `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`dragging_unfold_wait_msec\<class_Tree_theme_constant_dragging_unfold_wait_msec\>\`      `500`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`draw_guides\<class_Tree_theme_constant_draw_guides\>\`                                  `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`draw_relationship_lines\<class_Tree_theme_constant_draw_relationship_lines\>\`          `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`h_separation\<class_Tree_theme_constant_h_separation\>\`                                `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`icon_h_separation\<class_Tree_theme_constant_icon_h_separation\>\`                      `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`icon_max_width\<class_Tree_theme_constant_icon_max_width\>\`                            `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`inner_item_margin_bottom\<class_Tree_theme_constant_inner_item_margin_bottom\>\`        `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`inner_item_margin_left\<class_Tree_theme_constant_inner_item_margin_left\>\`            `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`inner_item_margin_right\<class_Tree_theme_constant_inner_item_margin_right\>\`          `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`inner_item_margin_top\<class_Tree_theme_constant_inner_item_margin_top\>\`              `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`item_margin\<class_Tree_theme_constant_item_margin\>\`                                  `16`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`outline_size\<class_Tree_theme_constant_outline_size\>\`                                `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`parent_hl_line_margin\<class_Tree_theme_constant_parent_hl_line_margin\>\`              `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`parent_hl_line_width\<class_Tree_theme_constant_parent_hl_line_width\>\`                `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`relationship_line_width\<class_Tree_theme_constant_relationship_line_width\>\`          `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`scroll_border\<class_Tree_theme_constant_scroll_border\>\`                              `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`scroll_speed\<class_Tree_theme_constant_scroll_speed\>\`                                `12`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`scrollbar_h_separation\<class_Tree_theme_constant_scrollbar_h_separation\>\`            `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`scrollbar_margin_bottom\<class_Tree_theme_constant_scrollbar_margin_bottom\>\`          [`-1`{.docutils .literal}](.pre)
  :ref:\`int\<class_int\>\`               :ref:\`scrollbar_margin_left\<class_Tree_theme_constant_scrollbar_margin_left\>\`              [`-1`{.docutils .literal}](.pre)
  :ref:\`int\<class_int\>\`               :ref:\`scrollbar_margin_right\<class_Tree_theme_constant_scrollbar_margin_right\>\`            [`-1`{.docutils .literal}](.pre)
  :ref:\`int\<class_int\>\`               :ref:\`scrollbar_margin_top\<class_Tree_theme_constant_scrollbar_margin_top\>\`                [`-1`{.docutils .literal}](.pre)
  :ref:\`int\<class_int\>\`               :ref:\`scrollbar_v_separation\<class_Tree_theme_constant_scrollbar_v_separation\>\`            `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`v_separation\<class_Tree_theme_constant_v_separation\>\`                                `4`{.docutils .literal}
  :ref:\`Font\<class_Font\>\`             :ref:\`font\<class_Tree_theme_font_font\>\`                                                     
  :ref:\`Font\<class_Font\>\`             :ref:\`title_button_font\<class_Tree_theme_font_title_button_font\>\`                           
  :ref:\`int\<class_int\>\`               :ref:\`font_size\<class_Tree_theme_font_size_font_size\>\`                                      
  :ref:\`int\<class_int\>\`               :ref:\`title_button_font_size\<class_Tree_theme_font_size_title_button_font_size\>\`            
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`arrow\<class_Tree_theme_icon_arrow\>\`                                                   
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`arrow_collapsed\<class_Tree_theme_icon_arrow_collapsed\>\`                               
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`arrow_collapsed_mirrored\<class_Tree_theme_icon_arrow_collapsed_mirrored\>\`             
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`checked\<class_Tree_theme_icon_checked\>\`                                               
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`checked_disabled\<class_Tree_theme_icon_checked_disabled\>\`                             
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`indeterminate\<class_Tree_theme_icon_indeterminate\>\`                                   
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`indeterminate_disabled\<class_Tree_theme_icon_indeterminate_disabled\>\`                 
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`scroll_hint\<class_Tree_theme_icon_scroll_hint\>\`                                       
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`select_arrow\<class_Tree_theme_icon_select_arrow\>\`                                     
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`unchecked\<class_Tree_theme_icon_unchecked\>\`                                           
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`unchecked_disabled\<class_Tree_theme_icon_unchecked_disabled\>\`                         
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`updown\<class_Tree_theme_icon_updown\>\`                                                 
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`button_hover\<class_Tree_theme_style_button_hover\>\`                                    
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`button_pressed\<class_Tree_theme_style_button_pressed\>\`                                
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`cursor\<class_Tree_theme_style_cursor\>\`                                                
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`cursor_unfocused\<class_Tree_theme_style_cursor_unfocused\>\`                            
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`custom_button\<class_Tree_theme_style_custom_button\>\`                                  
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`custom_button_hover\<class_Tree_theme_style_custom_button_hover\>\`                      
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`custom_button_pressed\<class_Tree_theme_style_custom_button_pressed\>\`                  
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`focus\<class_Tree_theme_style_focus\>\`                                                  
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`hovered\<class_Tree_theme_style_hovered\>\`                                              
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`hovered_dimmed\<class_Tree_theme_style_hovered_dimmed\>\`                                
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`hovered_selected\<class_Tree_theme_style_hovered_selected\>\`                            
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`hovered_selected_focus\<class_Tree_theme_style_hovered_selected_focus\>\`                
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`panel\<class_Tree_theme_style_panel\>\`                                                  
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`selected\<class_Tree_theme_style_selected\>\`                                            
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`selected_focus\<class_Tree_theme_style_selected_focus\>\`                                
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`title_button_hover\<class_Tree_theme_style_title_button_hover\>\`                        
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`title_button_normal\<class_Tree_theme_style_title_button_normal\>\`                      
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`title_button_pressed\<class_Tree_theme_style_title_button_pressed\>\`                    
  --------------------------------------- ---------------------------------------------------------------------------------------------- -------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**button_clicked**(item: :ref:\`TreeItem\<class_TreeItem\>\`, column:
:ref:\`int\<class_int\>\`, id: :ref:\`int\<class_int\>\`,
mouse_button_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Tree_signal_button_clicked\>\`

Emitted when a button on the tree was pressed (see
:ref:\`TreeItem.add_button()\<class_TreeItem_method_add_button\>\`).

------------------------------------------------------------------------

**cell_selected**() :ref:\`🔗\<class_Tree_signal_cell_selected\>\`

Emitted when a cell is selected.

------------------------------------------------------------------------

**check_propagated_to_item**(item: :ref:\`TreeItem\<class_TreeItem\>\`,
column: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Tree_signal_check_propagated_to_item\>\`

Emitted when
:ref:\`TreeItem.propagate_check()\<class_TreeItem_method_propagate_check\>\`
is called. Connect to this signal to process the items that are affected
when
:ref:\`TreeItem.propagate_check()\<class_TreeItem_method_propagate_check\>\`
is invoked. The order that the items affected will be processed is as
follows: the item that invoked the method, children of that item, and
finally parents of that item.

------------------------------------------------------------------------

**column_title_clicked**(column: :ref:\`int\<class_int\>\`,
mouse_button_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Tree_signal_column_title_clicked\>\`

Emitted when a column\'s title is clicked with either
:ref:\`@GlobalScope.MOUSE_BUTTON_LEFT\<class_@GlobalScope_constant_MOUSE_BUTTON_LEFT\>\`
or
:ref:\`@GlobalScope.MOUSE_BUTTON_RIGHT\<class_@GlobalScope_constant_MOUSE_BUTTON_RIGHT\>\`.

------------------------------------------------------------------------

**custom_item_clicked**(mouse_button_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Tree_signal_custom_item_clicked\>\`

Emitted when an item with
:ref:\`TreeItem.CELL_MODE_CUSTOM\<class_TreeItem_constant_CELL_MODE_CUSTOM\>\`
is clicked with a mouse button.

------------------------------------------------------------------------

**custom_popup_edited**(arrow_clicked: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Tree_signal_custom_popup_edited\>\`

Emitted when a cell with the
:ref:\`TreeItem.CELL_MODE_CUSTOM\<class_TreeItem_constant_CELL_MODE_CUSTOM\>\`
is clicked to be edited.

------------------------------------------------------------------------

**empty_clicked**(click_position: :ref:\`Vector2\<class_Vector2\>\`,
mouse_button_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Tree_signal_empty_clicked\>\`

Emitted when a mouse button is clicked in the empty space of the tree.

------------------------------------------------------------------------

**item_activated**() :ref:\`🔗\<class_Tree_signal_item_activated\>\`

Emitted when an item is double-clicked, or selected with a
`ui_accept`{.docutils .literal} input event (e.g. using :kbd:\`Enter\`
or :kbd:\`Space\` on the keyboard).

------------------------------------------------------------------------

**item_collapsed**(item: :ref:\`TreeItem\<class_TreeItem\>\`)
:ref:\`🔗\<class_Tree_signal_item_collapsed\>\`

Emitted when an item is expanded or collapsed by clicking on the folding
arrow or through code.

**Note:** Despite its name, this signal is also emitted when an item is
expanded.

------------------------------------------------------------------------

**item_edited**() :ref:\`🔗\<class_Tree_signal_item_edited\>\`

Emitted when an item is edited.

------------------------------------------------------------------------

**item_icon_double_clicked**()
:ref:\`🔗\<class_Tree_signal_item_icon_double_clicked\>\`

Emitted when an item\'s icon is double-clicked. For a signal that emits
when any part of the item is double-clicked, see
:ref:\`item_activated\<class_Tree_signal_item_activated\>\`.

------------------------------------------------------------------------

**item_mouse_selected**(mouse_position:
:ref:\`Vector2\<class_Vector2\>\`, mouse_button_index:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Tree_signal_item_mouse_selected\>\`

Emitted when an item is selected with a mouse button.

------------------------------------------------------------------------

**item_selected**() :ref:\`🔗\<class_Tree_signal_item_selected\>\`

Emitted when an item is selected.

------------------------------------------------------------------------

**multi_selected**(item: :ref:\`TreeItem\<class_TreeItem\>\`, column:
:ref:\`int\<class_int\>\`, selected: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Tree_signal_multi_selected\>\`

Emitted instead of
:ref:\`item_selected\<class_Tree_signal_item_selected\>\` if
:ref:\`select_mode\<class_Tree_property_select_mode\>\` is set to
:ref:\`SELECT_MULTI\<class_Tree_constant_SELECT_MULTI\>\`.

------------------------------------------------------------------------

**nothing_selected**() :ref:\`🔗\<class_Tree_signal_nothing_selected\>\`

Emitted when a left mouse button click does not select any item.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **SelectMode**: :ref:\`🔗\<enum_Tree_SelectMode\>\`

:ref:\`SelectMode\<enum_Tree_SelectMode\>\` **SELECT_SINGLE** =
`0`{.docutils .literal}

Allows selection of a single cell at a time. From the perspective of
items, only a single item is allowed to be selected. And there is only
one column selected in the selected item.

The focus cursor is always hidden in this mode, but it is positioned at
the current selection, making the currently selected item the currently
focused item.

:ref:\`SelectMode\<enum_Tree_SelectMode\>\` **SELECT_ROW** =
`1`{.docutils .literal}

Allows selection of a single row at a time. From the perspective of
items, only a single items is allowed to be selected. And all the
columns are selected in the selected item.

The focus cursor is always hidden in this mode, but it is positioned at
the first column of the current selection, making the currently selected
item the currently focused item.

:ref:\`SelectMode\<enum_Tree_SelectMode\>\` **SELECT_MULTI** =
`2`{.docutils .literal}

Allows selection of multiple cells at the same time. From the
perspective of items, multiple items are allowed to be selected. And
there can be multiple columns selected in each selected item.

The focus cursor is visible in this mode, the item or column under the
cursor is not necessarily selected.

------------------------------------------------------------------------

enum **DropModeFlags**: :ref:\`🔗\<enum_Tree_DropModeFlags\>\`

:ref:\`DropModeFlags\<enum_Tree_DropModeFlags\>\` **DROP_MODE_DISABLED**
= `0`{.docutils .literal}

Disables all drop sections, but still allows to detect the \"on item\"
drop section by
:ref:\`get_drop_section_at_position()\<class_Tree_method_get_drop_section_at_position\>\`.

**Note:** This is the default flag, it has no effect when combined with
other flags.

:ref:\`DropModeFlags\<enum_Tree_DropModeFlags\>\` **DROP_MODE_ON_ITEM**
= `1`{.docutils .literal}

Enables the \"on item\" drop section. This drop section covers the
entire item.

When combined with
:ref:\`DROP_MODE_INBETWEEN\<class_Tree_constant_DROP_MODE_INBETWEEN\>\`,
this drop section halves the height and stays centered vertically.

:ref:\`DropModeFlags\<enum_Tree_DropModeFlags\>\`
**DROP_MODE_INBETWEEN** = `2`{.docutils .literal}

Enables \"above item\" and \"below item\" drop sections. The \"above
item\" drop section covers the top half of the item, and the \"below
item\" drop section covers the bottom half.

When combined with
:ref:\`DROP_MODE_ON_ITEM\<class_Tree_constant_DROP_MODE_ON_ITEM\>\`,
these drop sections halves the height and stays on top / bottom
accordingly.

------------------------------------------------------------------------

enum **ScrollHintMode**: :ref:\`🔗\<enum_Tree_ScrollHintMode\>\`

:ref:\`ScrollHintMode\<enum_Tree_ScrollHintMode\>\`
**SCROLL_HINT_MODE_DISABLED** = `0`{.docutils .literal}

Scroll hints will never be shown.

:ref:\`ScrollHintMode\<enum_Tree_ScrollHintMode\>\`
**SCROLL_HINT_MODE_BOTH** = `1`{.docutils .literal}

Scroll hints will be shown at the top and bottom.

:ref:\`ScrollHintMode\<enum_Tree_ScrollHintMode\>\`
**SCROLL_HINT_MODE_TOP** = `2`{.docutils .literal}

Only the top scroll hint will be shown.

:ref:\`ScrollHintMode\<enum_Tree_ScrollHintMode\>\`
**SCROLL_HINT_MODE_BOTTOM** = `3`{.docutils .literal}

Only the bottom scroll hint will be shown.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **allow_reselect** = `false`{.docutils
.literal} :ref:\`🔗\<class_Tree_property_allow_reselect\>\`

- \|void\| **set_allow_reselect**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_allow_reselect**()

If `true`{.docutils .literal}, the currently selected cell may be
selected again.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **allow_rmb_select** = `false`{.docutils
.literal} :ref:\`🔗\<class_Tree_property_allow_rmb_select\>\`

- \|void\| **set_allow_rmb_select**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_allow_rmb_select**()

If `true`{.docutils .literal}, a right mouse button click can select
items.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **allow_search** = `true`{.docutils
.literal} :ref:\`🔗\<class_Tree_property_allow_search\>\`

- \|void\| **set_allow_search**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_allow_search**()

If `true`{.docutils .literal}, allows navigating the **Tree** with
letter keys through incremental search.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **auto_tooltip** = `true`{.docutils
.literal} :ref:\`🔗\<class_Tree_property_auto_tooltip\>\`

- \|void\| **set_auto_tooltip**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_auto_tooltip_enabled**()

If `true`{.docutils .literal}, tree items with no tooltip assigned
display their text as their tooltip. See also
:ref:\`TreeItem.get_tooltip_text()\<class_TreeItem_method_get_tooltip_text\>\`
and
:ref:\`TreeItem.get_button_tooltip_text()\<class_TreeItem_method_get_button_tooltip_text\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **column_titles_visible** =
`false`{.docutils .literal}
:ref:\`🔗\<class_Tree_property_column_titles_visible\>\`

- \|void\| **set_column_titles_visible**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **are_column_titles_visible**()

If `true`{.docutils .literal}, column titles are visible.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **columns** = `1`{.docutils .literal}
:ref:\`🔗\<class_Tree_property_columns\>\`

- \|void\| **set_columns**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_columns**()

The number of columns.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **drop_mode_flags** = `0`{.docutils .literal}
:ref:\`🔗\<class_Tree_property_drop_mode_flags\>\`

- \|void\| **set_drop_mode_flags**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_drop_mode_flags**()

The drop mode as an OR combination of flags. See
:ref:\`DropModeFlags\<enum_Tree_DropModeFlags\>\` constants. Once
dropping is done, reverts to
:ref:\`DROP_MODE_DISABLED\<class_Tree_constant_DROP_MODE_DISABLED\>\`.
Setting this during
:ref:\`Control._can_drop_data()\<class_Control_private_method__can_drop_data\>\`
is recommended.

This controls the drop sections, i.e. the decision and drawing of
possible drop locations based on the mouse position.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **enable_drag_unfolding** = `true`{.docutils
.literal} :ref:\`🔗\<class_Tree_property_enable_drag_unfolding\>\`

- \|void\| **set_enable_drag_unfolding**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_drag_unfolding_enabled**()

If `true`{.docutils .literal}, tree items will unfold when hovered over
during a drag-and-drop. The delay for when this happens is dictated by
:ref:\`dragging_unfold_wait_msec\<class_Tree_theme_constant_dragging_unfold_wait_msec\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **enable_recursive_folding** =
`true`{.docutils .literal}
:ref:\`🔗\<class_Tree_property_enable_recursive_folding\>\`

- \|void\| **set_enable_recursive_folding**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_recursive_folding_enabled**()

If `true`{.docutils .literal}, recursive folding is enabled for this
**Tree**. Holding down :kbd:\`Shift\` while clicking the fold arrow or
using `ui_right`{.docutils .literal}/`ui_left`{.docutils .literal}
shortcuts collapses or uncollapses the
:ref:\`TreeItem\<class_TreeItem\>\` and all its descendants.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **hide_folding** = `false`{.docutils
.literal} :ref:\`🔗\<class_Tree_property_hide_folding\>\`

- \|void\| **set_hide_folding**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_folding_hidden**()

If `true`{.docutils .literal}, the folding arrow is hidden.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **hide_root** = `false`{.docutils .literal}
:ref:\`🔗\<class_Tree_property_hide_root\>\`

- \|void\| **set_hide_root**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_root_hidden**()

If `true`{.docutils .literal}, the tree\'s root is hidden.

------------------------------------------------------------------------

:ref:\`ScrollHintMode\<enum_Tree_ScrollHintMode\>\` **scroll_hint_mode**
= `0`{.docutils .literal}
:ref:\`🔗\<class_Tree_property_scroll_hint_mode\>\`

- \|void\| **set_scroll_hint_mode**(value:
  :ref:\`ScrollHintMode\<enum_Tree_ScrollHintMode\>\`)
- :ref:\`ScrollHintMode\<enum_Tree_ScrollHintMode\>\`
  **get_scroll_hint_mode**()

The way which scroll hints (indicators that show that the content can
still be scrolled in a certain direction) will be shown.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **scroll_horizontal_enabled** =
`true`{.docutils .literal}
:ref:\`🔗\<class_Tree_property_scroll_horizontal_enabled\>\`

- \|void\| **set_h_scroll_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_h_scroll_enabled**()

If `true`{.docutils .literal}, enables horizontal scrolling.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **scroll_vertical_enabled** =
`true`{.docutils .literal}
:ref:\`🔗\<class_Tree_property_scroll_vertical_enabled\>\`

- \|void\| **set_v_scroll_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_v_scroll_enabled**()

If `true`{.docutils .literal}, enables vertical scrolling.

------------------------------------------------------------------------

:ref:\`SelectMode\<enum_Tree_SelectMode\>\` **select_mode** =
`0`{.docutils .literal} :ref:\`🔗\<class_Tree_property_select_mode\>\`

- \|void\| **set_select_mode**(value:
  :ref:\`SelectMode\<enum_Tree_SelectMode\>\`)
- :ref:\`SelectMode\<enum_Tree_SelectMode\>\` **get_select_mode**()

Allows single or multiple selection. See the
:ref:\`SelectMode\<enum_Tree_SelectMode\>\` constants.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **tile_scroll_hint** = `false`{.docutils
.literal} :ref:\`🔗\<class_Tree_property_tile_scroll_hint\>\`

- \|void\| **set_tile_scroll_hint**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_scroll_hint_tiled**()

If `true`{.docutils .literal}, the scroll hint texture will be tiled
instead of stretched. See
:ref:\`scroll_hint_mode\<class_Tree_property_scroll_hint_mode\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **clear**() :ref:\`🔗\<class_Tree_method_clear\>\`

Clears the tree. This removes all items.

------------------------------------------------------------------------

:ref:\`TreeItem\<class_TreeItem\>\` **create_item**(parent:
:ref:\`TreeItem\<class_TreeItem\>\` = null, index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_Tree_method_create_item\>\`

Creates an item in the tree and adds it as a child of `parent`{.docutils
.literal}, which can be either a valid
:ref:\`TreeItem\<class_TreeItem\>\` or `null`{.docutils .literal}.

If `parent`{.docutils .literal} is `null`{.docutils .literal}, the root
item will be the parent, or the new item will be the root itself if the
tree is empty.

The new item will be the `index`{.docutils .literal}-th child of parent,
or it will be the last child if there are not enough siblings.

------------------------------------------------------------------------

\|void\| **deselect_all**()
:ref:\`🔗\<class_Tree_method_deselect_all\>\`

Deselects all tree items (rows and columns). In
:ref:\`SELECT_MULTI\<class_Tree_constant_SELECT_MULTI\>\` mode also
removes selection cursor.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **edit_selected**(force_edit:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_Tree_method_edit_selected\>\`

Edits the selected tree item as if it was clicked.

Either the item must be set editable with
:ref:\`TreeItem.set_editable()\<class_TreeItem_method_set_editable\>\`
or `force_edit`{.docutils .literal} must be `true`{.docutils .literal}.

Returns `true`{.docutils .literal} if the item could be edited. Fails if
no item is selected.

------------------------------------------------------------------------

\|void\| **ensure_cursor_is_visible**()
:ref:\`🔗\<class_Tree_method_ensure_cursor_is_visible\>\`

Makes the currently focused cell visible.

This will scroll the tree if necessary. In
:ref:\`SELECT_ROW\<class_Tree_constant_SELECT_ROW\>\` mode, this will
not do horizontal scrolling, as all the cells in the selected row is
focused logically.

**Note:** Despite the name of this method, the focus cursor itself is
only visible in
:ref:\`SELECT_MULTI\<class_Tree_constant_SELECT_MULTI\>\` mode.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_button_id_at_position**(position:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Tree_method_get_button_id_at_position\>\`

Returns the button ID at `position`{.docutils .literal}, or -1 if no
button is there.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_column_at_position**(position:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Tree_method_get_column_at_position\>\`

Returns the column index at `position`{.docutils .literal}, or -1 if no
item is there.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_column_expand_ratio**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Tree_method_get_column_expand_ratio\>\`

Returns the expand ratio assigned to the column.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_column_title**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Tree_method_get_column_title\>\`

Returns the column\'s title.

------------------------------------------------------------------------

:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
**get_column_title_alignment**(column: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_Tree_method_get_column_title_alignment\>\`

Returns the column title alignment.

------------------------------------------------------------------------

:ref:\`TextDirection\<enum_Control_TextDirection\>\`
**get_column_title_direction**(column: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_Tree_method_get_column_title_direction\>\`

Returns column title base writing direction.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_column_title_language**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Tree_method_get_column_title_language\>\`

Returns column title language code.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\`
**get_column_title_tooltip_text**(column: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_Tree_method_get_column_title_tooltip_text\>\`

Returns the column title\'s tooltip text.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_column_width**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Tree_method_get_column_width\>\`

Returns the column\'s width in pixels.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **get_custom_popup_rect**() \|const\|
:ref:\`🔗\<class_Tree_method_get_custom_popup_rect\>\`

Returns the rectangle for custom popups. Helper to create custom cell
controls that display a popup. See
:ref:\`TreeItem.set_cell_mode()\<class_TreeItem_method_set_cell_mode\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_drop_section_at_position**(position:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Tree_method_get_drop_section_at_position\>\`

Returns the drop section at `position`{.docutils .literal}, or -100 if
no item is there.

Values -1, 0, or 1 will be returned for the \"above item\", \"on item\",
and \"below item\" drop sections, respectively. See
:ref:\`DropModeFlags\<enum_Tree_DropModeFlags\>\` for a description of
each drop section.

To get the item which the returned drop section is relative to, use
:ref:\`get_item_at_position()\<class_Tree_method_get_item_at_position\>\`.

------------------------------------------------------------------------

:ref:\`TreeItem\<class_TreeItem\>\` **get_edited**() \|const\|
:ref:\`🔗\<class_Tree_method_get_edited\>\`

Returns the currently edited item. Can be used with
:ref:\`item_edited\<class_Tree_signal_item_edited\>\` to get the item
that was modified.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_edited_column**() \|const\|
:ref:\`🔗\<class_Tree_method_get_edited_column\>\`

Returns the column for the currently edited item.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **get_item_area_rect**(item:
:ref:\`TreeItem\<class_TreeItem\>\`, column: :ref:\`int\<class_int\>\` =
-1, button_index: :ref:\`int\<class_int\>\` = -1) \|const\|
:ref:\`🔗\<class_Tree_method_get_item_area_rect\>\`

Returns the rectangle area for the specified
:ref:\`TreeItem\<class_TreeItem\>\`. If `column`{.docutils .literal} is
specified, only get the position and size of that column, otherwise get
the rectangle containing all columns. If a button index is specified,
the rectangle of that button will be returned.

------------------------------------------------------------------------

:ref:\`TreeItem\<class_TreeItem\>\` **get_item_at_position**(position:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Tree_method_get_item_at_position\>\`

Returns the tree item at the specified position (relative to the tree
origin position).

------------------------------------------------------------------------

:ref:\`TreeItem\<class_TreeItem\>\` **get_next_selected**(from:
:ref:\`TreeItem\<class_TreeItem\>\`)
:ref:\`🔗\<class_Tree_method_get_next_selected\>\`

Returns the next selected :ref:\`TreeItem\<class_TreeItem\>\` after the
given one, or `null`{.docutils .literal} if the end is reached.

If `from`{.docutils .literal} is `null`{.docutils .literal}, this
returns the first selected item.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_pressed_button**() \|const\|
:ref:\`🔗\<class_Tree_method_get_pressed_button\>\`

Returns the last pressed button\'s index.

------------------------------------------------------------------------

:ref:\`TreeItem\<class_TreeItem\>\` **get_root**() \|const\|
:ref:\`🔗\<class_Tree_method_get_root\>\`

Returns the tree\'s root item, or `null`{.docutils .literal} if the tree
is empty.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_scroll**() \|const\|
:ref:\`🔗\<class_Tree_method_get_scroll\>\`

Returns the current scrolling position.

------------------------------------------------------------------------

:ref:\`TreeItem\<class_TreeItem\>\` **get_selected**() \|const\|
:ref:\`🔗\<class_Tree_method_get_selected\>\`

Returns the currently focused item, or `null`{.docutils .literal} if no
item is focused.

In :ref:\`SELECT_ROW\<class_Tree_constant_SELECT_ROW\>\` and
:ref:\`SELECT_SINGLE\<class_Tree_constant_SELECT_SINGLE\>\` modes, the
focused item is same as the selected item. In
:ref:\`SELECT_MULTI\<class_Tree_constant_SELECT_MULTI\>\` mode, the
focused item is the item under the focus cursor, not necessarily
selected.

To get the currently selected item(s), use
:ref:\`get_next_selected()\<class_Tree_method_get_next_selected\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_selected_column**() \|const\|
:ref:\`🔗\<class_Tree_method_get_selected_column\>\`

Returns the currently focused column, or -1 if no column is focused.

In :ref:\`SELECT_SINGLE\<class_Tree_constant_SELECT_SINGLE\>\` mode, the
focused column is the selected column. In
:ref:\`SELECT_ROW\<class_Tree_constant_SELECT_ROW\>\` mode, the focused
column is always 0 if any item is selected. In
:ref:\`SELECT_MULTI\<class_Tree_constant_SELECT_MULTI\>\` mode, the
focused column is the column under the focus cursor, and there are not
necessarily any column selected.

To tell whether a column of an item is selected, use
:ref:\`TreeItem.is_selected()\<class_TreeItem_method_is_selected\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_column_clipping_content**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Tree_method_is_column_clipping_content\>\`

Returns `true`{.docutils .literal} if the column has enabled clipping
(see
:ref:\`set_column_clip_content()\<class_Tree_method_set_column_clip_content\>\`).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_column_expanding**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Tree_method_is_column_expanding\>\`

Returns `true`{.docutils .literal} if the column has enabled expanding
(see
:ref:\`set_column_expand()\<class_Tree_method_set_column_expand\>\`).

------------------------------------------------------------------------

\|void\| **scroll_to_item**(item: :ref:\`TreeItem\<class_TreeItem\>\`,
center_on_item: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_Tree_method_scroll_to_item\>\`

Causes the **Tree** to jump to the specified
:ref:\`TreeItem\<class_TreeItem\>\`.

------------------------------------------------------------------------

\|void\| **set_column_clip_content**(column: :ref:\`int\<class_int\>\`,
enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Tree_method_set_column_clip_content\>\`

Allows to enable clipping for column\'s content, making the content size
ignored.

------------------------------------------------------------------------

\|void\| **set_column_custom_minimum_width**(column:
:ref:\`int\<class_int\>\`, min_width: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Tree_method_set_column_custom_minimum_width\>\`

Overrides the calculated minimum width of a column. It can be set to
`0`{.docutils .literal} to restore the default behavior. Columns that
have the \"Expand\" flag will use their \"min_width\" in a similar
fashion to
:ref:\`Control.size_flags_stretch_ratio\<class_Control_property_size_flags_stretch_ratio\>\`.

------------------------------------------------------------------------

\|void\| **set_column_expand**(column: :ref:\`int\<class_int\>\`,
expand: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Tree_method_set_column_expand\>\`

If `true`{.docutils .literal}, the column will have the \"Expand\" flag
of :ref:\`Control\<class_Control\>\`. Columns that have the \"Expand\"
flag will use their expand ratio in a similar fashion to
:ref:\`Control.size_flags_stretch_ratio\<class_Control_property_size_flags_stretch_ratio\>\`
(see
:ref:\`set_column_expand_ratio()\<class_Tree_method_set_column_expand_ratio\>\`).

------------------------------------------------------------------------

\|void\| **set_column_expand_ratio**(column: :ref:\`int\<class_int\>\`,
ratio: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Tree_method_set_column_expand_ratio\>\`

Sets the relative expand ratio for a column. See
:ref:\`set_column_expand()\<class_Tree_method_set_column_expand\>\`.

------------------------------------------------------------------------

\|void\| **set_column_title**(column: :ref:\`int\<class_int\>\`, title:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_Tree_method_set_column_title\>\`

Sets the title of a column.

------------------------------------------------------------------------

\|void\| **set_column_title_alignment**(column:
:ref:\`int\<class_int\>\`, title_alignment:
:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`)
:ref:\`🔗\<class_Tree_method_set_column_title_alignment\>\`

Sets the column title alignment. Note that
:ref:\`@GlobalScope.HORIZONTAL_ALIGNMENT_FILL\<class_@GlobalScope_constant_HORIZONTAL_ALIGNMENT_FILL\>\`
is not supported for column titles.

------------------------------------------------------------------------

\|void\| **set_column_title_direction**(column:
:ref:\`int\<class_int\>\`, direction:
:ref:\`TextDirection\<enum_Control_TextDirection\>\`)
:ref:\`🔗\<class_Tree_method_set_column_title_direction\>\`

Sets column title base writing direction.

------------------------------------------------------------------------

\|void\| **set_column_title_language**(column:
:ref:\`int\<class_int\>\`, language: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_Tree_method_set_column_title_language\>\`

Sets the language code of the given `column`{.docutils .literal}\'s
title to `language`{.docutils .literal}. This is used for line-breaking
and text shaping algorithms. If `language`{.docutils .literal} is empty,
the current locale is used.

------------------------------------------------------------------------

\|void\| **set_column_title_tooltip_text**(column:
:ref:\`int\<class_int\>\`, tooltip_text:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_Tree_method_set_column_title_tooltip_text\>\`

Sets the column title\'s tooltip text.

------------------------------------------------------------------------

\|void\| **set_selected**(item: :ref:\`TreeItem\<class_TreeItem\>\`,
column: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Tree_method_set_selected\>\`

Selects the specified :ref:\`TreeItem\<class_TreeItem\>\` and column.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Color\<class_Color\>\` **children_hl_line_color** =
`Color(0.27, 0.27, 0.27, 1)`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_color_children_hl_line_color\>\`

The :ref:\`Color\<class_Color\>\` of the relationship lines between the
selected :ref:\`TreeItem\<class_TreeItem\>\` and its children.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **custom_button_font_highlight** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_color_custom_button_font_highlight\>\`

Text :ref:\`Color\<class_Color\>\` for a
:ref:\`TreeItem.CELL_MODE_CUSTOM\<class_TreeItem_constant_CELL_MODE_CUSTOM\>\`
mode cell when it\'s hovered.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **drop_position_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_color_drop_position_color\>\`

:ref:\`Color\<class_Color\>\` used to draw possible drop locations. See
:ref:\`DropModeFlags\<enum_Tree_DropModeFlags\>\` constants for further
description of drop locations.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_color** =
`Color(0.7, 0.7, 0.7, 1)`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_color_font_color\>\`

Default text :ref:\`Color\<class_Color\>\` of the item.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_disabled_color** =
`Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_color_font_disabled_color\>\`

Text :ref:\`Color\<class_Color\>\` for a
:ref:\`TreeItem.CELL_MODE_CHECK\<class_TreeItem_constant_CELL_MODE_CHECK\>\`
mode cell when it\'s non-editable (see
:ref:\`TreeItem.set_editable()\<class_TreeItem_method_set_editable\>\`).

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_hovered_color** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_color_font_hovered_color\>\`

Text :ref:\`Color\<class_Color\>\` used when the item is hovered and not
selected yet.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_hovered_dimmed_color** =
`Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_color_font_hovered_dimmed_color\>\`

Text :ref:\`Color\<class_Color\>\` used when the item is hovered, while
a button of the same item is hovered as the same time.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_hovered_selected_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_color_font_hovered_selected_color\>\`

Text :ref:\`Color\<class_Color\>\` used when the item is hovered and
selected.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_outline_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_color_font_outline_color\>\`

The tint of text outline of the item.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_selected_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_color_font_selected_color\>\`

Text :ref:\`Color\<class_Color\>\` used when the item is selected.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **guide_color** =
`Color(0.7, 0.7, 0.7, 0.25)`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_color_guide_color\>\`

:ref:\`Color\<class_Color\>\` of the guideline.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **parent_hl_line_color** =
`Color(0.27, 0.27, 0.27, 1)`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_color_parent_hl_line_color\>\`

The :ref:\`Color\<class_Color\>\` of the relationship lines between the
selected :ref:\`TreeItem\<class_TreeItem\>\` and its parents.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **relationship_line_color** =
`Color(0.27, 0.27, 0.27, 1)`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_color_relationship_line_color\>\`

The default :ref:\`Color\<class_Color\>\` of the relationship lines.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **scroll_hint_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_color_scroll_hint_color\>\`

:ref:\`Color\<class_Color\>\` used to modulate the
:ref:\`scroll_hint\<class_Tree_theme_icon_scroll_hint\>\` texture.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **title_button_color** =
`Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_color_title_button_color\>\`

Default text :ref:\`Color\<class_Color\>\` of the title button.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **button_margin** = `4`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_constant_button_margin\>\`

The horizontal space between each button in a cell.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **check_h_separation** = `4`{.docutils
.literal} :ref:\`🔗\<class_Tree_theme_constant_check_h_separation\>\`

The horizontal space between the checkbox and the text in a
:ref:\`TreeItem.CELL_MODE_CHECK\<class_TreeItem_constant_CELL_MODE_CHECK\>\`
mode cell.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **children_hl_line_width** = `1`{.docutils
.literal}
:ref:\`🔗\<class_Tree_theme_constant_children_hl_line_width\>\`

The width of the relationship lines between the selected
:ref:\`TreeItem\<class_TreeItem\>\` and its children.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **dragging_unfold_wait_msec** =
`500`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_constant_dragging_unfold_wait_msec\>\`

During a drag-and-drop, this is how many milliseconds to wait over a
section before the section unfolds.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **draw_guides** = `1`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_constant_draw_guides\>\`

Draws the guidelines if not zero, this acts as a boolean. The guideline
is a horizontal line drawn at the bottom of each item.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **draw_relationship_lines** = `0`{.docutils
.literal}
:ref:\`🔗\<class_Tree_theme_constant_draw_relationship_lines\>\`

Draws the relationship lines if not zero, this acts as a boolean.
Relationship lines are drawn at the start of child items to show
hierarchy.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **h_separation** = `4`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_constant_h_separation\>\`

The horizontal space between item cells. This is also used as the margin
at the start of an item when folding is disabled.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **icon_h_separation** = `4`{.docutils
.literal} :ref:\`🔗\<class_Tree_theme_constant_icon_h_separation\>\`

The horizontal space between the icon and the text in item\'s cells.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **icon_max_width** = `0`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_constant_icon_max_width\>\`

The maximum allowed width of the icon in item\'s cells. This limit is
applied on top of the default size of the icon, but before the value set
with
:ref:\`TreeItem.set_icon_max_width()\<class_TreeItem_method_set_icon_max_width\>\`.
The height is adjusted according to the icon\'s ratio.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **inner_item_margin_bottom** = `0`{.docutils
.literal}
:ref:\`🔗\<class_Tree_theme_constant_inner_item_margin_bottom\>\`

The inner bottom margin of a cell.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **inner_item_margin_left** = `0`{.docutils
.literal}
:ref:\`🔗\<class_Tree_theme_constant_inner_item_margin_left\>\`

The inner left margin of a cell.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **inner_item_margin_right** = `0`{.docutils
.literal}
:ref:\`🔗\<class_Tree_theme_constant_inner_item_margin_right\>\`

The inner right margin of a cell.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **inner_item_margin_top** = `0`{.docutils
.literal} :ref:\`🔗\<class_Tree_theme_constant_inner_item_margin_top\>\`

The inner top margin of a cell.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **item_margin** = `16`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_constant_item_margin\>\`

The horizontal margin at the start of an item. This is used when folding
is enabled for the item.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **outline_size** = `0`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_constant_outline_size\>\`

The size of the text outline.

**Note:** If using a font with
:ref:\`FontFile.multichannel_signed_distance_field\<class_FontFile_property_multichannel_signed_distance_field\>\`
enabled, its
:ref:\`FontFile.msdf_pixel_range\<class_FontFile_property_msdf_pixel_range\>\`
must be set to at least *twice* the value of
:ref:\`outline_size\<class_Tree_theme_constant_outline_size\>\` for
outline rendering to look correct. Otherwise, the outline may appear to
be cut off earlier than intended.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **parent_hl_line_margin** = `0`{.docutils
.literal} :ref:\`🔗\<class_Tree_theme_constant_parent_hl_line_margin\>\`

The space between the parent relationship lines for the selected
:ref:\`TreeItem\<class_TreeItem\>\` and the relationship lines to its
siblings that are not selected.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **parent_hl_line_width** = `1`{.docutils
.literal} :ref:\`🔗\<class_Tree_theme_constant_parent_hl_line_width\>\`

The width of the relationship lines between the selected
:ref:\`TreeItem\<class_TreeItem\>\` and its parents.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **relationship_line_width** = `1`{.docutils
.literal}
:ref:\`🔗\<class_Tree_theme_constant_relationship_line_width\>\`

The default width of the relationship lines.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **scroll_border** = `4`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_constant_scroll_border\>\`

The maximum distance between the mouse cursor and the control\'s border
to trigger border scrolling when dragging.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **scroll_speed** = `12`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_constant_scroll_speed\>\`

The speed of border scrolling.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **scrollbar_h_separation** = `4`{.docutils
.literal}
:ref:\`🔗\<class_Tree_theme_constant_scrollbar_h_separation\>\`

The horizontal separation of tree content and scrollbar.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **scrollbar_margin_bottom** = [`-1`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_Tree_theme_constant_scrollbar_margin_bottom\>\`

The bottom margin of the scrollbars. When negative, uses
:ref:\`panel\<class_Tree_theme_style_panel\>\` bottom margin.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **scrollbar_margin_left** = [`-1`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_Tree_theme_constant_scrollbar_margin_left\>\`

The left margin of the horizontal scrollbar. When negative, uses
:ref:\`panel\<class_Tree_theme_style_panel\>\` left margin.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **scrollbar_margin_right** = [`-1`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_Tree_theme_constant_scrollbar_margin_right\>\`

The right margin of the scrollbars. When negative, uses
:ref:\`panel\<class_Tree_theme_style_panel\>\` right margin.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **scrollbar_margin_top** = [`-1`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_Tree_theme_constant_scrollbar_margin_top\>\`

The top margin of the vertical scrollbar. When negative, uses
:ref:\`panel\<class_Tree_theme_style_panel\>\` top margin.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **scrollbar_v_separation** = `4`{.docutils
.literal}
:ref:\`🔗\<class_Tree_theme_constant_scrollbar_v_separation\>\`

The vertical separation of tree content and scrollbar.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **v_separation** = `4`{.docutils .literal}
:ref:\`🔗\<class_Tree_theme_constant_v_separation\>\`

The vertical padding inside each item, i.e. the distance between the
item\'s content and top/bottom border.

------------------------------------------------------------------------

:ref:\`Font\<class_Font\>\` **font**
:ref:\`🔗\<class_Tree_theme_font_font\>\`

:ref:\`Font\<class_Font\>\` of the item\'s text.

------------------------------------------------------------------------

:ref:\`Font\<class_Font\>\` **title_button_font**
:ref:\`🔗\<class_Tree_theme_font_title_button_font\>\`

:ref:\`Font\<class_Font\>\` of the title button\'s text.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_size**
:ref:\`🔗\<class_Tree_theme_font_size_font_size\>\`

Font size of the item\'s text.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **title_button_font_size**
:ref:\`🔗\<class_Tree_theme_font_size_title_button_font_size\>\`

Font size of the title button\'s text.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **arrow**
:ref:\`🔗\<class_Tree_theme_icon_arrow\>\`

The arrow icon used when a foldable item is not collapsed.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **arrow_collapsed**
:ref:\`🔗\<class_Tree_theme_icon_arrow_collapsed\>\`

The arrow icon used when a foldable item is collapsed (for left-to-right
layouts).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **arrow_collapsed_mirrored**
:ref:\`🔗\<class_Tree_theme_icon_arrow_collapsed_mirrored\>\`

The arrow icon used when a foldable item is collapsed (for right-to-left
layouts).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **checked**
:ref:\`🔗\<class_Tree_theme_icon_checked\>\`

The check icon to display when the
:ref:\`TreeItem.CELL_MODE_CHECK\<class_TreeItem_constant_CELL_MODE_CHECK\>\`
mode cell is checked and editable (see
:ref:\`TreeItem.set_editable()\<class_TreeItem_method_set_editable\>\`).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **checked_disabled**
:ref:\`🔗\<class_Tree_theme_icon_checked_disabled\>\`

The check icon to display when the
:ref:\`TreeItem.CELL_MODE_CHECK\<class_TreeItem_constant_CELL_MODE_CHECK\>\`
mode cell is checked and non-editable (see
:ref:\`TreeItem.set_editable()\<class_TreeItem_method_set_editable\>\`).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **indeterminate**
:ref:\`🔗\<class_Tree_theme_icon_indeterminate\>\`

The check icon to display when the
:ref:\`TreeItem.CELL_MODE_CHECK\<class_TreeItem_constant_CELL_MODE_CHECK\>\`
mode cell is indeterminate and editable (see
:ref:\`TreeItem.set_editable()\<class_TreeItem_method_set_editable\>\`).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **indeterminate_disabled**
:ref:\`🔗\<class_Tree_theme_icon_indeterminate_disabled\>\`

The check icon to display when the
:ref:\`TreeItem.CELL_MODE_CHECK\<class_TreeItem_constant_CELL_MODE_CHECK\>\`
mode cell is indeterminate and non-editable (see
:ref:\`TreeItem.set_editable()\<class_TreeItem_method_set_editable\>\`).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **scroll_hint**
:ref:\`🔗\<class_Tree_theme_icon_scroll_hint\>\`

The indicator that will be shown when the content can still be scrolled.
See :ref:\`scroll_hint_mode\<class_Tree_property_scroll_hint_mode\>\`.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **select_arrow**
:ref:\`🔗\<class_Tree_theme_icon_select_arrow\>\`

The arrow icon to display for the
:ref:\`TreeItem.CELL_MODE_RANGE\<class_TreeItem_constant_CELL_MODE_RANGE\>\`
mode cell.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **unchecked**
:ref:\`🔗\<class_Tree_theme_icon_unchecked\>\`

The check icon to display when the
:ref:\`TreeItem.CELL_MODE_CHECK\<class_TreeItem_constant_CELL_MODE_CHECK\>\`
mode cell is unchecked and editable (see
:ref:\`TreeItem.set_editable()\<class_TreeItem_method_set_editable\>\`).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **unchecked_disabled**
:ref:\`🔗\<class_Tree_theme_icon_unchecked_disabled\>\`

The check icon to display when the
:ref:\`TreeItem.CELL_MODE_CHECK\<class_TreeItem_constant_CELL_MODE_CHECK\>\`
mode cell is unchecked and non-editable (see
:ref:\`TreeItem.set_editable()\<class_TreeItem_method_set_editable\>\`).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **updown**
:ref:\`🔗\<class_Tree_theme_icon_updown\>\`

The updown arrow icon to display for the
:ref:\`TreeItem.CELL_MODE_RANGE\<class_TreeItem_constant_CELL_MODE_RANGE\>\`
mode cell.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **button_hover**
:ref:\`🔗\<class_Tree_theme_style_button_hover\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when a button in the tree is
hovered.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **button_pressed**
:ref:\`🔗\<class_Tree_theme_style_button_pressed\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when a button in the tree is
pressed.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **cursor**
:ref:\`🔗\<class_Tree_theme_style_cursor\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used for the cursor, when the
**Tree** is being focused.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **cursor_unfocused**
:ref:\`🔗\<class_Tree_theme_style_cursor_unfocused\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used for the cursor, when the
**Tree** is not being focused.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **custom_button**
:ref:\`🔗\<class_Tree_theme_style_custom_button\>\`

Default :ref:\`StyleBox\<class_StyleBox\>\` for a
:ref:\`TreeItem.CELL_MODE_CUSTOM\<class_TreeItem_constant_CELL_MODE_CUSTOM\>\`
mode cell when button is enabled with
:ref:\`TreeItem.set_custom_as_button()\<class_TreeItem_method_set_custom_as_button\>\`.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **custom_button_hover**
:ref:\`🔗\<class_Tree_theme_style_custom_button_hover\>\`

:ref:\`StyleBox\<class_StyleBox\>\` for a
:ref:\`TreeItem.CELL_MODE_CUSTOM\<class_TreeItem_constant_CELL_MODE_CUSTOM\>\`
mode button cell when it\'s hovered.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **custom_button_pressed**
:ref:\`🔗\<class_Tree_theme_style_custom_button_pressed\>\`

:ref:\`StyleBox\<class_StyleBox\>\` for a
:ref:\`TreeItem.CELL_MODE_CUSTOM\<class_TreeItem_constant_CELL_MODE_CUSTOM\>\`
mode button cell when it\'s pressed.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **focus**
:ref:\`🔗\<class_Tree_theme_style_focus\>\`

The focused style for the **Tree**, drawn on top of everything.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **hovered**
:ref:\`🔗\<class_Tree_theme_style_hovered\>\`

:ref:\`StyleBox\<class_StyleBox\>\` for the item being hovered, but not
selected.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **hovered_dimmed**
:ref:\`🔗\<class_Tree_theme_style_hovered_dimmed\>\`

:ref:\`StyleBox\<class_StyleBox\>\` for the item being hovered, while a
button of the same item is hovered as the same time.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **hovered_selected**
:ref:\`🔗\<class_Tree_theme_style_hovered_selected\>\`

:ref:\`StyleBox\<class_StyleBox\>\` for the hovered and selected items,
used when the **Tree** is not being focused.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **hovered_selected_focus**
:ref:\`🔗\<class_Tree_theme_style_hovered_selected_focus\>\`

:ref:\`StyleBox\<class_StyleBox\>\` for the hovered and selected items,
used when the **Tree** is being focused.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **panel**
:ref:\`🔗\<class_Tree_theme_style_panel\>\`

The background style for the **Tree**.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **selected**
:ref:\`🔗\<class_Tree_theme_style_selected\>\`

:ref:\`StyleBox\<class_StyleBox\>\` for the selected items, used when
the **Tree** is not being focused.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **selected_focus**
:ref:\`🔗\<class_Tree_theme_style_selected_focus\>\`

:ref:\`StyleBox\<class_StyleBox\>\` for the selected items, used when
the **Tree** is being focused.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **title_button_hover**
:ref:\`🔗\<class_Tree_theme_style_title_button_hover\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the title button is being
hovered.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **title_button_normal**
:ref:\`🔗\<class_Tree_theme_style_title_button_normal\>\`

Default :ref:\`StyleBox\<class_StyleBox\>\` for the title button.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **title_button_pressed**
:ref:\`🔗\<class_Tree_theme_style_title_button_pressed\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the title button is being
pressed.
:::
::::::::::::
:::::::::::::
