:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#button .section}
[]{#class-button}

# Button

**Inherits:** :ref:\`BaseButton\<class_BaseButton\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`CheckBox\<class_CheckBox\>\`,
:ref:\`CheckButton\<class_CheckButton\>\`,
:ref:\`ColorPickerButton\<class_ColorPickerButton\>\`,
:ref:\`MenuButton\<class_MenuButton\>\`,
:ref:\`OptionButton\<class_OptionButton\>\`

A themed button that can contain text and an icon.

::: {#description .classref-introduction-group .section}
## Description

**Button** is the standard themed button. It can contain text and an
icon, and it will display them according to the current
:ref:\`Theme\<class_Theme\>\`.

**Example:** Create a button and connect a method that will be called
when the button is pressed:

See also :ref:\`BaseButton\<class_BaseButton\>\` which contains common
properties and methods associated with this node.

**Note:** Buttons do not detect touch input and therefore don\'t support
multitouch, since mouse emulation can only press one button at a given
time. Use :ref:\`TouchScreenButton\<class_TouchScreenButton\>\` for
buttons that trigger gameplay movement or actions.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [2D Dodge The Creeps
  Demo](https://godotengine.org/asset-library/asset/2712){.reference
  .external}
- [Operating System Testing
  Demo](https://godotengine.org/asset-library/asset/2789){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------- ----------------------------------------------------------------------------------- -----------------------------
  :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`    :ref:\`alignment\<class_Button_property_alignment\>\`                               `1`{.docutils .literal}
  :ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\`                     :ref:\`autowrap_mode\<class_Button_property_autowrap_mode\>\`                       `0`{.docutils .literal}
  \|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\]   :ref:\`autowrap_trim_flags\<class_Button_property_autowrap_trim_flags\>\`           `128`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                               :ref:\`clip_text\<class_Button_property_clip_text\>\`                               `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                               :ref:\`expand_icon\<class_Button_property_expand_icon\>\`                           `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                               :ref:\`flat\<class_Button_property_flat\>\`                                         `false`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                                     :ref:\`icon\<class_Button_property_icon\>\`                                          
  :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`    :ref:\`icon_alignment\<class_Button_property_icon_alignment\>\`                     `0`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                           :ref:\`language\<class_Button_property_language\>\`                                 `""`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                           :ref:\`text\<class_Button_property_text\>\`                                         `""`{.docutils .literal}
  :ref:\`TextDirection\<enum_Control_TextDirection\>\`                      :ref:\`text_direction\<class_Button_property_text_direction\>\`                     `0`{.docutils .literal}
  :ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`               :ref:\`text_overrun_behavior\<class_Button_property_text_overrun_behavior\>\`       `0`{.docutils .literal}
  :ref:\`VerticalAlignment\<enum_@GlobalScope_VerticalAlignment\>\`        :ref:\`vertical_icon_alignment\<class_Button_property_vertical_icon_alignment\>\`   `1`{.docutils .literal}
  ------------------------------------------------------------------------- ----------------------------------------------------------------------------------- -----------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  --------------------------------------- --------------------------------------------------------------------------------------------- -------------------------------------------------------
  :ref:\`Color\<class_Color\>\`           :ref:\`font_color\<class_Button_theme_color_font_color\>\`                                    `Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_disabled_color\<class_Button_theme_color_font_disabled_color\>\`                  `Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_focus_color\<class_Button_theme_color_font_focus_color\>\`                        `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_hover_color\<class_Button_theme_color_font_hover_color\>\`                        `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_hover_pressed_color\<class_Button_theme_color_font_hover_pressed_color\>\`        `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_outline_color\<class_Button_theme_color_font_outline_color\>\`                    `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`font_pressed_color\<class_Button_theme_color_font_pressed_color\>\`                    `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`icon_disabled_color\<class_Button_theme_color_icon_disabled_color\>\`                  `Color(1, 1, 1, 0.4)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`icon_focus_color\<class_Button_theme_color_icon_focus_color\>\`                        `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`icon_hover_color\<class_Button_theme_color_icon_hover_color\>\`                        `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`icon_hover_pressed_color\<class_Button_theme_color_icon_hover_pressed_color\>\`        `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`icon_normal_color\<class_Button_theme_color_icon_normal_color\>\`                      `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`           :ref:\`icon_pressed_color\<class_Button_theme_color_icon_pressed_color\>\`                    `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`align_to_largest_stylebox\<class_Button_theme_constant_align_to_largest_stylebox\>\`   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`h_separation\<class_Button_theme_constant_h_separation\>\`                             `4`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`icon_max_width\<class_Button_theme_constant_icon_max_width\>\`                         `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`line_spacing\<class_Button_theme_constant_line_spacing\>\`                             `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`outline_size\<class_Button_theme_constant_outline_size\>\`                             `0`{.docutils .literal}
  :ref:\`Font\<class_Font\>\`             :ref:\`font\<class_Button_theme_font_font\>\`                                                  
  :ref:\`int\<class_int\>\`               :ref:\`font_size\<class_Button_theme_font_size_font_size\>\`                                   
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`icon\<class_Button_theme_icon_icon\>\`                                                  
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`disabled\<class_Button_theme_style_disabled\>\`                                         
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`disabled_mirrored\<class_Button_theme_style_disabled_mirrored\>\`                       
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`focus\<class_Button_theme_style_focus\>\`                                               
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`hover\<class_Button_theme_style_hover\>\`                                               
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`hover_mirrored\<class_Button_theme_style_hover_mirrored\>\`                             
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`hover_pressed\<class_Button_theme_style_hover_pressed\>\`                               
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`hover_pressed_mirrored\<class_Button_theme_style_hover_pressed_mirrored\>\`             
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`normal\<class_Button_theme_style_normal\>\`                                             
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`normal_mirrored\<class_Button_theme_style_normal_mirrored\>\`                           
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`pressed\<class_Button_theme_style_pressed\>\`                                           
  :ref:\`StyleBox\<class_StyleBox\>\`     :ref:\`pressed_mirrored\<class_Button_theme_style_pressed_mirrored\>\`                         
  --------------------------------------- --------------------------------------------------------------------------------------------- -------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
**alignment** = `1`{.docutils .literal}
:ref:\`🔗\<class_Button_property_alignment\>\`

- \|void\| **set_text_alignment**(value:
  :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`)
