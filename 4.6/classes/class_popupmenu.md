:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#popupmenu .section}
[]{#class-popupmenu}

# PopupMenu

**Inherits:** :ref:\`Popup\<class_Popup\>\` **\<**
:ref:\`Window\<class_Window\>\` **\<**
:ref:\`Viewport\<class_Viewport\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A modal window used to display a list of options.

::: {#description .classref-introduction-group .section}
## Description

**PopupMenu** is a modal window used to display a list of options.
Useful for toolbars and context menus.

The size of a **PopupMenu** can be limited by using
:ref:\`Window.max_size\<class_Window_property_max_size\>\`. If the
height of the list of items is larger than the maximum height of the
**PopupMenu**, a :ref:\`ScrollContainer\<class_ScrollContainer\>\`
within the popup will allow the user to scroll the contents. If no
maximum size is set, or if it is set to `0`{.docutils .literal}, the
**PopupMenu** height will be limited by its parent rect.

All `set_*`{.docutils .literal} methods allow negative item indices,
i.e. [`-1`{.docutils .literal}](.pre) to access the last item,
[`-2`{.docutils .literal}](.pre) to select the second-to-last item, and
so on.

**Incremental search:** Like :ref:\`ItemList\<class_ItemList\>\` and
:ref:\`Tree\<class_Tree\>\`, **PopupMenu** supports searching within the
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

**Note:** **PopupMenu** is invisible by default. To make it visible,
call one of the `popup_*`{.docutils .literal} methods from
:ref:\`Window\<class_Window\>\` on the node, such as
:ref:\`Window.popup_centered_clamped()\<class_Window_method_popup_centered_clamped\>\`.

**Note:** The ID values used for items are limited to 32 bits, not full
64 bits of :ref:\`int\<class_int\>\`. This has a range of
[`-2^32`{.docutils .literal}](.pre) to `2^32 - 1`{.docutils .literal},
i.e. [`-2147483648`{.docutils .literal}](.pre) to `2147483647`{.docutils
.literal}.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------- -------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                           :ref:\`allow_search\<class_PopupMenu_property_allow_search\>\`                                           `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`hide_on_checkable_item_selection\<class_PopupMenu_property_hide_on_checkable_item_selection\>\`   `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`hide_on_item_selection\<class_PopupMenu_property_hide_on_item_selection\>\`                       `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`hide_on_state_item_selection\<class_PopupMenu_property_hide_on_state_item_selection\>\`           `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                             :ref:\`item_count\<class_PopupMenu_property_item_count\>\`                                               `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`prefer_native_menu\<class_PopupMenu_property_prefer_native_menu\>\`                               `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`shrink_height\<class_PopupMenu_property_shrink_height\>\`                                         `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           :ref:\`shrink_width\<class_PopupMenu_property_shrink_width\>\`                                           `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`                         :ref:\`submenu_popup_delay\<class_PopupMenu_property_submenu_popup_delay\>\`                             `0.2`{.docutils .literal}
  :ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\`   :ref:\`system_menu_id\<class_PopupMenu_property_system_menu_id\>\`                                       `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                           transparent                                                                                              `true`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_transparent\>\`)
  :ref:\`bool\<class_bool\>\`                           transparent_bg                                                                                           `true`{.docutils .literal} (overrides :ref:\`Viewport\<class_Viewport_property_transparent_bg\>\`)
  ----------------------------------------------------- -------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                                 :ref:\`activate_item_by_event\<class_PopupMenu_method_activate_item_by_event\>\`(event: :ref:\`InputEvent\<class_InputEvent\>\`, for_global_only: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                    :ref:\`add_check_item\<class_PopupMenu_method_add_check_item\>\`(label: :ref:\`String\<class_String\>\`, id: :ref:\`int\<class_int\>\` = -1, accel: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0)
  \|void\|                                                    :ref:\`add_check_shortcut\<class_PopupMenu_method_add_check_shortcut\>\`(shortcut: :ref:\`Shortcut\<class_Shortcut\>\`, id: :ref:\`int\<class_int\>\` = -1, global: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                    :ref:\`add_icon_check_item\<class_PopupMenu_method_add_icon_check_item\>\`(texture: :ref:\`Texture2D\<class_Texture2D\>\`, label: :ref:\`String\<class_String\>\`, id: :ref:\`int\<class_int\>\` = -1, accel: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0)
  \|void\|                                                    :ref:\`add_icon_check_shortcut\<class_PopupMenu_method_add_icon_check_shortcut\>\`(texture: :ref:\`Texture2D\<class_Texture2D\>\`, shortcut: :ref:\`Shortcut\<class_Shortcut\>\`, id: :ref:\`int\<class_int\>\` = -1, global: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                    :ref:\`add_icon_item\<class_PopupMenu_method_add_icon_item\>\`(texture: :ref:\`Texture2D\<class_Texture2D\>\`, label: :ref:\`String\<class_String\>\`, id: :ref:\`int\<class_int\>\` = -1, accel: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0)
  \|void\|                                                    :ref:\`add_icon_radio_check_item\<class_PopupMenu_method_add_icon_radio_check_item\>\`(texture: :ref:\`Texture2D\<class_Texture2D\>\`, label: :ref:\`String\<class_String\>\`, id: :ref:\`int\<class_int\>\` = -1, accel: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0)
  \|void\|                                                    :ref:\`add_icon_radio_check_shortcut\<class_PopupMenu_method_add_icon_radio_check_shortcut\>\`(texture: :ref:\`Texture2D\<class_Texture2D\>\`, shortcut: :ref:\`Shortcut\<class_Shortcut\>\`, id: :ref:\`int\<class_int\>\` = -1, global: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                    :ref:\`add_icon_shortcut\<class_PopupMenu_method_add_icon_shortcut\>\`(texture: :ref:\`Texture2D\<class_Texture2D\>\`, shortcut: :ref:\`Shortcut\<class_Shortcut\>\`, id: :ref:\`int\<class_int\>\` = -1, global: :ref:\`bool\<class_bool\>\` = false, allow_echo: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                    :ref:\`add_item\<class_PopupMenu_method_add_item\>\`(label: :ref:\`String\<class_String\>\`, id: :ref:\`int\<class_int\>\` = -1, accel: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0)
  \|void\|                                                    :ref:\`add_multistate_item\<class_PopupMenu_method_add_multistate_item\>\`(label: :ref:\`String\<class_String\>\`, max_states: :ref:\`int\<class_int\>\`, default_state: :ref:\`int\<class_int\>\` = 0, id: :ref:\`int\<class_int\>\` = -1, accel: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0)
  \|void\|                                                    :ref:\`add_radio_check_item\<class_PopupMenu_method_add_radio_check_item\>\`(label: :ref:\`String\<class_String\>\`, id: :ref:\`int\<class_int\>\` = -1, accel: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0)
  \|void\|                                                    :ref:\`add_radio_check_shortcut\<class_PopupMenu_method_add_radio_check_shortcut\>\`(shortcut: :ref:\`Shortcut\<class_Shortcut\>\`, id: :ref:\`int\<class_int\>\` = -1, global: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                    :ref:\`add_separator\<class_PopupMenu_method_add_separator\>\`(label: :ref:\`String\<class_String\>\` = \"\", id: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                    :ref:\`add_shortcut\<class_PopupMenu_method_add_shortcut\>\`(shortcut: :ref:\`Shortcut\<class_Shortcut\>\`, id: :ref:\`int\<class_int\>\` = -1, global: :ref:\`bool\<class_bool\>\` = false, allow_echo: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                    :ref:\`add_submenu_item\<class_PopupMenu_method_add_submenu_item\>\`(label: :ref:\`String\<class_String\>\`, submenu: :ref:\`String\<class_String\>\`, id: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                    :ref:\`add_submenu_node_item\<class_PopupMenu_method_add_submenu_node_item\>\`(label: :ref:\`String\<class_String\>\`, submenu: :ref:\`PopupMenu\<class_PopupMenu\>\`, id: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                    :ref:\`clear\<class_PopupMenu_method_clear\>\`(free_submenus: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`int\<class_int\>\`                                   :ref:\`get_focused_item\<class_PopupMenu_method_get_focused_item\>\`() \|const\|
  :ref:\`Key\<enum_@GlobalScope_Key\>\`                      :ref:\`get_item_accelerator\<class_PopupMenu_method_get_item_accelerator\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`   :ref:\`get_item_auto_translate_mode\<class_PopupMenu_method_get_item_auto_translate_mode\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`                       :ref:\`get_item_icon\<class_PopupMenu_method_get_item_icon\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                   :ref:\`get_item_icon_max_width\<class_PopupMenu_method_get_item_icon_max_width\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Color\<class_Color\>\`                               :ref:\`get_item_icon_modulate\<class_PopupMenu_method_get_item_icon_modulate\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                   :ref:\`get_item_id\<class_PopupMenu_method_get_item_id\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                   :ref:\`get_item_indent\<class_PopupMenu_method_get_item_indent\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                   :ref:\`get_item_index\<class_PopupMenu_method_get_item_index\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                             :ref:\`get_item_language\<class_PopupMenu_method_get_item_language\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                           :ref:\`get_item_metadata\<class_PopupMenu_method_get_item_metadata\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                   :ref:\`get_item_multistate\<class_PopupMenu_method_get_item_multistate\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                   :ref:\`get_item_multistate_max\<class_PopupMenu_method_get_item_multistate_max\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Shortcut\<class_Shortcut\>\`                         :ref:\`get_item_shortcut\<class_PopupMenu_method_get_item_shortcut\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                             :ref:\`get_item_submenu\<class_PopupMenu_method_get_item_submenu\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`PopupMenu\<class_PopupMenu\>\`                       :ref:\`get_item_submenu_node\<class_PopupMenu_method_get_item_submenu_node\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                             :ref:\`get_item_text\<class_PopupMenu_method_get_item_text\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`TextDirection\<enum_Control_TextDirection\>\`        :ref:\`get_item_text_direction\<class_PopupMenu_method_get_item_text_direction\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                             :ref:\`get_item_tooltip\<class_PopupMenu_method_get_item_tooltip\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                 :ref:\`is_item_checkable\<class_PopupMenu_method_is_item_checkable\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                 :ref:\`is_item_checked\<class_PopupMenu_method_is_item_checked\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                 :ref:\`is_item_disabled\<class_PopupMenu_method_is_item_disabled\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                 :ref:\`is_item_radio_checkable\<class_PopupMenu_method_is_item_radio_checkable\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                 :ref:\`is_item_separator\<class_PopupMenu_method_is_item_separator\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                 :ref:\`is_item_shortcut_disabled\<class_PopupMenu_method_is_item_shortcut_disabled\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                 :ref:\`is_native_menu\<class_PopupMenu_method_is_native_menu\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                 :ref:\`is_system_menu\<class_PopupMenu_method_is_system_menu\>\`() \|const\|
  \|void\|                                                    :ref:\`remove_item\<class_PopupMenu_method_remove_item\>\`(index: :ref:\`int\<class_int\>\`)
  \|void\|                                                    :ref:\`scroll_to_item\<class_PopupMenu_method_scroll_to_item\>\`(index: :ref:\`int\<class_int\>\`)
  \|void\|                                                    :ref:\`set_focused_item\<class_PopupMenu_method_set_focused_item\>\`(index: :ref:\`int\<class_int\>\`)
  \|void\|                                                    :ref:\`set_item_accelerator\<class_PopupMenu_method_set_item_accelerator\>\`(index: :ref:\`int\<class_int\>\`, accel: :ref:\`Key\<enum_@GlobalScope_Key\>\`)
  \|void\|                                                    :ref:\`set_item_as_checkable\<class_PopupMenu_method_set_item_as_checkable\>\`(index: :ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                    :ref:\`set_item_as_radio_checkable\<class_PopupMenu_method_set_item_as_radio_checkable\>\`(index: :ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                    :ref:\`set_item_as_separator\<class_PopupMenu_method_set_item_as_separator\>\`(index: :ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                    :ref:\`set_item_auto_translate_mode\<class_PopupMenu_method_set_item_auto_translate_mode\>\`(index: :ref:\`int\<class_int\>\`, mode: :ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`)
  \|void\|                                                    :ref:\`set_item_checked\<class_PopupMenu_method_set_item_checked\>\`(index: :ref:\`int\<class_int\>\`, checked: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                    :ref:\`set_item_disabled\<class_PopupMenu_method_set_item_disabled\>\`(index: :ref:\`int\<class_int\>\`, disabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                    :ref:\`set_item_icon\<class_PopupMenu_method_set_item_icon\>\`(index: :ref:\`int\<class_int\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`)
  \|void\|                                                    :ref:\`set_item_icon_max_width\<class_PopupMenu_method_set_item_icon_max_width\>\`(index: :ref:\`int\<class_int\>\`, width: :ref:\`int\<class_int\>\`)
  \|void\|                                                    :ref:\`set_item_icon_modulate\<class_PopupMenu_method_set_item_icon_modulate\>\`(index: :ref:\`int\<class_int\>\`, modulate: :ref:\`Color\<class_Color\>\`)
  \|void\|                                                    :ref:\`set_item_id\<class_PopupMenu_method_set_item_id\>\`(index: :ref:\`int\<class_int\>\`, id: :ref:\`int\<class_int\>\`)
  \|void\|                                                    :ref:\`set_item_indent\<class_PopupMenu_method_set_item_indent\>\`(index: :ref:\`int\<class_int\>\`, indent: :ref:\`int\<class_int\>\`)
  \|void\|                                                    :ref:\`set_item_language\<class_PopupMenu_method_set_item_language\>\`(index: :ref:\`int\<class_int\>\`, language: :ref:\`String\<class_String\>\`)
  \|void\|                                                    :ref:\`set_item_metadata\<class_PopupMenu_method_set_item_metadata\>\`(index: :ref:\`int\<class_int\>\`, metadata: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                    :ref:\`set_item_multistate\<class_PopupMenu_method_set_item_multistate\>\`(index: :ref:\`int\<class_int\>\`, state: :ref:\`int\<class_int\>\`)
  \|void\|                                                    :ref:\`set_item_multistate_max\<class_PopupMenu_method_set_item_multistate_max\>\`(index: :ref:\`int\<class_int\>\`, max_states: :ref:\`int\<class_int\>\`)
  \|void\|                                                    :ref:\`set_item_shortcut\<class_PopupMenu_method_set_item_shortcut\>\`(index: :ref:\`int\<class_int\>\`, shortcut: :ref:\`Shortcut\<class_Shortcut\>\`, global: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                    :ref:\`set_item_shortcut_disabled\<class_PopupMenu_method_set_item_shortcut_disabled\>\`(index: :ref:\`int\<class_int\>\`, disabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                    :ref:\`set_item_submenu\<class_PopupMenu_method_set_item_submenu\>\`(index: :ref:\`int\<class_int\>\`, submenu: :ref:\`String\<class_String\>\`)
  \|void\|                                                    :ref:\`set_item_submenu_node\<class_PopupMenu_method_set_item_submenu_node\>\`(index: :ref:\`int\<class_int\>\`, submenu: :ref:\`PopupMenu\<class_PopupMenu\>\`)
  \|void\|                                                    :ref:\`set_item_text\<class_PopupMenu_method_set_item_text\>\`(index: :ref:\`int\<class_int\>\`, text: :ref:\`String\<class_String\>\`)
  \|void\|                                                    :ref:\`set_item_text_direction\<class_PopupMenu_method_set_item_text_direction\>\`(index: :ref:\`int\<class_int\>\`, direction: :ref:\`TextDirection\<enum_Control_TextDirection\>\`)
  \|void\|                                                    :ref:\`set_item_tooltip\<class_PopupMenu_method_set_item_tooltip\>\`(index: :ref:\`int\<class_int\>\`, tooltip: :ref:\`String\<class_String\>\`)
  \|void\|                                                    :ref:\`toggle_item_checked\<class_PopupMenu_method_toggle_item_checked\>\`(index: :ref:\`int\<class_int\>\`)
  \|void\|                                                    :ref:\`toggle_item_multistate\<class_PopupMenu_method_toggle_item_multistate\>\`(index: :ref:\`int\<class_int\>\`)
  ----------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- --------------------------------------------------------------------------------------------------- -----------------------------------------------------
  :ref:\`Color\<class_Color\>\`           :ref:\`font_accelerator_color\<class_PopupMenu_theme_color_font_accelerator_color\>\`               `Color(0.7, 0.7, 0.7, 0.8)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_color\<class_PopupMenu_theme_color_font_color\>\`                                       `Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_disabled_color\<class_PopupMenu_theme_color_font_disabled_color\>\`                     `Color(0.4, 0.4, 0.4, 0.8)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_hover_color\<class_PopupMenu_theme_color_font_hover_color\>\`                           `Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_outline_color\<class_PopupMenu_theme_color_font_outline_color\>\`                       `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_separator_color\<class_PopupMenu_theme_color_font_separator_color\>\`                   `Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_separator_outline_color\<class_PopupMenu_theme_color_font_separator_outline_color\>\`   `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`gutter_compact\<class_PopupMenu_theme_constant_gutter_compact\>\`                            `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`h_separation\<class_PopupMenu_theme_constant_h_separation\>\`                                `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`icon_max_width\<class_PopupMenu_theme_constant_icon_max_width\>\`                            `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`indent\<class_PopupMenu_theme_constant_indent\>\`                                            `10`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`item_end_padding\<class_PopupMenu_theme_constant_item_end_padding\>\`                        `2`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`item_start_padding\<class_PopupMenu_theme_constant_item_start_padding\>\`                    `2`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`outline_size\<class_PopupMenu_theme_constant_outline_size\>\`                                `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`separator_outline_size\<class_PopupMenu_theme_constant_separator_outline_size\>\`            `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`v_separation\<class_PopupMenu_theme_constant_v_separation\>\`                                `4`{.docutils .literal}
  :ref:\`Font\<class_Font\>\`             :ref:\`font\<class_PopupMenu_theme_font_font\>\`                                                     
  :ref:\`Font\<class_Font\>\`             :ref:\`font_separator\<class_PopupMenu_theme_font_font_separator\>\`                                 
  :ref:\`int\<class_int\>\`               :ref:\`font_separator_size\<class_PopupMenu_theme_font_size_font_separator_size\>\`                  
  :ref:\`int\<class_int\>\`               :ref:\`font_size\<class_PopupMenu_theme_font_size_font_size\>\`                                      
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`checked\<class_PopupMenu_theme_icon_checked\>\`                                               
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`checked_disabled\<class_PopupMenu_theme_icon_checked_disabled\>\`                             
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`radio_checked\<class_PopupMenu_theme_icon_radio_checked\>\`                                   
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`radio_checked_disabled\<class_PopupMenu_theme_icon_radio_checked_disabled\>\`                 
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`radio_unchecked\<class_PopupMenu_theme_icon_radio_unchecked\>\`                               
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`radio_unchecked_disabled\<class_PopupMenu_theme_icon_radio_unchecked_disabled\>\`             
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`submenu\<class_PopupMenu_theme_icon_submenu\>\`                                               
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`submenu_mirrored\<class_PopupMenu_theme_icon_submenu_mirrored\>\`                             
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`unchecked\<class_PopupMenu_theme_icon_unchecked\>\`                                           
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`unchecked_disabled\<class_PopupMenu_theme_icon_unchecked_disabled\>\`                         
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`hover\<class_PopupMenu_theme_style_hover\>\`                                                  
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`labeled_separator_left\<class_PopupMenu_theme_style_labeled_separator_left\>\`                
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`labeled_separator_right\<class_PopupMenu_theme_style_labeled_separator_right\>\`              
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`panel\<class_PopupMenu_theme_style_panel\>\`                                                  
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`separator\<class_PopupMenu_theme_style_separator\>\`                                          
  --------------------------------------- --------------------------------------------------------------------------------------------------- -----------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**id_focused**(id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PopupMenu_signal_id_focused\>\`

Emitted when the user navigated to an item of some `id`{.docutils
.literal} using the
:ref:\`ProjectSettings.input/ui_up\<class_ProjectSettings_property_input/ui_up\>\`
or
:ref:\`ProjectSettings.input/ui_down\<class_ProjectSettings_property_input/ui_down\>\`
input action.

------------------------------------------------------------------------

**id_pressed**(id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PopupMenu_signal_id_pressed\>\`

Emitted when an item of some `id`{.docutils .literal} is pressed. Also
emitted when its accelerator is activated on macOS.

**Note:** If `id`{.docutils .literal} is negative (either explicitly or
due to overflow), this will return the corresponding index instead.

------------------------------------------------------------------------

**index_pressed**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PopupMenu_signal_index_pressed\>\`

Emitted when an item of some `index`{.docutils .literal} is pressed.
Also emitted when its accelerator is activated on macOS.

------------------------------------------------------------------------

**menu_changed**() :ref:\`🔗\<class_PopupMenu_signal_menu_changed\>\`

Emitted when any item is added, modified or removed.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **allow_search** = `true`{.docutils
.literal} :ref:\`🔗\<class_PopupMenu_property_allow_search\>\`

- \|void\| **set_allow_search**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_allow_search**()

If `true`{.docutils .literal}, allows navigating **PopupMenu** with
letter keys.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **hide_on_checkable_item_selection** =
`true`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_property_hide_on_checkable_item_selection\>\`

- \|void\| **set_hide_on_checkable_item_selection**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_hide_on_checkable_item_selection**()

If `true`{.docutils .literal}, hides the **PopupMenu** when a checkbox
or radio button is selected.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **hide_on_item_selection** =
`true`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_property_hide_on_item_selection\>\`

- \|void\| **set_hide_on_item_selection**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_hide_on_item_selection**()

If `true`{.docutils .literal}, hides the **PopupMenu** when an item is
selected.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **hide_on_state_item_selection** =
`false`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_property_hide_on_state_item_selection\>\`

- \|void\| **set_hide_on_state_item_selection**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_hide_on_state_item_selection**()

If `true`{.docutils .literal}, hides the **PopupMenu** when a state item
is selected.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **item_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_property_item_count\>\`

- \|void\| **set_item_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_item_count**()

The number of items currently in the list.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **prefer_native_menu** = `false`{.docutils
.literal} :ref:\`🔗\<class_PopupMenu_property_prefer_native_menu\>\`

- \|void\| **set_prefer_native_menu**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_prefer_native_menu**()

If `true`{.docutils .literal}, :ref:\`MenuBar\<class_MenuBar\>\` will
use native menu when supported.

**Note:** If **PopupMenu** is linked to
:ref:\`StatusIndicator\<class_StatusIndicator\>\`,
:ref:\`MenuBar\<class_MenuBar\>\`, or another **PopupMenu** item it can
use native menu regardless of this property, use
:ref:\`is_native_menu()\<class_PopupMenu_method_is_native_menu\>\` to
check it.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shrink_height** = `true`{.docutils
.literal} :ref:\`🔗\<class_PopupMenu_property_shrink_height\>\`

- \|void\| **set_shrink_height**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_shrink_height**()

If `true`{.docutils .literal}, shrinks **PopupMenu** to minimum height
when it\'s shown.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shrink_width** = `true`{.docutils
.literal} :ref:\`🔗\<class_PopupMenu_property_shrink_width\>\`

- \|void\| **set_shrink_width**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_shrink_width**()

If `true`{.docutils .literal}, shrinks **PopupMenu** to minimum width
when it\'s shown.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **submenu_popup_delay** = `0.2`{.docutils
.literal} :ref:\`🔗\<class_PopupMenu_property_submenu_popup_delay\>\`

- \|void\| **set_submenu_popup_delay**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_submenu_popup_delay**()

Sets the delay time in seconds for the submenu item to popup on mouse
hovering. If the popup menu is added as a child of another (acting as a
submenu), it will inherit the delay time of the parent menu item.

**Note:** If the mouse is exiting a submenu item with an open submenu
and enters a different submenu item, the submenu popup delay time is
affected by the direction of the mouse movement toward the open submenu.
If the mouse is moving toward the submenu, the open submenu will wait
approximately `0.5`{.docutils .literal} seconds before closing, which
then allows the hovered submenu item to open. This additional delay
allows the mouse time to move to the open submenu across other menu
items without prematurely closing. If the mouse is not moving toward the
open submenu, for example in a downward direction, the open submenu will
close immediately.

------------------------------------------------------------------------

:ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\` **system_menu_id** =
`0`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_property_system_menu_id\>\`

- \|void\| **set_system_menu**(value:
  :ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\`)
- :ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\`
  **get_system_menu**()

If set to one of the values of
:ref:\`SystemMenus\<enum_NativeMenu_SystemMenus\>\`, this **PopupMenu**
is bound to the special system menu. Only one **PopupMenu** can be bound
to each special menu at a time.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **activate_item_by_event**(event:
:ref:\`InputEvent\<class_InputEvent\>\`, for_global_only:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_PopupMenu_method_activate_item_by_event\>\`

Checks the provided `event`{.docutils .literal} against the
**PopupMenu**\'s shortcuts and accelerators, and activates the first
item with matching events. If `for_global_only`{.docutils .literal} is
`true`{.docutils .literal}, only shortcuts and accelerators with
`global`{.docutils .literal} set to `true`{.docutils .literal} will be
called.

Returns `true`{.docutils .literal} if an item was successfully
activated.

**Note:** Certain :ref:\`Control\<class_Control\>\`s, such as
:ref:\`MenuButton\<class_MenuButton\>\`, will call this method
automatically.

------------------------------------------------------------------------

\|void\| **add_check_item**(label: :ref:\`String\<class_String\>\`, id:
:ref:\`int\<class_int\>\` = -1, accel:
:ref:\`Key\<enum_@GlobalScope_Key\>\` = 0)
:ref:\`🔗\<class_PopupMenu_method_add_check_item\>\`

Adds a new checkable item with text `label`{.docutils .literal}.

An `id`{.docutils .literal} can optionally be provided, as well as an
accelerator (`accel`{.docutils .literal}). If no `id`{.docutils
.literal} is provided, one will be created from the index. If no
`accel`{.docutils .literal} is provided, then the default value of 0
(corresponding to
:ref:\`@GlobalScope.KEY_NONE\<class_@GlobalScope_constant_KEY_NONE\>\`)
will be assigned to the item (which means it won\'t have any
accelerator). See
:ref:\`get_item_accelerator()\<class_PopupMenu_method_get_item_accelerator\>\`
for more info on accelerators.

**Note:** Checkable items just display a checkmark, but don\'t have any
built-in checking behavior and must be checked/unchecked manually. See
:ref:\`set_item_checked()\<class_PopupMenu_method_set_item_checked\>\`
for more info on how to control it.

------------------------------------------------------------------------

\|void\| **add_check_shortcut**(shortcut:
:ref:\`Shortcut\<class_Shortcut\>\`, id: :ref:\`int\<class_int\>\` = -1,
global: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_PopupMenu_method_add_check_shortcut\>\`

Adds a new checkable item and assigns the specified
:ref:\`Shortcut\<class_Shortcut\>\` to it. Sets the label of the
checkbox to the :ref:\`Shortcut\<class_Shortcut\>\`\'s name.

An `id`{.docutils .literal} can optionally be provided. If no
`id`{.docutils .literal} is provided, one will be created from the
index.

**Note:** Checkable items just display a checkmark, but don\'t have any
built-in checking behavior and must be checked/unchecked manually. See
:ref:\`set_item_checked()\<class_PopupMenu_method_set_item_checked\>\`
for more info on how to control it.

------------------------------------------------------------------------

\|void\| **add_icon_check_item**(texture:
:ref:\`Texture2D\<class_Texture2D\>\`, label:
:ref:\`String\<class_String\>\`, id: :ref:\`int\<class_int\>\` = -1,
accel: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0)
:ref:\`🔗\<class_PopupMenu_method_add_icon_check_item\>\`

Adds a new checkable item with text `label`{.docutils .literal} and icon
`texture`{.docutils .literal}.

An `id`{.docutils .literal} can optionally be provided, as well as an
accelerator (`accel`{.docutils .literal}). If no `id`{.docutils
.literal} is provided, one will be created from the index. If no
`accel`{.docutils .literal} is provided, then the default value of 0
(corresponding to
:ref:\`@GlobalScope.KEY_NONE\<class_@GlobalScope_constant_KEY_NONE\>\`)
will be assigned to the item (which means it won\'t have any
accelerator). See
:ref:\`get_item_accelerator()\<class_PopupMenu_method_get_item_accelerator\>\`
for more info on accelerators.

**Note:** Checkable items just display a checkmark, but don\'t have any
built-in checking behavior and must be checked/unchecked manually. See
:ref:\`set_item_checked()\<class_PopupMenu_method_set_item_checked\>\`
for more info on how to control it.

------------------------------------------------------------------------

\|void\| **add_icon_check_shortcut**(texture:
:ref:\`Texture2D\<class_Texture2D\>\`, shortcut:
:ref:\`Shortcut\<class_Shortcut\>\`, id: :ref:\`int\<class_int\>\` = -1,
global: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_PopupMenu_method_add_icon_check_shortcut\>\`

Adds a new checkable item and assigns the specified
:ref:\`Shortcut\<class_Shortcut\>\` and icon `texture`{.docutils
.literal} to it. Sets the label of the checkbox to the
:ref:\`Shortcut\<class_Shortcut\>\`\'s name.

An `id`{.docutils .literal} can optionally be provided. If no
`id`{.docutils .literal} is provided, one will be created from the
index.

**Note:** Checkable items just display a checkmark, but don\'t have any
built-in checking behavior and must be checked/unchecked manually. See
:ref:\`set_item_checked()\<class_PopupMenu_method_set_item_checked\>\`
for more info on how to control it.

------------------------------------------------------------------------

\|void\| **add_icon_item**(texture:
:ref:\`Texture2D\<class_Texture2D\>\`, label:
:ref:\`String\<class_String\>\`, id: :ref:\`int\<class_int\>\` = -1,
accel: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0)
:ref:\`🔗\<class_PopupMenu_method_add_icon_item\>\`

Adds a new item with text `label`{.docutils .literal} and icon
`texture`{.docutils .literal}.

An `id`{.docutils .literal} can optionally be provided, as well as an
accelerator (`accel`{.docutils .literal}). If no `id`{.docutils
.literal} is provided, one will be created from the index. If no
`accel`{.docutils .literal} is provided, then the default value of 0
(corresponding to
:ref:\`@GlobalScope.KEY_NONE\<class_@GlobalScope_constant_KEY_NONE\>\`)
will be assigned to the item (which means it won\'t have any
accelerator). See
:ref:\`get_item_accelerator()\<class_PopupMenu_method_get_item_accelerator\>\`
for more info on accelerators.

------------------------------------------------------------------------

\|void\| **add_icon_radio_check_item**(texture:
:ref:\`Texture2D\<class_Texture2D\>\`, label:
:ref:\`String\<class_String\>\`, id: :ref:\`int\<class_int\>\` = -1,
accel: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0)
:ref:\`🔗\<class_PopupMenu_method_add_icon_radio_check_item\>\`

Same as
:ref:\`add_icon_check_item()\<class_PopupMenu_method_add_icon_check_item\>\`,
but uses a radio check button.

------------------------------------------------------------------------

\|void\| **add_icon_radio_check_shortcut**(texture:
:ref:\`Texture2D\<class_Texture2D\>\`, shortcut:
:ref:\`Shortcut\<class_Shortcut\>\`, id: :ref:\`int\<class_int\>\` = -1,
global: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_PopupMenu_method_add_icon_radio_check_shortcut\>\`

Same as
:ref:\`add_icon_check_shortcut()\<class_PopupMenu_method_add_icon_check_shortcut\>\`,
but uses a radio check button.

------------------------------------------------------------------------

\|void\| **add_icon_shortcut**(texture:
:ref:\`Texture2D\<class_Texture2D\>\`, shortcut:
:ref:\`Shortcut\<class_Shortcut\>\`, id: :ref:\`int\<class_int\>\` = -1,
global: :ref:\`bool\<class_bool\>\` = false, allow_echo:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_PopupMenu_method_add_icon_shortcut\>\`

Adds a new item and assigns the specified
:ref:\`Shortcut\<class_Shortcut\>\` and icon `texture`{.docutils
.literal} to it. Sets the label of the checkbox to the
:ref:\`Shortcut\<class_Shortcut\>\`\'s name.

An `id`{.docutils .literal} can optionally be provided. If no
`id`{.docutils .literal} is provided, one will be created from the
index.

If `allow_echo`{.docutils .literal} is `true`{.docutils .literal}, the
shortcut can be activated with echo events.

------------------------------------------------------------------------

\|void\| **add_item**(label: :ref:\`String\<class_String\>\`, id:
:ref:\`int\<class_int\>\` = -1, accel:
:ref:\`Key\<enum_@GlobalScope_Key\>\` = 0)
:ref:\`🔗\<class_PopupMenu_method_add_item\>\`

Adds a new item with text `label`{.docutils .literal}.

An `id`{.docutils .literal} can optionally be provided, as well as an
accelerator (`accel`{.docutils .literal}). If no `id`{.docutils
.literal} is provided, one will be created from the index. If no
`accel`{.docutils .literal} is provided, then the default value of 0
(corresponding to
:ref:\`@GlobalScope.KEY_NONE\<class_@GlobalScope_constant_KEY_NONE\>\`)
will be assigned to the item (which means it won\'t have any
accelerator). See
:ref:\`get_item_accelerator()\<class_PopupMenu_method_get_item_accelerator\>\`
for more info on accelerators.

**Note:** The provided `id`{.docutils .literal} is used only in
:ref:\`id_pressed\<class_PopupMenu_signal_id_pressed\>\` and
:ref:\`id_focused\<class_PopupMenu_signal_id_focused\>\` signals. It\'s
not related to the `index`{.docutils .literal} arguments in e.g.
:ref:\`set_item_checked()\<class_PopupMenu_method_set_item_checked\>\`.

------------------------------------------------------------------------

\|void\| **add_multistate_item**(label: :ref:\`String\<class_String\>\`,
max_states: :ref:\`int\<class_int\>\`, default_state:
:ref:\`int\<class_int\>\` = 0, id: :ref:\`int\<class_int\>\` = -1,
accel: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0)
:ref:\`🔗\<class_PopupMenu_method_add_multistate_item\>\`

Adds a new multistate item with text `label`{.docutils .literal}.

Contrarily to normal binary items, multistate items can have more than
two states, as defined by `max_states`{.docutils .literal}. The default
value is defined by `default_state`{.docutils .literal}.

An `id`{.docutils .literal} can optionally be provided, as well as an
accelerator (`accel`{.docutils .literal}). If no `id`{.docutils
.literal} is provided, one will be created from the index. If no
`accel`{.docutils .literal} is provided, then the default value of 0
(corresponding to
:ref:\`@GlobalScope.KEY_NONE\<class_@GlobalScope_constant_KEY_NONE\>\`)
will be assigned to the item (which means it won\'t have any
accelerator). See
:ref:\`get_item_accelerator()\<class_PopupMenu_method_get_item_accelerator\>\`
for more info on accelerators.

``` literal-block

