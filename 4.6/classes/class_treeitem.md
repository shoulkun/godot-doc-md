:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#treeitem .section}
[]{#class-treeitem}

# TreeItem

**Inherits:** :ref:\`Object\<class_Object\>\`

An internal control for a single item inside
:ref:\`Tree\<class_Tree\>\`.

::: {#description .classref-introduction-group .section}
## Description

A single item of a :ref:\`Tree\<class_Tree\>\` control. It can contain
other **TreeItem**s as children, which allows it to create a hierarchy.
It can also contain text and buttons. **TreeItem** is not a
:ref:\`Node\<class_Node\>\`, it is internal to the
:ref:\`Tree\<class_Tree\>\`.

To create a **TreeItem**, use
:ref:\`Tree.create_item()\<class_Tree_method_create_item\>\` or
:ref:\`create_child()\<class_TreeItem_method_create_child\>\`. To remove
a **TreeItem**, use :ref:\`Object.free()\<class_Object_method_free\>\`.

**Note:** The ID values used for buttons are 32-bit, unlike
:ref:\`int\<class_int\>\` which is always 64-bit. They go from
[`-2147483648`{.docutils .literal}](.pre) to `2147483647`{.docutils
.literal}.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ---------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`collapsed\<class_TreeItem_property_collapsed\>\`
  :ref:\`int\<class_int\>\`     :ref:\`custom_minimum_height\<class_TreeItem_property_custom_minimum_height\>\`
  :ref:\`bool\<class_bool\>\`   :ref:\`disable_folding\<class_TreeItem_property_disable_folding\>\`
  :ref:\`bool\<class_bool\>\`   :ref:\`visible\<class_TreeItem_property_visible\>\`
  ----------------------------- ---------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------------ -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                 :ref:\`add_button\<class_TreeItem_method_add_button\>\`(column: :ref:\`int\<class_int\>\`, button: :ref:\`Texture2D\<class_Texture2D\>\`, id: :ref:\`int\<class_int\>\` = -1, disabled: :ref:\`bool\<class_bool\>\` = false, tooltip_text: :ref:\`String\<class_String\>\` = \"\", description: :ref:\`String\<class_String\>\` = \"\")
  \|void\|                                                                 :ref:\`add_child\<class_TreeItem_method_add_child\>\`(child: :ref:\`TreeItem\<class_TreeItem\>\`)
  \|void\|                                                                 :ref:\`call_recursive\<class_TreeItem_method_call_recursive\>\`(method: :ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
  \|void\|                                                                 :ref:\`clear_buttons\<class_TreeItem_method_clear_buttons\>\`()
  \|void\|                                                                 :ref:\`clear_custom_bg_color\<class_TreeItem_method_clear_custom_bg_color\>\`(column: :ref:\`int\<class_int\>\`)
  \|void\|                                                                 :ref:\`clear_custom_color\<class_TreeItem_method_clear_custom_color\>\`(column: :ref:\`int\<class_int\>\`)
  :ref:\`TreeItem\<class_TreeItem\>\`                                      :ref:\`create_child\<class_TreeItem_method_create_child\>\`(index: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                                 :ref:\`deselect\<class_TreeItem_method_deselect\>\`(column: :ref:\`int\<class_int\>\`)
  \|void\|                                                                 :ref:\`erase_button\<class_TreeItem_method_erase_button\>\`(column: :ref:\`int\<class_int\>\`, button_index: :ref:\`int\<class_int\>\`)
  :ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`                :ref:\`get_auto_translate_mode\<class_TreeItem_method_get_auto_translate_mode\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\`                    :ref:\`get_autowrap_mode\<class_TreeItem_method_get_autowrap_mode\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`                                    :ref:\`get_button\<class_TreeItem_method_get_button\>\`(column: :ref:\`int\<class_int\>\`, button_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                :ref:\`get_button_by_id\<class_TreeItem_method_get_button_by_id\>\`(column: :ref:\`int\<class_int\>\`, id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Color\<class_Color\>\`                                            :ref:\`get_button_color\<class_TreeItem_method_get_button_color\>\`(column: :ref:\`int\<class_int\>\`, id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                :ref:\`get_button_count\<class_TreeItem_method_get_button_count\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                :ref:\`get_button_id\<class_TreeItem_method_get_button_id\>\`(column: :ref:\`int\<class_int\>\`, button_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                          :ref:\`get_button_tooltip_text\<class_TreeItem_method_get_button_tooltip_text\>\`(column: :ref:\`int\<class_int\>\`, button_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`TreeCellMode\<enum_TreeItem_TreeCellMode\>\`                      :ref:\`get_cell_mode\<class_TreeItem_method_get_cell_mode\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`TreeItem\<class_TreeItem\>\`                                      :ref:\`get_child\<class_TreeItem_method_get_child\>\`(index: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                                :ref:\`get_child_count\<class_TreeItem_method_get_child_count\>\`()
  :ref:\`Array\<class_Array\>\`\[:ref:\`TreeItem\<class_TreeItem\>\`\]     :ref:\`get_children\<class_TreeItem_method_get_children\>\`()
  :ref:\`Color\<class_Color\>\`                                            :ref:\`get_custom_bg_color\<class_TreeItem_method_get_custom_bg_color\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Color\<class_Color\>\`                                            :ref:\`get_custom_color\<class_TreeItem_method_get_custom_color\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Callable\<class_Callable\>\`                                      :ref:\`get_custom_draw_callback\<class_TreeItem_method_get_custom_draw_callback\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Font\<class_Font\>\`                                              :ref:\`get_custom_font\<class_TreeItem_method_get_custom_font\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                :ref:\`get_custom_font_size\<class_TreeItem_method_get_custom_font_size\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`StyleBox\<class_StyleBox\>\`                                      :ref:\`get_custom_stylebox\<class_TreeItem_method_get_custom_stylebox\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                          :ref:\`get_description\<class_TreeItem_method_get_description\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                              :ref:\`get_expand_right\<class_TreeItem_method_get_expand_right\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`TreeItem\<class_TreeItem\>\`                                      :ref:\`get_first_child\<class_TreeItem_method_get_first_child\>\`() \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`                                    :ref:\`get_icon\<class_TreeItem_method_get_icon\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                :ref:\`get_icon_max_width\<class_TreeItem_method_get_icon_max_width\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Color\<class_Color\>\`                                            :ref:\`get_icon_modulate\<class_TreeItem_method_get_icon_modulate\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`                                    :ref:\`get_icon_overlay\<class_TreeItem_method_get_icon_overlay\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Rect2\<class_Rect2\>\`                                            :ref:\`get_icon_region\<class_TreeItem_method_get_icon_region\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                :ref:\`get_index\<class_TreeItem_method_get_index\>\`()
  :ref:\`String\<class_String\>\`                                          :ref:\`get_language\<class_TreeItem_method_get_language\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                                        :ref:\`get_metadata\<class_TreeItem_method_get_metadata\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`TreeItem\<class_TreeItem\>\`                                      :ref:\`get_next\<class_TreeItem_method_get_next\>\`() \|const\|
  :ref:\`TreeItem\<class_TreeItem\>\`                                      :ref:\`get_next_in_tree\<class_TreeItem_method_get_next_in_tree\>\`(wrap: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`TreeItem\<class_TreeItem\>\`                                      :ref:\`get_next_visible\<class_TreeItem_method_get_next_visible\>\`(wrap: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`TreeItem\<class_TreeItem\>\`                                      :ref:\`get_parent\<class_TreeItem_method_get_parent\>\`() \|const\|
  :ref:\`TreeItem\<class_TreeItem\>\`                                      :ref:\`get_prev\<class_TreeItem_method_get_prev\>\`()
  :ref:\`TreeItem\<class_TreeItem\>\`                                      :ref:\`get_prev_in_tree\<class_TreeItem_method_get_prev_in_tree\>\`(wrap: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`TreeItem\<class_TreeItem\>\`                                      :ref:\`get_prev_visible\<class_TreeItem_method_get_prev_visible\>\`(wrap: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`float\<class_float\>\`                                            :ref:\`get_range\<class_TreeItem_method_get_range\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                  :ref:\`get_range_config\<class_TreeItem_method_get_range_config\>\`(column: :ref:\`int\<class_int\>\`)
  :ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`    :ref:\`get_structured_text_bidi_override\<class_TreeItem_method_get_structured_text_bidi_override\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`                                            :ref:\`get_structured_text_bidi_override_options\<class_TreeItem_method_get_structured_text_bidi_override_options\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                          :ref:\`get_suffix\<class_TreeItem_method_get_suffix\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                          :ref:\`get_text\<class_TreeItem_method_get_text\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`   :ref:\`get_text_alignment\<class_TreeItem_method_get_text_alignment\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`TextDirection\<enum_Control_TextDirection\>\`                     :ref:\`get_text_direction\<class_TreeItem_method_get_text_direction\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`              :ref:\`get_text_overrun_behavior\<class_TreeItem_method_get_text_overrun_behavior\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                          :ref:\`get_tooltip_text\<class_TreeItem_method_get_tooltip_text\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Tree\<class_Tree\>\`                                              :ref:\`get_tree\<class_TreeItem_method_get_tree\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                              :ref:\`is_any_collapsed\<class_TreeItem_method_is_any_collapsed\>\`(only_visible: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`bool\<class_bool\>\`                                              :ref:\`is_button_disabled\<class_TreeItem_method_is_button_disabled\>\`(column: :ref:\`int\<class_int\>\`, button_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                              :ref:\`is_checked\<class_TreeItem_method_is_checked\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                              :ref:\`is_custom_set_as_button\<class_TreeItem_method_is_custom_set_as_button\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                              :ref:\`is_edit_multiline\<class_TreeItem_method_is_edit_multiline\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                              :ref:\`is_editable\<class_TreeItem_method_is_editable\>\`(column: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`                                              :ref:\`is_indeterminate\<class_TreeItem_method_is_indeterminate\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                              :ref:\`is_selectable\<class_TreeItem_method_is_selectable\>\`(column: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                              :ref:\`is_selected\<class_TreeItem_method_is_selected\>\`(column: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`                                              :ref:\`is_visible_in_tree\<class_TreeItem_method_is_visible_in_tree\>\`() \|const\|
  \|void\|                                                                 :ref:\`move_after\<class_TreeItem_method_move_after\>\`(item: :ref:\`TreeItem\<class_TreeItem\>\`)
  \|void\|                                                                 :ref:\`move_before\<class_TreeItem_method_move_before\>\`(item: :ref:\`TreeItem\<class_TreeItem\>\`)
  \|void\|                                                                 :ref:\`propagate_check\<class_TreeItem_method_propagate_check\>\`(column: :ref:\`int\<class_int\>\`, emit_signal: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                                                                 :ref:\`remove_child\<class_TreeItem_method_remove_child\>\`(child: :ref:\`TreeItem\<class_TreeItem\>\`)
  \|void\|                                                                 :ref:\`select\<class_TreeItem_method_select\>\`(column: :ref:\`int\<class_int\>\`)
  \|void\|                                                                 :ref:\`set_auto_translate_mode\<class_TreeItem_method_set_auto_translate_mode\>\`(column: :ref:\`int\<class_int\>\`, mode: :ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`)
  \|void\|                                                                 :ref:\`set_autowrap_mode\<class_TreeItem_method_set_autowrap_mode\>\`(column: :ref:\`int\<class_int\>\`, autowrap_mode: :ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\`)
  \|void\|                                                                 :ref:\`set_button\<class_TreeItem_method_set_button\>\`(column: :ref:\`int\<class_int\>\`, button_index: :ref:\`int\<class_int\>\`, button: :ref:\`Texture2D\<class_Texture2D\>\`)
  \|void\|                                                                 :ref:\`set_button_color\<class_TreeItem_method_set_button_color\>\`(column: :ref:\`int\<class_int\>\`, button_index: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                                 :ref:\`set_button_description\<class_TreeItem_method_set_button_description\>\`(column: :ref:\`int\<class_int\>\`, button_index: :ref:\`int\<class_int\>\`, description: :ref:\`String\<class_String\>\`)
  \|void\|                                                                 :ref:\`set_button_disabled\<class_TreeItem_method_set_button_disabled\>\`(column: :ref:\`int\<class_int\>\`, button_index: :ref:\`int\<class_int\>\`, disabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                 :ref:\`set_button_tooltip_text\<class_TreeItem_method_set_button_tooltip_text\>\`(column: :ref:\`int\<class_int\>\`, button_index: :ref:\`int\<class_int\>\`, tooltip: :ref:\`String\<class_String\>\`)
  \|void\|                                                                 :ref:\`set_cell_mode\<class_TreeItem_method_set_cell_mode\>\`(column: :ref:\`int\<class_int\>\`, mode: :ref:\`TreeCellMode\<enum_TreeItem_TreeCellMode\>\`)
  \|void\|                                                                 :ref:\`set_checked\<class_TreeItem_method_set_checked\>\`(column: :ref:\`int\<class_int\>\`, checked: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                 :ref:\`set_collapsed_recursive\<class_TreeItem_method_set_collapsed_recursive\>\`(enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                 :ref:\`set_custom_as_button\<class_TreeItem_method_set_custom_as_button\>\`(column: :ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                 :ref:\`set_custom_bg_color\<class_TreeItem_method_set_custom_bg_color\>\`(column: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`, just_outline: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                                 :ref:\`set_custom_color\<class_TreeItem_method_set_custom_color\>\`(column: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                                 :ref:\`set_custom_draw\<class_TreeItem_method_set_custom_draw\>\`(column: :ref:\`int\<class_int\>\`, object: :ref:\`Object\<class_Object\>\`, callback: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                                 :ref:\`set_custom_draw_callback\<class_TreeItem_method_set_custom_draw_callback\>\`(column: :ref:\`int\<class_int\>\`, callback: :ref:\`Callable\<class_Callable\>\`)
  \|void\|                                                                 :ref:\`set_custom_font\<class_TreeItem_method_set_custom_font\>\`(column: :ref:\`int\<class_int\>\`, font: :ref:\`Font\<class_Font\>\`)
  \|void\|                                                                 :ref:\`set_custom_font_size\<class_TreeItem_method_set_custom_font_size\>\`(column: :ref:\`int\<class_int\>\`, font_size: :ref:\`int\<class_int\>\`)
  \|void\|                                                                 :ref:\`set_custom_stylebox\<class_TreeItem_method_set_custom_stylebox\>\`(column: :ref:\`int\<class_int\>\`, stylebox: :ref:\`StyleBox\<class_StyleBox\>\`)
  \|void\|                                                                 :ref:\`set_description\<class_TreeItem_method_set_description\>\`(column: :ref:\`int\<class_int\>\`, description: :ref:\`String\<class_String\>\`)
  \|void\|                                                                 :ref:\`set_edit_multiline\<class_TreeItem_method_set_edit_multiline\>\`(column: :ref:\`int\<class_int\>\`, multiline: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                 :ref:\`set_editable\<class_TreeItem_method_set_editable\>\`(column: :ref:\`int\<class_int\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                 :ref:\`set_expand_right\<class_TreeItem_method_set_expand_right\>\`(column: :ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                 :ref:\`set_icon\<class_TreeItem_method_set_icon\>\`(column: :ref:\`int\<class_int\>\`, texture: :ref:\`Texture2D\<class_Texture2D\>\`)
  \|void\|                                                                 :ref:\`set_icon_max_width\<class_TreeItem_method_set_icon_max_width\>\`(column: :ref:\`int\<class_int\>\`, width: :ref:\`int\<class_int\>\`)
  \|void\|                                                                 :ref:\`set_icon_modulate\<class_TreeItem_method_set_icon_modulate\>\`(column: :ref:\`int\<class_int\>\`, modulate: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                                 :ref:\`set_icon_overlay\<class_TreeItem_method_set_icon_overlay\>\`(column: :ref:\`int\<class_int\>\`, texture: :ref:\`Texture2D\<class_Texture2D\>\`)
  \|void\|                                                                 :ref:\`set_icon_region\<class_TreeItem_method_set_icon_region\>\`(column: :ref:\`int\<class_int\>\`, region: :ref:\`Rect2\<class_Rect2\>\`)
  \|void\|                                                                 :ref:\`set_indeterminate\<class_TreeItem_method_set_indeterminate\>\`(column: :ref:\`int\<class_int\>\`, indeterminate: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                 :ref:\`set_language\<class_TreeItem_method_set_language\>\`(column: :ref:\`int\<class_int\>\`, language: :ref:\`String\<class_String\>\`)
  \|void\|                                                                 :ref:\`set_metadata\<class_TreeItem_method_set_metadata\>\`(column: :ref:\`int\<class_int\>\`, meta: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                                 :ref:\`set_range\<class_TreeItem_method_set_range\>\`(column: :ref:\`int\<class_int\>\`, value: :ref:\`float\<class_float\>\`)
  \|void\|                                                                 :ref:\`set_range_config\<class_TreeItem_method_set_range_config\>\`(column: :ref:\`int\<class_int\>\`, min: :ref:\`float\<class_float\>\`, max: :ref:\`float\<class_float\>\`, step: :ref:\`float\<class_float\>\`, expr: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                                 :ref:\`set_selectable\<class_TreeItem_method_set_selectable\>\`(column: :ref:\`int\<class_int\>\`, selectable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                 :ref:\`set_structured_text_bidi_override\<class_TreeItem_method_set_structured_text_bidi_override\>\`(column: :ref:\`int\<class_int\>\`, parser: :ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`)
  \|void\|                                                                 :ref:\`set_structured_text_bidi_override_options\<class_TreeItem_method_set_structured_text_bidi_override_options\>\`(column: :ref:\`int\<class_int\>\`, args: :ref:\`Array\<class_Array\>\`)
  \|void\|                                                                 :ref:\`set_suffix\<class_TreeItem_method_set_suffix\>\`(column: :ref:\`int\<class_int\>\`, text: :ref:\`String\<class_String\>\`)
  \|void\|                                                                 :ref:\`set_text\<class_TreeItem_method_set_text\>\`(column: :ref:\`int\<class_int\>\`, text: :ref:\`String\<class_String\>\`)
  \|void\|                                                                 :ref:\`set_text_alignment\<class_TreeItem_method_set_text_alignment\>\`(column: :ref:\`int\<class_int\>\`, text_alignment: :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`)
  \|void\|                                                                 :ref:\`set_text_direction\<class_TreeItem_method_set_text_direction\>\`(column: :ref:\`int\<class_int\>\`, direction: :ref:\`TextDirection\<enum_Control_TextDirection\>\`)
  \|void\|                                                                 :ref:\`set_text_overrun_behavior\<class_TreeItem_method_set_text_overrun_behavior\>\`(column: :ref:\`int\<class_int\>\`, overrun_behavior: :ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`)
  \|void\|                                                                 :ref:\`set_tooltip_text\<class_TreeItem_method_set_tooltip_text\>\`(column: :ref:\`int\<class_int\>\`, tooltip: :ref:\`String\<class_String\>\`)
  \|void\|                                                                 :ref:\`uncollapse_tree\<class_TreeItem_method_uncollapse_tree\>\`()
  ------------------------------------------------------------------------ -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **TreeCellMode**: :ref:\`🔗\<enum_TreeItem_TreeCellMode\>\`

:ref:\`TreeCellMode\<enum_TreeItem_TreeCellMode\>\` **CELL_MODE_STRING**
= `0`{.docutils .literal}

Cell shows a string label, optionally with an icon. When editable, the
text can be edited using a :ref:\`LineEdit\<class_LineEdit\>\`, or a
:ref:\`TextEdit\<class_TextEdit\>\` popup if
:ref:\`set_edit_multiline()\<class_TreeItem_method_set_edit_multiline\>\`
is used.

:ref:\`TreeCellMode\<enum_TreeItem_TreeCellMode\>\` **CELL_MODE_CHECK**
= `1`{.docutils .literal}

Cell shows a checkbox, optionally with text and an icon. The checkbox
can be pressed, released, or indeterminate (via
:ref:\`set_indeterminate()\<class_TreeItem_method_set_indeterminate\>\`).
The checkbox can\'t be clicked unless the cell is editable.

:ref:\`TreeCellMode\<enum_TreeItem_TreeCellMode\>\` **CELL_MODE_RANGE**
= `2`{.docutils .literal}

Cell shows a numeric range. When editable, it can be edited using a
range slider. Use
:ref:\`set_range()\<class_TreeItem_method_set_range\>\` to set the value
and
:ref:\`set_range_config()\<class_TreeItem_method_set_range_config\>\` to
configure the range.

This cell can also be used in a text dropdown mode when you assign a
text with :ref:\`set_text()\<class_TreeItem_method_set_text\>\`.
Separate options with a comma, e.g.
`"Option1,Option2,Option3"`{.docutils .literal}.

:ref:\`TreeCellMode\<enum_TreeItem_TreeCellMode\>\` **CELL_MODE_ICON** =
`3`{.docutils .literal}

Cell shows an icon. It can\'t be edited nor display text. The icon is
always centered within the cell.

:ref:\`TreeCellMode\<enum_TreeItem_TreeCellMode\>\` **CELL_MODE_CUSTOM**
= `4`{.docutils .literal}

Cell shows as a clickable button. It will display an arrow similar to
:ref:\`OptionButton\<class_OptionButton\>\`, but doesn\'t feature a
dropdown (for that you can use
:ref:\`CELL_MODE_RANGE\<class_TreeItem_constant_CELL_MODE_RANGE\>\`).
Clicking the button emits the
:ref:\`Tree.item_edited\<class_Tree_signal_item_edited\>\` signal. The
button is flat by default, you can use
:ref:\`set_custom_as_button()\<class_TreeItem_method_set_custom_as_button\>\`
to display it with a :ref:\`StyleBox\<class_StyleBox\>\`.

This mode also supports custom drawing using
:ref:\`set_custom_draw_callback()\<class_TreeItem_method_set_custom_draw_callback\>\`.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **collapsed**
:ref:\`🔗\<class_TreeItem_property_collapsed\>\`

- \|void\| **set_collapsed**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_collapsed**()

If `true`{.docutils .literal}, the TreeItem is collapsed.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **custom_minimum_height**
:ref:\`🔗\<class_TreeItem_property_custom_minimum_height\>\`

- \|void\| **set_custom_minimum_height**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_custom_minimum_height**()

The custom minimum height.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **disable_folding**
:ref:\`🔗\<class_TreeItem_property_disable_folding\>\`

- \|void\| **set_disable_folding**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_folding_disabled**()

If `true`{.docutils .literal}, folding is disabled for this TreeItem.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **visible**
:ref:\`🔗\<class_TreeItem_property_visible\>\`

- \|void\| **set_visible**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_visible**()

If `true`{.docutils .literal}, the **TreeItem** is visible (default).

Note that if a **TreeItem** is set to not be visible, none of its
children will be visible either.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_button**(column: :ref:\`int\<class_int\>\`, button:
:ref:\`Texture2D\<class_Texture2D\>\`, id: :ref:\`int\<class_int\>\` =
-1, disabled: :ref:\`bool\<class_bool\>\` = false, tooltip_text:
:ref:\`String\<class_String\>\` = \"\", description:
:ref:\`String\<class_String\>\` = \"\")
:ref:\`🔗\<class_TreeItem_method_add_button\>\`

Adds a button with :ref:\`Texture2D\<class_Texture2D\>\`
`button`{.docutils .literal} to the end of the cell at column
`column`{.docutils .literal}. The `id`{.docutils .literal} is used to
identify the button in the according
:ref:\`Tree.button_clicked\<class_Tree_signal_button_clicked\>\` signal
and can be different from the buttons index. If not specified, the next
available index is used, which may be retrieved by calling
:ref:\`get_button_count()\<class_TreeItem_method_get_button_count\>\`
immediately before this method. Optionally, the button can be
`disabled`{.docutils .literal} and have a `tooltip_text`{.docutils
.literal}. `description`{.docutils .literal} is used as the button
description for assistive apps.

------------------------------------------------------------------------

\|void\| **add_child**(child: :ref:\`TreeItem\<class_TreeItem\>\`)
:ref:\`🔗\<class_TreeItem_method_add_child\>\`

Adds a previously unparented **TreeItem** as a direct child of this one.
The `child`{.docutils .literal} item must not be a part of any
:ref:\`Tree\<class_Tree\>\` or parented to any **TreeItem**. See also
:ref:\`remove_child()\<class_TreeItem_method_remove_child\>\`.

------------------------------------------------------------------------

\|void\| **call_recursive**(method:
:ref:\`StringName\<class_StringName\>\`, \...) \|vararg\|
:ref:\`🔗\<class_TreeItem_method_call_recursive\>\`

Calls the `method`{.docutils .literal} on the actual TreeItem and its
children recursively. Pass parameters as a comma separated list.

------------------------------------------------------------------------

\|void\| **clear_buttons**()
:ref:\`🔗\<class_TreeItem_method_clear_buttons\>\`

Removes all buttons from all columns of this item.

------------------------------------------------------------------------

\|void\| **clear_custom_bg_color**(column: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TreeItem_method_clear_custom_bg_color\>\`

Resets the background color for the given column to default.

------------------------------------------------------------------------

\|void\| **clear_custom_color**(column: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TreeItem_method_clear_custom_color\>\`

Resets the color for the given column to default.

------------------------------------------------------------------------

:ref:\`TreeItem\<class_TreeItem\>\` **create_child**(index:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_TreeItem_method_create_child\>\`

Creates an item and adds it as a child.

The new item will be inserted as position `index`{.docutils .literal}
(the default value [`-1`{.docutils .literal}](.pre) means the last
position), or it will be the last child if `index`{.docutils .literal}
is higher than the child count.

------------------------------------------------------------------------

\|void\| **deselect**(column: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TreeItem_method_deselect\>\`

Deselects the given column.

------------------------------------------------------------------------

\|void\| **erase_button**(column: :ref:\`int\<class_int\>\`,
button_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TreeItem_method_erase_button\>\`

Removes the button at index `button_index`{.docutils .literal} in column
`column`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`
**get_auto_translate_mode**(column: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_auto_translate_mode\>\`

Returns the column\'s auto translate mode.

------------------------------------------------------------------------

:ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\`
**get_autowrap_mode**(column: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_autowrap_mode\>\`

Returns the text autowrap mode in the given `column`{.docutils
.literal}. By default it is
:ref:\`TextServer.AUTOWRAP_OFF\<class_TextServer_constant_AUTOWRAP_OFF\>\`.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_button**(column:
:ref:\`int\<class_int\>\`, button_index: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_TreeItem_method_get_button\>\`

Returns the :ref:\`Texture2D\<class_Texture2D\>\` of the button at index
`button_index`{.docutils .literal} in column `column`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_button_by_id**(column:
:ref:\`int\<class_int\>\`, id: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_button_by_id\>\`

Returns the button index if there is a button with ID `id`{.docutils
.literal} in column `column`{.docutils .literal}, otherwise returns -1.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_button_color**(column:
:ref:\`int\<class_int\>\`, id: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_button_color\>\`

Returns the color of the button with ID `id`{.docutils .literal} in
column `column`{.docutils .literal}. If the specified button does not
exist, returns :ref:\`Color.BLACK\<class_Color_constant_BLACK\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_button_count**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_button_count\>\`

Returns the number of buttons in column `column`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_button_id**(column:
:ref:\`int\<class_int\>\`, button_index: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_TreeItem_method_get_button_id\>\`

Returns the ID for the button at index `button_index`{.docutils
.literal} in column `column`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_button_tooltip_text**(column:
:ref:\`int\<class_int\>\`, button_index: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_TreeItem_method_get_button_tooltip_text\>\`

Returns the tooltip text for the button at index
`button_index`{.docutils .literal} in column `column`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`TreeCellMode\<enum_TreeItem_TreeCellMode\>\`
**get_cell_mode**(column: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_cell_mode\>\`

Returns the column\'s cell mode.

------------------------------------------------------------------------

:ref:\`TreeItem\<class_TreeItem\>\` **get_child**(index:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TreeItem_method_get_child\>\`

Returns a child item by its `index`{.docutils .literal} (see
:ref:\`get_child_count()\<class_TreeItem_method_get_child_count\>\`).
This method is often used for iterating all children of an item.

Negative indices access the children from the last one.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_child_count**()
:ref:\`🔗\<class_TreeItem_method_get_child_count\>\`

Returns the number of child items.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`TreeItem\<class_TreeItem\>\`\]
**get_children**() :ref:\`🔗\<class_TreeItem_method_get_children\>\`

Returns an array of references to the item\'s children.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_custom_bg_color**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_custom_bg_color\>\`

Returns the custom background color of column `column`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_custom_color**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_custom_color\>\`

Returns the custom color of column `column`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Callable\<class_Callable\>\` **get_custom_draw_callback**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_custom_draw_callback\>\`

Returns the custom callback of column `column`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Font\<class_Font\>\` **get_custom_font**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_custom_font\>\`

Returns custom font used to draw text in the column `column`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_custom_font_size**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_custom_font_size\>\`

Returns custom font size used to draw text in the column
`column`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **get_custom_stylebox**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_custom_stylebox\>\`

Returns the given column\'s custom :ref:\`StyleBox\<class_StyleBox\>\`
used to draw the background.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_description**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_description\>\`

Returns the given column\'s description for assistive apps.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_expand_right**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_expand_right\>\`

Returns `true`{.docutils .literal} if `expand_right`{.docutils .literal}
is set.

------------------------------------------------------------------------

:ref:\`TreeItem\<class_TreeItem\>\` **get_first_child**() \|const\|
:ref:\`🔗\<class_TreeItem_method_get_first_child\>\`

Returns the TreeItem\'s first child.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_icon**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_icon\>\`

Returns the given column\'s icon :ref:\`Texture2D\<class_Texture2D\>\`.
Error if no icon is set.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_icon_max_width**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_icon_max_width\>\`

Returns the maximum allowed width of the icon in the given
`column`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_icon_modulate**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_icon_modulate\>\`

Returns the :ref:\`Color\<class_Color\>\` modulating the column\'s icon.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_icon_overlay**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_icon_overlay\>\`

Returns the given column\'s icon overlay
:ref:\`Texture2D\<class_Texture2D\>\`.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **get_icon_region**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_icon_region\>\`

Returns the icon :ref:\`Texture2D\<class_Texture2D\>\` region as
:ref:\`Rect2\<class_Rect2\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_index**()
:ref:\`🔗\<class_TreeItem_method_get_index\>\`

Returns the node\'s order in the tree. For example, if called on the
first child item the position is `0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_language**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_language\>\`

Returns item\'s text language code.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_metadata**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_metadata\>\`

Returns the metadata value that was set for the given column using
:ref:\`set_metadata()\<class_TreeItem_method_set_metadata\>\`.

------------------------------------------------------------------------

:ref:\`TreeItem\<class_TreeItem\>\` **get_next**() \|const\|
:ref:\`🔗\<class_TreeItem_method_get_next\>\`

Returns the next sibling TreeItem in the tree or a `null`{.docutils
.literal} object if there is none.

------------------------------------------------------------------------

:ref:\`TreeItem\<class_TreeItem\>\` **get_next_in_tree**(wrap:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_TreeItem_method_get_next_in_tree\>\`

Returns the next TreeItem in the tree (in the context of a depth-first
search) or a `null`{.docutils .literal} object if there is none.

If `wrap`{.docutils .literal} is enabled, the method will wrap around to
the first element in the tree when called on the last element, otherwise
it returns `null`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`TreeItem\<class_TreeItem\>\` **get_next_visible**(wrap:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_TreeItem_method_get_next_visible\>\`

Returns the next visible TreeItem in the tree (in the context of a
depth-first search) or a `null`{.docutils .literal} object if there is
none.

If `wrap`{.docutils .literal} is enabled, the method will wrap around to
the first visible element in the tree when called on the last visible
element, otherwise it returns `null`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`TreeItem\<class_TreeItem\>\` **get_parent**() \|const\|
:ref:\`🔗\<class_TreeItem_method_get_parent\>\`

Returns the parent TreeItem or a `null`{.docutils .literal} object if
there is none.

------------------------------------------------------------------------

:ref:\`TreeItem\<class_TreeItem\>\` **get_prev**()
:ref:\`🔗\<class_TreeItem_method_get_prev\>\`

Returns the previous sibling TreeItem in the tree or a `null`{.docutils
.literal} object if there is none.

------------------------------------------------------------------------

:ref:\`TreeItem\<class_TreeItem\>\` **get_prev_in_tree**(wrap:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_TreeItem_method_get_prev_in_tree\>\`

Returns the previous TreeItem in the tree (in the context of a
depth-first search) or a `null`{.docutils .literal} object if there is
none.

If `wrap`{.docutils .literal} is enabled, the method will wrap around to
the last element in the tree when called on the first visible element,
otherwise it returns `null`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`TreeItem\<class_TreeItem\>\` **get_prev_visible**(wrap:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_TreeItem_method_get_prev_visible\>\`

Returns the previous visible sibling TreeItem in the tree (in the
context of a depth-first search) or a `null`{.docutils .literal} object
if there is none.

If `wrap`{.docutils .literal} is enabled, the method will wrap around to
the last visible element in the tree when called on the first visible
element, otherwise it returns `null`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_range**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_range\>\`

Returns the value of a
:ref:\`CELL_MODE_RANGE\<class_TreeItem_constant_CELL_MODE_RANGE\>\`
column.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **get_range_config**(column:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TreeItem_method_get_range_config\>\`

Returns a dictionary containing the range parameters for a given column.
The keys are \"min\", \"max\", \"step\", and \"expr\".

------------------------------------------------------------------------

:ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`
**get_structured_text_bidi_override**(column: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_TreeItem_method_get_structured_text_bidi_override\>\`

Returns the BiDi algorithm override set for this cell.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`
**get_structured_text_bidi_override_options**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_structured_text_bidi_override_options\>\`

Returns the additional BiDi options set for this cell.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_suffix**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_suffix\>\`

Gets the suffix string shown after the column value.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_text**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_text\>\`

Returns the given column\'s text.

------------------------------------------------------------------------

:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
**get_text_alignment**(column: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_text_alignment\>\`

Returns the given column\'s text alignment.

------------------------------------------------------------------------

:ref:\`TextDirection\<enum_Control_TextDirection\>\`
**get_text_direction**(column: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_text_direction\>\`

Returns item\'s text base writing direction.

------------------------------------------------------------------------

:ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`
**get_text_overrun_behavior**(column: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_TreeItem_method_get_text_overrun_behavior\>\`

Returns the clipping behavior when the text exceeds the item\'s bounding
rectangle in the given `column`{.docutils .literal}. By default it is
:ref:\`TextServer.OVERRUN_TRIM_ELLIPSIS\<class_TextServer_constant_OVERRUN_TRIM_ELLIPSIS\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_tooltip_text**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_get_tooltip_text\>\`

Returns the given column\'s tooltip text.

------------------------------------------------------------------------

:ref:\`Tree\<class_Tree\>\` **get_tree**() \|const\|
:ref:\`🔗\<class_TreeItem_method_get_tree\>\`

Returns the :ref:\`Tree\<class_Tree\>\` that owns this TreeItem.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_any_collapsed**(only_visible:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_TreeItem_method_is_any_collapsed\>\`

Returns `true`{.docutils .literal} if this **TreeItem**, or any of its
descendants, is collapsed.

If `only_visible`{.docutils .literal} is `true`{.docutils .literal} it
ignores non-visible **TreeItem**s.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_button_disabled**(column:
:ref:\`int\<class_int\>\`, button_index: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_TreeItem_method_is_button_disabled\>\`

Returns `true`{.docutils .literal} if the button at index
`button_index`{.docutils .literal} for the given `column`{.docutils
.literal} is disabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_checked**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_is_checked\>\`

Returns `true`{.docutils .literal} if the given `column`{.docutils
.literal} is checked.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_custom_set_as_button**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_is_custom_set_as_button\>\`

Returns `true`{.docutils .literal} if the cell was made into a button
with
:ref:\`set_custom_as_button()\<class_TreeItem_method_set_custom_as_button\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_edit_multiline**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_is_edit_multiline\>\`

Returns `true`{.docutils .literal} if the given `column`{.docutils
.literal} is multiline editable.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_editable**(column:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TreeItem_method_is_editable\>\`

Returns `true`{.docutils .literal} if the given `column`{.docutils
.literal} is editable.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_indeterminate**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_is_indeterminate\>\`

Returns `true`{.docutils .literal} if the given `column`{.docutils
.literal} is indeterminate.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_selectable**(column:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TreeItem_method_is_selectable\>\`

Returns `true`{.docutils .literal} if the given `column`{.docutils
.literal} is selectable.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_selected**(column:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TreeItem_method_is_selected\>\`

Returns `true`{.docutils .literal} if the given `column`{.docutils
.literal} is selected.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_visible_in_tree**() \|const\|
:ref:\`🔗\<class_TreeItem_method_is_visible_in_tree\>\`

Returns `true`{.docutils .literal} if
:ref:\`visible\<class_TreeItem_property_visible\>\` is `true`{.docutils
.literal} and all its ancestors are also visible.

------------------------------------------------------------------------

\|void\| **move_after**(item: :ref:\`TreeItem\<class_TreeItem\>\`)
:ref:\`🔗\<class_TreeItem_method_move_after\>\`

Moves this TreeItem right after the given `item`{.docutils .literal}.

**Note:** You can\'t move to the root or move the root.

------------------------------------------------------------------------

\|void\| **move_before**(item: :ref:\`TreeItem\<class_TreeItem\>\`)
:ref:\`🔗\<class_TreeItem_method_move_before\>\`

Moves this TreeItem right before the given `item`{.docutils .literal}.

**Note:** You can\'t move to the root or move the root.

------------------------------------------------------------------------

\|void\| **propagate_check**(column: :ref:\`int\<class_int\>\`,
emit_signal: :ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_TreeItem_method_propagate_check\>\`

Propagates this item\'s checked status to its children and parents for
the given `column`{.docutils .literal}. It is possible to process the
items affected by this method call by connecting to
:ref:\`Tree.check_propagated_to_item\<class_Tree_signal_check_propagated_to_item\>\`.
The order that the items affected will be processed is as follows: the
item invoking this method, children of that item, and finally parents of
that item. If `emit_signal`{.docutils .literal} is `false`{.docutils
.literal}, then
:ref:\`Tree.check_propagated_to_item\<class_Tree_signal_check_propagated_to_item\>\`
will not be emitted.

------------------------------------------------------------------------

\|void\| **remove_child**(child: :ref:\`TreeItem\<class_TreeItem\>\`)
:ref:\`🔗\<class_TreeItem_method_remove_child\>\`

Removes the given child **TreeItem** and all its children from the
:ref:\`Tree\<class_Tree\>\`. Note that it doesn\'t free the item from
memory, so it can be reused later (see
:ref:\`add_child()\<class_TreeItem_method_add_child\>\`). To completely
remove a **TreeItem** use
:ref:\`Object.free()\<class_Object_method_free\>\`.

**Note:** If you want to move a child from one
:ref:\`Tree\<class_Tree\>\` to another, then instead of removing and
adding it manually you can use
:ref:\`move_before()\<class_TreeItem_method_move_before\>\` or
:ref:\`move_after()\<class_TreeItem_method_move_after\>\`.

------------------------------------------------------------------------

\|void\| **select**(column: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TreeItem_method_select\>\`

Selects the given `column`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_auto_translate_mode**(column: :ref:\`int\<class_int\>\`,
mode: :ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`)
:ref:\`🔗\<class_TreeItem_method_set_auto_translate_mode\>\`

Sets the given column\'s auto translate mode to `mode`{.docutils
.literal}.

All columns use
:ref:\`Node.AUTO_TRANSLATE_MODE_INHERIT\<class_Node_constant_AUTO_TRANSLATE_MODE_INHERIT\>\`
by default, which uses the same auto translate mode as the
:ref:\`Tree\<class_Tree\>\` itself.

------------------------------------------------------------------------

\|void\| **set_autowrap_mode**(column: :ref:\`int\<class_int\>\`,
autowrap_mode: :ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\`)
:ref:\`🔗\<class_TreeItem_method_set_autowrap_mode\>\`

Sets the autowrap mode in the given `column`{.docutils .literal}. If set
to something other than
:ref:\`TextServer.AUTOWRAP_OFF\<class_TextServer_constant_AUTOWRAP_OFF\>\`,
the text gets wrapped inside the cell\'s bounding rectangle.

------------------------------------------------------------------------

\|void\| **set_button**(column: :ref:\`int\<class_int\>\`, button_index:
:ref:\`int\<class_int\>\`, button:
:ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_TreeItem_method_set_button\>\`

Sets the given column\'s button :ref:\`Texture2D\<class_Texture2D\>\` at
index `button_index`{.docutils .literal} to `button`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **set_button_color**(column: :ref:\`int\<class_int\>\`,
button_index: :ref:\`int\<class_int\>\`, color:
:ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_TreeItem_method_set_button_color\>\`

Sets the given column\'s button color at index `button_index`{.docutils
.literal} to `color`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_button_description**(column: :ref:\`int\<class_int\>\`,
button_index: :ref:\`int\<class_int\>\`, description:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TreeItem_method_set_button_description\>\`

Sets the given column\'s button description at index
`button_index`{.docutils .literal} for assistive apps.

------------------------------------------------------------------------

\|void\| **set_button_disabled**(column: :ref:\`int\<class_int\>\`,
button_index: :ref:\`int\<class_int\>\`, disabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TreeItem_method_set_button_disabled\>\`

If `true`{.docutils .literal}, disables the button at index
`button_index`{.docutils .literal} in the given `column`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **set_button_tooltip_text**(column: :ref:\`int\<class_int\>\`,
button_index: :ref:\`int\<class_int\>\`, tooltip:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TreeItem_method_set_button_tooltip_text\>\`

Sets the tooltip text for the button at index `button_index`{.docutils
.literal} in the given `column`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_cell_mode**(column: :ref:\`int\<class_int\>\`, mode:
:ref:\`TreeCellMode\<enum_TreeItem_TreeCellMode\>\`)
:ref:\`🔗\<class_TreeItem_method_set_cell_mode\>\`

Sets the given column\'s cell mode to `mode`{.docutils .literal}. This
determines how the cell is displayed and edited.

------------------------------------------------------------------------

\|void\| **set_checked**(column: :ref:\`int\<class_int\>\`, checked:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TreeItem_method_set_checked\>\`

If `checked`{.docutils .literal} is `true`{.docutils .literal}, the
given `column`{.docutils .literal} is checked. Clears column\'s
indeterminate status.

------------------------------------------------------------------------

\|void\| **set_collapsed_recursive**(enable:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TreeItem_method_set_collapsed_recursive\>\`

Collapses or uncollapses this **TreeItem** and all the descendants of
this item.

------------------------------------------------------------------------

\|void\| **set_custom_as_button**(column: :ref:\`int\<class_int\>\`,
enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TreeItem_method_set_custom_as_button\>\`

Makes a cell with
:ref:\`CELL_MODE_CUSTOM\<class_TreeItem_constant_CELL_MODE_CUSTOM\>\`
display as a non-flat button with a :ref:\`StyleBox\<class_StyleBox\>\`.

------------------------------------------------------------------------

\|void\| **set_custom_bg_color**(column: :ref:\`int\<class_int\>\`,
color: :ref:\`Color\<class_Color\>\`, just_outline:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_TreeItem_method_set_custom_bg_color\>\`

Sets the given column\'s custom background color and whether to just use
it as an outline.

**Note:** If a custom :ref:\`StyleBox\<class_StyleBox\>\` is set, the
background color will be drawn behind it.

------------------------------------------------------------------------

\|void\| **set_custom_color**(column: :ref:\`int\<class_int\>\`, color:
:ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_TreeItem_method_set_custom_color\>\`

Sets the given column\'s custom color.

------------------------------------------------------------------------

\|void\| **set_custom_draw**(column: :ref:\`int\<class_int\>\`, object:
:ref:\`Object\<class_Object\>\`, callback:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_TreeItem_method_set_custom_draw\>\`

**Deprecated:** Use
:ref:\`set_custom_draw_callback()\<class_TreeItem_method_set_custom_draw_callback\>\`
instead.

Sets the given column\'s custom draw callback to the
`callback`{.docutils .literal} method on `object`{.docutils .literal}.

The method named `callback`{.docutils .literal} should accept two
arguments: the **TreeItem** that is drawn and its position and size as a
:ref:\`Rect2\<class_Rect2\>\`.

------------------------------------------------------------------------

\|void\| **set_custom_draw_callback**(column: :ref:\`int\<class_int\>\`,
callback: :ref:\`Callable\<class_Callable\>\`)
:ref:\`🔗\<class_TreeItem_method_set_custom_draw_callback\>\`

Sets the given column\'s custom draw callback. Use an empty
:ref:\`Callable\<class_Callable\>\` (`Callable()`{.docutils .literal})
to clear the custom callback. The cell has to be in
:ref:\`CELL_MODE_CUSTOM\<class_TreeItem_constant_CELL_MODE_CUSTOM\>\` to
use this feature.

The `callback`{.docutils .literal} should accept two arguments: the
**TreeItem** that is drawn and its position and size as a
:ref:\`Rect2\<class_Rect2\>\`.

------------------------------------------------------------------------

\|void\| **set_custom_font**(column: :ref:\`int\<class_int\>\`, font:
:ref:\`Font\<class_Font\>\`)
:ref:\`🔗\<class_TreeItem_method_set_custom_font\>\`

Sets custom font used to draw text in the given `column`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **set_custom_font_size**(column: :ref:\`int\<class_int\>\`,
font_size: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TreeItem_method_set_custom_font_size\>\`

Sets custom font size used to draw text in the given `column`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **set_custom_stylebox**(column: :ref:\`int\<class_int\>\`,
stylebox: :ref:\`StyleBox\<class_StyleBox\>\`)
:ref:\`🔗\<class_TreeItem_method_set_custom_stylebox\>\`

Sets the given column\'s custom :ref:\`StyleBox\<class_StyleBox\>\` used
to draw the background.

**Note:** If a custom background color is set, the
:ref:\`StyleBox\<class_StyleBox\>\` will be drawn in front of it.

------------------------------------------------------------------------

\|void\| **set_description**(column: :ref:\`int\<class_int\>\`,
description: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TreeItem_method_set_description\>\`

Sets the given column\'s description for assistive apps.

------------------------------------------------------------------------

\|void\| **set_edit_multiline**(column: :ref:\`int\<class_int\>\`,
multiline: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TreeItem_method_set_edit_multiline\>\`

If `multiline`{.docutils .literal} is `true`{.docutils .literal}, the
given `column`{.docutils .literal} is multiline editable.

**Note:** This option only affects the type of control
(:ref:\`LineEdit\<class_LineEdit\>\` or
:ref:\`TextEdit\<class_TextEdit\>\`) that appears when editing the
column. You can set multiline values with
:ref:\`set_text()\<class_TreeItem_method_set_text\>\` even if the column
is not multiline editable.

------------------------------------------------------------------------

\|void\| **set_editable**(column: :ref:\`int\<class_int\>\`, enabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TreeItem_method_set_editable\>\`

If `enabled`{.docutils .literal} is `true`{.docutils .literal}, the
given `column`{.docutils .literal} is editable.

------------------------------------------------------------------------

\|void\| **set_expand_right**(column: :ref:\`int\<class_int\>\`, enable:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TreeItem_method_set_expand_right\>\`

If `enable`{.docutils .literal} is `true`{.docutils .literal}, the given
`column`{.docutils .literal} is expanded to the right.

------------------------------------------------------------------------

\|void\| **set_icon**(column: :ref:\`int\<class_int\>\`, texture:
:ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_TreeItem_method_set_icon\>\`

Sets the given cell\'s icon :ref:\`Texture2D\<class_Texture2D\>\`. If
the cell is in
:ref:\`CELL_MODE_ICON\<class_TreeItem_constant_CELL_MODE_ICON\>\` mode,
the icon is displayed in the center of the cell. Otherwise, the icon is
displayed before the cell\'s text.
:ref:\`CELL_MODE_RANGE\<class_TreeItem_constant_CELL_MODE_RANGE\>\` does
not display an icon.

------------------------------------------------------------------------

\|void\| **set_icon_max_width**(column: :ref:\`int\<class_int\>\`,
width: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TreeItem_method_set_icon_max_width\>\`

Sets the maximum allowed width of the icon in the given
`column`{.docutils .literal}. This limit is applied on top of the
default size of the icon and on top of
:ref:\`Tree.icon_max_width\<class_Tree_theme_constant_icon_max_width\>\`.
The height is adjusted according to the icon\'s ratio.

------------------------------------------------------------------------

\|void\| **set_icon_modulate**(column: :ref:\`int\<class_int\>\`,
modulate: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_TreeItem_method_set_icon_modulate\>\`

Modulates the given column\'s icon with `modulate`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_icon_overlay**(column: :ref:\`int\<class_int\>\`,
texture: :ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_TreeItem_method_set_icon_overlay\>\`

Sets the given cell\'s icon overlay
:ref:\`Texture2D\<class_Texture2D\>\`. The cell has to be in
:ref:\`CELL_MODE_ICON\<class_TreeItem_constant_CELL_MODE_ICON\>\` mode,
and icon has to be set. Overlay is drawn on top of icon, in the bottom
left corner.

------------------------------------------------------------------------

\|void\| **set_icon_region**(column: :ref:\`int\<class_int\>\`, region:
:ref:\`Rect2\<class_Rect2\>\`)
:ref:\`🔗\<class_TreeItem_method_set_icon_region\>\`

Sets the given column\'s icon\'s texture region.

------------------------------------------------------------------------

\|void\| **set_indeterminate**(column: :ref:\`int\<class_int\>\`,
indeterminate: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TreeItem_method_set_indeterminate\>\`

If `indeterminate`{.docutils .literal} is `true`{.docutils .literal},
the given `column`{.docutils .literal} is marked indeterminate.

**Note:** If set `true`{.docutils .literal} from `false`{.docutils
.literal}, then column is cleared of checked status.

------------------------------------------------------------------------

\|void\| **set_language**(column: :ref:\`int\<class_int\>\`, language:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TreeItem_method_set_language\>\`

Sets the language code of the given `column`{.docutils .literal}\'s text
to `language`{.docutils .literal}. This is used for line-breaking and
text shaping algorithms. If `language`{.docutils .literal} is empty, the
current locale is used.

------------------------------------------------------------------------

\|void\| **set_metadata**(column: :ref:\`int\<class_int\>\`, meta:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_TreeItem_method_set_metadata\>\`

Sets the metadata value for the given column, which can be retrieved
later using
:ref:\`get_metadata()\<class_TreeItem_method_get_metadata\>\`. This can
be used, for example, to store a reference to the original data.

------------------------------------------------------------------------

\|void\| **set_range**(column: :ref:\`int\<class_int\>\`, value:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_TreeItem_method_set_range\>\`

Sets the value of a
:ref:\`CELL_MODE_RANGE\<class_TreeItem_constant_CELL_MODE_RANGE\>\`
column.

------------------------------------------------------------------------

\|void\| **set_range_config**(column: :ref:\`int\<class_int\>\`, min:
:ref:\`float\<class_float\>\`, max: :ref:\`float\<class_float\>\`, step:
:ref:\`float\<class_float\>\`, expr: :ref:\`bool\<class_bool\>\` =
false) :ref:\`🔗\<class_TreeItem_method_set_range_config\>\`

Sets the range of accepted values for a column. The column must be in
the :ref:\`CELL_MODE_RANGE\<class_TreeItem_constant_CELL_MODE_RANGE\>\`
mode.

If `expr`{.docutils .literal} is `true`{.docutils .literal}, the edit
mode slider will use an exponential scale as with
:ref:\`Range.exp_edit\<class_Range_property_exp_edit\>\`.

------------------------------------------------------------------------

\|void\| **set_selectable**(column: :ref:\`int\<class_int\>\`,
selectable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TreeItem_method_set_selectable\>\`

If `selectable`{.docutils .literal} is `true`{.docutils .literal}, the
given `column`{.docutils .literal} is selectable.

------------------------------------------------------------------------

\|void\| **set_structured_text_bidi_override**(column:
:ref:\`int\<class_int\>\`, parser:
:ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`)
:ref:\`🔗\<class_TreeItem_method_set_structured_text_bidi_override\>\`

Set BiDi algorithm override for the structured text. Has effect for
cells that display text.

------------------------------------------------------------------------

\|void\| **set_structured_text_bidi_override_options**(column:
:ref:\`int\<class_int\>\`, args: :ref:\`Array\<class_Array\>\`)
:ref:\`🔗\<class_TreeItem_method_set_structured_text_bidi_override_options\>\`

Set additional options for BiDi override. Has effect for cells that
display text.

------------------------------------------------------------------------

\|void\| **set_suffix**(column: :ref:\`int\<class_int\>\`, text:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TreeItem_method_set_suffix\>\`

Sets a string to be shown after a column\'s value (for example, a unit
abbreviation).

------------------------------------------------------------------------

\|void\| **set_text**(column: :ref:\`int\<class_int\>\`, text:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TreeItem_method_set_text\>\`

Sets the given column\'s text value.

------------------------------------------------------------------------

\|void\| **set_text_alignment**(column: :ref:\`int\<class_int\>\`,
text_alignment:
:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`)
:ref:\`🔗\<class_TreeItem_method_set_text_alignment\>\`

Sets the given column\'s text alignment to `text_alignment`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **set_text_direction**(column: :ref:\`int\<class_int\>\`,
direction: :ref:\`TextDirection\<enum_Control_TextDirection\>\`)
:ref:\`🔗\<class_TreeItem_method_set_text_direction\>\`

Sets item\'s text base writing direction.

------------------------------------------------------------------------

\|void\| **set_text_overrun_behavior**(column:
:ref:\`int\<class_int\>\`, overrun_behavior:
:ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`)
:ref:\`🔗\<class_TreeItem_method_set_text_overrun_behavior\>\`

Sets the clipping behavior when the text exceeds the item\'s bounding
rectangle in the given `column`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_tooltip_text**(column: :ref:\`int\<class_int\>\`,
tooltip: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TreeItem_method_set_tooltip_text\>\`

Sets the given column\'s tooltip text.

------------------------------------------------------------------------

\|void\| **uncollapse_tree**()
:ref:\`🔗\<class_TreeItem_method_uncollapse_tree\>\`

Uncollapses all **TreeItem**s necessary to reveal this **TreeItem**,
i.e. all ancestor **TreeItem**s.
:::
:::::::::
::::::::::