- :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
  **get_text_alignment**()

Text alignment policy for the button\'s text.

------------------------------------------------------------------------

:ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\` **autowrap_mode**
= `0`{.docutils .literal}
:ref:\`🔗\<class_Button_property_autowrap_mode\>\`

- \|void\| **set_autowrap_mode**(value:
  :ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\`)
- :ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\`
  **get_autowrap_mode**()

If set to something other than
:ref:\`TextServer.AUTOWRAP_OFF\<class_TextServer_constant_AUTOWRAP_OFF\>\`,
the text gets wrapped inside the node\'s bounding rectangle.

------------------------------------------------------------------------

\|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\]
**autowrap_trim_flags** = `128`{.docutils .literal}
:ref:\`🔗\<class_Button_property_autowrap_trim_flags\>\`

- \|void\| **set_autowrap_trim_flags**(value:
  \|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\])
- \|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\]
  **get_autowrap_trim_flags**()

Autowrap space trimming flags. See
:ref:\`TextServer.BREAK_TRIM_START_EDGE_SPACES\<class_TextServer_constant_BREAK_TRIM_START_EDGE_SPACES\>\`
and
:ref:\`TextServer.BREAK_TRIM_END_EDGE_SPACES\<class_TextServer_constant_BREAK_TRIM_END_EDGE_SPACES\>\`
for more info.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **clip_text** = `false`{.docutils .literal}
:ref:\`🔗\<class_Button_property_clip_text\>\`

- \|void\| **set_clip_text**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_clip_text**()

If `true`{.docutils .literal}, text that is too large to fit the button
is clipped horizontally. If `false`{.docutils .literal}, the button will
always be wide enough to hold the text. The text is not vertically
clipped, and the button\'s height is not affected by this property.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **expand_icon** = `false`{.docutils
.literal} :ref:\`🔗\<class_Button_property_expand_icon\>\`

- \|void\| **set_expand_icon**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_expand_icon**()

When enabled, the button\'s icon will expand/shrink to fit the button\'s
size while keeping its aspect. See also
:ref:\`icon_max_width\<class_Button_theme_constant_icon_max_width\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **flat** = `false`{.docutils .literal}
:ref:\`🔗\<class_Button_property_flat\>\`

- \|void\| **set_flat**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_flat**()

Flat buttons don\'t display decoration.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **icon**
:ref:\`🔗\<class_Button_property_icon\>\`

- \|void\| **set_button_icon**(value:
  :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_button_icon**()

Button\'s icon, if text is present the icon will be placed before the
text.

To edit margin and spacing of the icon, use
:ref:\`h_separation\<class_Button_theme_constant_h_separation\>\` theme
property and `content_margin_*`{.docutils .literal} properties of the
used :ref:\`StyleBox\<class_StyleBox\>\`es.

------------------------------------------------------------------------

:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
**icon_alignment** = `0`{.docutils .literal}
:ref:\`🔗\<class_Button_property_icon_alignment\>\`

- \|void\| **set_icon_alignment**(value:
  :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`)
- :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
  **get_icon_alignment**()