func _ready():
    add_multistate_item("Item", 3, 0)

    index_pressed.connect(func(index: int):
            toggle_item_multistate(index)
            match get_item_multistate(index):
                0:
                    print("First state")
                1:
                    print("Second state")
                2:
                    print("Third state")
        )
```

**Note:** Multistate items don\'t update their state automatically and
must be done manually. See
:ref:\`toggle_item_multistate()\<class_PopupMenu_method_toggle_item_multistate\>\`,
:ref:\`set_item_multistate()\<class_PopupMenu_method_set_item_multistate\>\`
and
:ref:\`get_item_multistate()\<class_PopupMenu_method_get_item_multistate\>\`
for more info on how to control it.

------------------------------------------------------------------------

\|void\| **add_radio_check_item**(label:
:ref:\`String\<class_String\>\`, id: :ref:\`int\<class_int\>\` = -1,
accel: :ref:\`Key\<enum_@GlobalScope_Key\>\` = 0)
:ref:\`🔗\<class_PopupMenu_method_add_radio_check_item\>\`

Adds a new radio check button with text `label`{.docutils .literal}.

An `id`{.docutils .literal} can optionally be provided, as well as an
accelerator (`accel`{.docutils .literal}). If no `id`{.docutils
.literal} is provided, one will be created from the index. If no
`accel`{.docutils .literal} is provided, then the default value of 0
(corresponding to
:ref:\`@GlobalScope.KEY_NONE\<class_@GlobalScope_constant_KEY_NONE\>\`)
will be assigned to the item (which means it won\'t have any
accelerator). See
:ref:\`get_item_accelerator()\<class_PopupMenu_method_get_item_accelerator\>\`
for more info on accelerators.

**Note:** Checkable items just display a checkmark, but don\'t have any
built-in checking behavior and must be checked/unchecked manually. See
:ref:\`set_item_checked()\<class_PopupMenu_method_set_item_checked\>\`
for more info on how to control it.

------------------------------------------------------------------------

\|void\| **add_radio_check_shortcut**(shortcut:
:ref:\`Shortcut\<class_Shortcut\>\`, id: :ref:\`int\<class_int\>\` = -1,
global: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_PopupMenu_method_add_radio_check_shortcut\>\`

Adds a new radio check button and assigns a
:ref:\`Shortcut\<class_Shortcut\>\` to it. Sets the label of the
checkbox to the :ref:\`Shortcut\<class_Shortcut\>\`\'s name.

An `id`{.docutils .literal} can optionally be provided. If no
`id`{.docutils .literal} is provided, one will be created from the
index.

**Note:** Checkable items just display a checkmark, but don\'t have any
built-in checking behavior and must be checked/unchecked manually. See
:ref:\`set_item_checked()\<class_PopupMenu_method_set_item_checked\>\`
for more info on how to control it.

------------------------------------------------------------------------

\|void\| **add_separator**(label: :ref:\`String\<class_String\>\` =
\"\", id: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_PopupMenu_method_add_separator\>\`

Adds a separator between items. Separators also occupy an index, which
you can set by using the `id`{.docutils .literal} parameter.

A `label`{.docutils .literal} can optionally be provided, which will
appear at the center of the separator.

------------------------------------------------------------------------

\|void\| **add_shortcut**(shortcut: :ref:\`Shortcut\<class_Shortcut\>\`,
id: :ref:\`int\<class_int\>\` = -1, global: :ref:\`bool\<class_bool\>\`
= false, allow_echo: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_PopupMenu_method_add_shortcut\>\`

Adds a :ref:\`Shortcut\<class_Shortcut\>\`.

An `id`{.docutils .literal} can optionally be provided. If no
`id`{.docutils .literal} is provided, one will be created from the
index.

If `allow_echo`{.docutils .literal} is `true`{.docutils .literal}, the
shortcut can be activated with echo events.

------------------------------------------------------------------------

\|void\| **add_submenu_item**(label: :ref:\`String\<class_String\>\`,
submenu: :ref:\`String\<class_String\>\`, id: :ref:\`int\<class_int\>\`
= -1) :ref:\`🔗\<class_PopupMenu_method_add_submenu_item\>\`

**Deprecated:** Prefer using
:ref:\`add_submenu_node_item()\<class_PopupMenu_method_add_submenu_node_item\>\`
instead.

Adds an item that will act as a submenu of the parent **PopupMenu** node
when clicked. The `submenu`{.docutils .literal} argument must be the
name of an existing **PopupMenu** that has been added as a child to this
node. This submenu will be shown when the item is clicked, hovered for
long enough, or activated using the `ui_select`{.docutils .literal} or
`ui_right`{.docutils .literal} input actions.

An `id`{.docutils .literal} can optionally be provided. If no
`id`{.docutils .literal} is provided, one will be created from the
index.

------------------------------------------------------------------------

\|void\| **add_submenu_node_item**(label:
:ref:\`String\<class_String\>\`, submenu:
:ref:\`PopupMenu\<class_PopupMenu\>\`, id: :ref:\`int\<class_int\>\` =
-1) :ref:\`🔗\<class_PopupMenu_method_add_submenu_node_item\>\`

Adds an item that will act as a submenu of the parent **PopupMenu** node
when clicked. This submenu will be shown when the item is clicked,
hovered for long enough, or activated using the `ui_select`{.docutils
.literal} or `ui_right`{.docutils .literal} input actions.

`submenu`{.docutils .literal} must be either child of this **PopupMenu**
or has no parent node (in which case it will be automatically added as a
child). If the `submenu`{.docutils .literal} popup has another parent,
this method will fail.

An `id`{.docutils .literal} can optionally be provided. If no
`id`{.docutils .literal} is provided, one will be created from the
index.

------------------------------------------------------------------------

\|void\| **clear**(free_submenus: :ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_PopupMenu_method_clear\>\`

Removes all items from the **PopupMenu**. If `free_submenus`{.docutils
.literal} is `true`{.docutils .literal}, the submenu nodes are
automatically freed.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_focused_item**() \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_focused_item\>\`

Returns the index of the currently focused item. Returns [`-1`{.docutils
.literal}](.pre) if no item is focused.

------------------------------------------------------------------------

:ref:\`Key\<enum_@GlobalScope_Key\>\` **get_item_accelerator**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_accelerator\>\`

Returns the accelerator of the item at the given `index`{.docutils
.literal}. An accelerator is a keyboard shortcut that can be pressed to
trigger the menu button even if it\'s not currently open. The return
value is an integer which is generally a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`). If no
accelerator is defined for the specified `index`{.docutils .literal},
:ref:\`get_item_accelerator()\<class_PopupMenu_method_get_item_accelerator\>\`
returns `0`{.docutils .literal} (corresponding to
:ref:\`@GlobalScope.KEY_NONE\<class_@GlobalScope_constant_KEY_NONE\>\`).

------------------------------------------------------------------------

:ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`
**get_item_auto_translate_mode**(index: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_auto_translate_mode\>\`

Returns the auto translate mode of the item at the given
`index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_item_icon**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_icon\>\`

Returns the icon of the item at the given `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_item_icon_max_width**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_icon_max_width\>\`

Returns the maximum allowed width of the icon for the item at the given
`index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_item_icon_modulate**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_icon_modulate\>\`

Returns a :ref:\`Color\<class_Color\>\` modulating the item\'s icon at
the given `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_item_id**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_id\>\`

Returns the ID of the item at the given `index`{.docutils .literal}.
`id`{.docutils .literal} can be manually assigned, while index can not.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_item_indent**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_indent\>\`

Returns the horizontal offset of the item at the given `index`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_item_index**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_index\>\`

Returns the index of the item containing the specified `id`{.docutils
.literal}. Index is automatically assigned to each item by the engine
and can not be set manually.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_item_language**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_language\>\`

Returns item\'s text language code.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_item_metadata**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_metadata\>\`

Returns the metadata of the specified item, which might be of any type.
You can set it with
:ref:\`set_item_metadata()\<class_PopupMenu_method_set_item_metadata\>\`,
which provides a simple way of assigning context data to items.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_item_multistate**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_multistate\>\`

Returns the state of the item at the given `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_item_multistate_max**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_multistate_max\>\`

Returns the max states of the item at the given `index`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Shortcut\<class_Shortcut\>\` **get_item_shortcut**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_shortcut\>\`

Returns the :ref:\`Shortcut\<class_Shortcut\>\` associated with the item
at the given `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_item_submenu**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_submenu\>\`

**Deprecated:** Prefer using
:ref:\`get_item_submenu_node()\<class_PopupMenu_method_get_item_submenu_node\>\`
instead.

Returns the submenu name of the item at the given `index`{.docutils
.literal}. See
:ref:\`add_submenu_item()\<class_PopupMenu_method_add_submenu_item\>\`
for more info on how to add a submenu.

------------------------------------------------------------------------

:ref:\`PopupMenu\<class_PopupMenu\>\` **get_item_submenu_node**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_submenu_node\>\`

Returns the submenu of the item at the given `index`{.docutils
.literal}, or `null`{.docutils .literal} if no submenu was added. See
:ref:\`add_submenu_node_item()\<class_PopupMenu_method_add_submenu_node_item\>\`
for more info on how to add a submenu.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_item_text**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_text\>\`

Returns the text of the item at the given `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`TextDirection\<enum_Control_TextDirection\>\`
**get_item_text_direction**(index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_text_direction\>\`

Returns item\'s text base writing direction.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_item_tooltip**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_get_item_tooltip\>\`

Returns the tooltip associated with the item at the given
`index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_item_checkable**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_is_item_checkable\>\`

Returns `true`{.docutils .literal} if the item at the given
`index`{.docutils .literal} is checkable in some way, i.e. if it has a
checkbox or radio button.

**Note:** Checkable items just display a checkmark or radio button, but
don\'t have any built-in checking behavior and must be checked/unchecked
manually.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_item_checked**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_is_item_checked\>\`

Returns `true`{.docutils .literal} if the item at the given
`index`{.docutils .literal} is checked.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_item_disabled**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_is_item_disabled\>\`

Returns `true`{.docutils .literal} if the item at the given
`index`{.docutils .literal} is disabled. When it is disabled it can\'t
be selected, or its action invoked.

See
:ref:\`set_item_disabled()\<class_PopupMenu_method_set_item_disabled\>\`
for more info on how to disable an item.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_item_radio_checkable**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_is_item_radio_checkable\>\`

Returns `true`{.docutils .literal} if the item at the given
`index`{.docutils .literal} has radio button-style checkability.

**Note:** This is purely cosmetic; you must add the logic for
checking/unchecking items in radio groups.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_item_separator**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_is_item_separator\>\`

Returns `true`{.docutils .literal} if the item is a separator. If it is,
it will be displayed as a line. See
:ref:\`add_separator()\<class_PopupMenu_method_add_separator\>\` for
more info on how to add a separator.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_item_shortcut_disabled**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_PopupMenu_method_is_item_shortcut_disabled\>\`

Returns `true`{.docutils .literal} if the specified item\'s shortcut is
disabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_native_menu**() \|const\|
:ref:\`🔗\<class_PopupMenu_method_is_native_menu\>\`

Returns `true`{.docutils .literal} if the system native menu is
supported and currently used by this **PopupMenu**.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_system_menu**() \|const\|
:ref:\`🔗\<class_PopupMenu_method_is_system_menu\>\`

Returns `true`{.docutils .literal} if the menu is bound to the special
system menu.

------------------------------------------------------------------------

\|void\| **remove_item**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PopupMenu_method_remove_item\>\`

Removes the item at the given `index`{.docutils .literal} from the menu.

**Note:** The indices of items after the removed item will be shifted by
one.

------------------------------------------------------------------------

\|void\| **scroll_to_item**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PopupMenu_method_scroll_to_item\>\`

Moves the scroll view to make the item at the given `index`{.docutils
.literal} visible.

------------------------------------------------------------------------

\|void\| **set_focused_item**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_focused_item\>\`

Sets the currently focused item as the given `index`{.docutils
.literal}.

Passing [`-1`{.docutils .literal}](.pre) as the index makes so that no
item is focused.

------------------------------------------------------------------------

\|void\| **set_item_accelerator**(index: :ref:\`int\<class_int\>\`,
accel: :ref:\`Key\<enum_@GlobalScope_Key\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_accelerator\>\`

Sets the accelerator of the item at the given `index`{.docutils
.literal}. An accelerator is a keyboard shortcut that can be pressed to
trigger the menu button even if it\'s not currently open.
`accel`{.docutils .literal} is generally a combination of
:ref:\`KeyModifierMask\<enum_@GlobalScope_KeyModifierMask\>\`s and
:ref:\`Key\<enum_@GlobalScope_Key\>\`s using bitwise OR such as
`KEY_MASK_CTRL | KEY_A`{.docutils .literal} (:kbd:\`Ctrl + A\`).

------------------------------------------------------------------------

\|void\| **set_item_as_checkable**(index: :ref:\`int\<class_int\>\`,
enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_as_checkable\>\`

Sets whether the item at the given `index`{.docutils .literal} has a
checkbox. If `false`{.docutils .literal}, sets the type of the item to
plain text.

**Note:** Checkable items just display a checkmark, but don\'t have any
built-in checking behavior and must be checked/unchecked manually.

------------------------------------------------------------------------

\|void\| **set_item_as_radio_checkable**(index:
:ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_as_radio_checkable\>\`

Sets the type of the item at the given `index`{.docutils .literal} to
radio button. If `false`{.docutils .literal}, sets the type of the item
to plain text.

------------------------------------------------------------------------

\|void\| **set_item_as_separator**(index: :ref:\`int\<class_int\>\`,
enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_as_separator\>\`

Mark the item at the given `index`{.docutils .literal} as a separator,
which means that it would be displayed as a line. If `false`{.docutils
.literal}, sets the type of the item to plain text.

------------------------------------------------------------------------

\|void\| **set_item_auto_translate_mode**(index:
:ref:\`int\<class_int\>\`, mode:
:ref:\`AutoTranslateMode\<enum_Node_AutoTranslateMode\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_auto_translate_mode\>\`

Sets the auto translate mode of the item at the given `index`{.docutils
.literal}.

Items use
:ref:\`Node.AUTO_TRANSLATE_MODE_INHERIT\<class_Node_constant_AUTO_TRANSLATE_MODE_INHERIT\>\`
by default, which uses the same auto translate mode as the **PopupMenu**
itself.

------------------------------------------------------------------------

\|void\| **set_item_checked**(index: :ref:\`int\<class_int\>\`, checked:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_checked\>\`

Sets the checkstate status of the item at the given `index`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **set_item_disabled**(index: :ref:\`int\<class_int\>\`,
disabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_disabled\>\`

Enables/disables the item at the given `index`{.docutils .literal}. When
it is disabled, it can\'t be selected and its action can\'t be invoked.

------------------------------------------------------------------------

\|void\| **set_item_icon**(index: :ref:\`int\<class_int\>\`, icon:
:ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_icon\>\`

Replaces the :ref:\`Texture2D\<class_Texture2D\>\` icon of the item at
the given `index`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_item_icon_max_width**(index: :ref:\`int\<class_int\>\`,
width: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_icon_max_width\>\`

Sets the maximum allowed width of the icon for the item at the given
`index`{.docutils .literal}. This limit is applied on top of the default
size of the icon and on top of
:ref:\`icon_max_width\<class_PopupMenu_theme_constant_icon_max_width\>\`.
The height is adjusted according to the icon\'s ratio.

------------------------------------------------------------------------

\|void\| **set_item_icon_modulate**(index: :ref:\`int\<class_int\>\`,
modulate: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_icon_modulate\>\`

Sets a modulating :ref:\`Color\<class_Color\>\` of the item\'s icon at
the given `index`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_item_id**(index: :ref:\`int\<class_int\>\`, id:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_id\>\`

Sets the `id`{.docutils .literal} of the item at the given
`index`{.docutils .literal}.

The `id`{.docutils .literal} is used in
:ref:\`id_pressed\<class_PopupMenu_signal_id_pressed\>\` and
:ref:\`id_focused\<class_PopupMenu_signal_id_focused\>\` signals.

------------------------------------------------------------------------

\|void\| **set_item_indent**(index: :ref:\`int\<class_int\>\`, indent:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_indent\>\`

Sets the horizontal offset of the item at the given `index`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **set_item_language**(index: :ref:\`int\<class_int\>\`,
language: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_language\>\`

Sets the language code of the text for the item at the given index to
`language`{.docutils .literal}. This is used for line-breaking and text
shaping algorithms. If `language`{.docutils .literal} is empty, the
current locale is used.

------------------------------------------------------------------------

\|void\| **set_item_metadata**(index: :ref:\`int\<class_int\>\`,
metadata: :ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_metadata\>\`

Sets the metadata of an item, which may be of any type. You can later
get it with
:ref:\`get_item_metadata()\<class_PopupMenu_method_get_item_metadata\>\`,
which provides a simple way of assigning context data to items.

------------------------------------------------------------------------

\|void\| **set_item_multistate**(index: :ref:\`int\<class_int\>\`,
state: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_multistate\>\`

Sets the state of a multistate item. See
:ref:\`add_multistate_item()\<class_PopupMenu_method_add_multistate_item\>\`
for details.

------------------------------------------------------------------------

\|void\| **set_item_multistate_max**(index: :ref:\`int\<class_int\>\`,
max_states: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_multistate_max\>\`

Sets the max states of a multistate item. See
:ref:\`add_multistate_item()\<class_PopupMenu_method_add_multistate_item\>\`
for details.

------------------------------------------------------------------------

\|void\| **set_item_shortcut**(index: :ref:\`int\<class_int\>\`,
shortcut: :ref:\`Shortcut\<class_Shortcut\>\`, global:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_PopupMenu_method_set_item_shortcut\>\`

Sets a :ref:\`Shortcut\<class_Shortcut\>\` for the item at the given
`index`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_item_shortcut_disabled**(index:
:ref:\`int\<class_int\>\`, disabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_shortcut_disabled\>\`

Disables the :ref:\`Shortcut\<class_Shortcut\>\` of the item at the
given `index`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_item_submenu**(index: :ref:\`int\<class_int\>\`, submenu:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_submenu\>\`

**Deprecated:** Prefer using
:ref:\`set_item_submenu_node()\<class_PopupMenu_method_set_item_submenu_node\>\`
instead.

Sets the submenu of the item at the given `index`{.docutils .literal}.
The submenu is the name of a child **PopupMenu** node that would be
shown when the item is clicked.

------------------------------------------------------------------------

\|void\| **set_item_submenu_node**(index: :ref:\`int\<class_int\>\`,
submenu: :ref:\`PopupMenu\<class_PopupMenu\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_submenu_node\>\`

Sets the submenu of the item at the given `index`{.docutils .literal}.
The submenu is a **PopupMenu** node that would be shown when the item is
clicked. It must either be a child of this **PopupMenu** or has no
parent (in which case it will be automatically added as a child). If the
`submenu`{.docutils .literal} popup has another parent, this method will
fail.

------------------------------------------------------------------------

\|void\| **set_item_text**(index: :ref:\`int\<class_int\>\`, text:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_text\>\`

Sets the text of the item at the given `index`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_item_text_direction**(index: :ref:\`int\<class_int\>\`,
direction: :ref:\`TextDirection\<enum_Control_TextDirection\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_text_direction\>\`

Sets item\'s text base writing direction.

------------------------------------------------------------------------

\|void\| **set_item_tooltip**(index: :ref:\`int\<class_int\>\`, tooltip:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_PopupMenu_method_set_item_tooltip\>\`

Sets the :ref:\`String\<class_String\>\` tooltip of the item at the
given `index`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **toggle_item_checked**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PopupMenu_method_toggle_item_checked\>\`

Toggles the check state of the item at the given `index`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **toggle_item_multistate**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_PopupMenu_method_toggle_item_multistate\>\`

Cycle to the next state of a multistate item. See
:ref:\`add_multistate_item()\<class_PopupMenu_method_add_multistate_item\>\`
for details.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Color\<class_Color\>\` **font_accelerator_color** =
`Color(0.7, 0.7, 0.7, 0.8)`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_theme_color_font_accelerator_color\>\`

The text :ref:\`Color\<class_Color\>\` used for shortcuts and
accelerators that show next to the menu item name when defined. See
:ref:\`get_item_accelerator()\<class_PopupMenu_method_get_item_accelerator\>\`
for more info on accelerators.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_color** =
`Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_theme_color_font_color\>\`

The default text :ref:\`Color\<class_Color\>\` for menu items\' names.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_disabled_color** =
`Color(0.4, 0.4, 0.4, 0.8)`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_theme_color_font_disabled_color\>\`

:ref:\`Color\<class_Color\>\` used for disabled menu items\' text.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_hover_color** =
`Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_theme_color_font_hover_color\>\`

:ref:\`Color\<class_Color\>\` used for the hovered text.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_outline_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_theme_color_font_outline_color\>\`

The tint of text outline of the menu item.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_separator_color** =
`Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_theme_color_font_separator_color\>\`

:ref:\`Color\<class_Color\>\` used for labeled separators\' text. See
:ref:\`add_separator()\<class_PopupMenu_method_add_separator\>\`.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_separator_outline_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_theme_color_font_separator_outline_color\>\`

The tint of text outline of the labeled separator.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **gutter_compact** = `1`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_theme_constant_gutter_compact\>\`

If not `0`{.docutils .literal}, the icon gutter will be merged with the
checkbox gutter when possible. This acts as a boolean.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **h_separation** = `4`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_theme_constant_h_separation\>\`

The horizontal space between the item\'s elements.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **icon_max_width** = `0`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_theme_constant_icon_max_width\>\`

The maximum allowed width of the item\'s icon. This limit is applied on
top of the default size of the icon, but before the value set with
:ref:\`set_item_icon_max_width()\<class_PopupMenu_method_set_item_icon_max_width\>\`.
The height is adjusted according to the icon\'s ratio.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **indent** = `10`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_theme_constant_indent\>\`

Width of the single indentation level.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **item_end_padding** = `2`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_theme_constant_item_end_padding\>\`

Horizontal padding to the right of the items (or left, in RTL layout).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **item_start_padding** = `2`{.docutils
.literal}
:ref:\`🔗\<class_PopupMenu_theme_constant_item_start_padding\>\`

Horizontal padding to the left of the items (or right, in RTL layout).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **outline_size** = `0`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_theme_constant_outline_size\>\`

The size of the item text outline.

**Note:** If using a font with
:ref:\`FontFile.multichannel_signed_distance_field\<class_FontFile_property_multichannel_signed_distance_field\>\`
enabled, its
:ref:\`FontFile.msdf_pixel_range\<class_FontFile_property_msdf_pixel_range\>\`
must be set to at least *twice* the value of
:ref:\`outline_size\<class_PopupMenu_theme_constant_outline_size\>\` for
outline rendering to look correct. Otherwise, the outline may appear to
be cut off earlier than intended.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **separator_outline_size** = `0`{.docutils
.literal}
:ref:\`🔗\<class_PopupMenu_theme_constant_separator_outline_size\>\`

The size of the labeled separator text outline.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **v_separation** = `4`{.docutils .literal}
:ref:\`🔗\<class_PopupMenu_theme_constant_v_separation\>\`

The vertical space between each menu item.

------------------------------------------------------------------------

:ref:\`Font\<class_Font\>\` **font**
:ref:\`🔗\<class_PopupMenu_theme_font_font\>\`

:ref:\`Font\<class_Font\>\` used for the menu items.

------------------------------------------------------------------------

:ref:\`Font\<class_Font\>\` **font_separator**
:ref:\`🔗\<class_PopupMenu_theme_font_font_separator\>\`

:ref:\`Font\<class_Font\>\` used for the labeled separator.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_separator_size**
:ref:\`🔗\<class_PopupMenu_theme_font_size_font_separator_size\>\`

Font size of the labeled separator.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_size**
:ref:\`🔗\<class_PopupMenu_theme_font_size_font_size\>\`

Font size of the menu items.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **checked**
:ref:\`🔗\<class_PopupMenu_theme_icon_checked\>\`

:ref:\`Texture2D\<class_Texture2D\>\` icon for the checked checkbox
items.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **checked_disabled**
:ref:\`🔗\<class_PopupMenu_theme_icon_checked_disabled\>\`

:ref:\`Texture2D\<class_Texture2D\>\` icon for the checked checkbox
items when they are disabled.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **radio_checked**
:ref:\`🔗\<class_PopupMenu_theme_icon_radio_checked\>\`

:ref:\`Texture2D\<class_Texture2D\>\` icon for the checked radio button
items.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **radio_checked_disabled**
:ref:\`🔗\<class_PopupMenu_theme_icon_radio_checked_disabled\>\`

:ref:\`Texture2D\<class_Texture2D\>\` icon for the checked radio button
items when they are disabled.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **radio_unchecked**
:ref:\`🔗\<class_PopupMenu_theme_icon_radio_unchecked\>\`

:ref:\`Texture2D\<class_Texture2D\>\` icon for the unchecked radio
button items.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **radio_unchecked_disabled**
:ref:\`🔗\<class_PopupMenu_theme_icon_radio_unchecked_disabled\>\`

:ref:\`Texture2D\<class_Texture2D\>\` icon for the unchecked radio
button items when they are disabled.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **submenu**
:ref:\`🔗\<class_PopupMenu_theme_icon_submenu\>\`

:ref:\`Texture2D\<class_Texture2D\>\` icon for the submenu arrow (for
left-to-right layouts).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **submenu_mirrored**
:ref:\`🔗\<class_PopupMenu_theme_icon_submenu_mirrored\>\`

:ref:\`Texture2D\<class_Texture2D\>\` icon for the submenu arrow (for
right-to-left layouts).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **unchecked**
:ref:\`🔗\<class_PopupMenu_theme_icon_unchecked\>\`

:ref:\`Texture2D\<class_Texture2D\>\` icon for the unchecked checkbox
items.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **unchecked_disabled**
:ref:\`🔗\<class_PopupMenu_theme_icon_unchecked_disabled\>\`

:ref:\`Texture2D\<class_Texture2D\>\` icon for the unchecked checkbox
items when they are disabled.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **hover**
:ref:\`🔗\<class_PopupMenu_theme_style_hover\>\`

:ref:\`StyleBox\<class_StyleBox\>\` displayed when the **PopupMenu**
item is hovered.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **labeled_separator_left**
:ref:\`🔗\<class_PopupMenu_theme_style_labeled_separator_left\>\`

:ref:\`StyleBox\<class_StyleBox\>\` for the left side of labeled
separator. See
:ref:\`add_separator()\<class_PopupMenu_method_add_separator\>\`.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **labeled_separator_right**
:ref:\`🔗\<class_PopupMenu_theme_style_labeled_separator_right\>\`

:ref:\`StyleBox\<class_StyleBox\>\` for the right side of labeled
separator. See
:ref:\`add_separator()\<class_PopupMenu_method_add_separator\>\`.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **panel**
:ref:\`🔗\<class_PopupMenu_theme_style_panel\>\`

:ref:\`StyleBox\<class_StyleBox\>\` for the background panel.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **separator**
:ref:\`🔗\<class_PopupMenu_theme_style_separator\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used for the separators. See
:ref:\`add_separator()\<class_PopupMenu_method_add_separator\>\`.
:::
:::::::::::
::::::::::::
