::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#menubar .section}
[]{#class-menubar}

# MenuBar

**Inherits:** :ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A horizontal menu bar that creates a menu for each
:ref:\`PopupMenu\<class_PopupMenu\>\` child.

::: {#description .classref-introduction-group .section}
## Description

A horizontal menu bar that creates a menu for each
:ref:\`PopupMenu\<class_PopupMenu\>\` child. New items are created by
adding :ref:\`PopupMenu\<class_PopupMenu\>\`s to this node. Item title
is determined by :ref:\`Window.title\<class_Window_property_title\>\`,
or node name if :ref:\`Window.title\<class_Window_property_title\>\` is
empty. Item title can be overridden using
:ref:\`set_menu_title()\<class_MenuBar_method_set_menu_title\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------ -------------------------------------------------------------------------- -------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                            :ref:\`flat\<class_MenuBar_property_flat\>\`                               `false`{.docutils .literal}
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`           focus_mode                                                                 `3`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_focus_mode\>\`)
  :ref:\`String\<class_String\>\`                        :ref:\`language\<class_MenuBar_property_language\>\`                       `""`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                            :ref:\`prefer_global_menu\<class_MenuBar_property_prefer_global_menu\>\`   `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                              :ref:\`start_index\<class_MenuBar_property_start_index\>\`                 [`-1`{.docutils .literal}](.pre)
  :ref:\`bool\<class_bool\>\`                            :ref:\`switch_on_hover\<class_MenuBar_property_switch_on_hover\>\`         `true`{.docutils .literal}
  :ref:\`TextDirection\<enum_Control_TextDirection\>\`   :ref:\`text_direction\<class_MenuBar_property_text_direction\>\`           `0`{.docutils .literal}
  ------------------------------------------------------ -------------------------------------------------------------------------- -------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`               :ref:\`get_menu_count\<class_MenuBar_method_get_menu_count\>\`() \|const\|
  :ref:\`PopupMenu\<class_PopupMenu\>\`   :ref:\`get_menu_popup\<class_MenuBar_method_get_menu_popup\>\`(menu: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`         :ref:\`get_menu_title\<class_MenuBar_method_get_menu_title\>\`(menu: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`         :ref:\`get_menu_tooltip\<class_MenuBar_method_get_menu_tooltip\>\`(menu: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`             :ref:\`is_menu_disabled\<class_MenuBar_method_is_menu_disabled\>\`(menu: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`             :ref:\`is_menu_hidden\<class_MenuBar_method_is_menu_hidden\>\`(menu: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`             :ref:\`is_native_menu\<class_MenuBar_method_is_native_menu\>\`() \|const\|
  \|void\|                                :ref:\`set_disable_shortcuts\<class_MenuBar_method_set_disable_shortcuts\>\`(disabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                :ref:\`set_menu_disabled\<class_MenuBar_method_set_menu_disabled\>\`(menu: :ref:\`int\<class_int\>\`, disabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                :ref:\`set_menu_hidden\<class_MenuBar_method_set_menu_hidden\>\`(menu: :ref:\`int\<class_int\>\`, hidden: :ref:\`bool\<class_bool\>\`)
  \|void\|                                :ref:\`set_menu_title\<class_MenuBar_method_set_menu_title\>\`(menu: :ref:\`int\<class_int\>\`, title: :ref:\`String\<class_String\>\`)
  \|void\|                                :ref:\`set_menu_tooltip\<class_MenuBar_method_set_menu_tooltip\>\`(menu: :ref:\`int\<class_int\>\`, tooltip: :ref:\`String\<class_String\>\`)
  --------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  ------------------------------------- ----------------------------------------------------------------------------------------- -------------------------------------------------------
  :ref:\`Color\<class_Color\>\`         :ref:\`font_color\<class_MenuBar_theme_color_font_color\>\`                               `Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`         :ref:\`font_disabled_color\<class_MenuBar_theme_color_font_disabled_color\>\`             `Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`         :ref:\`font_focus_color\<class_MenuBar_theme_color_font_focus_color\>\`                   `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`         :ref:\`font_hover_color\<class_MenuBar_theme_color_font_hover_color\>\`                   `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`         :ref:\`font_hover_pressed_color\<class_MenuBar_theme_color_font_hover_pressed_color\>\`   `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`         :ref:\`font_outline_color\<class_MenuBar_theme_color_font_outline_color\>\`               `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`         :ref:\`font_pressed_color\<class_MenuBar_theme_color_font_pressed_color\>\`               `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`             :ref:\`h_separation\<class_MenuBar_theme_constant_h_separation\>\`                        `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`             :ref:\`outline_size\<class_MenuBar_theme_constant_outline_size\>\`                        `0`{.docutils .literal}
  :ref:\`Font\<class_Font\>\`           :ref:\`font\<class_MenuBar_theme_font_font\>\`                                             
  :ref:\`int\<class_int\>\`             :ref:\`font_size\<class_MenuBar_theme_font_size_font_size\>\`                              
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`disabled\<class_MenuBar_theme_style_disabled\>\`                                    
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`disabled_mirrored\<class_MenuBar_theme_style_disabled_mirrored\>\`                  
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`hover\<class_MenuBar_theme_style_hover\>\`                                          
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`hover_mirrored\<class_MenuBar_theme_style_hover_mirrored\>\`                        
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`hover_pressed\<class_MenuBar_theme_style_hover_pressed\>\`                          
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`hover_pressed_mirrored\<class_MenuBar_theme_style_hover_pressed_mirrored\>\`        
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`normal\<class_MenuBar_theme_style_normal\>\`                                        
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`normal_mirrored\<class_MenuBar_theme_style_normal_mirrored\>\`                      
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`pressed\<class_MenuBar_theme_style_pressed\>\`                                      
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`pressed_mirrored\<class_MenuBar_theme_style_pressed_mirrored\>\`                    
  ------------------------------------- ----------------------------------------------------------------------------------------- -------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **flat** = `false`{.docutils .literal}
:ref:\`🔗\<class_MenuBar_property_flat\>\`

- \|void\| **set_flat**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_flat**()

Flat **MenuBar** don\'t display item decoration.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **language** = `""`{.docutils .literal}
:ref:\`🔗\<class_MenuBar_property_language\>\`

- \|void\| **set_language**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_language**()

Language code used for line-breaking and text shaping algorithms. If
left empty, the current locale is used instead.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **prefer_global_menu** = `true`{.docutils
.literal} :ref:\`🔗\<class_MenuBar_property_prefer_global_menu\>\`

- \|void\| **set_prefer_global_menu**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_prefer_global_menu**()

If `true`{.docutils .literal}, **MenuBar** will use system global menu
when supported.

**Note:** If `true`{.docutils .literal} and global menu is supported,
this node is not displayed, has zero size, and all its child nodes
except :ref:\`PopupMenu\<class_PopupMenu\>\`s are inaccessible.

**Note:** This property overrides the value of the
:ref:\`PopupMenu.prefer_native_menu\<class_PopupMenu_property_prefer_native_menu\>\`
property of the child nodes.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **start_index** = [`-1`{.docutils
.literal}](.pre) :ref:\`🔗\<class_MenuBar_property_start_index\>\`

- \|void\| **set_start_index**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_start_index**()

Position order in the global menu to insert **MenuBar** items at. All
menu items in the **MenuBar** are always inserted as a continuous range.
Menus with lower
:ref:\`start_index\<class_MenuBar_property_start_index\>\` are inserted
first. Menus with
:ref:\`start_index\<class_MenuBar_property_start_index\>\` equal to
[`-1`{.docutils .literal}](.pre) are inserted last.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **switch_on_hover** = `true`{.docutils
.literal} :ref:\`🔗\<class_MenuBar_property_switch_on_hover\>\`

- \|void\| **set_switch_on_hover**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_switch_on_hover**()

If `true`{.docutils .literal}, when the cursor hovers above menu item,
it will close the current :ref:\`PopupMenu\<class_PopupMenu\>\` and open
the other one.

------------------------------------------------------------------------

:ref:\`TextDirection\<enum_Control_TextDirection\>\` **text_direction**
= `0`{.docutils .literal}
:ref:\`🔗\<class_MenuBar_property_text_direction\>\`

- \|void\| **set_text_direction**(value:
  :ref:\`TextDirection\<enum_Control_TextDirection\>\`)
- :ref:\`TextDirection\<enum_Control_TextDirection\>\`
  **get_text_direction**()

Base text writing direction.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **get_menu_count**() \|const\|
:ref:\`🔗\<class_MenuBar_method_get_menu_count\>\`

Returns number of menu items.

------------------------------------------------------------------------

:ref:\`PopupMenu\<class_PopupMenu\>\` **get_menu_popup**(menu:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MenuBar_method_get_menu_popup\>\`

Returns :ref:\`PopupMenu\<class_PopupMenu\>\` associated with menu item.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_menu_title**(menu:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MenuBar_method_get_menu_title\>\`

Returns menu item title.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_menu_tooltip**(menu:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MenuBar_method_get_menu_tooltip\>\`

Returns menu item tooltip.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_menu_disabled**(menu:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MenuBar_method_is_menu_disabled\>\`

Returns `true`{.docutils .literal} if the menu item is disabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_menu_hidden**(menu:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MenuBar_method_is_menu_hidden\>\`

Returns `true`{.docutils .literal} if the menu item is hidden.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_native_menu**() \|const\|
:ref:\`🔗\<class_MenuBar_method_is_native_menu\>\`

Returns `true`{.docutils .literal} if the current system\'s global menu
is supported and used by this **MenuBar**.

------------------------------------------------------------------------

\|void\| **set_disable_shortcuts**(disabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_MenuBar_method_set_disable_shortcuts\>\`

If `true`{.docutils .literal}, shortcuts are disabled and cannot be used
to trigger the button.

------------------------------------------------------------------------

\|void\| **set_menu_disabled**(menu: :ref:\`int\<class_int\>\`,
disabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_MenuBar_method_set_menu_disabled\>\`

If `true`{.docutils .literal}, menu item is disabled.

------------------------------------------------------------------------

\|void\| **set_menu_hidden**(menu: :ref:\`int\<class_int\>\`, hidden:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_MenuBar_method_set_menu_hidden\>\`

If `true`{.docutils .literal}, menu item is hidden.

------------------------------------------------------------------------

\|void\| **set_menu_title**(menu: :ref:\`int\<class_int\>\`, title:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_MenuBar_method_set_menu_title\>\`

Sets menu item title.

------------------------------------------------------------------------

\|void\| **set_menu_tooltip**(menu: :ref:\`int\<class_int\>\`, tooltip:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_MenuBar_method_set_menu_tooltip\>\`

Sets menu item tooltip.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Color\<class_Color\>\` **font_color** =
`Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
:ref:\`🔗\<class_MenuBar_theme_color_font_color\>\`

Default text :ref:\`Color\<class_Color\>\` of the menu item.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_disabled_color** =
`Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
:ref:\`🔗\<class_MenuBar_theme_color_font_disabled_color\>\`

Text :ref:\`Color\<class_Color\>\` used when the menu item is disabled.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_focus_color** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_MenuBar_theme_color_font_focus_color\>\`

Text :ref:\`Color\<class_Color\>\` used when the menu item is focused.
Only replaces the normal text color of the menu item. Disabled, hovered,
and pressed states take precedence over this color.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_hover_color** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_MenuBar_theme_color_font_hover_color\>\`

Text :ref:\`Color\<class_Color\>\` used when the menu item is being
hovered.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_hover_pressed_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_MenuBar_theme_color_font_hover_pressed_color\>\`

Text :ref:\`Color\<class_Color\>\` used when the menu item is being
hovered and pressed.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_outline_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_MenuBar_theme_color_font_outline_color\>\`

The tint of text outline of the menu item.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_pressed_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_MenuBar_theme_color_font_pressed_color\>\`

Text :ref:\`Color\<class_Color\>\` used when the menu item is being
pressed.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **h_separation** = `4`{.docutils .literal}
:ref:\`🔗\<class_MenuBar_theme_constant_h_separation\>\`

The horizontal space between menu items.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **outline_size** = `0`{.docutils .literal}
:ref:\`🔗\<class_MenuBar_theme_constant_outline_size\>\`

The size of the text outline.

**Note:** If using a font with
:ref:\`FontFile.multichannel_signed_distance_field\<class_FontFile_property_multichannel_signed_distance_field\>\`
enabled, its
:ref:\`FontFile.msdf_pixel_range\<class_FontFile_property_msdf_pixel_range\>\`
must be set to at least *twice* the value of
:ref:\`outline_size\<class_MenuBar_theme_constant_outline_size\>\` for
outline rendering to look correct. Otherwise, the outline may appear to
be cut off earlier than intended.

------------------------------------------------------------------------

:ref:\`Font\<class_Font\>\` **font**
:ref:\`🔗\<class_MenuBar_theme_font_font\>\`

:ref:\`Font\<class_Font\>\` of the menu item\'s text.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_size**
:ref:\`🔗\<class_MenuBar_theme_font_size_font_size\>\`

Font size of the menu item\'s text.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **disabled**
:ref:\`🔗\<class_MenuBar_theme_style_disabled\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the menu item is disabled.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **disabled_mirrored**
:ref:\`🔗\<class_MenuBar_theme_style_disabled_mirrored\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the menu item is disabled
(for right-to-left layouts).

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **hover**
:ref:\`🔗\<class_MenuBar_theme_style_hover\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the menu item is being
hovered.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **hover_mirrored**
:ref:\`🔗\<class_MenuBar_theme_style_hover_mirrored\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the menu item is being
hovered (for right-to-left layouts).

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **hover_pressed**
:ref:\`🔗\<class_MenuBar_theme_style_hover_pressed\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the menu item is being
pressed and hovered at the same time.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **hover_pressed_mirrored**
:ref:\`🔗\<class_MenuBar_theme_style_hover_pressed_mirrored\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the menu item is being
pressed and hovered at the same time (for right-to-left layouts).

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **normal**
:ref:\`🔗\<class_MenuBar_theme_style_normal\>\`

Default :ref:\`StyleBox\<class_StyleBox\>\` for the menu item.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **normal_mirrored**
:ref:\`🔗\<class_MenuBar_theme_style_normal_mirrored\>\`

Default :ref:\`StyleBox\<class_StyleBox\>\` for the menu item (for
right-to-left layouts).

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **pressed**
:ref:\`🔗\<class_MenuBar_theme_style_pressed\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the menu item is being
pressed.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **pressed_mirrored**
:ref:\`🔗\<class_MenuBar_theme_style_pressed_mirrored\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the menu item is being
pressed (for right-to-left layouts).
:::
::::::::::
:::::::::::