Specifies if the icon should be aligned horizontally to the left, right,
or center of a button. Uses the same
:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
constants as the text alignment. If centered horizontally and
vertically, text will draw on top of the icon.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **language** = `""`{.docutils .literal}
:ref:\`🔗\<class_Button_property_language\>\`

- \|void\| **set_language**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_language**()

Language code used for line-breaking and text shaping algorithms. If
left empty, the current locale is used instead.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **text** = `""`{.docutils .literal}
:ref:\`🔗\<class_Button_property_text\>\`

- \|void\| **set_text**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_text**()

The button\'s text that will be displayed inside the button\'s area.

------------------------------------------------------------------------

:ref:\`TextDirection\<enum_Control_TextDirection\>\` **text_direction**
= `0`{.docutils .literal}
:ref:\`🔗\<class_Button_property_text_direction\>\`

- \|void\| **set_text_direction**(value:
  :ref:\`TextDirection\<enum_Control_TextDirection\>\`)
- :ref:\`TextDirection\<enum_Control_TextDirection\>\`
  **get_text_direction**()

Base text writing direction.

------------------------------------------------------------------------

:ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`
**text_overrun_behavior** = `0`{.docutils .literal}
:ref:\`🔗\<class_Button_property_text_overrun_behavior\>\`

- \|void\| **set_text_overrun_behavior**(value:
  :ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`)
