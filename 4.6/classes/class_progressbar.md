:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#progressbar .section}
[]{#class-progressbar}

# ProgressBar

**Inherits:** :ref:\`Range\<class_Range\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A control used for visual representation of a percentage.

::: {#description .classref-introduction-group .section}
## Description

A control used for visual representation of a percentage. Shows the fill
percentage in the center. Can also be used to show indeterminate
progress. For more fill modes, use
:ref:\`TextureProgressBar\<class_TextureProgressBar\>\` instead.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- -------------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`editor_preview_indeterminate\<class_ProgressBar_property_editor_preview_indeterminate\>\`    
  :ref:\`int\<class_int\>\`     :ref:\`fill_mode\<class_ProgressBar_property_fill_mode\>\`                                         `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   :ref:\`indeterminate\<class_ProgressBar_property_indeterminate\>\`                                 `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   :ref:\`show_percentage\<class_ProgressBar_property_show_percentage\>\`                             `true`{.docutils .literal}
  ----------------------------- -------------------------------------------------------------------------------------------------- -----------------------------
:::

::: {#theme-properties .classref-reftable-group .section}
## Theme Properties

  ------------------------------------- --------------------------------------------------------------------------------- --------------------------------------------------
  :ref:\`Color\<class_Color\>\`         :ref:\`font_color\<class_ProgressBar_theme_color_font_color\>\`                   `Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`         :ref:\`font_outline_color\<class_ProgressBar_theme_color_font_outline_color\>\`   `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`             :ref:\`outline_size\<class_ProgressBar_theme_constant_outline_size\>\`            `0`{.docutils .literal}
  :ref:\`Font\<class_Font\>\`           :ref:\`font\<class_ProgressBar_theme_font_font\>\`                                 
  :ref:\`int\<class_int\>\`             :ref:\`font_size\<class_ProgressBar_theme_font_size_font_size\>\`                  
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`background\<class_ProgressBar_theme_style_background\>\`                    
  :ref:\`StyleBox\<class_StyleBox\>\`   :ref:\`fill\<class_ProgressBar_theme_style_fill\>\`                                
  ------------------------------------- --------------------------------------------------------------------------------- --------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **FillMode**: :ref:\`🔗\<enum_ProgressBar_FillMode\>\`

:ref:\`FillMode\<enum_ProgressBar_FillMode\>\` **FILL_BEGIN_TO_END** =
`0`{.docutils .literal}

The progress bar fills from begin to end horizontally, according to the
language direction. If
:ref:\`Control.is_layout_rtl()\<class_Control_method_is_layout_rtl\>\`
returns `false`{.docutils .literal}, it fills from left to right, and if
it returns `true`{.docutils .literal}, it fills from right to left.

:ref:\`FillMode\<enum_ProgressBar_FillMode\>\` **FILL_END_TO_BEGIN** =
`1`{.docutils .literal}

The progress bar fills from end to begin horizontally, according to the
language direction. If
:ref:\`Control.is_layout_rtl()\<class_Control_method_is_layout_rtl\>\`
returns `false`{.docutils .literal}, it fills from right to left, and if
it returns `true`{.docutils .literal}, it fills from left to right.

:ref:\`FillMode\<enum_ProgressBar_FillMode\>\` **FILL_TOP_TO_BOTTOM** =
`2`{.docutils .literal}

The progress fills from top to bottom.

:ref:\`FillMode\<enum_ProgressBar_FillMode\>\` **FILL_BOTTOM_TO_TOP** =
`3`{.docutils .literal}

The progress fills from bottom to top.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **editor_preview_indeterminate**
:ref:\`🔗\<class_ProgressBar_property_editor_preview_indeterminate\>\`

- \|void\| **set_editor_preview_indeterminate**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\`
  **is_editor_preview_indeterminate_enabled**()

If `false`{.docutils .literal}, the
:ref:\`indeterminate\<class_ProgressBar_property_indeterminate\>\`
animation will be paused in the editor.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **fill_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_ProgressBar_property_fill_mode\>\`

- \|void\| **set_fill_mode**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_fill_mode**()

The fill direction. See :ref:\`FillMode\<enum_ProgressBar_FillMode\>\`
for possible values.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **indeterminate** = `false`{.docutils
.literal} :ref:\`🔗\<class_ProgressBar_property_indeterminate\>\`

- \|void\| **set_indeterminate**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_indeterminate**()

When set to `true`{.docutils .literal}, the progress bar indicates that
something is happening with an animation, but does not show the fill
percentage or value.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **show_percentage** = `true`{.docutils
.literal} :ref:\`🔗\<class_ProgressBar_property_show_percentage\>\`

- \|void\| **set_show_percentage**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_percentage_shown**()

If `true`{.docutils .literal}, the fill percentage is displayed on the
bar.
:::

------------------------------------------------------------------------

::: {#theme-property-descriptions .classref-descriptions-group .section}
## Theme Property Descriptions

:ref:\`Color\<class_Color\>\` **font_color** =
`Color(0.95, 0.95, 0.95, 1)`{.docutils .literal}
:ref:\`🔗\<class_ProgressBar_theme_color_font_color\>\`

The color of the text.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_outline_color** =
`Color(0, 0, 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_ProgressBar_theme_color_font_outline_color\>\`

The tint of text outline of the **ProgressBar**.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **outline_size** = `0`{.docutils .literal}
:ref:\`🔗\<class_ProgressBar_theme_constant_outline_size\>\`

The size of the text outline.

**Note:** If using a font with
:ref:\`FontFile.multichannel_signed_distance_field\<class_FontFile_property_multichannel_signed_distance_field\>\`
enabled, its
:ref:\`FontFile.msdf_pixel_range\<class_FontFile_property_msdf_pixel_range\>\`
must be set to at least *twice* the value of
:ref:\`outline_size\<class_ProgressBar_theme_constant_outline_size\>\`
for outline rendering to look correct. Otherwise, the outline may appear
to be cut off earlier than intended.

------------------------------------------------------------------------

:ref:\`Font\<class_Font\>\` **font**
:ref:\`🔗\<class_ProgressBar_theme_font_font\>\`

Font used to draw the fill percentage if
:ref:\`show_percentage\<class_ProgressBar_property_show_percentage\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_size**
:ref:\`🔗\<class_ProgressBar_theme_font_size_font_size\>\`

Font size used to draw the fill percentage if
:ref:\`show_percentage\<class_ProgressBar_property_show_percentage\>\`
is `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **background**
:ref:\`🔗\<class_ProgressBar_theme_style_background\>\`

The style of the background.

------------------------------------------------------------------------

:ref:\`StyleBox\<class_StyleBox\>\` **fill**
:ref:\`🔗\<class_ProgressBar_theme_style_fill\>\`

The style of the progress (i.e. the part that fills the bar).
:::
:::::::::
::::::::::
