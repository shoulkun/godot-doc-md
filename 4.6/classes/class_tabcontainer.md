:::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::::: {#tabcontainer .section}
[]{#class-tabcontainer}

# TabContainer

**Inherits:** :ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A container that creates a tab for each child control, displaying only
the active tab\'s control.

::: {#description .classref-introduction-group .section}
## Description

Arranges child controls into a tabbed view, creating a tab for each one.
The active tab\'s corresponding control is made visible, while all other
child controls are hidden. Ignores non-control children.

**Note:** The drawing of the clickable tabs is handled by this node;
:ref:\`TabBar\<class_TabBar\>\` is not needed.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using Containers \<../tutorials/ui/gui_containers\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------- --------------------------------------------------------------------------------------------------- ----------------------------------
  :ref:\`bool\<class_bool\>\`                             :ref:\`all_tabs_in_front\<class_TabContainer_property_all_tabs_in_front\>\`                         `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                             :ref:\`clip_tabs\<class_TabContainer_property_clip_tabs\>\`                                         `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                               :ref:\`current_tab\<class_TabContainer_property_current_tab\>\`                                     [`-1`{.docutils .literal}](.pre)
  :ref:\`bool\<class_bool\>\`                             :ref:\`deselect_enabled\<class_TabContainer_property_deselect_enabled\>\`                           `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                             :ref:\`drag_to_rearrange_enabled\<class_TabContainer_property_drag_to_rearrange_enabled\>\`         `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                             :ref:\`switch_on_drag_hover\<class_TabContainer_property_switch_on_drag_hover\>\`                   `true`{.docutils .literal}
  :ref:\`AlignmentMode\<enum_TabBar_AlignmentMode\>\`     :ref:\`tab_alignment\<class_TabContainer_property_tab_alignment\>\`                                 `0`{.docutils .literal}
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`            :ref:\`tab_focus_mode\<class_TabContainer_property_tab_focus_mode\>\`                               `2`{.docutils .literal}
  :ref:\`TabPosition\<enum_TabContainer_TabPosition\>\`   :ref:\`tabs_position\<class_TabContainer_property_tabs_position\>\`                                 `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                               :ref:\`tabs_rearrange_group\<class_TabContainer_property_tabs_rearrange_group\>\`                   [`-1`{.docutils .literal}](.pre)
  :ref:\`bool\<class_bool\>\`                             :ref:\`tabs_visible\<class_TabContainer_property_tabs_visible\>\`                                   `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                             :ref:\`use_hidden_tabs_for_min_size\<class_TabContainer_property_use_hidden_tabs_for_min_size\>\`   `false`{.docutils .literal}
  ------------------------------------------------------- --------------------------------------------------------------------------------------------------- ----------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Control\<class_Control\>\`       :ref:\`get_current_tab_control\<class_TabContainer_method_get_current_tab_control\>\`() \|const\|
  :ref:\`Popup\<class_Popup\>\`           :ref:\`get_popup\<class_TabContainer_method_get_popup\>\`() \|const\|
  :ref:\`int\<class_int\>\`               :ref:\`get_previous_tab\<class_TabContainer_method_get_previous_tab\>\`() \|const\|
  :ref:\`TabBar\<class_TabBar\>\`         :ref:\`get_tab_bar\<class_TabContainer_method_get_tab_bar\>\`() \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`get_tab_button_icon\<class_TabContainer_method_get_tab_button_icon\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Control\<class_Control\>\`       :ref:\`get_tab_control\<class_TabContainer_method_get_tab_control\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`               :ref:\`get_tab_count\<class_TabContainer_method_get_tab_count\>\`() \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`get_tab_icon\<class_TabContainer_method_get_tab_icon\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`               :ref:\`get_tab_icon_max_width\<class_TabContainer_method_get_tab_icon_max_width\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`               :ref:\`get_tab_idx_at_point\<class_TabContainer_method_get_tab_idx_at_point\>\`(point: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`int\<class_int\>\`               :ref:\`get_tab_idx_from_control\<class_TabContainer_method_get_tab_idx_from_control\>\`(control: :ref:\`Control\<class_Control\>\`) \|const\|
  :ref:\`Variant\<class_Variant\>\`       :ref:\`get_tab_metadata\<class_TabContainer_method_get_tab_metadata\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`         :ref:\`get_tab_title\<class_TabContainer_method_get_tab_title\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`         :ref:\`get_tab_tooltip\<class_TabContainer_method_get_tab_tooltip\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`             :ref:\`is_tab_disabled\<class_TabContainer_method_is_tab_disabled\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`             :ref:\`is_tab_hidden\<class_TabContainer_method_is_tab_hidden\>\`(tab_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`             :ref:\`select_next_available\<class_TabContainer_method_select_next_available\>\`()
  :ref:\`bool\<class_bool\>\`             :ref:\`select_previous_available\<class_TabContainer_method_select_previous_available\>\`()
  \|void\|                                :ref:\`set_popup\<class_TabContainer_method_set_popup\>\`(popup: :ref:\`Node\<class_Node\>\`)
  \|void\|                                :ref:\`set_tab_button_icon\<class_TabContainer_method_set_tab_button_icon\>\`(tab_idx: :ref:\`int\<class_int\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`)
  \|void\|                                :ref:\`set_tab_disabled\<class_TabContainer_method_set_tab_disabled\>\`(tab_idx: :ref:\`int\<class_int\>\`, disabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                :ref:\`set_tab_hidden\<class_TabContainer_method_set_tab_hidden\>\`(tab_idx: :ref:\`int\<class_int\>\`, hidden: :ref:\`bool\<class_bool\>\`)
  \|void\|                                :ref:\`set_tab_icon\<class_TabContainer_method_set_tab_icon\>\`(tab_idx: :ref:\`int\<class_int\>\`, icon: :ref:\`Texture2D\<class_Texture2D\>\`)
  \|void\|                                :ref:\`set_tab_icon_max_width\<class_TabContainer_method_set_tab_icon_max_width\>\`(tab_idx: :ref:\`int\<class_int\>\`, width: :ref:\`int\<class_int\>\`)
  \|void\|                                :ref:\`set_tab_metadata\<class_TabContainer_method_set_tab_metadata\>\`(tab_idx: :ref:\`int\<class_int\>\`, metadata: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                :ref:\`set_tab_title\<class_TabContainer_method_set_tab_title\>\`(tab_idx: :ref:\`int\<class_int\>\`, title: :ref:\`String\<class_String\>\`)
  \|void\|                                :ref:\`set_tab_tooltip\<class_TabContainer_method_set_tab_tooltip\>\`(tab_idx: :ref:\`int\<class_int\>\`, tooltip: :ref:\`String\<class_String\>\`)
  --------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- ---------------------------------------------------------------------------------------- -------------------------------------------------------
  :ref:\`Color\<class_Color\>\`           :ref:\`drop_mark_color\<class_TabContainer_theme_color_drop_mark_color\>\`               `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_disabled_color\<class_TabContainer_theme_color_font_disabled_color\>\`       `Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_hovered_color\<class_TabContainer_theme_color_font_hovered_color\>\`         `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_outline_color\<class_TabContainer_theme_color_font_outline_color\>\`         `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_selected_color\<class_TabContainer_theme_color_font_selected_color\>\`       `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_unselected_color\<class_TabContainer_theme_color_font_unselected_color\>\`   `Color(0.7, 0.7, 0.7, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`icon_disabled_color\<class_TabContainer_theme_color_icon_disabled_color\>\`       `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`icon_hovered_color\<class_TabContainer_theme_color_icon_hovered_color\>\`         `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`icon_selected_color\<class_TabContainer_theme_color_icon_selected_color\>\`       `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`icon_unselected_color\<class_TabContainer_theme_color_icon_unselected_color\>\`   `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`icon_max_width\<class_TabContainer_theme_constant_icon_max_width\>\`              `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`icon_separation\<class_TabContainer_theme_constant_icon_separation\>\`            `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`outline_size\<class_TabContainer_theme_constant_outline_size\>\`                  `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`side_margin\<class_TabContainer_theme_constant_side_margin\>\`                    `8`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`tab_separation\<class_TabContainer_theme_constant_tab_separation\>\`              `0`{.docutils .literal}
  :ref:\`Font\<class_Font\>\`             :ref:\`font\<class_TabContainer_theme_font_font\>\`                                       
  :ref:\`int\<class_int\>\`               :ref:\`font_size\<class_TabContainer_theme_font_size_font_size\>\`                        
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`decrement\<class_TabContainer_theme_icon_decrement\>\`                             
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`decrement_highlight\<class_TabContainer_theme_icon_decrement_highlight\>\`         
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`drop_mark\<class_TabContainer_theme_icon_drop_mark\>\`                             
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`increment\<class_TabContainer_theme_icon_increment\>\`                             
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`increment_highlight\<class_TabContainer_theme_icon_increment_highlight\>\`         
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`menu\<class_TabContainer_theme_icon_menu\>\`                                       
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`menu_highlight\<class_TabContainer_theme_icon_menu_highlight\>\`                   
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`panel\<class_TabContainer_theme_style_panel\>\`                                    
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`tab_disabled\<class_TabContainer_theme_style_tab_disabled\>\`                      
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`tab_focus\<class_TabContainer_theme_style_tab_focus\>\`                            
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`tab_hovered\<class_TabContainer_theme_style_tab_hovered\>\`                        
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`tab_selected\<class_TabContainer_theme_style_tab_selected\>\`                      
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`tab_unselected\<class_TabContainer_theme_style_tab_unselected\>\`                  
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`tabbar_background\<class_TabContainer_theme_style_tabbar_background\>\`            
  --------------------------------------- ---------------------------------------------------------------------------------------- -------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**active_tab_rearranged**(idx_to: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabContainer_signal_active_tab_rearranged\>\`

Emitted when the active tab is rearranged via mouse drag. See
:ref:\`drag_to_rearrange_enabled\<class_TabContainer_property_drag_to_rearrange_enabled\>\`.

------------------------------------------------------------------------

**pre_popup_pressed**()
:ref:\`🔗\<class_TabContainer_signal_pre_popup_pressed\>\`

Emitted when the **TabContainer**\'s :ref:\`Popup\<class_Popup\>\`
button is clicked. See
:ref:\`set_popup()\<class_TabContainer_method_set_popup\>\` for details.

------------------------------------------------------------------------

**tab_button_pressed**(tab: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabContainer_signal_tab_button_pressed\>\`

Emitted when the user clicks on the button icon on this tab.

------------------------------------------------------------------------

**tab_changed**(tab: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabContainer_signal_tab_changed\>\`

Emitted when switching to another tab.

------------------------------------------------------------------------

**tab_clicked**(tab: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabContainer_signal_tab_clicked\>\`

Emitted when a tab is clicked, even if it is the current tab.

------------------------------------------------------------------------

**tab_hovered**(tab: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabContainer_signal_tab_hovered\>\`

Emitted when a tab is hovered by the mouse.

------------------------------------------------------------------------

**tab_selected**(tab: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabContainer_signal_tab_selected\>\`

Emitted when a tab is selected via click, directional input, or script,
even if it is the current tab.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **TabPosition**: :ref:\`🔗\<enum_TabContainer_TabPosition\>\`

:ref:\`TabPosition\<enum_TabContainer_TabPosition\>\` **POSITION_TOP** =
`0`{.docutils .literal}

Places the tab bar at the top.

:ref:\`TabPosition\<enum_TabContainer_TabPosition\>\`
**POSITION_BOTTOM** = `1`{.docutils .literal}

Places the tab bar at the bottom. The tab bar\'s
:ref:\`StyleBox\<class_StyleBox\>\` will be flipped vertically.

:ref:\`TabPosition\<enum_TabContainer_TabPosition\>\` **POSITION_MAX** =
`2`{.docutils .literal}

Represents the size of the
:ref:\`TabPosition\<enum_TabContainer_TabPosition\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **all_tabs_in_front** = `false`{.docutils
.literal} :ref:\`🔗\<class_TabContainer_property_all_tabs_in_front\>\`

- \|void\| **set_all_tabs_in_front**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_all_tabs_in_front**()

If `true`{.docutils .literal}, all tabs are drawn in front of the panel.
If `false`{.docutils .literal}, inactive tabs are drawn behind the
panel.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **clip_tabs** = `true`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_property_clip_tabs\>\`

- \|void\| **set_clip_tabs**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_clip_tabs**()

If `true`{.docutils .literal}, tabs overflowing this node\'s width will
be hidden, displaying two navigation buttons instead. Otherwise, this
node\'s minimum size is updated so that all tabs are visible.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **current_tab** = [`-1`{.docutils
.literal}](.pre) :ref:\`🔗\<class_TabContainer_property_current_tab\>\`

- \|void\| **set_current_tab**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_current_tab**()

The current tab index. When set, this index\'s
:ref:\`Control\<class_Control\>\` node\'s `visible`{.docutils .literal}
property is set to `true`{.docutils .literal} and all others are set to
`false`{.docutils .literal}.

A value of [`-1`{.docutils .literal}](.pre) means that no tab is
selected.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **deselect_enabled** = `false`{.docutils
.literal} :ref:\`🔗\<class_TabContainer_property_deselect_enabled\>\`

- \|void\| **set_deselect_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_deselect_enabled**()

If `true`{.docutils .literal}, all tabs can be deselected so that no tab
is selected. Click on the
:ref:\`current_tab\<class_TabContainer_property_current_tab\>\` to
deselect it.

Only the tab header will be shown if no tabs are selected.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **drag_to_rearrange_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_property_drag_to_rearrange_enabled\>\`

- \|void\| **set_drag_to_rearrange_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_drag_to_rearrange_enabled**()

If `true`{.docutils .literal}, tabs can be rearranged with mouse drag.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **switch_on_drag_hover** = `true`{.docutils
.literal}
:ref:\`🔗\<class_TabContainer_property_switch_on_drag_hover\>\`

- \|void\| **set_switch_on_drag_hover**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_switch_on_drag_hover**()

If `true`{.docutils .literal}, hovering over a tab while dragging
something will switch to that tab. Does not have effect when hovering
another tab to rearrange.

------------------------------------------------------------------------

:ref:\`AlignmentMode\<enum_TabBar_AlignmentMode\>\` **tab_alignment** =
`0`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_property_tab_alignment\>\`

- \|void\| **set_tab_alignment**(value:
  :ref:\`AlignmentMode\<enum_TabBar_AlignmentMode\>\`)
- :ref:\`AlignmentMode\<enum_TabBar_AlignmentMode\>\`
  **get_tab_alignment**()

The position at which tabs will be placed.

------------------------------------------------------------------------

:ref:\`FocusMode\<enum_Control_FocusMode\>\` **tab_focus_mode** =
`2`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_property_tab_focus_mode\>\`

- \|void\| **set_tab_focus_mode**(value:
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`)
- :ref:\`FocusMode\<enum_Control_FocusMode\>\` **get_tab_focus_mode**()

The focus access mode for the internal :ref:\`TabBar\<class_TabBar\>\`
node.

------------------------------------------------------------------------

:ref:\`TabPosition\<enum_TabContainer_TabPosition\>\` **tabs_position**
= `0`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_property_tabs_position\>\`

- \|void\| **set_tabs_position**(value:
  :ref:\`TabPosition\<enum_TabContainer_TabPosition\>\`)
- :ref:\`TabPosition\<enum_TabContainer_TabPosition\>\`
  **get_tabs_position**()

The horizontal alignment of the tabs.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **tabs_rearrange_group** = [`-1`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_TabContainer_property_tabs_rearrange_group\>\`

- \|void\| **set_tabs_rearrange_group**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_tabs_rearrange_group**()

**TabContainer**s with the same rearrange group ID will allow dragging
the tabs between them. Enable drag with
:ref:\`drag_to_rearrange_enabled\<class_TabContainer_property_drag_to_rearrange_enabled\>\`.

Setting this to [`-1`{.docutils .literal}](.pre) will disable
rearranging between **TabContainer**s.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **tabs_visible** = `true`{.docutils
.literal} :ref:\`🔗\<class_TabContainer_property_tabs_visible\>\`

- \|void\| **set_tabs_visible**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **are_tabs_visible**()

If `true`{.docutils .literal}, tabs are visible. If `false`{.docutils
.literal}, tabs\' content and titles are hidden.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_hidden_tabs_for_min_size** =
`false`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_property_use_hidden_tabs_for_min_size\>\`

- \|void\| **set_use_hidden_tabs_for_min_size**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_use_hidden_tabs_for_min_size**()

If `true`{.docutils .literal}, child :ref:\`Control\<class_Control\>\`
nodes that are hidden have their minimum size take into account in the
total, instead of only the currently visible one.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Control\<class_Control\>\` **get_current_tab_control**()
\|const\|
:ref:\`🔗\<class_TabContainer_method_get_current_tab_control\>\`

Returns the child :ref:\`Control\<class_Control\>\` node located at the
active tab index.

------------------------------------------------------------------------

:ref:\`Popup\<class_Popup\>\` **get_popup**() \|const\|
:ref:\`🔗\<class_TabContainer_method_get_popup\>\`

Returns the :ref:\`Popup\<class_Popup\>\` node instance if one has been
set already with
:ref:\`set_popup()\<class_TabContainer_method_set_popup\>\`.

**Warning:** This is a required internal node, removing and freeing it
may cause a crash. If you wish to hide it or any of its children, use
their :ref:\`Window.visible\<class_Window_property_visible\>\` property.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_previous_tab**() \|const\|
:ref:\`🔗\<class_TabContainer_method_get_previous_tab\>\`

Returns the previously active tab index.

------------------------------------------------------------------------

:ref:\`TabBar\<class_TabBar\>\` **get_tab_bar**() \|const\|
:ref:\`🔗\<class_TabContainer_method_get_tab_bar\>\`

Returns the :ref:\`TabBar\<class_TabBar\>\` contained in this container.

**Warning:** This is a required internal node, removing and freeing it
or editing its tabs may cause a crash. If you wish to edit the tabs, use
the methods provided in **TabContainer**.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_tab_button_icon**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabContainer_method_get_tab_button_icon\>\`

Returns the button icon from the tab at index `tab_idx`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Control\<class_Control\>\` **get_tab_control**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabContainer_method_get_tab_control\>\`

Returns the :ref:\`Control\<class_Control\>\` node from the tab at index
`tab_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_tab_count**() \|const\|
:ref:\`🔗\<class_TabContainer_method_get_tab_count\>\`

Returns the number of tabs.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_tab_icon**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabContainer_method_get_tab_icon\>\`

Returns the :ref:\`Texture2D\<class_Texture2D\>\` for the tab at index
`tab_idx`{.docutils .literal} or `null`{.docutils .literal} if the tab
has no :ref:\`Texture2D\<class_Texture2D\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_tab_icon_max_width**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabContainer_method_get_tab_icon_max_width\>\`

Returns the maximum allowed width of the icon for the tab at index
`tab_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_tab_idx_at_point**(point:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_TabContainer_method_get_tab_idx_at_point\>\`

Returns the index of the tab at local coordinates `point`{.docutils
.literal}. Returns [`-1`{.docutils .literal}](.pre) if the point is
outside the control boundaries or if there\'s no tab at the queried
position.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_tab_idx_from_control**(control:
:ref:\`Control\<class_Control\>\`) \|const\|
:ref:\`🔗\<class_TabContainer_method_get_tab_idx_from_control\>\`

Returns the index of the tab tied to the given `control`{.docutils
.literal}. The control must be a child of the **TabContainer**.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_tab_metadata**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabContainer_method_get_tab_metadata\>\`

Returns the metadata value set to the tab at index `tab_idx`{.docutils
.literal} using
:ref:\`set_tab_metadata()\<class_TabContainer_method_set_tab_metadata\>\`.
If no metadata was previously set, returns `null`{.docutils .literal} by
default.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_tab_title**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabContainer_method_get_tab_title\>\`

Returns the title of the tab at index `tab_idx`{.docutils .literal}. Tab
titles default to the name of the indexed child node, but this can be
overridden with
:ref:\`set_tab_title()\<class_TabContainer_method_set_tab_title\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_tab_tooltip**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabContainer_method_get_tab_tooltip\>\`

Returns the tooltip text of the tab at index `tab_idx`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_tab_disabled**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabContainer_method_is_tab_disabled\>\`

Returns `true`{.docutils .literal} if the tab at index
`tab_idx`{.docutils .literal} is disabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_tab_hidden**(tab_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TabContainer_method_is_tab_hidden\>\`

Returns `true`{.docutils .literal} if the tab at index
`tab_idx`{.docutils .literal} is hidden.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **select_next_available**()
:ref:\`🔗\<class_TabContainer_method_select_next_available\>\`

Selects the first available tab with greater index than the currently
selected. Returns `true`{.docutils .literal} if tab selection changed.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **select_previous_available**()
:ref:\`🔗\<class_TabContainer_method_select_previous_available\>\`

Selects the first available tab with lower index than the currently
selected. Returns `true`{.docutils .literal} if tab selection changed.

------------------------------------------------------------------------

\|void\| **set_popup**(popup: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_TabContainer_method_set_popup\>\`

If set on a :ref:\`Popup\<class_Popup\>\` node instance, a popup menu
icon appears in the top-right corner of the **TabContainer** (setting it
to `null`{.docutils .literal} will make it go away). Clicking it will
expand the :ref:\`Popup\<class_Popup\>\` node.

------------------------------------------------------------------------

\|void\| **set_tab_button_icon**(tab_idx: :ref:\`int\<class_int\>\`,
icon: :ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_TabContainer_method_set_tab_button_icon\>\`

Sets the button icon from the tab at index `tab_idx`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **set_tab_disabled**(tab_idx: :ref:\`int\<class_int\>\`,
disabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TabContainer_method_set_tab_disabled\>\`

If `disabled`{.docutils .literal} is `true`{.docutils .literal},
disables the tab at index `tab_idx`{.docutils .literal}, making it
non-interactable.

------------------------------------------------------------------------

\|void\| **set_tab_hidden**(tab_idx: :ref:\`int\<class_int\>\`, hidden:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TabContainer_method_set_tab_hidden\>\`

If `hidden`{.docutils .literal} is `true`{.docutils .literal}, hides the
tab at index `tab_idx`{.docutils .literal}, making it disappear from the
tab area.

------------------------------------------------------------------------

\|void\| **set_tab_icon**(tab_idx: :ref:\`int\<class_int\>\`, icon:
:ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_TabContainer_method_set_tab_icon\>\`

Sets an icon for the tab at index `tab_idx`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_tab_icon_max_width**(tab_idx: :ref:\`int\<class_int\>\`,
width: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TabContainer_method_set_tab_icon_max_width\>\`

Sets the maximum allowed width of the icon for the tab at index
`tab_idx`{.docutils .literal}. This limit is applied on top of the
default size of the icon and on top of
:ref:\`icon_max_width\<class_TabContainer_theme_constant_icon_max_width\>\`.
The height is adjusted according to the icon\'s ratio.

------------------------------------------------------------------------

\|void\| **set_tab_metadata**(tab_idx: :ref:\`int\<class_int\>\`,
metadata: :ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_TabContainer_method_set_tab_metadata\>\`

Sets the metadata value for the tab at index `tab_idx`{.docutils
.literal}, which can be retrieved later using
:ref:\`get_tab_metadata()\<class_TabContainer_method_get_tab_metadata\>\`.

------------------------------------------------------------------------

\|void\| **set_tab_title**(tab_idx: :ref:\`int\<class_int\>\`, title:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TabContainer_method_set_tab_title\>\`

Sets a custom title for the tab at index `tab_idx`{.docutils .literal}
(tab titles default to the name of the indexed child node). Set it back
to the child\'s name to make the tab default to it again.

------------------------------------------------------------------------

\|void\| **set_tab_tooltip**(tab_idx: :ref:\`int\<class_int\>\`,
tooltip: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_TabContainer_method_set_tab_tooltip\>\`

Sets a custom tooltip text for tab at index `tab_idx`{.docutils
.literal}.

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
:ref:\`🔗\<class_TabContainer_theme_color_drop_mark_color\>\`

Modulation color for the
:ref:\`drop_mark\<class_TabContainer_theme_icon_drop_mark\>\` icon.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_disabled_color** =
`Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_theme_color_font_disabled_color\>\`

Font color of disabled tabs.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_hovered_color** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_theme_color_font_hovered_color\>\`

Font color of the currently hovered tab. Does not apply to the selected
tab.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_outline_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_theme_color_font_outline_color\>\`

The tint of text outline of the tab name.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_selected_color** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_theme_color_font_selected_color\>\`

Font color of the currently selected tab.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_unselected_color** =
`Color(0.7, 0.7, 0.7, 1)`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_theme_color_font_unselected_color\>\`

Font color of the other, unselected tabs.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **icon_disabled_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_theme_color_icon_disabled_color\>\`

Icon color of disabled tabs.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **icon_hovered_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_theme_color_icon_hovered_color\>\`

Icon color of the currently hovered tab. Does not apply to the selected
tab.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **icon_selected_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_theme_color_icon_selected_color\>\`

Icon color of the currently selected tab.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **icon_unselected_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_theme_color_icon_unselected_color\>\`

Icon color of the other, unselected tabs.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **icon_max_width** = `0`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_theme_constant_icon_max_width\>\`

The maximum allowed width of the tab\'s icon. This limit is applied on
top of the default size of the icon, but before the value set with
:ref:\`TabBar.set_tab_icon_max_width()\<class_TabBar_method_set_tab_icon_max_width\>\`.
The height is adjusted according to the icon\'s ratio.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **icon_separation** = `4`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_theme_constant_icon_separation\>\`

Space between tab\'s name and its icon.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **outline_size** = `0`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_theme_constant_outline_size\>\`

The size of the tab text outline.

**Note:** If using a font with
:ref:\`FontFile.multichannel_signed_distance_field\<class_FontFile_property_multichannel_signed_distance_field\>\`
enabled, its
:ref:\`FontFile.msdf_pixel_range\<class_FontFile_property_msdf_pixel_range\>\`
must be set to at least *twice* the value of
:ref:\`outline_size\<class_TabContainer_theme_constant_outline_size\>\`
for outline rendering to look correct. Otherwise, the outline may appear
to be cut off earlier than intended.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **side_margin** = `8`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_theme_constant_side_margin\>\`

The space at the left or right edges of the tab bar, accordingly with
the current
:ref:\`tab_alignment\<class_TabContainer_property_tab_alignment\>\`.

The margin is ignored with
:ref:\`TabBar.ALIGNMENT_RIGHT\<class_TabBar_constant_ALIGNMENT_RIGHT\>\`
if the tabs are clipped (see
:ref:\`clip_tabs\<class_TabContainer_property_clip_tabs\>\`) or a popup
has been set (see
:ref:\`set_popup()\<class_TabContainer_method_set_popup\>\`). The margin
is always ignored with
:ref:\`TabBar.ALIGNMENT_CENTER\<class_TabBar_constant_ALIGNMENT_CENTER\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **tab_separation** = `0`{.docutils .literal}
:ref:\`🔗\<class_TabContainer_theme_constant_tab_separation\>\`

The space between tabs in the tab bar.

------------------------------------------------------------------------

:ref:\`Font\<class_Font\>\` **font**
:ref:\`🔗\<class_TabContainer_theme_font_font\>\`

The font used to draw tab names.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_size**
:ref:\`🔗\<class_TabContainer_theme_font_size_font_size\>\`

Font size of the tab names.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **decrement**
:ref:\`🔗\<class_TabContainer_theme_icon_decrement\>\`

Icon for the left arrow button that appears when there are too many tabs
to fit in the container width. When the button is disabled (i.e. the
first tab is visible), it appears semi-transparent.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **decrement_highlight**
:ref:\`🔗\<class_TabContainer_theme_icon_decrement_highlight\>\`

Icon for the left arrow button that appears when there are too many tabs
to fit in the container width. Used when the button is being hovered
with the cursor.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **drop_mark**
:ref:\`🔗\<class_TabContainer_theme_icon_drop_mark\>\`

Icon shown to indicate where a dragged tab is gonna be dropped (see
:ref:\`drag_to_rearrange_enabled\<class_TabContainer_property_drag_to_rearrange_enabled\>\`).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **increment**
:ref:\`🔗\<class_TabContainer_theme_icon_increment\>\`

Icon for the right arrow button that appears when there are too many
tabs to fit in the container width. When the button is disabled (i.e.
the last tab is visible) it appears semi-transparent.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **increment_highlight**
:ref:\`🔗\<class_TabContainer_theme_icon_increment_highlight\>\`

Icon for the right arrow button that appears when there are too many
tabs to fit in the container width. Used when the button is being
hovered with the cursor.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **menu**
:ref:\`🔗\<class_TabContainer_theme_icon_menu\>\`

The icon for the menu button (see
:ref:\`set_popup()\<class_TabContainer_method_set_popup\>\`).

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **menu_highlight**
:ref:\`🔗\<class_TabContainer_theme_icon_menu_highlight\>\`

The icon for the menu button (see
:ref:\`set_popup()\<class_TabContainer_method_set_popup\>\`) when it\'s
being hovered with the cursor.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **panel**
:ref:\`🔗\<class_TabContainer_theme_style_panel\>\`

The style for the background fill.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **tab_disabled**
:ref:\`🔗\<class_TabContainer_theme_style_tab_disabled\>\`

The style of disabled tabs.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **tab_focus**
:ref:\`🔗\<class_TabContainer_theme_style_tab_focus\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the
:ref:\`TabBar\<class_TabBar\>\` is focused. The
:ref:\`tab_focus\<class_TabContainer_theme_style_tab_focus\>\`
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
:ref:\`🔗\<class_TabContainer_theme_style_tab_hovered\>\`

The style of the currently hovered tab.

**Note:** This style will be drawn with the same width as
:ref:\`tab_unselected\<class_TabContainer_theme_style_tab_unselected\>\`
at minimum.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **tab_selected**
:ref:\`🔗\<class_TabContainer_theme_style_tab_selected\>\`

The style of the currently selected tab.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **tab_unselected**
:ref:\`🔗\<class_TabContainer_theme_style_tab_unselected\>\`

The style of the other, unselected tabs.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **tabbar_background**
:ref:\`🔗\<class_TabContainer_theme_style_tabbar_background\>\`

The style for the background fill of the :ref:\`TabBar\<class_TabBar\>\`
area.
:::
:::::::::::::
::::::::::::::