- :ref:\`OverrunBehavior\<enum_TextServer_OverrunBehavior\>\`
  **get_text_overrun_behavior**()

Sets the clipping behavior when the text exceeds the node\'s bounding
rectangle.

------------------------------------------------------------------------

:ref:\`VerticalAlignment\<enum_@GlobalScope_VerticalAlignment\>\`
**vertical_icon_alignment** = `1`{.docutils .literal}
:ref:\`🔗\<class_Button_property_vertical_icon_alignment\>\`

- \|void\| **set_vertical_icon_alignment**(value:
  :ref:\`VerticalAlignment\<enum_@GlobalScope_VerticalAlignment\>\`)
- :ref:\`VerticalAlignment\<enum_@GlobalScope_VerticalAlignment\>\`
  **get_vertical_icon_alignment**()

Specifies if the icon should be aligned vertically to the top, bottom,
or center of a button. Uses the same
:ref:\`VerticalAlignment\<enum_@GlobalScope_VerticalAlignment\>\`
constants as the text alignment. If centered horizontally and
vertically, text will draw on top of the icon.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Color\<class_Color\>\` **font_color** =
`Color(0.875, 0.875, 0.875, 1)`{.docutils .literal}
:ref:\`🔗\<class_Button_theme_color_font_color\>\`

Default text :ref:\`Color\<class_Color\>\` of the **Button**.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_disabled_color** =
`Color(0.875, 0.875, 0.875, 0.5)`{.docutils .literal}
:ref:\`🔗\<class_Button_theme_color_font_disabled_color\>\`

Text :ref:\`Color\<class_Color\>\` used when the **Button** is disabled.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_focus_color** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_Button_theme_color_font_focus_color\>\`

Text :ref:\`Color\<class_Color\>\` used when the **Button** is focused.
Only replaces the normal text color of the button. Disabled, hovered,
and pressed states take precedence over this color.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_hover_color** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_Button_theme_color_font_hover_color\>\`

Text :ref:\`Color\<class_Color\>\` used when the **Button** is being
hovered.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_hover_pressed_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Button_theme_color_font_hover_pressed_color\>\`

Text :ref:\`Color\<class_Color\>\` used when the **Button** is being
hovered and pressed.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_outline_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_Button_theme_color_font_outline_color\>\`

The tint of text outline of the **Button**.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_pressed_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Button_theme_color_font_pressed_color\>\`

Text :ref:\`Color\<class_Color\>\` used when the **Button** is being
pressed.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **icon_disabled_color** =
`Color(1, 1, 1, 0.4)`{.docutils .literal}
:ref:\`🔗\<class_Button_theme_color_icon_disabled_color\>\`

Icon modulate :ref:\`Color\<class_Color\>\` used when the **Button** is
disabled.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **icon_focus_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Button_theme_color_icon_focus_color\>\`

Icon modulate :ref:\`Color\<class_Color\>\` used when the **Button** is
focused. Only replaces the normal modulate color of the button.
Disabled, hovered, and pressed states take precedence over this color.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **icon_hover_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Button_theme_color_icon_hover_color\>\`

Icon modulate :ref:\`Color\<class_Color\>\` used when the **Button** is
being hovered.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **icon_hover_pressed_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Button_theme_color_icon_hover_pressed_color\>\`

Icon modulate :ref:\`Color\<class_Color\>\` used when the **Button** is
being hovered and pressed.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **icon_normal_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Button_theme_color_icon_normal_color\>\`

Default icon modulate :ref:\`Color\<class_Color\>\` of the **Button**.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **icon_pressed_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_Button_theme_color_icon_pressed_color\>\`

Icon modulate :ref:\`Color\<class_Color\>\` used when the **Button** is
being pressed.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **align_to_largest_stylebox** = `0`{.docutils
.literal}
:ref:\`🔗\<class_Button_theme_constant_align_to_largest_stylebox\>\`

This constant acts as a boolean. If `true`{.docutils .literal}, the
minimum size of the button and text/icon alignment is always based on
the largest stylebox margins, otherwise it\'s based on the current
button state stylebox margins.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **h_separation** = `4`{.docutils .literal}
:ref:\`🔗\<class_Button_theme_constant_h_separation\>\`

The horizontal space between **Button**\'s icon and text. Negative
values will be treated as `0`{.docutils .literal} when used.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **icon_max_width** = `0`{.docutils .literal}
:ref:\`🔗\<class_Button_theme_constant_icon_max_width\>\`

The maximum allowed width of the **Button**\'s icon. This limit is
applied on top of the default size of the icon, or its expanded size if
:ref:\`expand_icon\<class_Button_property_expand_icon\>\` is
`true`{.docutils .literal}. The height is adjusted according to the
icon\'s ratio. If the button has additional icons (e.g.
:ref:\`CheckBox\<class_CheckBox\>\`), they will also be limited.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **line_spacing** = `0`{.docutils .literal}
:ref:\`🔗\<class_Button_theme_constant_line_spacing\>\`

Additional vertical spacing between lines (in pixels), spacing is added
to line descent. This value can be negative.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **outline_size** = `0`{.docutils .literal}
:ref:\`🔗\<class_Button_theme_constant_outline_size\>\`

The size of the text outline.

**Note:** If using a font with
:ref:\`FontFile.multichannel_signed_distance_field\<class_FontFile_property_multichannel_signed_distance_field\>\`
enabled, its
:ref:\`FontFile.msdf_pixel_range\<class_FontFile_property_msdf_pixel_range\>\`
must be set to at least *twice* the value of
:ref:\`outline_size\<class_Button_theme_constant_outline_size\>\` for
outline rendering to look correct. Otherwise, the outline may appear to
be cut off earlier than intended.

------------------------------------------------------------------------

:ref:\`Font\<class_Font\>\` **font**
:ref:\`🔗\<class_Button_theme_font_font\>\`

:ref:\`Font\<class_Font\>\` of the **Button**\'s text.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_size**
:ref:\`🔗\<class_Button_theme_font_size_font_size\>\`

Font size of the **Button**\'s text.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **icon**
:ref:\`🔗\<class_Button_theme_icon_icon\>\`

Default icon for the **Button**. Appears only if
:ref:\`icon\<class_Button_property_icon\>\` is not assigned.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **disabled**
:ref:\`🔗\<class_Button_theme_style_disabled\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the **Button** is
disabled.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **disabled_mirrored**
:ref:\`🔗\<class_Button_theme_style_disabled_mirrored\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the **Button** is disabled
(for right-to-left layouts).

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **focus**
:ref:\`🔗\<class_Button_theme_style_focus\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the **Button** is focused.
The :ref:\`focus\<class_Button_theme_style_focus\>\`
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

:ref:\`StyleBox\<class_StyleBox\>\` **hover**
:ref:\`🔗\<class_Button_theme_style_hover\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the **Button** is being
hovered.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **hover_mirrored**
:ref:\`🔗\<class_Button_theme_style_hover_mirrored\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the **Button** is being
hovered (for right-to-left layouts).

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **hover_pressed**
:ref:\`🔗\<class_Button_theme_style_hover_pressed\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the **Button** is being
pressed and hovered at the same time.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **hover_pressed_mirrored**
:ref:\`🔗\<class_Button_theme_style_hover_pressed_mirrored\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the **Button** is being
pressed and hovered at the same time (for right-to-left layouts).

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **normal**
:ref:\`🔗\<class_Button_theme_style_normal\>\`

Default :ref:\`StyleBox\<class_StyleBox\>\` for the **Button**.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **normal_mirrored**
:ref:\`🔗\<class_Button_theme_style_normal_mirrored\>\`

Default :ref:\`StyleBox\<class_StyleBox\>\` for the **Button** (for
right-to-left layouts).

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **pressed**
:ref:\`🔗\<class_Button_theme_style_pressed\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the **Button** is being
pressed.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **pressed_mirrored**
:ref:\`🔗\<class_Button_theme_style_pressed_mirrored\>\`

:ref:\`StyleBox\<class_StyleBox\>\` used when the **Button** is being
pressed (for right-to-left layouts).
:::
:::::::::
::::::::::
