::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#itemlist .section}
[]{#class-itemlist}

# ItemList

**Inherits:** :ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A vertical list of selectable items with one or multiple columns.

::: {#description .classref-introduction-group .section}
## Description

This control provides a vertical list of selectable items that may be in
a single or in multiple columns, with each item having options for text
and an icon. Tooltips are supported and may be different for every item
in the list.

Selectable items in the list may be selected or deselected and multiple
selection may be enabled. Selection with right mouse button may also be
enabled to allow use of popup context menus. Items may also be
\"activated\" by double-clicking them or by pressing :kbd:\`Enter\`.

Item text only supports single-line strings. Newline characters (e.g.
`\n`{.docutils .literal}) in the string won\'t produce a newline. Text
wrapping is enabled in
:ref:\`ICON_MODE_TOP\<class_ItemList_constant_ICON_MODE_TOP\>\` mode,
but the column\'s width is adjusted to fully fit its content by default.
You need to set
:ref:\`fixed_column_width\<class_ItemList_property_fixed_column_width\>\`
greater than zero to wrap the text.

All `set_*`{.docutils .literal} methods allow negative item indices,
i.e. [`-1`{.docutils .literal}](.pre) to access the last item,
[`-2`{.docutils .literal}](.pre) to select the second-to-last item, and
so on.

**Incremental search:** Like :ref:\`PopupMenu\<class_PopupMenu\>\` and
:ref:\`Tree\<class_Tree\>\`, **ItemList** supports searching within the
list while the control is focused. Press a key that matches the first
letter of an item\'s name to select the first item starting with the
given letter. After that point, there are two ways to perform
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

  ------------------------------------------------------------- --------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                                   :ref:\`allow_reselect\<class_ItemList_property_allow_reselect\>\`                 `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                   :ref:\`allow_rmb_select\<class_ItemList_property_allow_rmb_select\>\`             `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                   :ref:\`allow_search\<class_ItemList_property_allow_search\>\`                     `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                   :ref:\`auto_height\<class_ItemList_property_auto_height\>\`                       `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                   :ref:\`auto_width\<class_ItemList_property_auto_width\>\`                         `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                   clip_contents                                                                     `true`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_clip_contents\>\`)
  :ref:\`int\<class_int\>\`                                     :ref:\`fixed_column_width\<class_ItemList_property_fixed_column_width\>\`         `0`{.docutils .literal}
  :ref:\`Vector2i\<class_Vector2i\>\`                           :ref:\`fixed_icon_size\<class_ItemList_property_fixed_icon_size\>\`               `Vector2i(0, 0)`{.docutils .literal}
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`                  focus_mode                                                                        `2`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_focus_mode\>\`)
  :ref:\`IconMode\<enum_ItemList_IconMode\>\`                   :ref:\`icon_mode\<class_ItemList_property_icon_mode\>\`                           `1`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                 :ref:\`icon_scale\<class_ItemList_property_icon_scale\>\`                         `1.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                     :ref:\`item_count\<class_ItemList_property_item_count\>\`                         `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                     :ref:\`max_columns\<class_ItemList_property_max_columns\>\`                       `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                     :ref:\`max_text_lines\<class_ItemList_property_max_text_lines\>\`                 `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                   :ref:\`same_column_width\<class_ItemList_property_same_column_width\>\`           `false`{.docutils .literal}
  :ref:\`ScrollHintMode\<enum_ItemList_ScrollHintMode\>\`       :ref:\`scroll_hint_mode\<class_ItemList_property_scroll_hint_mode\>\`             `0`{.docutils .literal}
  :ref:\`SelectMode\<enum_ItemList_SelectMode\>\`               :ref:\`select_mode\<class_ItemList_property_select_mode\>\`                       `0`{.docutils .literal}
  :ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`   :ref:\`text_overrun_behavior\<class_ItemList_property_text_overrun_behavior\>\`   `3`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                   :ref:\`tile_scroll_hint\<class_ItemList_property_tile_scroll_hint\>\`             `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                   :ref:\`wraparound_items\<class_ItemList_property_wraparound_items\>\`             `true`{.docutils .literal}
  ------------------------------------------------------------- --------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                                   :ref:\`add_icon_item\<class_ItemList_method_add_icon_item\>\`(icon: :ref:\`Texture2D\<class_Texture2D\>\`, selectable: :ref:\`bool\<class_bool\>\` = true)
  :ref:\`int\<class_int\>\`                                   :ref:\`add_item\<class_ItemList_method_add_item\>\`(text: :ref:\`String\<class_String\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\` = null, selectable: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                                                    :ref:\`clear\<class_ItemList_method_clear\>\`()
  \|void\|                                                    :ref:\`deselect\<class_ItemList_method_deselect\>\`(idx: :ref:\`int\<class_int\>\`)
  \|void\|                                                    :ref:\`deselect_all\<class_ItemList_method_deselect_all\>\`()
  \|void\|                                                    :ref:\`ensure_current_is_visible\<class_ItemList_method_ensure_current_is_visible\>\`()
  \|void\|                                                    :ref:\`force_update_list_size\<class_ItemList_method_force_update_list_size\>\`()
  :ref:\`HScrollBar\<class_HScrollBar\>\`                     :ref:\`get_h_scroll_bar\<class_ItemList_method_get_h_scroll_bar\>\`()
  :ref:\`int\<class_int\>\`                                   :ref:\`get_item_at_position\<class_ItemList_method_get_item_at_position\>\`(position: :ref:\`Vector2\<class_Vector2\>\`, exact: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`   :ref:\`get_item_auto_translate_mode\<class_ItemList_method_get_item_auto_translate_mode\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Color\<class_Color\>\`                               :ref:\`get_item_custom_bg_color\<class_ItemList_method_get_item_custom_bg_color\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Color\<class_Color\>\`                               :ref:\`get_item_custom_fg_color\<class_ItemList_method_get_item_custom_fg_color\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`                       :ref:\`get_item_icon\<class_ItemList_method_get_item_icon\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Color\<class_Color\>\`                               :ref:\`get_item_icon_modulate\<class_ItemList_method_get_item_icon_modulate\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Rect2\<class_Rect2\>\`                               :ref:\`get_item_icon_region\<class_ItemList_method_get_item_icon_region\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                             :ref:\`get_item_language\<class_ItemList_method_get_item_language\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                           :ref:\`get_item_metadata\<class_ItemList_method_get_item_metadata\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Rect2\<class_Rect2\>\`                               :ref:\`get_item_rect\<class_ItemList_method_get_item_rect\>\`(idx: :ref:\`int\<class_int\>\`, expand: :ref:\`bool\<class_bool\>\` = true) \|const\|
  :ref:\`String\<class_String\>\`                             :ref:\`get_item_text\<class_ItemList_method_get_item_text\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`TextDirection\<enum_Control_TextDirection\>\`        :ref:\`get_item_text_direction\<class_ItemList_method_get_item_text_direction\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                             :ref:\`get_item_tooltip\<class_ItemList_method_get_item_tooltip\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`         :ref:\`get_selected_items\<class_ItemList_method_get_selected_items\>\`()
  :ref:\`VScrollBar\<class_VScrollBar\>\`                     :ref:\`get_v_scroll_bar\<class_ItemList_method_get_v_scroll_bar\>\`()
  :ref:\`bool\<class_bool\>\`                                 :ref:\`is_anything_selected\<class_ItemList_method_is_anything_selected\>\`()
  :ref:\`bool\<class_bool\>\`                                 :ref:\`is_item_disabled\<class_ItemList_method_is_item_disabled\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                 :ref:\`is_item_icon_transposed\<class_ItemList_method_is_item_icon_transposed\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                 :ref:\`is_item_selectable\<class_ItemList_method_is_item_selectable\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                 :ref:\`is_item_tooltip_enabled\<class_ItemList_method_is_item_tooltip_enabled\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                 :ref:\`is_selected\<class_ItemList_method_is_selected\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                    :ref:\`move_item\<class_ItemList_method_move_item\>\`(from_idx: :ref:\`int\<class_int\>\`, to_idx: :ref:\`int\<class_int\>\`)
  \|void\|                                                    :ref:\`remove_item\<class_ItemList_method_remove_item\>\`(idx: :ref:\`int\<class_int\>\`)
  \|void\|                                                    :ref:\`select\<class_ItemList_method_select\>\`(idx: :ref:\`int\<class_int\>\`, single: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                                                    :ref:\`set_item_auto_translate_mode\<class_ItemList_method_set_item_auto_translate_mode\>\`(idx: :ref:\`int\<class_int\>\`, mode: :ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`)
  \|void\|                                                    :ref:\`set_item_custom_bg_color\<class_ItemList_method_set_item_custom_bg_color\>\`(idx: :ref:\`int\<class_int\>\`, custom_bg_color: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                    :ref:\`set_item_custom_fg_color\<class_ItemList_method_set_item_custom_fg_color\>\`(idx: :ref:\`int\<class_int\>\`, custom_fg_color: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                    :ref:\`set_item_disabled\<class_ItemList_method_set_item_disabled\>\`(idx: :ref:\`int\<class_int\>\`, disabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                    :ref:\`set_item_icon\<class_ItemList_method_set_item_icon\>\`(idx: :ref:\`int\<class_int\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`)
  \|void\|                                                    :ref:\`set_item_icon_modulate\<class_ItemList_method_set_item_icon_modulate\>\`(idx: :ref:\`int\<class_int\>\`, modulate: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                    :ref:\`set_item_icon_region\<class_ItemList_method_set_item_icon_region\>\`(idx: :ref:\`int\<class_int\>\`, rect: :ref:\`Rect2\<class_Rect2\>\`)
  \|void\|                                                    :ref:\`set_item_icon_transposed\<class_ItemList_method_set_item_icon_transposed\>\`(idx: :ref:\`int\<class_int\>\`, transposed: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                    :ref:\`set_item_language\<class_ItemList_method_set_item_language\>\`(idx: :ref:\`int\<class_int\>\`, language: :ref:\`String\<class_String\>\`)
  \|void\|                                                    :ref:\`set_item_metadata\<class_ItemList_method_set_item_metadata\>\`(idx: :ref:\`int\<class_int\>\`, metadata: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                    :ref:\`set_item_selectable\<class_ItemList_method_set_item_selectable\>\`(idx: :ref:\`int\<class_int\>\`, selectable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                    :ref:\`set_item_text\<class_ItemList_method_set_item_text\>\`(idx: :ref:\`int\<class_int\>\`, text: :ref:\`String\<class_String\>\`)
  \|void\|                                                    :ref:\`set_item_text_direction\<class_ItemList_method_set_item_text_direction\>\`(idx: :ref:\`int\<class_int\>\`, direction: :ref:\`TextDirection\<enum_Control_TextDirection\>\`)
  \|void\|                                                    :ref:\`set_item_tooltip\<class_ItemList_method_set_item_tooltip\>\`(idx: :ref:\`int\<class_int\>\`, tooltip: :ref:\`String\<class_String\>\`)
  \|void\|                                                    :ref:\`set_item_tooltip_enabled\<class_ItemList_method_set_item_tooltip_enabled\>\`(idx: :ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                    :ref:\`sort_items_by_text\<class_ItemList_method_sort_items_by_text\>\`()
  ----------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- ------------------------------------------------------------------------------------------------ --------------------------------------------------
  :ref:\`Color\<class_Color\>\`           :ref:\`font_color\<class_ItemList_theme_color_font_color\>\`                                     `Color(0.65, 0.65, 0.65, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_hovered_color\<class_ItemList_theme_color_font_hovered_color\>\`                     `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_hovered_selected_color\<class_ItemList_theme_color_font_hovered_selected_color\>\`   `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_outline_color\<class_ItemList_theme_color_font_outline_color\>\`                     `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_selected_color\<class_ItemList_theme_color_font_selected_color\>\`                   `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`guide_color\<class_ItemList_theme_color_guide_color\>\`                                   `Color(0.7, 0.7, 0.7, 0.25)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`scroll_hint_color\<class_ItemList_theme_color_scroll_hint_color\>\`                       `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`h_separation\<class_ItemList_theme_constant_h_separation\>\`                              `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`icon_margin\<class_ItemList_theme_constant_icon_margin\>\`                                `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`line_separation\<class_ItemList_theme_constant_line_separation\>\`                        `2`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`outline_size\<class_ItemList_theme_constant_outline_size\>\`                              `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`v_separation\<class_ItemList_theme_constant_v_separation\>\`                              `4`{.docutils .literal}
  :ref:\`Font\<class_Font\>\`             :ref:\`font\<class_ItemList_theme_font_font\>\`                                                   
  :ref:\`int\<class_int\>\`               :ref:\`font_size\<class_ItemList_theme_font_size_font_size\>\`                                    
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`scroll_hint\<class_ItemList_theme_icon_scroll_hint\>\`                                     
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`cursor\<class_ItemList_theme_style_cursor\>\`                                              
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`cursor_unfocused\<class_ItemList_theme_style_cursor_unfocused\>\`                          
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`focus\<class_ItemList_theme_style_focus\>\`                                                
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`hovered\<class_ItemList_theme_style_hovered\>\`                                            
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`hovered_selected\<class_ItemList_theme_style_hovered_selected\>\`                          
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`hovered_selected_focus\<class_ItemList_theme_style_hovered_selected_focus\>\`              
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`panel\<class_ItemList_theme_style_panel\>\`                                                
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`selected\<class_ItemList_theme_style_selected\>\`                                          
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`selected_focus\<class_ItemList_theme_style_selected_focus\>\`                              
  --------------------------------------- ------------------------------------------------------------------------------------------------ --------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**empty_clicked**(at_position: :ref:\`Vector2\<class_Vector2\>\`,
mouse_button_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ItemList_signal_empty_clicked\>\`

Emitted when any mouse click is issued within the rect of the list but
on empty space.

`at_position`{.docutils .literal} is the click position in this
control\'s local coordinate system.

------------------------------------------------------------------------

**item_activated**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ItemList_signal_item_activated\>\`

Emitted when specified list item is activated via double-clicking or by
pressing :kbd:\`Enter\`.

------------------------------------------------------------------------

**item_clicked**(index: :ref:\`int\<class_int\>\`, at_position:
:ref:\`Vector2\<class_Vector2\>\`, mouse_button_index:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ItemList_signal_item_clicked\>\`

Emitted when specified list item has been clicked with any mouse button.

`at_position`{.docutils .literal} is the click position in this
control\'s local coordinate system.

------------------------------------------------------------------------

**item_selected**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ItemList_signal_item_selected\>\`

Emitted when specified item has been selected. Only applicable in single
selection mode.

:ref:\`allow_reselect\<class_ItemList_property_allow_reselect\>\` must
be enabled to reselect an item.

------------------------------------------------------------------------

**multi_selected**(index: :ref:\`int\<class_int\>\`, selected:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_ItemList_signal_multi_selected\>\`

Emitted when a multiple selection is altered on a list allowing multiple
selection.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **IconMode**: :ref:\`🔗\<enum_ItemList_IconMode\>\`

:ref:\`IconMode\<enum_ItemList_IconMode\>\` **ICON_MODE_TOP** =
`0`{.docutils .literal}

Icon is drawn above the text.

:ref:\`IconMode\<enum_ItemList_IconMode\>\` **ICON_MODE_LEFT** =
`1`{.docutils .literal}

Icon is drawn to the left of the text.

------------------------------------------------------------------------

enum **SelectMode**: :ref:\`🔗\<enum_ItemList_SelectMode\>\`

:ref:\`SelectMode\<enum_ItemList_SelectMode\>\` **SELECT_SINGLE** =
`0`{.docutils .literal}

Only allow selecting a single item.

:ref:\`SelectMode\<enum_ItemList_SelectMode\>\` **SELECT_MULTI** =
`1`{.docutils .literal}

Allows selecting multiple items by holding :kbd:\`Ctrl\` or
:kbd:\`Shift\`.

:ref:\`SelectMode\<enum_ItemList_SelectMode\>\` **SELECT_TOGGLE** =
`2`{.docutils .literal}

Allows selecting multiple items by toggling them on and off.

------------------------------------------------------------------------

enum **ScrollHintMode**: :ref:\`🔗\<enum_ItemList_ScrollHintMode\>\`

:ref:\`ScrollHintMode\<enum_ItemList_ScrollHintMode\>\`
**SCROLL_HINT_MODE_DISABLED** = `0`{.docutils .literal}

Scroll hints will never be shown.

:ref:\`ScrollHintMode\<enum_ItemList_ScrollHintMode\>\`
**SCROLL_HINT_MODE_BOTH** = `1`{.docutils .literal}

Scroll hints will be shown at the top and bottom.

:ref:\`ScrollHintMode\<enum_ItemList_ScrollHintMode\>\`
**SCROLL_HINT_MODE_TOP** = `2`{.docutils .literal}

Only the top scroll hint will be shown.

:ref:\`ScrollHintMode\<enum_ItemList_ScrollHintMode\>\`
**SCROLL_HINT_MODE_BOTTOM** = `3`{.docutils .literal}

Only the bottom scroll hint will be shown.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **allow_reselect** = `false`{.docutils
.literal} :ref:\`🔗\<class_ItemList_property_allow_reselect\>\`

- \|void\| **set_allow_reselect**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_allow_reselect**()

If `true`{.docutils .literal}, the currently selected item can be
selected again.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **allow_rmb_select** = `false`{.docutils
.literal} :ref:\`🔗\<class_ItemList_property_allow_rmb_select\>\`

- \|void\| **set_allow_rmb_select**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_allow_rmb_select**()

If `true`{.docutils .literal}, right mouse button click can select
items.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **allow_search** = `true`{.docutils
.literal} :ref:\`🔗\<class_ItemList_property_allow_search\>\`

- \|void\| **set_allow_search**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_allow_search**()

If `true`{.docutils .literal}, allows navigating the **ItemList** with
letter keys through incremental search.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **auto_height** = `false`{.docutils
.literal} :ref:\`🔗\<class_ItemList_property_auto_height\>\`

- \|void\| **set_auto_height**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **has_auto_height**()

If `true`{.docutils .literal}, the control will automatically resize the
height to fit its content.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **auto_width** = `false`{.docutils .literal}
:ref:\`🔗\<class_ItemList_property_auto_width\>\`

- \|void\| **set_auto_width**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **has_auto_width**()

If `true`{.docutils .literal}, the control will automatically resize the
width to fit its content.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **fixed_column_width** = `0`{.docutils
.literal} :ref:\`🔗\<class_ItemList_property_fixed_column_width\>\`

- \|void\| **set_fixed_column_width**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_fixed_column_width**()

The width all columns will be adjusted to.

A value of zero disables the adjustment, each item will have a width
equal to the width of its content and the columns will have an uneven
width.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **fixed_icon_size** =
`Vector2i(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_ItemList_property_fixed_icon_size\>\`

- \|void\| **set_fixed_icon_size**(value:
  :ref:\`Vector2i\<class_Vector2i\>\`)
- :ref:\`Vector2i\<class_Vector2i\>\` **get_fixed_icon_size**()

The size all icons will be adjusted to.

If either X or Y component is not greater than zero, icon size won\'t be
affected.

------------------------------------------------------------------------

:ref:\`IconMode\<enum_ItemList_IconMode\>\` **icon_mode** =
`1`{.docutils .literal} :ref:\`🔗\<class_ItemList_property_icon_mode\>\`

- \|void\| **set_icon_mode**(value:
  :ref:\`IconMode\<enum_ItemList_IconMode\>\`)
- :ref:\`IconMode\<enum_ItemList_IconMode\>\` **get_icon_mode**()

The icon position, whether above or to the left of the text. See the
:ref:\`IconMode\<enum_ItemList_IconMode\>\` constants.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **icon_scale** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_ItemList_property_icon_scale\>\`

- \|void\| **set_icon_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_icon_scale**()

The scale of icon applied after
:ref:\`fixed_icon_size\<class_ItemList_property_fixed_icon_size\>\` and
transposing takes effect.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **item_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_ItemList_property_item_count\>\`

- \|void\| **set_item_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_item_count**()

The number of items currently in the list.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_columns** = `1`{.docutils .literal}
:ref:\`🔗\<class_ItemList_property_max_columns\>\`

- \|void\| **set_max_columns**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max_columns**()

Maximum columns the list will have.

If greater than zero, the content will be split among the specified
columns.

A value of zero means unlimited columns, i.e. all items will be put in
the same row.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_text_lines** = `1`{.docutils .literal}
:ref:\`🔗\<class_ItemList_property_max_text_lines\>\`

- \|void\| **set_max_text_lines**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max_text_lines**()

Maximum lines of text allowed in each item. Space will be reserved even
when there is not enough lines of text to display.

**Note:** This property takes effect only when
:ref:\`icon_mode\<class_ItemList_property_icon_mode\>\` is
:ref:\`ICON_MODE_TOP\<class_ItemList_constant_ICON_MODE_TOP\>\`. To make
the text wrap,
:ref:\`fixed_column_width\<class_ItemList_property_fixed_column_width\>\`
should be greater than zero.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **same_column_width** = `false`{.docutils
.literal} :ref:\`🔗\<class_ItemList_property_same_column_width\>\`

- \|void\| **set_same_column_width**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_same_column_width**()

Whether all columns will have the same width.

If `true`{.docutils .literal}, the width is equal to the largest column
width of all columns.

------------------------------------------------------------------------

:ref:\`ScrollHintMode\<enum_ItemList_ScrollHintMode\>\`
**scroll_hint_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_ItemList_property_scroll_hint_mode\>\`

- \|void\| **set_scroll_hint_mode**(value:
  :ref:\`ScrollHintMode\<enum_ItemList_ScrollHintMode\>\`)
- :ref:\`ScrollHintMode\<enum_ItemList_ScrollHintMode\>\`
  **get_scroll_hint_mode**()

The way which scroll hints (indicators that show that the content can
still be scrolled in a certain direction) will be shown.

------------------------------------------------------------------------

:ref:\`SelectMode\<enum_ItemList_SelectMode\>\` **select_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_ItemList_property_select_mode\>\`

- \|void\| **set_select_mode**(value:
  :ref:\`SelectMode\<enum_ItemList_SelectMode\>\`)
- :ref:\`SelectMode\<enum_ItemList_SelectMode\>\` **get_select_mode**()

Allows single or multiple item selection. See the
:ref:\`SelectMode\<enum_ItemList_SelectMode\>\` constants.

------------------------------------------------------------------------

:ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`
**text_overrun_behavior** = `3`{.docutils .literal}
:ref:\`🔗\<class_ItemList_property_text_overrun_behavior\>\`

- \|void\| **set_text_overrun_behavior**(value:
  :ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`)
- :ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`
  **get_text_overrun_behavior**()

The clipping behavior when the text exceeds an item\'s bounding
rectangle.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **tile_scroll_hint** = `false`{.docutils
.literal} :ref:\`🔗\<class_ItemList_property_tile_scroll_hint\>\`

- \|void\| **set_tile_scroll_hint**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_scroll_hint_tiled**()

If `true`{.docutils .literal}, the scroll hint texture will be tiled
instead of stretched. See
:ref:\`scroll_hint_mode\<class_ItemList_property_scroll_hint_mode\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **wraparound_items** = `true`{.docutils
.literal} :ref:\`🔗\<class_ItemList_property_wraparound_items\>\`

- \|void\| **set_wraparound_items**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **has_wraparound_items**()

If `true`{.docutils .literal}, the control will automatically move items
into a new row to fit its content. See also
:ref:\`HFlowContainer\<class_HFlowContainer\>\` for this behavior.

If `false`{.docutils .literal}, the control will add a horizontal
scrollbar to make all items visible.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **add_icon_item**(icon:
:ref:\`Texture2D\<class_Texture2D\>\`, selectable:
:ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_ItemList_method_add_icon_item\>\`

Adds an item to the item list with no text, only an icon. Returns the
index of an added item.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **add_item**(text:
:ref:\`String\<class_String\>\`, icon:
:ref:\`Texture2D\<class_Texture2D\>\` = null, selectable:
:ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_ItemList_method_add_item\>\`

Adds an item to the item list with specified text. Returns the index of
an added item.

Specify an `icon`{.docutils .literal}, or use `null`{.docutils .literal}
as the `icon`{.docutils .literal} for a list item with no icon.

If `selectable`{.docutils .literal} is `true`{.docutils .literal}, the
list item will be selectable.

------------------------------------------------------------------------

\|void\| **clear**() :ref:\`🔗\<class_ItemList_method_clear\>\`

Removes all items from the list.

------------------------------------------------------------------------

\|void\| **deselect**(idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ItemList_method_deselect\>\`

Ensures the item associated with the specified index is not selected.

------------------------------------------------------------------------

\|void\| **deselect_all**()
:ref:\`🔗\<class_ItemList_method_deselect_all\>\`

Ensures there are no items selected.

------------------------------------------------------------------------

\|void\| **ensure_current_is_visible**()
:ref:\`🔗\<class_ItemList_method_ensure_current_is_visible\>\`

Ensure current selection is visible, adjusting the scroll position as
necessary.

------------------------------------------------------------------------

\|void\| **force_update_list_size**()
:ref:\`🔗\<class_ItemList_method_force_update_list_size\>\`

Forces an update to the list size based on its items. This happens
automatically whenever size of the items, or other relevant settings
like :ref:\`auto_height\<class_ItemList_property_auto_height\>\`,
change. The method can be used to trigger the update ahead of next
drawing pass.

------------------------------------------------------------------------

:ref:\`HScrollBar\<class_HScrollBar\>\` **get_h_scroll_bar**()
:ref:\`🔗\<class_ItemList_method_get_h_scroll_bar\>\`

Returns the horizontal scrollbar.

**Warning:** This is a required internal node, removing and freeing it
may cause a crash. If you wish to hide it or any of its children, use
their :ref:\`CanvasItem.visible\<class_CanvasItem_property_visible\>\`
property.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_item_at_position**(position:
:ref:\`Vector2\<class_Vector2\>\`, exact: :ref:\`bool\<class_bool\>\` =
false) \|const\|
:ref:\`🔗\<class_ItemList_method_get_item_at_position\>\`

Returns the item index at the given `position`{.docutils .literal}.

When there is no item at that point, -1 will be returned if
`exact`{.docutils .literal} is `true`{.docutils .literal}, and the
closest item index will be returned otherwise.

**Note:** The returned value is unreliable if called right after
modifying the **ItemList**, before it redraws in the next frame.

------------------------------------------------------------------------

:ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`
**get_item_auto_translate_mode**(idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_ItemList_method_get_item_auto_translate_mode\>\`

Returns item\'s auto translate mode.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_item_custom_bg_color**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ItemList_method_get_item_custom_bg_color\>\`

Returns the custom background color of the item specified by
`idx`{.docutils .literal} index.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_item_custom_fg_color**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ItemList_method_get_item_custom_fg_color\>\`

Returns the custom foreground color of the item specified by
`idx`{.docutils .literal} index.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_item_icon**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ItemList_method_get_item_icon\>\`

Returns the icon associated with the specified index.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_item_icon_modulate**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ItemList_method_get_item_icon_modulate\>\`

Returns a :ref:\`Color\<class_Color\>\` modulating item\'s icon at the
specified index.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **get_item_icon_region**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ItemList_method_get_item_icon_region\>\`

Returns the region of item\'s icon used. The whole icon will be used if
the region has no area.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_item_language**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ItemList_method_get_item_language\>\`

Returns item\'s text language code.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_item_metadata**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ItemList_method_get_item_metadata\>\`

Returns the metadata value of the specified index.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **get_item_rect**(idx:
:ref:\`int\<class_int\>\`, expand: :ref:\`bool\<class_bool\>\` = true)
\|const\| :ref:\`🔗\<class_ItemList_method_get_item_rect\>\`

Returns the position and size of the item with the specified index, in
the coordinate system of the **ItemList** node. If `expand`{.docutils
.literal} is `true`{.docutils .literal} the last column expands to fill
the rest of the row.

**Note:** The returned value is unreliable if called right after
modifying the **ItemList**, before it redraws in the next frame.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_item_text**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ItemList_method_get_item_text\>\`

Returns the text associated with the specified index.

------------------------------------------------------------------------

:ref:\`TextDirection\<enum_Control_TextDirection\>\`
**get_item_text_direction**(idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ItemList_method_get_item_text_direction\>\`

Returns item\'s text base writing direction.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_item_tooltip**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ItemList_method_get_item_tooltip\>\`

Returns the tooltip hint associated with the specified index.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\`
**get_selected_items**()
:ref:\`🔗\<class_ItemList_method_get_selected_items\>\`

Returns an array with the indexes of the selected items.

------------------------------------------------------------------------

:ref:\`VScrollBar\<class_VScrollBar\>\` **get_v_scroll_bar**()
:ref:\`🔗\<class_ItemList_method_get_v_scroll_bar\>\`

Returns the vertical scrollbar.

**Warning:** This is a required internal node, removing and freeing it
may cause a crash. If you wish to hide it or any of its children, use
their :ref:\`CanvasItem.visible\<class_CanvasItem_property_visible\>\`
property.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_anything_selected**()
:ref:\`🔗\<class_ItemList_method_is_anything_selected\>\`

Returns `true`{.docutils .literal} if one or more items are selected.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_item_disabled**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ItemList_method_is_item_disabled\>\`

Returns `true`{.docutils .literal} if the item at the specified index is
disabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_item_icon_transposed**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ItemList_method_is_item_icon_transposed\>\`

Returns `true`{.docutils .literal} if the item icon will be drawn
transposed, i.e. the X and Y axes are swapped.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_item_selectable**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ItemList_method_is_item_selectable\>\`

Returns `true`{.docutils .literal} if the item at the specified index is
selectable.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_item_tooltip_enabled**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ItemList_method_is_item_tooltip_enabled\>\`

Returns `true`{.docutils .literal} if the tooltip is enabled for
specified item index.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_selected**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_ItemList_method_is_selected\>\`

Returns `true`{.docutils .literal} if the item at the specified index is
currently selected.

------------------------------------------------------------------------

\|void\| **move_item**(from_idx: :ref:\`int\<class_int\>\`, to_idx:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ItemList_method_move_item\>\`

Moves item from index `from_idx`{.docutils .literal} to
`to_idx`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **remove_item**(idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ItemList_method_remove_item\>\`

Removes the item specified by `idx`{.docutils .literal} index from the
list.

------------------------------------------------------------------------

\|void\| **select**(idx: :ref:\`int\<class_int\>\`, single:
:ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_ItemList_method_select\>\`

Select the item at the specified index.

**Note:** This method does not trigger the item selection signal.

------------------------------------------------------------------------

\|void\| **set_item_auto_translate_mode**(idx:
:ref:\`int\<class_int\>\`, mode:
:ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`)
:ref:\`🔗\<class_ItemList_method_set_item_auto_translate_mode\>\`

Sets the auto translate mode of the item associated with the specified
index.

Items use
:ref:\`Node.AUTO_TRANSLATE_MODE_INHERIT\<class_Node_constant_AUTO_TRANSLATE_MODE_INHERIT\>\`
by default, which uses the same auto translate mode as the **ItemList**
itself.

------------------------------------------------------------------------

\|void\| **set_item_custom_bg_color**(idx: :ref:\`int\<class_int\>\`,
custom_bg_color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_ItemList_method_set_item_custom_bg_color\>\`

Sets the background color of the item specified by `idx`{.docutils
.literal} index to the specified :ref:\`Color\<class_Color\>\`.

------------------------------------------------------------------------

\|void\| **set_item_custom_fg_color**(idx: :ref:\`int\<class_int\>\`,
custom_fg_color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_ItemList_method_set_item_custom_fg_color\>\`

Sets the foreground color of the item specified by `idx`{.docutils
.literal} index to the specified :ref:\`Color\<class_Color\>\`.

------------------------------------------------------------------------

\|void\| **set_item_disabled**(idx: :ref:\`int\<class_int\>\`, disabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_ItemList_method_set_item_disabled\>\`

Disables (or enables) the item at the specified index.

Disabled items cannot be selected and do not trigger activation signals
(when double-clicking or pressing :kbd:\`Enter\`).

------------------------------------------------------------------------

\|void\| **set_item_icon**(idx: :ref:\`int\<class_int\>\`, icon:
:ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_ItemList_method_set_item_icon\>\`

Sets (or replaces) the icon\'s :ref:\`Texture2D\<class_Texture2D\>\`
associated with the specified index.

------------------------------------------------------------------------

\|void\| **set_item_icon_modulate**(idx: :ref:\`int\<class_int\>\`,
modulate: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_ItemList_method_set_item_icon_modulate\>\`

Sets a modulating :ref:\`Color\<class_Color\>\` of the item associated
with the specified index.

------------------------------------------------------------------------

\|void\| **set_item_icon_region**(idx: :ref:\`int\<class_int\>\`, rect:
:ref:\`Rect2\<class_Rect2\>\`)
:ref:\`🔗\<class_ItemList_method_set_item_icon_region\>\`

Sets the region of item\'s icon used. The whole icon will be used if the
region has no area.

------------------------------------------------------------------------

\|void\| **set_item_icon_transposed**(idx: :ref:\`int\<class_int\>\`,
transposed: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_ItemList_method_set_item_icon_transposed\>\`

Sets whether the item icon will be drawn transposed.

------------------------------------------------------------------------

\|void\| **set_item_language**(idx: :ref:\`int\<class_int\>\`, language:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ItemList_method_set_item_language\>\`

Sets the language code of the text for the item at the given index to
`language`{.docutils .literal}. This is used for line-breaking and text
shaping algorithms. If `language`{.docutils .literal} is empty, the
current locale is used.

------------------------------------------------------------------------

\|void\| **set_item_metadata**(idx: :ref:\`int\<class_int\>\`, metadata:
:ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_ItemList_method_set_item_metadata\>\`

Sets a value (of any type) to be stored with the item associated with
the specified index.

------------------------------------------------------------------------

\|void\| **set_item_selectable**(idx: :ref:\`int\<class_int\>\`,
selectable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_ItemList_method_set_item_selectable\>\`

Allows or disallows selection of the item associated with the specified
index.

------------------------------------------------------------------------

\|void\| **set_item_text**(idx: :ref:\`int\<class_int\>\`, text:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ItemList_method_set_item_text\>\`

Sets text of the item associated with the specified index.

------------------------------------------------------------------------

\|void\| **set_item_text_direction**(idx: :ref:\`int\<class_int\>\`,
direction: :ref:\`TextDirection\<enum_Control_TextDirection\>\`)
:ref:\`🔗\<class_ItemList_method_set_item_text_direction\>\`

Sets item\'s text base writing direction.

------------------------------------------------------------------------

\|void\| **set_item_tooltip**(idx: :ref:\`int\<class_int\>\`, tooltip:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ItemList_method_set_item_tooltip\>\`

Sets the tooltip hint for the item associated with the specified index.

------------------------------------------------------------------------

\|void\| **set_item_tooltip_enabled**(idx: :ref:\`int\<class_int\>\`,
enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_ItemList_method_set_item_tooltip_enabled\>\`

Sets whether the tooltip hint is enabled for specified item index.

------------------------------------------------------------------------

\|void\| **sort_items_by_text**()
:ref:\`🔗\<class_ItemList_method_sort_items_by_text\>\`

Sorts items in the list by their text.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Color\<class_Color\>\` **font_color** =
`Color(0.65, 0.65, 0.65, 1)`{.docutils .literal}
:ref:\`🔗\<class_ItemList_theme_color_font_color\>\`

Default text :ref:\`Color\<class_Color\>\` of the item.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_hovered_color** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_ItemList_theme_color_font_hovered_color\>\`

Text :ref:\`Color\<class_Color\>\` used when the item is hovered and not
selected yet.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_hovered_selected_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_ItemList_theme_color_font_hovered_selected_color\>\`

Text :ref:\`Color\<class_Color\>\` used when the item is hovered and
selected.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_outline_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_ItemList_theme_color_font_outline_color\>\`

The tint of text outline of the item.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_selected_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_ItemList_theme_color_font_selected_color\>\`

Text :ref:\`Color\<class_Color\>\` used when the item is selected, but
not hovered.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **guide_color** =
`Color(0.7, 0.7, 0.7, 0.25)`{.docutils .literal}
:ref:\`🔗\<class_ItemList_theme_color_guide_color\>\`

:ref:\`Color\<class_Color\>\` of the guideline. The guideline is a line
drawn between each row of items.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **scroll_hint_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_ItemList_theme_color_scroll_hint_color\>\`

:ref:\`Color\<class_Color\>\` used to modulate the
:ref:\`scroll_hint\<class_ItemList_theme_icon_scroll_hint\>\` texture.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **h_separation** = `4`{.docutils .literal}
:ref:\`🔗\<class_ItemList_theme_constant_h_separation\>\`

The horizontal spacing between items.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **icon_margin** = `4`{.docutils .literal}
:ref:\`🔗\<class_ItemList_theme_constant_icon_margin\>\`

The spacing between item\'s icon and text.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **line_separation** = `2`{.docutils .literal}
:ref:\`🔗\<class_ItemList_theme_constant_line_separation\>\`

The vertical spacing between each line of text.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **outline_size** = `0`{.docutils .literal}
:ref:\`🔗\<class_ItemList_theme_constant_outline_size\>\`

The size of the item text outline.

**Note:** If using a font with
:ref:\`FontFile.multichannel_signed_distance_field\<class_FontFile_property_multichannel_signed_distance_field\>\`
enabled, its
:ref:\`FontFile.msdf_pixel_range\<class_FontFile_property_msdf_pixel_range\>\`
must be set to at least *twice* the value of
:ref:\`outline_size\<class_ItemList_theme_constant_outline_size\>\` for
outline rendering to look correct. Otherwise, the outline may appear to
be cut off earlier than intended.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **v_separation** = `4`{.docutils .literal}
:ref:\`🔗\<class_ItemList_theme_constant_v_separation\>\`

The vertical spacing between items.

------------------------------------------------------------------------

:ref:\`Font\<class_Font\>\` **font**
:ref:\`🔗\<class_ItemList_theme_font_font\>\`

:ref:\`Font\<class_Font\>\` of the item\'s text.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_size**
:ref:\`🔗\<class_ItemList_theme_font_size_font_size\>\`

Font size of the item\'s text.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **scroll_hint**
:ref:\`🔗\<class_ItemList_theme_icon_scroll_hint\>\`

The indicator that will be shown when the content can still be scrolled.
See
:ref:\`scroll_hint_mode\<class_ItemList_property_scroll_hint_mode\>\`.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **cursor**
:ref:\`🔗\<class_ItemList_theme_style_cursor\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used for the cursor, when the
**ItemList** is being focused.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **cursor_unfocused**
:ref:\`🔗\<class_ItemList_theme_style_cursor_unfocused\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used for the cursor, when the
**ItemList** is not being focused.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **focus**
:ref:\`🔗\<class_ItemList_theme_style_focus\>\`

The focused style for the **ItemList**, drawn on top of everything.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **hovered**
:ref:\`🔗\<class_ItemList_theme_style_hovered\>\`

:ref:\`StyleBox\<class_StyleBox\>\` for the hovered, but not selected
items.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **hovered_selected**
:ref:\`🔗\<class_ItemList_theme_style_hovered_selected\>\`

:ref:\`StyleBox\<class_StyleBox\>\` for the hovered and selected items,
used when the **ItemList** is not being focused.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **hovered_selected_focus**
:ref:\`🔗\<class_ItemList_theme_style_hovered_selected_focus\>\`

:ref:\`StyleBox\<class_StyleBox\>\` for the hovered and selected items,
used when the **ItemList** is being focused.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **panel**
:ref:\`🔗\<class_ItemList_theme_style_panel\>\`

The background style for the **ItemList**.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **selected**
:ref:\`🔗\<class_ItemList_theme_style_selected\>\`

:ref:\`StyleBox\<class_StyleBox\>\` for the selected items, used when
the **ItemList** is not being focused.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **selected_focus**
:ref:\`🔗\<class_ItemList_theme_style_selected_focus\>\`

:ref:\`StyleBox\<class_StyleBox\>\` for the selected items, used when
the **ItemList** is being focused.
:::
::::::::::::
:::::::::::::
