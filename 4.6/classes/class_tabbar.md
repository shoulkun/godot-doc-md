::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#tabbar .section}
[]{#class-tabbar}

# TabBar

**Inherits:** :ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A control that provides a horizontal bar with tabs.

::: {#description .classref-introduction-group .section}
## Description

A control that provides a horizontal bar with tabs. Similar to
:ref:\`TabContainer\<class_TabContainer\>\` but is only in charge of
drawing tabs, not interacting with children.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------------------------- --------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`clip_tabs\<class_TabBar_property_clip_tabs\>\`                                   `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`close_with_middle_mouse\<class_TabBar_property_close_with_middle_mouse\>\`       `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                   :ref:\`current_tab\<class_TabBar_property_current_tab\>\`                               [`-1`{.docutils .literal}](.pre)
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`deselect_enabled\<class_TabBar_property_deselect_enabled\>\`                     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`drag_to_rearrange_enabled\<class_TabBar_property_drag_to_rearrange_enabled\>\`   `false`{.docutils .literal}
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`                                focus_mode                                                                              `2`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_focus_mode\>\`)
  :ref:\`int\<class_int\>\`                                                   :ref:\`max_tab_width\<class_TabBar_property_max_tab_width\>\`                           `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`scroll_to_selected\<class_TabBar_property_scroll_to_selected\>\`                 `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`scrolling_enabled\<class_TabBar_property_scrolling_enabled\>\`                   `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`select_with_rmb\<class_TabBar_property_select_with_rmb\>\`                       `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                 :ref:\`switch_on_drag_hover\<class_TabBar_property_switch_on_drag_hover\>\`             `true`{.docutils .literal}
  :ref:\`AlignmentMode\<enum_TabBar_AlignmentMode\>\`                         :ref:\`tab_alignment\<class_TabBar_property_tab_alignment\>\`                           `0`{.docutils .literal}
  :ref:\`CloseButtonDisplayPolicy\<enum_TabBar_CloseButtonDisplayPolicy\>\`   :ref:\`tab_close_display_policy\<class_TabBar_property_tab_close_display_policy\>\`     `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                   :ref:\`tab_count\<class_TabBar_property_tab_count\>\`                                   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                   :ref:\`tabs_rearrange_group\<class_TabBar_property_tabs_rearrange_group\>\`             [`-1`{.docutils .literal}](.pre)
  --------------------------------------------------------------------------- --------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                               :ref:\`add_tab\<class_TabBar_method_add_tab\>\`(title: :ref:\`String\<class_String\>\` = \"\", icon: :ref:\`Texture2D\<class_Texture2D\>\` = null)
  \|void\|                                               :ref:\`clear_tabs\<class_TabBar_method_clear_tabs\>\`()
  \|void\|                                               :ref:\`ensure_tab_visible\<class_TabBar_method_ensure_tab_visible\>\`(idx: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`                            :ref:\`get_offset_buttons_visible\<class_TabBar_method_get_offset_buttons_visible\>\`() \|const\|
  :ref:\`int\<class_int\>\`                              :ref:\`get_previous_tab\<class_TabBar_method_get_previous_tab\>\`() \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`                  :ref:\`get_tab_button_icon\<class_TabBar_method_get_tab_button_icon\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`                  :ref:\`get_tab_icon\<class_TabBar_method_get_tab_icon\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                              :ref:\`get_tab_icon_max_width\<class_TabBar_method_get_tab_icon_max_width\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                              :ref:\`get_tab_idx_at_point\<class_TabBar_method_get_tab_idx_at_point\>\`(point: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`String\<class_String\>\`                        :ref:\`get_tab_language\<class_TabBar_method_get_tab_language\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`                      :ref:\`get_tab_metadata\<class_TabBar_method_get_tab_metadata\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                              :ref:\`get_tab_offset\<class_TabBar_method_get_tab_offset\>\`() \|const\|
  :ref:\`Rect2\<class_Rect2\>\`                          :ref:\`get_tab_rect\<class_TabBar_method_get_tab_rect\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`TextDirection\<enum_Control_TextDirection\>\`   :ref:\`get_tab_text_direction\<class_TabBar_method_get_tab_text_direction\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                        :ref:\`get_tab_title\<class_TabBar_method_get_tab_title\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                        :ref:\`get_tab_tooltip\<class_TabBar_method_get_tab_tooltip\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                            :ref:\`is_tab_disabled\<class_TabBar_method_is_tab_disabled\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                            :ref:\`is_tab_hidden\<class_TabBar_method_is_tab_hidden\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                               :ref:\`move_tab\<class_TabBar_method_move_tab\>\`(from: :ref:\`int\<class_int\>\`, to: :ref:\`int\<class_int\>\`)
  \|void\|                                               :ref:\`remove_tab\<class_TabBar_method_remove_tab\>\`(tab_idx: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`                            :ref:\`select_next_available\<class_TabBar_method_select_next_available\>\`()
  :ref:\`bool\<class_bool\>\`                            :ref:\`select_previous_available\<class_TabBar_method_select_previous_available\>\`()
  \|void\|                                               :ref:\`set_tab_button_icon\<class_TabBar_method_set_tab_button_icon\>\`(tab_idx: :ref:\`int\<class_int\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`)
  \|void\|                                               :ref:\`set_tab_disabled\<class_TabBar_method_set_tab_disabled\>\`(tab_idx: :ref:\`int\<class_int\>\`, disabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                               :ref:\`set_tab_hidden\<class_TabBar_method_set_tab_hidden\>\`(tab_idx: :ref:\`int\<class_int\>\`, hidden: :ref:\`bool\<class_bool\>\`)
  \|void\|                                               :ref:\`set_tab_icon\<class_TabBar_method_set_tab_icon\>\`(tab_idx: :ref:\`int\<class_int\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`)
  \|void\|                                               :ref:\`set_tab_icon_max_width\<class_TabBar_method_set_tab_icon_max_width\>\`(tab_idx: :ref:\`int\<class_int\>\`, width: :ref:\`int\<class_int\>\`)
  \|void\|                                               :ref:\`set_tab_language\<class_TabBar_method_set_tab_language\>\`(tab_idx: :ref:\`int\<class_int\>\`, language: :ref:\`String\<class_String\>\`)
  \|void\|                                               :ref:\`set_tab_metadata\<class_TabBar_method_set_tab_metadata\>\`(tab_idx: :ref:\`int\<class_int\>\`, metadata: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                               :ref:\`set_tab_text_direction\<class_TabBar_method_set_tab_text_direction\>\`(tab_idx: :ref:\`int\<class_int\>\`, direction: :ref:\`TextDirection\<enum_Control_TextDirection\>\`)
  \|void\|                                               :ref:\`set_tab_title\<class_TabBar_method_set_tab_title\>\`(tab_idx: :ref:\`int\<class_int\>\`, title: :ref:\`String\<class_String\>\`)
  \|void\|                                               :ref:\`set_tab_tooltip\<class_TabBar_method_set_tab_tooltip\>\`(tab_idx: :ref:\`int\<class_int\>\`, tooltip: :ref:\`String\<class_String\>\`)
  ------------------------------------------------------ ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- --------------------------------------------------------------------------------------- -------------------------------------------------------
  :ref:\`Color\<class_Color\>\`           :ref:\`drop_mark_color\<class_TabBar_theme_color_drop_mark_color\>\`                    `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_disabled_color\<class_TabBar_theme_color_font_disabled_color\>\`            `Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_hovered_color\<class_TabBar_theme_color_font_hovered_color\>\`              `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_outline_color\<class_TabBar_theme_color_font_outline_color\>\`              `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_selected_color\<class_TabBar_theme_color_font_selected_color\>\`            `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_unselected_color\<class_TabBar_theme_color_font_unselected_color\>\`        `Color(0.7, 0.7, 0.7, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`icon_disabled_color\<class_TabBar_theme_color_icon_disabled_color\>\`            `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`icon_hovered_color\<class_TabBar_theme_color_icon_hovered_color\>\`              `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`icon_selected_color\<class_TabBar_theme_color_icon_selected_color\>\`            `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`icon_unselected_color\<class_TabBar_theme_color_icon_unselected_color\>\`        `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`h_separation\<class_TabBar_theme_constant_h_separation\>\`                       `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`hover_switch_wait_msec\<class_TabBar_theme_constant_hover_switch_wait_msec\>\`   `500`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`icon_max_width\<class_TabBar_theme_constant_icon_max_width\>\`                   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`outline_size\<class_TabBar_theme_constant_outline_size\>\`                       `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`tab_separation\<class_TabBar_theme_constant_tab_separation\>\`                   `0`{.docutils .literal}
  :ref:\`Font\<class_Font\>\`             :ref:\`font\<class_TabBar_theme_font_font\>\`                                            
  :ref:\`int\<class_int\>\`               :ref:\`font_size\<class_TabBar_theme_font_size_font_size\>\`                             
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`close\<class_TabBar_theme_icon_close\>\`                                          
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`decrement\<class_TabBar_theme_icon_decrement\>\`                                  
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`decrement_highlight\<class_TabBar_theme_icon_decrement_highlight\>\`              
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`drop_mark\<class_TabBar_theme_icon_drop_mark\>\`                                  
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`increment\<class_TabBar_theme_icon_increment\>\`                                  
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`increment_highlight\<class_TabBar_theme_icon_increment_highlight\>\`              
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`button_highlight\<class_TabBar_theme_style_button_highlight\>\`                   
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`button_pressed\<class_TabBar_theme_style_button_pressed\>\`                       
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`tab_disabled\<class_TabBar_theme_style_tab_disabled\>\`                           
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`tab_focus\<class_TabBar_theme_style_tab_focus\>\`                                 
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`tab_hovered\<class_TabBar_theme_style_tab_hovered\>\`                             
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`tab_selected\<class_TabBar_theme_style_tab_selected\>\`                           
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`tab_unselected\<class_TabBar_theme_style_tab_unselected\>\`                       
  --------------------------------------- --------------------------------------------------------------------------------------- -------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**active_tab_rearranged**(idx_to: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabBar_signal_active_tab_rearranged\>\`

Emitted when the active tab is rearranged via mouse drag. See
:ref:\`drag_to_rearrange_enabled\<class_TabBar_property_drag_to_rearrange_enabled\>\`.

------------------------------------------------------------------------

**tab_button_pressed**(tab: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabBar_signal_tab_button_pressed\>\`

Emitted when a tab\'s right button is pressed. See
:ref:\`set_tab_button_icon()\<class_TabBar_method_set_tab_button_icon\>\`.

------------------------------------------------------------------------

**tab_changed**(tab: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabBar_signal_tab_changed\>\`

Emitted when switching to another tab.

------------------------------------------------------------------------

**tab_clicked**(tab: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabBar_signal_tab_clicked\>\`

Emitted when a tab is clicked, even if it is the current tab.

------------------------------------------------------------------------

**tab_close_pressed**(tab: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabBar_signal_tab_close_pressed\>\`

Emitted when a tab\'s close button is pressed or, if
:ref:\`close_with_middle_mouse\<class_TabBar_property_close_with_middle_mouse\>\`
is `true`{.docutils .literal}, when middle-clicking on a tab.

**Note:** Tabs are not removed automatically; this behavior needs to be
coded manually. For example:

------------------------------------------------------------------------

**tab_hovered**(tab: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabBar_signal_tab_hovered\>\`

Emitted when a tab is hovered by the mouse.

------------------------------------------------------------------------

**tab_rmb_clicked**(tab: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabBar_signal_tab_rmb_clicked\>\`

Emitted when a tab is right-clicked.

------------------------------------------------------------------------

**tab_selected**(tab: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabBar_signal_tab_selected\>\`

Emitted when a tab is selected via click, directional input, or script,
even if it is the current tab.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **AlignmentMode**: :ref:\`🔗\<enum_TabBar_AlignmentMode\>\`

:ref:\`AlignmentMode\<enum_TabBar_AlignmentMode\>\` **ALIGNMENT_LEFT** =
`0`{.docutils .literal}

Aligns tabs to the left.

:ref:\`AlignmentMode\<enum_TabBar_AlignmentMode\>\` **ALIGNMENT_CENTER**
= `1`{.docutils .literal}

Aligns tabs in the middle.

:ref:\`AlignmentMode\<enum_TabBar_AlignmentMode\>\` **ALIGNMENT_RIGHT**
= `2`{.docutils .literal}

Aligns tabs to the right.

:ref:\`AlignmentMode\<enum_TabBar_AlignmentMode\>\` **ALIGNMENT_MAX** =
`3`{.docutils .literal}

Represents the size of the
:ref:\`AlignmentMode\<enum_TabBar_AlignmentMode\>\` enum.

------------------------------------------------------------------------

enum **CloseButtonDisplayPolicy**:
:ref:\`🔗\<enum_TabBar_CloseButtonDisplayPolicy\>\`

:ref:\`CloseButtonDisplayPolicy\<enum_TabBar_CloseButtonDisplayPolicy\>\`
**CLOSE_BUTTON_SHOW_NEVER** = `0`{.docutils .literal}

Never show the close buttons.

:ref:\`CloseButtonDisplayPolicy\<enum_TabBar_CloseButtonDisplayPolicy\>\`
**CLOSE_BUTTON_SHOW_ACTIVE_ONLY** = `1`{.docutils .literal}

Only show the close button on the currently active tab.

:ref:\`CloseButtonDisplayPolicy\<enum_TabBar_CloseButtonDisplayPolicy\>\`
**CLOSE_BUTTON_SHOW_ALWAYS** = `2`{.docutils .literal}

Show the close button on all tabs.

:ref:\`CloseButtonDisplayPolicy\<enum_TabBar_CloseButtonDisplayPolicy\>\`
**CLOSE_BUTTON_MAX** = `3`{.docutils .literal}

Represents the size of the
:ref:\`CloseButtonDisplayPolicy\<enum_TabBar_CloseButtonDisplayPolicy\>\`
enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **clip_tabs** = `true`{.docutils .literal}
:ref:\`🔗\<class_TabBar_property_clip_tabs\>\`

- \|void\| **set_clip_tabs**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_clip_tabs**()

If `true`{.docutils .literal}, tabs overflowing this node\'s width will
be hidden, displaying two navigation buttons instead. Otherwise, this
node\'s minimum size is updated so that all tabs are visible.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **close_with_middle_mouse** =
`true`{.docutils .literal}
:ref:\`🔗\<class_TabBar_property_close_with_middle_mouse\>\`

- \|void\| **set_close_with_middle_mouse**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_close_with_middle_mouse**()

If `true`{.docutils .literal}, middle-clicking on a tab will emit the
:ref:\`tab_close_pressed\<class_TabBar_signal_tab_close_pressed\>\`
signal.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **current_tab** = [`-1`{.docutils
.literal}](.pre) :ref:\`🔗\<class_TabBar_property_current_tab\>\`

- \|void\| **set_current_tab**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_current_tab**()

The index of the current selected tab. A value of [`-1`{.docutils
.literal}](.pre) means that no tab is selected and can only be set when
:ref:\`deselect_enabled\<class_TabBar_property_deselect_enabled\>\` is
`true`{.docutils .literal} or if all tabs are hidden or disabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **deselect_enabled** = `false`{.docutils
.literal} :ref:\`🔗\<class_TabBar_property_deselect_enabled\>\`

- \|void\| **set_deselect_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_deselect_enabled**()

If `true`{.docutils .literal}, all tabs can be deselected so that no tab
is selected. Click on the current tab to deselect it.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **drag_to_rearrange_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_TabBar_property_drag_to_rearrange_enabled\>\`

- \|void\| **set_drag_to_rearrange_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_drag_to_rearrange_enabled**()

If `true`{.docutils .literal}, tabs can be rearranged with mouse drag.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_tab_width** = `0`{.docutils .literal}
:ref:\`🔗\<class_TabBar_property_max_tab_width\>\`

- \|void\| **set_max_tab_width**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max_tab_width**()

Sets the maximum width which all tabs should be limited to. Unlimited if
set to `0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **scroll_to_selected** = `true`{.docutils
.literal} :ref:\`🔗\<class_TabBar_property_scroll_to_selected\>\`

- \|void\| **set_scroll_to_selected**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_scroll_to_selected**()

If `true`{.docutils .literal}, the tab offset will be changed to keep
the currently selected tab visible.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **scrolling_enabled** = `true`{.docutils
.literal} :ref:\`🔗\<class_TabBar_property_scrolling_enabled\>\`

- \|void\| **set_scrolling_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_scrolling_enabled**()

if `true`{.docutils .literal}, the mouse\'s scroll wheel can be used to
navigate the scroll view.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **select_with_rmb** = `false`{.docutils
.literal} :ref:\`🔗\<class_TabBar_property_select_with_rmb\>\`

- \|void\| **set_select_with_rmb**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_select_with_rmb**()

If `true`{.docutils .literal}, enables selecting a tab with the right
mouse button.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **switch_on_drag_hover** = `true`{.docutils
.literal} :ref:\`🔗\<class_TabBar_property_switch_on_drag_hover\>\`

- \|void\| **set_switch_on_drag_hover**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_switch_on_drag_hover**()

If `true`{.docutils .literal}, hovering over a tab while dragging
something will switch to that tab. Does not have effect when hovering
another tab to rearrange. The delay for when this happens is dictated by
:ref:\`hover_switch_wait_msec\<class_TabBar_theme_constant_hover_switch_wait_msec\>\`.

------------------------------------------------------------------------

:ref:\`AlignmentMode\<enum_TabBar_AlignmentMode\>\` **tab_alignment** =
`0`{.docutils .literal}
:ref:\`🔗\<class_TabBar_property_tab_alignment\>\`

- \|void\| **set_tab_alignment**(value:
  :ref:\`AlignmentMode\<enum_TabBar_AlignmentMode\>\`)
- :ref:\`AlignmentMode\<enum_TabBar_AlignmentMode\>\`
  **get_tab_alignment**()

The horizontal alignment of the tabs.

------------------------------------------------------------------------

:ref:\`CloseButtonDisplayPolicy\<enum_TabBar_CloseButtonDisplayPolicy\>\`
**tab_close_display_policy** = `0`{.docutils .literal}
:ref:\`🔗\<class_TabBar_property_tab_close_display_policy\>\`

- \|void\| **set_tab_close_display_policy**(value:
  :ref:\`CloseButtonDisplayPolicy\<enum_TabBar_CloseButtonDisplayPolicy\>\`)
- :ref:\`CloseButtonDisplayPolicy\<enum_TabBar_CloseButtonDisplayPolicy\>\`
  **get_tab_close_display_policy**()

When the close button will appear on the tabs.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **tab_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_TabBar_property_tab_count\>\`

- \|void\| **set_tab_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_tab_count**()

The number of tabs currently in the bar.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **tabs_rearrange_group** = [`-1`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_TabBar_property_tabs_rearrange_group\>\`

- \|void\| **set_tabs_rearrange_group**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_tabs_rearrange_group**()

**TabBar**s with the same rearrange group ID will allow dragging the
tabs between them. Enable drag with
:ref:\`drag_to_rearrange_enabled\<class_TabBar_property_drag_to_rearrange_enabled\>\`.

Setting this to [`-1`{.docutils .literal}](.pre) will disable
rearranging between **TabBar**s.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_tab**(title: :ref:\`String\<class_String\>\` = \"\",
icon: :ref:\`Texture2D\<class_Texture2D\>\` = null)
:ref:\`🔗\<class_TabBar_method_add_tab\>\`

Adds a new tab.

------------------------------------------------------------------------

\|void\| **clear_tabs**() :ref:\`🔗\<class_TabBar_method_clear_tabs\>\`

Clears all tabs.

------------------------------------------------------------------------

\|void\| **ensure_tab_visible**(idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabBar_method_ensure_tab_visible\>\`

Moves the scroll view to make the tab visible.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_offset_buttons_visible**() \|const\|
:ref:\`🔗\<class_TabBar_method_get_offset_buttons_visible\>\`

Returns `true`{.docutils .literal} if the offset buttons (the ones that
appear when there\'s not enough space for all tabs) are visible.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_previous_tab**() \|const\|
:ref:\`🔗\<class_TabBar_method_get_previous_tab\>\`

Returns the previously active tab index.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_tab_button_icon**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabBar_method_get_tab_button_icon\>\`

Returns the icon for the right button of the tab at index
`tab_idx`{.docutils .literal} or `null`{.docutils .literal} if the right
button has no icon.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_tab_icon**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabBar_method_get_tab_icon\>\`

Returns the icon for the tab at index `tab_idx`{.docutils .literal} or
`null`{.docutils .literal} if the tab has no icon.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_tab_icon_max_width**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabBar_method_get_tab_icon_max_width\>\`

Returns the maximum allowed width of the icon for the tab at index
`tab_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_tab_idx_at_point**(point:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_TabBar_method_get_tab_idx_at_point\>\`

Returns the index of the tab at local coordinates `point`{.docutils
.literal}. Returns [`-1`{.docutils .literal}](.pre) if the point is
outside the control boundaries or if there\'s no tab at the queried
position.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_tab_language**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabBar_method_get_tab_language\>\`

Returns tab title language code.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_tab_metadata**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabBar_method_get_tab_metadata\>\`

Returns the metadata value set to the tab at index `tab_idx`{.docutils
.literal} using
:ref:\`set_tab_metadata()\<class_TabBar_method_set_tab_metadata\>\`. If
no metadata was previously set, returns `null`{.docutils .literal} by
default.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_tab_offset**() \|const\|
:ref:\`🔗\<class_TabBar_method_get_tab_offset\>\`

Returns the number of hidden tabs offsetted to the left.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **get_tab_rect**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabBar_method_get_tab_rect\>\`

Returns tab :ref:\`Rect2\<class_Rect2\>\` with local position and size.

------------------------------------------------------------------------

:ref:\`TextDirection\<enum_Control_TextDirection\>\`
**get_tab_text_direction**(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabBar_method_get_tab_text_direction\>\`

Returns tab title text base writing direction.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_tab_title**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabBar_method_get_tab_title\>\`

Returns the title of the tab at index `tab_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_tab_tooltip**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabBar_method_get_tab_tooltip\>\`

Returns the tooltip text of the tab at index `tab_idx`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_tab_disabled**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabBar_method_is_tab_disabled\>\`

Returns `true`{.docutils .literal} if the tab at index
`tab_idx`{.docutils .literal} is disabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_tab_hidden**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabBar_method_is_tab_hidden\>\`

Returns `true`{.docutils .literal} if the tab at index
`tab_idx`{.docutils .literal} is hidden.

------------------------------------------------------------------------

\|void\| **move_tab**(from: :ref:\`int\<class_int\>\`, to:
:ref:\`int\<class_int\>\`) :ref:\`🔗\<class_TabBar_method_move_tab\>\`

Moves a tab from `from`{.docutils .literal} to `to`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **remove_tab**(tab_idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabBar_method_remove_tab\>\`

Removes the tab at index `tab_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **select_next_available**()
:ref:\`🔗\<class_TabBar_method_select_next_available\>\`

Selects the first available tab with greater index than the currently
selected. Returns `true`{.docutils .literal} if tab selection changed.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **select_previous_available**()
:ref:\`🔗\<class_TabBar_method_select_previous_available\>\`

Selects the first available tab with lower index than the currently
selected. Returns `true`{.docutils .literal} if tab selection changed.

------------------------------------------------------------------------

\|void\| **set_tab_button_icon**(tab_idx: :ref:\`int\<class_int\>\`,
icon: :ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_TabBar_method_set_tab_button_icon\>\`

Sets an `icon`{.docutils .literal} for the button of the tab at index
`tab_idx`{.docutils .literal} (located to the right, before the close
button), making it visible and clickable (See
:ref:\`tab_button_pressed\<class_TabBar_signal_tab_button_pressed\>\`).
Giving it a `null`{.docutils .literal} value will hide the button.

------------------------------------------------------------------------

\|void\| **set_tab_disabled**(tab_idx: :ref:\`int\<class_int\>\`,
disabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TabBar_method_set_tab_disabled\>\`

If `disabled`{.docutils .literal} is `true`{.docutils .literal},
disables the tab at index `tab_idx`{.docutils .literal}, making it
non-interactable.

------------------------------------------------------------------------

\|void\| **set_tab_hidden**(tab_idx: :ref:\`int\<class_int\>\`, hidden:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TabBar_method_set_tab_hidden\>\`

If `hidden`{.docutils .literal} is `true`{.docutils .literal}, hides the
tab at index `tab_idx`{.docutils .literal}, making it disappear from the
tab area.

------------------------------------------------------------------------

\|void\| **set_tab_icon**(tab_idx: :ref:\`int\<class_int\>\`, icon:
:ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_TabBar_method_set_tab_icon\>\`

Sets an `icon`{.docutils .literal} for the tab at index
`tab_idx`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_tab_icon_max_width**(tab_idx: :ref:\`int\<class_int\>\`,
width: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabBar_method_set_tab_icon_max_width\>\`

Sets the maximum allowed width of the icon for the tab at index
`tab_idx`{.docutils .literal}. This limit is applied on top of the
default size of the icon and on top of
:ref:\`icon_max_width\<class_TabBar_theme_constant_icon_max_width\>\`.
The height is adjusted according to the icon\'s ratio.

------------------------------------------------------------------------

\|void\| **set_tab_language**(tab_idx: :ref:\`int\<class_int\>\`,
language: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TabBar_method_set_tab_language\>\`

Sets the language code of the title for the tab at index
`tab_idx`{.docutils .literal} to `language`{.docutils .literal}. This is
used for line-breaking and text shaping algorithms. If
`language`{.docutils .literal} is empty, the current locale is used.

------------------------------------------------------------------------

\|void\| **set_tab_metadata**(tab_idx: :ref:\`int\<class_int\>\`,
metadata: :ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_TabBar_method_set_tab_metadata\>\`

Sets the metadata value for the tab at index `tab_idx`{.docutils
.literal}, which can be retrieved later using
:ref:\`get_tab_metadata()\<class_TabBar_method_get_tab_metadata\>\`.

------------------------------------------------------------------------

\|void\| **set_tab_text_direction**(tab_idx: :ref:\`int\<class_int\>\`,
direction: :ref:\`TextDirection\<enum_Control_TextDirection\>\`)
:ref:\`🔗\<class_TabBar_method_set_tab_text_direction\>\`

Sets tab title base writing direction.

------------------------------------------------------------------------

\|void\| **set_tab_title**(tab_idx: :ref:\`int\<class_int\>\`, title:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TabBar_method_set_tab_title\>\`

Sets a `title`{.docutils .literal} for the tab at index
`tab_idx`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_tab_tooltip**(tab_idx: :ref:\`int\<class_int\>\`,
tooltip: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TabBar_method_set_tab_tooltip\>\`

Sets a `tooltip`{.docutils .literal} for tab at index
`tab_idx`{.docutils .literal}.

**Note:** By default, if the `tooltip`{.docutils .literal} is empty and
the tab text is truncated (not all characters fit into the tab), the
title will be displayed as a tooltip. To hide the tooltip, assign
`" "`{.docutils .literal} as the `tooltip`{.docutils .literal} text.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Color\<class_Color\>\` **drop_mark_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_TabBar_theme_color_drop_mark_color\>\`

Modulation color for the
:ref:\`drop_mark\<class_TabBar_theme_icon_drop_mark\>\` icon.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_disabled_color** =
`Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
:ref:\`🔗\<class_TabBar_theme_color_font_disabled_color\>\`

Font color of disabled tabs.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_hovered_color** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_TabBar_theme_color_font_hovered_color\>\`

Font color of the currently hovered tab. Does not apply to the selected
tab.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_outline_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_TabBar_theme_color_font_outline_color\>\`

The tint of text outline of the tab name.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_selected_color** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_TabBar_theme_color_font_selected_color\>\`

Font color of the currently selected tab.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_unselected_color** =
`Color(0.7, 0.7, 0.7, 1)`{.docutils .literal}
:ref:\`🔗\<class_TabBar_theme_color_font_unselected_color\>\`

Font color of the other, unselected tabs.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **icon_disabled_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_TabBar_theme_color_icon_disabled_color\>\`

Icon color of disabled tabs.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **icon_hovered_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_TabBar_theme_color_icon_hovered_color\>\`

Icon color of the currently hovered tab. Does not apply to the selected
tab.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **icon_selected_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_TabBar_theme_color_icon_selected_color\>\`

Icon color of the currently selected tab.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **icon_unselected_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_TabBar_theme_color_icon_unselected_color\>\`

Icon color of the other, unselected tabs.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **h_separation** = `4`{.docutils .literal}
:ref:\`🔗\<class_TabBar_theme_constant_h_separation\>\`

The horizontal separation between the elements inside tabs.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **hover_switch_wait_msec** = `500`{.docutils
.literal}
:ref:\`🔗\<class_TabBar_theme_constant_hover_switch_wait_msec\>\`

During a drag-and-drop, this is how many milliseconds to wait before
switching the tab.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **icon_max_width** = `0`{.docutils .literal}
:ref:\`🔗\<class_TabBar_theme_constant_icon_max_width\>\`

The maximum allowed width of the tab\'s icon. This limit is applied on
top of the default size of the icon, but before the value set with
:ref:\`set_tab_icon_max_width()\<class_TabBar_method_set_tab_icon_max_width\>\`.
The height is adjusted according to the icon\'s ratio.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **outline_size** = `0`{.docutils .literal}
:ref:\`🔗\<class_TabBar_theme_constant_outline_size\>\`

The size of the tab text outline.

**Note:** If using a font with
:ref:\`FontFile.multichannel_signed_distance_field\<class_FontFile_property_multichannel_signed_distance_field\>\`
enabled, its
:ref:\`FontFile.msdf_pixel_range\<class_FontFile_property_msdf_pixel_range\>\`
must be set to at least *twice* the value of
:ref:\`outline_size\<class_TabBar_theme_constant_outline_size\>\` for
outline rendering to look correct. Otherwise, the outline may appear to
be cut off earlier than intended.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **tab_separation** = `0`{.docutils .literal}
:ref:\`🔗\<class_TabBar_theme_constant_tab_separation\>\`

The space between tabs in the tab bar.

------------------------------------------------------------------------

:ref:\`Font\<class_Font\>\` **font**
:ref:\`🔗\<class_TabBar_theme_font_font\>\`

The font used to draw tab names.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_size**
:ref:\`🔗\<class_TabBar_theme_font_size_font_size\>\`

Font size of the tab names.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **close**
:ref:\`🔗\<class_TabBar_theme_icon_close\>\`

The icon for the close button (see
:ref:\`tab_close_display_policy\<class_TabBar_property_tab_close_display_policy\>\`).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **decrement**
:ref:\`🔗\<class_TabBar_theme_icon_decrement\>\`

Icon for the left arrow button that appears when there are too many tabs
to fit in the container width. When the button is disabled (i.e. the
first tab is visible), it appears semi-transparent.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **decrement_highlight**
:ref:\`🔗\<class_TabBar_theme_icon_decrement_highlight\>\`

Icon for the left arrow button that appears when there are too many tabs
to fit in the container width. Used when the button is being hovered
with the cursor.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **drop_mark**
:ref:\`🔗\<class_TabBar_theme_icon_drop_mark\>\`

Icon shown to indicate where a dragged tab is gonna be dropped (see
:ref:\`drag_to_rearrange_enabled\<class_TabBar_property_drag_to_rearrange_enabled\>\`).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **increment**
:ref:\`🔗\<class_TabBar_theme_icon_increment\>\`

Icon for the right arrow button that appears when there are too many
tabs to fit in the container width. When the button is disabled (i.e.
the last tab is visible) it appears semi-transparent.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **increment_highlight**
:ref:\`🔗\<class_TabBar_theme_icon_increment_highlight\>\`

Icon for the right arrow button that appears when there are too many
tabs to fit in the container width. Used when the button is being
hovered with the cursor.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **button_highlight**
:ref:\`🔗\<class_TabBar_theme_style_button_highlight\>\`

Background of the tab and close buttons when they\'re being hovered with
the cursor.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **button_pressed**
:ref:\`🔗\<class_TabBar_theme_style_button_pressed\>\`

Background of the tab and close buttons when it\'s being pressed.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **tab_disabled**
:ref:\`🔗\<class_TabBar_theme_style_tab_disabled\>\`

The style of disabled tabs.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **tab_focus**
:ref:\`🔗\<class_TabBar_theme_style_tab_focus\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the **TabBar** is focused.
The :ref:\`tab_focus\<class_TabBar_theme_style_tab_focus\>\`
:ref:\`StyleBox\<class_StyleBox\>\` is displayed *over* the base
:ref:\`StyleBox\<class_StyleBox\>\` of the selected tab, so a partially
transparent :ref:\`StyleBox\<class_StyleBox\>\` should be used to ensure
the base :ref:\`StyleBox\<class_StyleBox\>\` remains visible. A
:ref:\`StyleBox\<class_StyleBox\>\` that represents an outline or an
underline works well for this purpose. To disable the focus visual
effect, assign a :ref:\`StyleBoxEmpty\<class_StyleBoxEmpty\>\` resource.
Note that disabling the focus visual effect will harm
keyboard/controller navigation usability, so this is not recommended for
accessibility reasons.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **tab_hovered**
:ref:\`🔗\<class_TabBar_theme_style_tab_hovered\>\`

The style of the currently hovered tab. Does not apply to the selected
tab.

**Note:** This style will be drawn with the same width as
:ref:\`tab_unselected\<class_TabBar_theme_style_tab_unselected\>\` at
minimum.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **tab_selected**
:ref:\`🔗\<class_TabBar_theme_style_tab_selected\>\`

The style of the currently selected tab.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **tab_unselected**
:ref:\`🔗\<class_TabBar_theme_style_tab_unselected\>\`

The style of the other, unselected tabs.
:::
::::::::::::
:::::::::::::
