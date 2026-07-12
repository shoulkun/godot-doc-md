github_url
:   hide

# ItemList {#class_ItemList}

**Inherits:** [Control](#class_Control) **\<** [CanvasItem](#class_CanvasItem) **\<** [Node](#class_Node) **\<** [Object](#class_Object)

A vertical list of selectable items with one or multiple columns.

## Description

This control provides a vertical list of selectable items that may be in a single or in multiple columns, with each item having options for text and an icon. Tooltips are supported and may be different for every item in the list.

Selectable items in the list may be selected or deselected and multiple selection may be enabled. Selection with right mouse button may also be enabled to allow use of popup context menus. Items may also be \"activated\" by double-clicking them or by pressing Enter.

Item text only supports single-line strings. Newline characters (e.g. `\n`) in the string won\'t produce a newline. Text wrapping is enabled in [ICON_MODE_TOP](#class_ItemList_constant_ICON_MODE_TOP) mode, but the column\'s width is adjusted to fully fit its content by default. You need to set [fixed_column_width](#class_ItemList_property_fixed_column_width) greater than zero to wrap the text.

All `set_*` methods allow negative item indices, i.e. `-1` to access the last item, `-2` to select the second-to-last item, and so on.

\*\*Incremental search:\*\* Like [PopupMenu](#class_PopupMenu) and [Tree](#class_Tree), **ItemList** supports searching within the list while the control is focused. Press a key that matches the first letter of an item\'s name to select the first item starting with the given letter. After that point, there are two ways to perform incremental search: 1) Press the same key again before the timeout duration to select the next item starting with the same letter. 2) Press letter keys that match the rest of the word before the timeout duration to match to select the item in question directly. Both of these actions will be reset to the beginning of the list if the timeout duration has passed since the last keystroke was registered. You can adjust the timeout duration by changing [ProjectSettings.gui/timers/incremental_search_max_interval_msec](#class_ProjectSettings_property_gui/timers/incremental_search_max_interval_msec).

## Properties

## Methods

## Theme Properties

------------------------------------------------------------------------

## Signals

::: {#class_ItemList_signal_empty_clicked}
:::

**empty_clicked**(at_position: [Vector2](#class_Vector2), mouse_button_index: [int](#class_int)) [🔗](#class_ItemList_signal_empty_clicked)

Emitted when any mouse click is issued within the rect of the list but on empty space.

`at_position` is the click position in this control\'s local coordinate system.

------------------------------------------------------------------------

::: {#class_ItemList_signal_item_activated}
:::

**item_activated**(index: [int](#class_int)) [🔗](#class_ItemList_signal_item_activated)

Emitted when specified list item is activated via double-clicking or by pressing Enter.

------------------------------------------------------------------------

::: {#class_ItemList_signal_item_clicked}
:::

**item_clicked**(index: [int](#class_int), at_position: [Vector2](#class_Vector2), mouse_button_index: [int](#class_int)) [🔗](#class_ItemList_signal_item_clicked)

Emitted when specified list item has been clicked with any mouse button.

`at_position` is the click position in this control\'s local coordinate system.

------------------------------------------------------------------------

::: {#class_ItemList_signal_item_selected}
:::

**item_selected**(index: [int](#class_int)) [🔗](#class_ItemList_signal_item_selected)

Emitted when specified item has been selected. Only applicable in single selection mode.

[allow_reselect](#class_ItemList_property_allow_reselect) must be enabled to reselect an item.

------------------------------------------------------------------------

::: {#class_ItemList_signal_multi_selected}
:::

**multi_selected**(index: [int](#class_int), selected: [bool](#class_bool)) [🔗](#class_ItemList_signal_multi_selected)

Emitted when a multiple selection is altered on a list allowing multiple selection.

------------------------------------------------------------------------

## Enumerations

::: {#enum_ItemList_IconMode}
:::

enum **IconMode**: [🔗](#enum_ItemList_IconMode)

::: {#class_ItemList_constant_ICON_MODE_TOP}
:::

[IconMode](#enum_ItemList_IconMode) **ICON_MODE_TOP** = `0`

Icon is drawn above the text.

::: {#class_ItemList_constant_ICON_MODE_LEFT}
:::

[IconMode](#enum_ItemList_IconMode) **ICON_MODE_LEFT** = `1`

Icon is drawn to the left of the text.

------------------------------------------------------------------------

::: {#enum_ItemList_SelectMode}
:::

enum **SelectMode**: [🔗](#enum_ItemList_SelectMode)

::: {#class_ItemList_constant_SELECT_SINGLE}
:::

[SelectMode](#enum_ItemList_SelectMode) **SELECT_SINGLE** = `0`

Only allow selecting a single item.

::: {#class_ItemList_constant_SELECT_MULTI}
:::

[SelectMode](#enum_ItemList_SelectMode) **SELECT_MULTI** = `1`

Allows selecting multiple items by holding Ctrl or Shift.

::: {#class_ItemList_constant_SELECT_TOGGLE}
:::

[SelectMode](#enum_ItemList_SelectMode) **SELECT_TOGGLE** = `2`

Allows selecting multiple items by toggling them on and off.

------------------------------------------------------------------------

::: {#enum_ItemList_ScrollHintMode}
:::

enum **ScrollHintMode**: [🔗](#enum_ItemList_ScrollHintMode)

::: {#class_ItemList_constant_SCROLL_HINT_MODE_DISABLED}
:::

[ScrollHintMode](#enum_ItemList_ScrollHintMode) **SCROLL_HINT_MODE_DISABLED** = `0`

Scroll hints will never be shown.

::: {#class_ItemList_constant_SCROLL_HINT_MODE_BOTH}
:::

[ScrollHintMode](#enum_ItemList_ScrollHintMode) **SCROLL_HINT_MODE_BOTH** = `1`

Scroll hints will be shown at the top and bottom.

::: {#class_ItemList_constant_SCROLL_HINT_MODE_TOP}
:::

[ScrollHintMode](#enum_ItemList_ScrollHintMode) **SCROLL_HINT_MODE_TOP** = `2`

Only the top scroll hint will be shown.

::: {#class_ItemList_constant_SCROLL_HINT_MODE_BOTTOM}
:::

[ScrollHintMode](#enum_ItemList_ScrollHintMode) **SCROLL_HINT_MODE_BOTTOM** = `3`

Only the bottom scroll hint will be shown.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_ItemList_property_allow_reselect}
:::

[bool](#class_bool) **allow_reselect** = `false` [🔗](#class_ItemList_property_allow_reselect)

- void (No return value.) **set_allow_reselect**(value: [bool](#class_bool))
- [bool](#class_bool) **get_allow_reselect**()

If `true`, the currently selected item can be selected again.

------------------------------------------------------------------------

::: {#class_ItemList_property_allow_rmb_select}
:::

[bool](#class_bool) **allow_rmb_select** = `false` [🔗](#class_ItemList_property_allow_rmb_select)

- void (No return value.) **set_allow_rmb_select**(value: [bool](#class_bool))
- [bool](#class_bool) **get_allow_rmb_select**()

If `true`, right mouse button click can select items.

------------------------------------------------------------------------

::: {#class_ItemList_property_allow_search}
:::

[bool](#class_bool) **allow_search** = `true` [🔗](#class_ItemList_property_allow_search)

- void (No return value.) **set_allow_search**(value: [bool](#class_bool))
- [bool](#class_bool) **get_allow_search**()

If `true`, allows navigating the **ItemList** with letter keys through incremental search.

------------------------------------------------------------------------

::: {#class_ItemList_property_auto_height}
:::

[bool](#class_bool) **auto_height** = `false` [🔗](#class_ItemList_property_auto_height)

- void (No return value.) **set_auto_height**(value: [bool](#class_bool))
- [bool](#class_bool) **has_auto_height**()

If `true`, the control will automatically resize the height to fit its content.

------------------------------------------------------------------------

::: {#class_ItemList_property_auto_width}
:::

[bool](#class_bool) **auto_width** = `false` [🔗](#class_ItemList_property_auto_width)

- void (No return value.) **set_auto_width**(value: [bool](#class_bool))
- [bool](#class_bool) **has_auto_width**()

If `true`, the control will automatically resize the width to fit its content.

------------------------------------------------------------------------

::: {#class_ItemList_property_fixed_column_width}
:::

[int](#class_int) **fixed_column_width** = `0` [🔗](#class_ItemList_property_fixed_column_width)

- void (No return value.) **set_fixed_column_width**(value: [int](#class_int))
- [int](#class_int) **get_fixed_column_width**()

The width all columns will be adjusted to.

A value of zero disables the adjustment, each item will have a width equal to the width of its content and the columns will have an uneven width.

------------------------------------------------------------------------

::: {#class_ItemList_property_fixed_icon_size}
:::

[Vector2i](#class_Vector2i) **fixed_icon_size** = `Vector2i(0, 0)` [🔗](#class_ItemList_property_fixed_icon_size)

- void (No return value.) **set_fixed_icon_size**(value: [Vector2i](#class_Vector2i))
- [Vector2i](#class_Vector2i) **get_fixed_icon_size**()

The size all icons will be adjusted to.

If either X or Y component is not greater than zero, icon size won\'t be affected.

------------------------------------------------------------------------

::: {#class_ItemList_property_icon_mode}
:::

[IconMode](#enum_ItemList_IconMode) **icon_mode** = `1` [🔗](#class_ItemList_property_icon_mode)

- void (No return value.) **set_icon_mode**(value: [IconMode](#enum_ItemList_IconMode))
- [IconMode](#enum_ItemList_IconMode) **get_icon_mode**()

The icon position, whether above or to the left of the text. See the [IconMode](#enum_ItemList_IconMode) constants.

------------------------------------------------------------------------

::: {#class_ItemList_property_icon_scale}
:::

[float](#class_float) **icon_scale** = `1.0` [🔗](#class_ItemList_property_icon_scale)

- void (No return value.) **set_icon_scale**(value: [float](#class_float))
- [float](#class_float) **get_icon_scale**()

The scale of icon applied after [fixed_icon_size](#class_ItemList_property_fixed_icon_size) and transposing takes effect.

------------------------------------------------------------------------

::: {#class_ItemList_property_item_count}
:::

[int](#class_int) **item_count** = `0` [🔗](#class_ItemList_property_item_count)

- void (No return value.) **set_item_count**(value: [int](#class_int))
- [int](#class_int) **get_item_count**()

The number of items currently in the list.

------------------------------------------------------------------------

::: {#class_ItemList_property_item_{index}/disabled}
:::

[bool](#class_bool) **item\_{index}/disabled** = `false` [🔗](#class_ItemList_property_item_{index}/disabled)

If `true`, the item at `index` is disabled.

\*\*Note:\*\* `index` is a value in the `0 .. item_count - 1` range.

------------------------------------------------------------------------

::: {#class_ItemList_property_item_{index}/icon}
:::

[Texture2D](#class_Texture2D) **item\_{index}/icon** [🔗](#class_ItemList_property_item_{index}/icon)

The icon of the item at `index`.

\*\*Note:\*\* `index` is a value in the `0 .. item_count - 1` range.

------------------------------------------------------------------------

::: {#class_ItemList_property_item_{index}/selectable}
:::

[bool](#class_bool) **item\_{index}/selectable** = `true` [🔗](#class_ItemList_property_item_{index}/selectable)

If `true`, the item at `index` is selectable.

\*\*Note:\*\* `index` is a value in the `0 .. item_count - 1` range.

------------------------------------------------------------------------

::: {#class_ItemList_property_item_{index}/text}
:::

[String](#class_String) **item\_{index}/text** = `""` [🔗](#class_ItemList_property_item_{index}/text)

The text of the item at `index`.

\*\*Note:\*\* `index` is a value in the `0 .. item_count - 1` range.

------------------------------------------------------------------------

::: {#class_ItemList_property_max_columns}
:::

[int](#class_int) **max_columns** = `1` [🔗](#class_ItemList_property_max_columns)

- void (No return value.) **set_max_columns**(value: [int](#class_int))
- [int](#class_int) **get_max_columns**()

Maximum columns the list will have.

If greater than zero, the content will be split among the specified columns.

A value of zero means unlimited columns, i.e. all items will be put in the same row.

------------------------------------------------------------------------

::: {#class_ItemList_property_max_text_lines}
:::

[int](#class_int) **max_text_lines** = `1` [🔗](#class_ItemList_property_max_text_lines)

- void (No return value.) **set_max_text_lines**(value: [int](#class_int))
- [int](#class_int) **get_max_text_lines**()

Maximum lines of text allowed in each item. Space will be reserved even when there is not enough lines of text to display.

\*\*Note:\*\* This property takes effect only when [icon_mode](#class_ItemList_property_icon_mode) is [ICON_MODE_TOP](#class_ItemList_constant_ICON_MODE_TOP). To make the text wrap, [fixed_column_width](#class_ItemList_property_fixed_column_width) should be greater than zero.

------------------------------------------------------------------------

::: {#class_ItemList_property_same_column_width}
:::

[bool](#class_bool) **same_column_width** = `false` [🔗](#class_ItemList_property_same_column_width)

- void (No return value.) **set_same_column_width**(value: [bool](#class_bool))
- [bool](#class_bool) **is_same_column_width**()

Whether all columns will have the same width.

If `true`, the width is equal to the largest column width of all columns.

------------------------------------------------------------------------

::: {#class_ItemList_property_scroll_hint_mode}
:::

[ScrollHintMode](#enum_ItemList_ScrollHintMode) **scroll_hint_mode** = `0` [🔗](#class_ItemList_property_scroll_hint_mode)

- void (No return value.) **set_scroll_hint_mode**(value: [ScrollHintMode](#enum_ItemList_ScrollHintMode))
- [ScrollHintMode](#enum_ItemList_ScrollHintMode) **get_scroll_hint_mode**()

The way which scroll hints (indicators that show that the content can still be scrolled in a certain direction) will be shown.

------------------------------------------------------------------------

::: {#class_ItemList_property_select_mode}
:::

[SelectMode](#enum_ItemList_SelectMode) **select_mode** = `0` [🔗](#class_ItemList_property_select_mode)

- void (No return value.) **set_select_mode**(value: [SelectMode](#enum_ItemList_SelectMode))
- [SelectMode](#enum_ItemList_SelectMode) **get_select_mode**()

Allows single or multiple item selection. See the [SelectMode](#enum_ItemList_SelectMode) constants.

------------------------------------------------------------------------

::: {#class_ItemList_property_text_overrun_behavior}
:::

[OverrunBehavior](#enum_TextServer_OverrunBehavior) **text_overrun_behavior** = `3` [🔗](#class_ItemList_property_text_overrun_behavior)

- void (No return value.) **set_text_overrun_behavior**(value: [OverrunBehavior](#enum_TextServer_OverrunBehavior))
- [OverrunBehavior](#enum_TextServer_OverrunBehavior) **get_text_overrun_behavior**()

The clipping behavior when the text exceeds an item\'s bounding rectangle.

------------------------------------------------------------------------

::: {#class_ItemList_property_tile_scroll_hint}
:::

[bool](#class_bool) **tile_scroll_hint** = `false` [🔗](#class_ItemList_property_tile_scroll_hint)

- void (No return value.) **set_tile_scroll_hint**(value: [bool](#class_bool))
- [bool](#class_bool) **is_scroll_hint_tiled**()

If `true`, the scroll hint texture will be tiled instead of stretched. See [scroll_hint_mode](#class_ItemList_property_scroll_hint_mode).

------------------------------------------------------------------------

::: {#class_ItemList_property_wraparound_items}
:::

[bool](#class_bool) **wraparound_items** = `true` [🔗](#class_ItemList_property_wraparound_items)

- void (No return value.) **set_wraparound_items**(value: [bool](#class_bool))
- [bool](#class_bool) **has_wraparound_items**()

If `true`, the control will automatically move items into a new row to fit its content. See also [HFlowContainer](#class_HFlowContainer) for this behavior.

If `false`, the control will add a horizontal scrollbar to make all items visible.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_ItemList_method_add_icon_item}
:::

[int](#class_int) **add_icon_item**(icon: [Texture2D](#class_Texture2D), selectable: [bool](#class_bool) = true) [🔗](#class_ItemList_method_add_icon_item)

Adds an item to the item list with no text, only an icon. Returns the index of an added item.

------------------------------------------------------------------------

::: {#class_ItemList_method_add_item}
:::

[int](#class_int) **add_item**(text: [String](#class_String), icon: [Texture2D](#class_Texture2D) = null, selectable: [bool](#class_bool) = true) [🔗](#class_ItemList_method_add_item)

Adds an item to the item list with specified text. Returns the index of an added item.

Specify an `icon`, or use `null` as the `icon` for a list item with no icon.

If `selectable` is `true`, the list item will be selectable.

------------------------------------------------------------------------

::: {#class_ItemList_method_center_on_current}
:::

void (No return value.) **center_on_current**(center_verically: [bool](#class_bool) = true, center_horizontally: [bool](#class_bool) = true) [🔗](#class_ItemList_method_center_on_current)

Ensures the currently selected item (the first selected item if multiple selection is enabled) is visible, adjusting the scroll position as necessary to place the item at the center of the list if possible. See also [ensure_current_is_visible()](#class_ItemList_method_ensure_current_is_visible).

Fails and prints an error if both arguments are `false`.

------------------------------------------------------------------------

::: {#class_ItemList_method_clear}
:::

void (No return value.) **clear**() [🔗](#class_ItemList_method_clear)

Removes all items from the list.

------------------------------------------------------------------------

::: {#class_ItemList_method_deselect}
:::

void (No return value.) **deselect**(idx: [int](#class_int)) [🔗](#class_ItemList_method_deselect)

Ensures the item associated with the specified index is not selected.

------------------------------------------------------------------------

::: {#class_ItemList_method_deselect_all}
:::

void (No return value.) **deselect_all**() [🔗](#class_ItemList_method_deselect_all)

Ensures there are no items selected.

------------------------------------------------------------------------

::: {#class_ItemList_method_ensure_current_is_visible}
:::

void (No return value.) **ensure_current_is_visible**() [🔗](#class_ItemList_method_ensure_current_is_visible)

Ensures the currently selected item (the first selected item if multiple selection is enabled) is visible, adjusting the scroll position as necessary. See also [center_on_current()](#class_ItemList_method_center_on_current).

------------------------------------------------------------------------

::: {#class_ItemList_method_force_update_list_size}
:::

void (No return value.) **force_update_list_size**() [🔗](#class_ItemList_method_force_update_list_size)

Forces an update to the list size based on its items. This happens automatically whenever size of the items, or other relevant settings like [auto_height](#class_ItemList_property_auto_height), change. The method can be used to trigger the update ahead of next drawing pass.

------------------------------------------------------------------------

::: {#class_ItemList_method_get_h_scroll_bar}
:::

[HScrollBar](#class_HScrollBar) **get_h_scroll_bar**() [🔗](#class_ItemList_method_get_h_scroll_bar)

Returns the horizontal scrollbar.

\*\*Warning:\*\* This is a required internal node, removing and freeing it may cause a crash. If you wish to hide it or any of its children, use their [CanvasItem.visible](#class_CanvasItem_property_visible) property.

------------------------------------------------------------------------

::: {#class_ItemList_method_get_item_at_position}
:::

[int](#class_int) **get_item_at_position**(position: [Vector2](#class_Vector2), exact: [bool](#class_bool) = false) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_get_item_at_position)

Returns the item index at the given `position`.

When there is no item at that point, -1 will be returned if `exact` is `true`, and the closest item index will be returned otherwise.

\*\*Note:\*\* The returned value is unreliable if called right after modifying the **ItemList**, before it redraws in the next frame.

------------------------------------------------------------------------

::: {#class_ItemList_method_get_item_auto_translate_mode}
:::

[AutoTranslateMode](#enum_Node_AutoTranslateMode) **get_item_auto_translate_mode**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_get_item_auto_translate_mode)

Returns item\'s auto translate mode.

------------------------------------------------------------------------

::: {#class_ItemList_method_get_item_custom_bg_color}
:::

[Color](#class_Color) **get_item_custom_bg_color**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_get_item_custom_bg_color)

Returns the custom background color of the item specified by `idx` index.

------------------------------------------------------------------------

::: {#class_ItemList_method_get_item_custom_fg_color}
:::

[Color](#class_Color) **get_item_custom_fg_color**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_get_item_custom_fg_color)

Returns the custom foreground color of the item specified by `idx` index.

------------------------------------------------------------------------

::: {#class_ItemList_method_get_item_icon}
:::

[Texture2D](#class_Texture2D) **get_item_icon**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_get_item_icon)

Returns the icon associated with the specified index.

------------------------------------------------------------------------

::: {#class_ItemList_method_get_item_icon_modulate}
:::

[Color](#class_Color) **get_item_icon_modulate**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_get_item_icon_modulate)

Returns a [Color](#class_Color) modulating item\'s icon at the specified index.

------------------------------------------------------------------------

::: {#class_ItemList_method_get_item_icon_region}
:::

[Rect2](#class_Rect2) **get_item_icon_region**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_get_item_icon_region)

Returns the region of item\'s icon used. The whole icon will be used if the region has no area.

------------------------------------------------------------------------

::: {#class_ItemList_method_get_item_language}
:::

[String](#class_String) **get_item_language**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_get_item_language)

Returns item\'s text language code.

------------------------------------------------------------------------

::: {#class_ItemList_method_get_item_metadata}
:::

[Variant](#class_Variant) **get_item_metadata**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_get_item_metadata)

Returns the metadata value of the specified index.

------------------------------------------------------------------------

::: {#class_ItemList_method_get_item_rect}
:::

[Rect2](#class_Rect2) **get_item_rect**(idx: [int](#class_int), expand: [bool](#class_bool) = true) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_get_item_rect)

Returns the position and size of the item with the specified index, in the coordinate system of the **ItemList** node. If `expand` is `true` the last column expands to fill the rest of the row.

\*\*Note:\*\* The returned value is unreliable if called right after modifying the **ItemList**, before it redraws in the next frame.

------------------------------------------------------------------------

::: {#class_ItemList_method_get_item_text}
:::

[String](#class_String) **get_item_text**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_get_item_text)

Returns the text associated with the specified index.

------------------------------------------------------------------------

::: {#class_ItemList_method_get_item_text_direction}
:::

[TextDirection](#enum_Control_TextDirection) **get_item_text_direction**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_get_item_text_direction)

Returns item\'s text base writing direction.

------------------------------------------------------------------------

::: {#class_ItemList_method_get_item_tooltip}
:::

[String](#class_String) **get_item_tooltip**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_get_item_tooltip)

Returns the tooltip hint associated with the specified index.

------------------------------------------------------------------------

::: {#class_ItemList_method_get_selected_items}
:::

[PackedInt32Array](#class_PackedInt32Array) **get_selected_items**() [🔗](#class_ItemList_method_get_selected_items)

Returns an array with the indexes of the selected items.

------------------------------------------------------------------------

::: {#class_ItemList_method_get_v_scroll_bar}
:::

[VScrollBar](#class_VScrollBar) **get_v_scroll_bar**() [🔗](#class_ItemList_method_get_v_scroll_bar)

Returns the vertical scrollbar.

\*\*Warning:\*\* This is a required internal node, removing and freeing it may cause a crash. If you wish to hide it or any of its children, use their [CanvasItem.visible](#class_CanvasItem_property_visible) property.

------------------------------------------------------------------------

::: {#class_ItemList_method_is_anything_selected}
:::

[bool](#class_bool) **is_anything_selected**() [🔗](#class_ItemList_method_is_anything_selected)

Returns `true` if one or more items are selected.

------------------------------------------------------------------------

::: {#class_ItemList_method_is_item_disabled}
:::

[bool](#class_bool) **is_item_disabled**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_is_item_disabled)

Returns `true` if the item at the specified index is disabled.

------------------------------------------------------------------------

::: {#class_ItemList_method_is_item_icon_transposed}
:::

[bool](#class_bool) **is_item_icon_transposed**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_is_item_icon_transposed)

Returns `true` if the item icon will be drawn transposed, i.e. the X and Y axes are swapped.

------------------------------------------------------------------------

::: {#class_ItemList_method_is_item_selectable}
:::

[bool](#class_bool) **is_item_selectable**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_is_item_selectable)

Returns `true` if the item at the specified index is selectable.

------------------------------------------------------------------------

::: {#class_ItemList_method_is_item_tooltip_enabled}
:::

[bool](#class_bool) **is_item_tooltip_enabled**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_is_item_tooltip_enabled)

Returns `true` if the tooltip is enabled for specified item index.

------------------------------------------------------------------------

::: {#class_ItemList_method_is_selected}
:::

[bool](#class_bool) **is_selected**(idx: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_ItemList_method_is_selected)

Returns `true` if the item at the specified index is currently selected.

------------------------------------------------------------------------

::: {#class_ItemList_method_move_item}
:::

void (No return value.) **move_item**(from_idx: [int](#class_int), to_idx: [int](#class_int)) [🔗](#class_ItemList_method_move_item)

Moves item from index `from_idx` to `to_idx`.

------------------------------------------------------------------------

::: {#class_ItemList_method_remove_item}
:::

void (No return value.) **remove_item**(idx: [int](#class_int)) [🔗](#class_ItemList_method_remove_item)

Removes the item specified by `idx` index from the list.

------------------------------------------------------------------------

::: {#class_ItemList_method_select}
:::

void (No return value.) **select**(idx: [int](#class_int), single: [bool](#class_bool) = true) [🔗](#class_ItemList_method_select)

Selects the item at the specified index.

\*\*Note:\*\* This method does not trigger the item selection signal.

------------------------------------------------------------------------

::: {#class_ItemList_method_set_item_auto_translate_mode}
:::

void (No return value.) **set_item_auto_translate_mode**(idx: [int](#class_int), mode: [AutoTranslateMode](#enum_Node_AutoTranslateMode)) [🔗](#class_ItemList_method_set_item_auto_translate_mode)

Sets the auto translate mode of the item associated with the specified index.

Items use [Node.AUTO_TRANSLATE_MODE_INHERIT](#class_Node_constant_AUTO_TRANSLATE_MODE_INHERIT) by default, which uses the same auto translate mode as the **ItemList** itself.

------------------------------------------------------------------------

::: {#class_ItemList_method_set_item_custom_bg_color}
:::

void (No return value.) **set_item_custom_bg_color**(idx: [int](#class_int), custom_bg_color: [Color](#class_Color)) [🔗](#class_ItemList_method_set_item_custom_bg_color)

Sets the background color of the item specified by `idx` index to the specified [Color](#class_Color).

------------------------------------------------------------------------

::: {#class_ItemList_method_set_item_custom_fg_color}
:::

void (No return value.) **set_item_custom_fg_color**(idx: [int](#class_int), custom_fg_color: [Color](#class_Color)) [🔗](#class_ItemList_method_set_item_custom_fg_color)

Sets the foreground color of the item specified by `idx` index to the specified [Color](#class_Color).

------------------------------------------------------------------------

::: {#class_ItemList_method_set_item_disabled}
:::

void (No return value.) **set_item_disabled**(idx: [int](#class_int), disabled: [bool](#class_bool)) [🔗](#class_ItemList_method_set_item_disabled)

Disables (or enables) the item at the specified index.

Disabled items cannot be selected and do not trigger activation signals (when double-clicking or pressing Enter).

------------------------------------------------------------------------

::: {#class_ItemList_method_set_item_icon}
:::

void (No return value.) **set_item_icon**(idx: [int](#class_int), icon: [Texture2D](#class_Texture2D)) [🔗](#class_ItemList_method_set_item_icon)

Sets (or replaces) the icon\'s [Texture2D](#class_Texture2D) associated with the specified index.

------------------------------------------------------------------------

::: {#class_ItemList_method_set_item_icon_modulate}
:::

void (No return value.) **set_item_icon_modulate**(idx: [int](#class_int), modulate: [Color](#class_Color)) [🔗](#class_ItemList_method_set_item_icon_modulate)

Sets a modulating [Color](#class_Color) of the item associated with the specified index.

------------------------------------------------------------------------

::: {#class_ItemList_method_set_item_icon_region}
:::

void (No return value.) **set_item_icon_region**(idx: [int](#class_int), rect: [Rect2](#class_Rect2)) [🔗](#class_ItemList_method_set_item_icon_region)

Sets the region of item\'s icon used. The whole icon will be used if the region has no area.

------------------------------------------------------------------------

::: {#class_ItemList_method_set_item_icon_transposed}
:::

void (No return value.) **set_item_icon_transposed**(idx: [int](#class_int), transposed: [bool](#class_bool)) [🔗](#class_ItemList_method_set_item_icon_transposed)

Sets whether the item icon will be drawn transposed.

------------------------------------------------------------------------

::: {#class_ItemList_method_set_item_language}
:::

void (No return value.) **set_item_language**(idx: [int](#class_int), language: [String](#class_String)) [🔗](#class_ItemList_method_set_item_language)

Sets the language code of the text for the item at the given index to `language`. This is used for line-breaking and text shaping algorithms. If `language` is empty, the current locale is used.

------------------------------------------------------------------------

::: {#class_ItemList_method_set_item_metadata}
:::

void (No return value.) **set_item_metadata**(idx: [int](#class_int), metadata: [Variant](#class_Variant)) [🔗](#class_ItemList_method_set_item_metadata)

Sets a value (of any type) to be stored with the item associated with the specified index.

------------------------------------------------------------------------

::: {#class_ItemList_method_set_item_selectable}
:::

void (No return value.) **set_item_selectable**(idx: [int](#class_int), selectable: [bool](#class_bool)) [🔗](#class_ItemList_method_set_item_selectable)

Allows or disallows selection of the item associated with the specified index.

------------------------------------------------------------------------

::: {#class_ItemList_method_set_item_text}
:::

void (No return value.) **set_item_text**(idx: [int](#class_int), text: [String](#class_String)) [🔗](#class_ItemList_method_set_item_text)

Sets text of the item associated with the specified index.

------------------------------------------------------------------------

::: {#class_ItemList_method_set_item_text_direction}
:::

void (No return value.) **set_item_text_direction**(idx: [int](#class_int), direction: [TextDirection](#enum_Control_TextDirection)) [🔗](#class_ItemList_method_set_item_text_direction)

Sets item\'s text base writing direction.

------------------------------------------------------------------------

::: {#class_ItemList_method_set_item_tooltip}
:::

void (No return value.) **set_item_tooltip**(idx: [int](#class_int), tooltip: [String](#class_String)) [🔗](#class_ItemList_method_set_item_tooltip)

Sets the tooltip hint for the item associated with the specified index.

------------------------------------------------------------------------

::: {#class_ItemList_method_set_item_tooltip_enabled}
:::

void (No return value.) **set_item_tooltip_enabled**(idx: [int](#class_int), enable: [bool](#class_bool)) [🔗](#class_ItemList_method_set_item_tooltip_enabled)

Sets whether the tooltip hint is enabled for specified item index.

------------------------------------------------------------------------

::: {#class_ItemList_method_sort_items_by_text}
:::

void (No return value.) **sort_items_by_text**() [🔗](#class_ItemList_method_sort_items_by_text)

Sorts items in the list by their text.

------------------------------------------------------------------------

## Theme Property Descriptions

::: {#class_ItemList_theme_color_font_color}
:::

[Color](#class_Color) **font_color** = `Color(0.65, 0.65, 0.65, 1)` [🔗](#class_ItemList_theme_color_font_color)

Default text [Color](#class_Color) of the item.

------------------------------------------------------------------------

::: {#class_ItemList_theme_color_font_hovered_color}
:::

[Color](#class_Color) **font_hovered_color** = `Color(0.95, 0.95, 0.95, 1)` [🔗](#class_ItemList_theme_color_font_hovered_color)

Text [Color](#class_Color) used when the item is hovered and not selected yet.

------------------------------------------------------------------------

::: {#class_ItemList_theme_color_font_hovered_selected_color}
:::

[Color](#class_Color) **font_hovered_selected_color** = `Color(1, 1, 1, 1)` [🔗](#class_ItemList_theme_color_font_hovered_selected_color)

Text [Color](#class_Color) used when the item is hovered and selected.

------------------------------------------------------------------------

::: {#class_ItemList_theme_color_font_outline_color}
:::

[Color](#class_Color) **font_outline_color** = `Color(0, 0, 0, 1)` [🔗](#class_ItemList_theme_color_font_outline_color)

The tint of text outline of the item.

------------------------------------------------------------------------

::: {#class_ItemList_theme_color_font_selected_color}
:::

[Color](#class_Color) **font_selected_color** = `Color(1, 1, 1, 1)` [🔗](#class_ItemList_theme_color_font_selected_color)

Text [Color](#class_Color) used when the item is selected, but not hovered.

------------------------------------------------------------------------

::: {#class_ItemList_theme_color_guide_color}
:::

[Color](#class_Color) **guide_color** = `Color(0.7, 0.7, 0.7, 0.25)` [🔗](#class_ItemList_theme_color_guide_color)

[Color](#class_Color) of the guideline. The guideline is a line drawn between each row of items.

------------------------------------------------------------------------

::: {#class_ItemList_theme_color_scroll_hint_color}
:::

[Color](#class_Color) **scroll_hint_color** = `Color(0, 0, 0, 1)` [🔗](#class_ItemList_theme_color_scroll_hint_color)

[Color](#class_Color) used to modulate the [scroll_hint](#class_ItemList_theme_icon_scroll_hint) texture.

------------------------------------------------------------------------

::: {#class_ItemList_theme_constant_h_separation}
:::

[int](#class_int) **h_separation** = `4` [🔗](#class_ItemList_theme_constant_h_separation)

The horizontal spacing between items.

------------------------------------------------------------------------

::: {#class_ItemList_theme_constant_icon_margin}
:::

[int](#class_int) **icon_margin** = `4` [🔗](#class_ItemList_theme_constant_icon_margin)

The spacing between item\'s icon and text.

------------------------------------------------------------------------

::: {#class_ItemList_theme_constant_line_separation}
:::

[int](#class_int) **line_separation** = `2` [🔗](#class_ItemList_theme_constant_line_separation)

The vertical spacing between each line of text.

------------------------------------------------------------------------

::: {#class_ItemList_theme_constant_outline_size}
:::

[int](#class_int) **outline_size** = `0` [🔗](#class_ItemList_theme_constant_outline_size)

The size of the item text outline.

\*\*Note:\*\* If using a font with [FontFile.multichannel_signed_distance_field](#class_FontFile_property_multichannel_signed_distance_field) enabled, its [FontFile.msdf_pixel_range](#class_FontFile_property_msdf_pixel_range) must be set to at least *twice* the value of [outline_size](#class_ItemList_theme_constant_outline_size) for outline rendering to look correct. Otherwise, the outline may appear to be cut off earlier than intended.

------------------------------------------------------------------------

::: {#class_ItemList_theme_constant_v_separation}
:::

[int](#class_int) **v_separation** = `4` [🔗](#class_ItemList_theme_constant_v_separation)

The vertical spacing between items.

------------------------------------------------------------------------

::: {#class_ItemList_theme_font_font}
:::

[Font](#class_Font) **font** [🔗](#class_ItemList_theme_font_font)

[Font](#class_Font) of the item\'s text.

------------------------------------------------------------------------

::: {#class_ItemList_theme_font_size_font_size}
:::

[int](#class_int) **font_size** [🔗](#class_ItemList_theme_font_size_font_size)

Font size of the item\'s text.

------------------------------------------------------------------------

::: {#class_ItemList_theme_icon_scroll_hint}
:::

[Texture2D](#class_Texture2D) **scroll_hint** [🔗](#class_ItemList_theme_icon_scroll_hint)

The indicator that will be shown when the content can still be scrolled. See [scroll_hint_mode](#class_ItemList_property_scroll_hint_mode).

------------------------------------------------------------------------

::: {#class_ItemList_theme_style_cursor}
:::

[StyleBox](#class_StyleBox) **cursor** [🔗](#class_ItemList_theme_style_cursor)

[StyleBox](#class_StyleBox) used for the cursor, when the **ItemList** is being focused.

------------------------------------------------------------------------

::: {#class_ItemList_theme_style_cursor_unfocused}
:::

[StyleBox](#class_StyleBox) **cursor_unfocused** [🔗](#class_ItemList_theme_style_cursor_unfocused)

[StyleBox](#class_StyleBox) used for the cursor, when the **ItemList** is not being focused.

------------------------------------------------------------------------

::: {#class_ItemList_theme_style_focus}
:::

[StyleBox](#class_StyleBox) **focus** [🔗](#class_ItemList_theme_style_focus)

The focused style for the **ItemList**, drawn on top of everything.

------------------------------------------------------------------------

::: {#class_ItemList_theme_style_hovered}
:::

[StyleBox](#class_StyleBox) **hovered** [🔗](#class_ItemList_theme_style_hovered)

[StyleBox](#class_StyleBox) for the hovered, but not selected items.

------------------------------------------------------------------------

::: {#class_ItemList_theme_style_hovered_selected}
:::

[StyleBox](#class_StyleBox) **hovered_selected** [🔗](#class_ItemList_theme_style_hovered_selected)

[StyleBox](#class_StyleBox) for the hovered and selected items, used when the **ItemList** is not being focused.

------------------------------------------------------------------------

::: {#class_ItemList_theme_style_hovered_selected_focus}
:::

[StyleBox](#class_StyleBox) **hovered_selected_focus** [🔗](#class_ItemList_theme_style_hovered_selected_focus)

[StyleBox](#class_StyleBox) for the hovered and selected items, used when the **ItemList** is being focused.

------------------------------------------------------------------------

::: {#class_ItemList_theme_style_panel}
:::

[StyleBox](#class_StyleBox) **panel** [🔗](#class_ItemList_theme_style_panel)

The background style for the **ItemList**.

------------------------------------------------------------------------

::: {#class_ItemList_theme_style_selected}
:::

[StyleBox](#class_StyleBox) **selected** [🔗](#class_ItemList_theme_style_selected)

[StyleBox](#class_StyleBox) for the selected items, used when the **ItemList** is not being focused.

------------------------------------------------------------------------

::: {#class_ItemList_theme_style_selected_focus}
:::

[StyleBox](#class_StyleBox) **selected_focus** [🔗](#class_ItemList_theme_style_selected_focus)

[StyleBox](#class_StyleBox) for the selected items, used when the **ItemList** is being focused.
