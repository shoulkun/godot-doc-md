::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#systemfont .section}
[]{#class-systemfont}

# SystemFont

**Inherits:** :ref:\`Font\<class_Font\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A font loaded from a system font. Falls back to a default theme font if
not implemented on the host OS.

::: {#description .classref-introduction-group .section}
## Description

**SystemFont** loads a font from a system font with the first matching
name from :ref:\`font_names\<class_SystemFont_property_font_names\>\`.

It will attempt to match font style, but it\'s not guaranteed.

The returned font might be part of a font collection or be a variable
font with OpenType \"weight\", \"width\" and/or \"italic\" features set.

You can create :ref:\`FontVariation\<class_FontVariation\>\` of the
system font for precise control over its features.

**Note:** This class is implemented on iOS, Linux, macOS and Windows, on
other platforms it will fallback to default theme font.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------- -------------------------------------------
  :ref:\`bool\<class_bool\>\`                                           :ref:\`allow_system_fallback\<class_SystemFont_property_allow_system_fallback\>\`                             `true`{.docutils .literal}
  :ref:\`FontAntialiasing\<enum_TextServer_FontAntialiasing\>\`         :ref:\`antialiasing\<class_SystemFont_property_antialiasing\>\`                                               `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`disable_embedded_bitmaps\<class_SystemFont_property_disable_embedded_bitmaps\>\`                       `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`font_italic\<class_SystemFont_property_font_italic\>\`                                                 `false`{.docutils .literal}
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                 :ref:\`font_names\<class_SystemFont_property_font_names\>\`                                                   `PackedStringArray()`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                             :ref:\`font_stretch\<class_SystemFont_property_font_stretch\>\`                                               `100`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                             :ref:\`font_weight\<class_SystemFont_property_font_weight\>\`                                                 `400`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`force_autohinter\<class_SystemFont_property_force_autohinter\>\`                                       `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`generate_mipmaps\<class_SystemFont_property_generate_mipmaps\>\`                                       `false`{.docutils .literal}
  :ref:\`Hinting\<enum_TextServer_Hinting\>\`                           :ref:\`hinting\<class_SystemFont_property_hinting\>\`                                                         `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`keep_rounding_remainders\<class_SystemFont_property_keep_rounding_remainders\>\`                       `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`modulate_color_glyphs\<class_SystemFont_property_modulate_color_glyphs\>\`                             `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                             :ref:\`msdf_pixel_range\<class_SystemFont_property_msdf_pixel_range\>\`                                       `16`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                             :ref:\`msdf_size\<class_SystemFont_property_msdf_size\>\`                                                     `48`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`multichannel_signed_distance_field\<class_SystemFont_property_multichannel_signed_distance_field\>\`   `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`oversampling\<class_SystemFont_property_oversampling\>\`                                               `0.0`{.docutils .literal}
  :ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`   :ref:\`subpixel_positioning\<class_SystemFont_property_subpixel_positioning\>\`                               `1`{.docutils .literal}
  --------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------- -------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **allow_system_fallback** = `true`{.docutils
.literal} :ref:\`🔗\<class_SystemFont_property_allow_system_fallback\>\`

- \|void\| **set_allow_system_fallback**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_allow_system_fallback**()

If set to `true`{.docutils .literal}, system fonts can be automatically
used as fallbacks.

------------------------------------------------------------------------

:ref:\`FontAntialiasing\<enum_TextServer_FontAntialiasing\>\`
**antialiasing** = `1`{.docutils .literal}
:ref:\`🔗\<class_SystemFont_property_antialiasing\>\`

- \|void\| **set_antialiasing**(value:
  :ref:\`FontAntialiasing\<enum_TextServer_FontAntialiasing\>\`)
- :ref:\`FontAntialiasing\<enum_TextServer_FontAntialiasing\>\`
  **get_antialiasing**()

Font anti-aliasing mode.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **disable_embedded_bitmaps** =
`true`{.docutils .literal}
:ref:\`🔗\<class_SystemFont_property_disable_embedded_bitmaps\>\`

- \|void\| **set_disable_embedded_bitmaps**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_disable_embedded_bitmaps**()

If set to `true`{.docutils .literal}, embedded font bitmap loading is
disabled (bitmap-only and color fonts ignore this property).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **font_italic** = `false`{.docutils
.literal} :ref:\`🔗\<class_SystemFont_property_font_italic\>\`

- \|void\| **set_font_italic**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_font_italic**()

If set to `true`{.docutils .literal}, italic or oblique font is
preferred.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\` **font_names** =
`PackedStringArray()`{.docutils .literal}
:ref:\`🔗\<class_SystemFont_property_font_names\>\`

- \|void\| **set_font_names**(value:
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`)
- :ref:\`PackedStringArray\<class_PackedStringArray\>\`
  **get_font_names**()

Array of font family names to search, first matching font found is used.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedStringArray\<class_PackedStringArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_stretch** = `100`{.docutils .literal}
:ref:\`🔗\<class_SystemFont_property_font_stretch\>\`

- \|void\| **set_font_stretch**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_font_stretch**()

Preferred font stretch amount, compared to a normal width. A percentage
value between `50%`{.docutils .literal} and `200%`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_weight** = `400`{.docutils .literal}
:ref:\`🔗\<class_SystemFont_property_font_weight\>\`

- \|void\| **set_font_weight**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_font_weight**()

Preferred weight (boldness) of the font. A value in the
[`100...999`{.docutils .literal}](.pre) range, normal font weight is
`400`{.docutils .literal}, bold font weight is `700`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **force_autohinter** = `false`{.docutils
.literal} :ref:\`🔗\<class_SystemFont_property_force_autohinter\>\`

- \|void\| **set_force_autohinter**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_force_autohinter**()

If set to `true`{.docutils .literal}, auto-hinting is supported and
preferred over font built-in hinting.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **generate_mipmaps** = `false`{.docutils
.literal} :ref:\`🔗\<class_SystemFont_property_generate_mipmaps\>\`

- \|void\| **set_generate_mipmaps**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_generate_mipmaps**()

If set to `true`{.docutils .literal}, generate mipmaps for the font
textures.

------------------------------------------------------------------------

:ref:\`Hinting\<enum_TextServer_Hinting\>\` **hinting** = `1`{.docutils
.literal} :ref:\`🔗\<class_SystemFont_property_hinting\>\`

- \|void\| **set_hinting**(value:
  :ref:\`Hinting\<enum_TextServer_Hinting\>\`)
- :ref:\`Hinting\<enum_TextServer_Hinting\>\` **get_hinting**()

Font hinting mode.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **keep_rounding_remainders** =
`true`{.docutils .literal}
:ref:\`🔗\<class_SystemFont_property_keep_rounding_remainders\>\`

- \|void\| **set_keep_rounding_remainders**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_keep_rounding_remainders**()

If set to `true`{.docutils .literal}, when aligning glyphs to the pixel
boundaries rounding remainders are accumulated to ensure more uniform
glyph distribution. This setting has no effect if subpixel positioning
is enabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **modulate_color_glyphs** =
`false`{.docutils .literal}
:ref:\`🔗\<class_SystemFont_property_modulate_color_glyphs\>\`

- \|void\| **set_modulate_color_glyphs**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_modulate_color_glyphs**()

If set to `true`{.docutils .literal}, color modulation is applied when
drawing colored glyphs, otherwise it\'s applied to the monochrome glyphs
only.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **msdf_pixel_range** = `16`{.docutils
.literal} :ref:\`🔗\<class_SystemFont_property_msdf_pixel_range\>\`

- \|void\| **set_msdf_pixel_range**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_msdf_pixel_range**()

The width of the range around the shape between the minimum and maximum
representable signed distance. If using font outlines,
:ref:\`msdf_pixel_range\<class_SystemFont_property_msdf_pixel_range\>\`
must be set to at least *twice* the size of the largest font outline.
The default
:ref:\`msdf_pixel_range\<class_SystemFont_property_msdf_pixel_range\>\`
value of `16`{.docutils .literal} allows outline sizes up to
`8`{.docutils .literal} to look correct.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **msdf_size** = `48`{.docutils .literal}
:ref:\`🔗\<class_SystemFont_property_msdf_size\>\`

- \|void\| **set_msdf_size**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_msdf_size**()

Source font size used to generate MSDF textures. Higher values allow for
more precision, but are slower to render and require more memory. Only
increase this value if you notice a visible lack of precision in glyph
rendering.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **multichannel_signed_distance_field** =
`false`{.docutils .literal}
:ref:\`🔗\<class_SystemFont_property_multichannel_signed_distance_field\>\`

- \|void\| **set_multichannel_signed_distance_field**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\`
  **is_multichannel_signed_distance_field**()

If set to `true`{.docutils .literal}, glyphs of all sizes are rendered
using single multichannel signed distance field generated from the
dynamic font vector data.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **oversampling** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_SystemFont_property_oversampling\>\`

- \|void\| **set_oversampling**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_oversampling**()

If set to a positive value, overrides the oversampling factor of the
viewport this font is used in. See
:ref:\`Viewport.oversampling\<class_Viewport_property_oversampling\>\`.
This value doesn\'t override the `oversampling`{.docutils .literal}
parameter of `draw_*`{.docutils .literal} methods.

------------------------------------------------------------------------

:ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`
**subpixel_positioning** = `1`{.docutils .literal}
:ref:\`🔗\<class_SystemFont_property_subpixel_positioning\>\`

- \|void\| **set_subpixel_positioning**(value:
  :ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`)
- :ref:\`SubpixelPositioning\<enum_TextServer_SubpixelPositioning\>\`
  **get_subpixel_positioning**()

Font glyph subpixel positioning mode. Subpixel positioning provides
shaper text and better kerning for smaller font sizes, at the cost of
memory usage and font rasterization speed. Use
:ref:\`TextServer.SUBPIXEL_POSITIONING_AUTO\<class_TextServer_constant_SUBPIXEL_POSITIONING_AUTO\>\`
to automatically enable it based on the font size.
:::
::::::
:::::::
