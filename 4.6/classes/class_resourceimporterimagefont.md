:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#resourceimporterimagefont .section}
[]{#class-resourceimporterimagefont}

# ResourceImporterImageFont

**Inherits:** :ref:\`ResourceImporter\<class_ResourceImporter\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Imports a bitmap font where all glyphs have the same width and height.

::: {#description .classref-introduction-group .section}
## Description

This image-based workflow can be easier to use than
:ref:\`ResourceImporterBMFont\<class_ResourceImporterBMFont\>\`, but it
requires all glyphs to have the same width and height, glyph advances
and drawing offsets can be customized. This makes
**ResourceImporterImageFont** most suited to fixed-width fonts.

See also
:ref:\`ResourceImporterDynamicFont\<class_ResourceImporterDynamicFont\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Bitmap fonts - Using
  fonts](../tutorials/ui/gui_using_fonts.html#bitmap-fonts){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------- ---------------------------------------------------------------------------------------- -------------------------------------------
  :ref:\`int\<class_int\>\`                               :ref:\`ascent\<class_ResourceImporterImageFont_property_ascent\>\`                       `0`{.docutils .literal}
  :ref:\`Rect2i\<class_Rect2i\>\`                         :ref:\`character_margin\<class_ResourceImporterImageFont_property_character_margin\>\`   `Rect2i(0, 0, 0, 0)`{.docutils .literal}
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`character_ranges\<class_ResourceImporterImageFont_property_character_ranges\>\`   `PackedStringArray()`{.docutils .literal}
  :ref:\`int\<class_int\>\`                               :ref:\`columns\<class_ResourceImporterImageFont_property_columns\>\`                     `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                             :ref:\`compress\<class_ResourceImporterImageFont_property_compress\>\`                   `true`{.docutils .literal}
  :ref:\`int\<class_int\>\`                               :ref:\`descent\<class_ResourceImporterImageFont_property_descent\>\`                     `0`{.docutils .literal}
  :ref:\`Array\<class_Array\>\`                           :ref:\`fallbacks\<class_ResourceImporterImageFont_property_fallbacks\>\`                 `[]`{.docutils .literal}
  :ref:\`Rect2i\<class_Rect2i\>\`                         :ref:\`image_margin\<class_ResourceImporterImageFont_property_image_margin\>\`           `Rect2i(0, 0, 0, 0)`{.docutils .literal}
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`kerning_pairs\<class_ResourceImporterImageFont_property_kerning_pairs\>\`         `PackedStringArray()`{.docutils .literal}
  :ref:\`int\<class_int\>\`                               :ref:\`rows\<class_ResourceImporterImageFont_property_rows\>\`                           `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`                               :ref:\`scaling_mode\<class_ResourceImporterImageFont_property_scaling_mode\>\`           `2`{.docutils .literal}
  ------------------------------------------------------- ---------------------------------------------------------------------------------------- -------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **ascent** = `0`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterImageFont_property_ascent\>\`

Font ascent (number of pixels above the baseline). If set to
`0`{.docutils .literal}, half of the character height is used.

------------------------------------------------------------------------

:ref:\`Rect2i\<class_Rect2i\>\` **character_margin** =
`Rect2i(0, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterImageFont_property_character_margin\>\`

Margin applied around every imported glyph. If your font image contains
guides (in the form of lines between glyphs) or if spacing between
characters appears incorrect, try adjusting
:ref:\`character_margin\<class_ResourceImporterImageFont_property_character_margin\>\`.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**character_ranges** = `PackedStringArray()`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterImageFont_property_character_ranges\>\`

The character ranges to import from the font image. This is an array
that maps each position on the image (in tile coordinates, not pixels).
The font atlas is traversed from left to right and top to bottom.
Characters can be specified with decimal numbers (126), hexadecimal
numbers (`0x007e`{.docutils .literal} or `U+007e`{.docutils .literal}),
or between single quotes (`'~'`{.docutils .literal}). Ranges can be
specified with a hyphen between characters.

For example, [`0-127`{.docutils .literal}](.pre) represents the full
ASCII range. It can also be written as [`0x0000-0x007f`{.docutils
.literal}](.pre) (or [`U+0000-U+007f`{.docutils .literal}](.pre)). As
another example, `' `{.docutils .literal}[`'-'~'`{.docutils
.literal}](.pre) is equivalent to [`32-126`{.docutils .literal}](.pre)
and represents the range of printable (visible) ASCII characters.

For any range, the character advance and offset can be customized by
appending three space-separated integer values (additional advance, x
offset, y offset) to the end. For example [`'a'-'b'`{.docutils
.literal}](.pre)` 4 5 2`{.docutils .literal} sets the advance to
`char_width + 4`{.docutils .literal} and offset to
`Vector2(5, 2)`{.docutils .literal} for both a and b characters.

**Note:** The overall number of characters must not exceed the number of
:ref:\`columns\<class_ResourceImporterImageFont_property_columns\>\`
multiplied by
:ref:\`rows\<class_ResourceImporterImageFont_property_rows\>\`.
Otherwise, the font will fail to import.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedStringArray\<class_PackedStringArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **columns** = `1`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterImageFont_property_columns\>\`

Number of columns in the font image. See also
:ref:\`rows\<class_ResourceImporterImageFont_property_rows\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **compress** = `true`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterImageFont_property_compress\>\`

If `true`{.docutils .literal}, uses lossless compression for the
resulting font.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **descent** = `0`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterImageFont_property_descent\>\`

Font descent (number of pixels below the baseline). If set to
`0`{.docutils .literal}, half of the character height is used.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **fallbacks** = `[]`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterImageFont_property_fallbacks\>\`

List of font fallbacks to use if a glyph isn\'t found in this bitmap
font. Fonts at the beginning of the array are attempted first.

------------------------------------------------------------------------

:ref:\`Rect2i\<class_Rect2i\>\` **image_margin** =
`Rect2i(0, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterImageFont_property_image_margin\>\`

Margin to cut on the sides of the entire image. This can be used to cut
parts of the image that contain attribution information or similar.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\` **kerning_pairs**
= `PackedStringArray()`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterImageFont_property_kerning_pairs\>\`

Kerning pairs for the font. Kerning pair adjust the spacing between two
characters.

Each string consist of three space separated values: \"from\" string,
\"to\" string and integer offset. Each combination form the two string
for a kerning pair, e.g, `ab cd `{.docutils .literal}[`-3`{.docutils
.literal}](.pre) will create kerning pairs `ac`{.docutils .literal},
`ad`{.docutils .literal}, `bc`{.docutils .literal}, and `bd`{.docutils
.literal} with offset [`-3`{.docutils .literal}](.pre).
`\uXXXX`{.docutils .literal} escape sequences can be used to add Unicode
characters.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedStringArray\<class_PackedStringArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **rows** = `1`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterImageFont_property_rows\>\`

Number of rows in the font image. See also
:ref:\`columns\<class_ResourceImporterImageFont_property_columns\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **scaling_mode** = `2`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterImageFont_property_scaling_mode\>\`

Font scaling mode.
:::
:::::::
::::::::
