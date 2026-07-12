::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#font .section}
[]{#class-font}

# Font

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`FontFile\<class_FontFile\>\`,
:ref:\`FontVariation\<class_FontVariation\>\`,
:ref:\`SystemFont\<class_SystemFont\>\`

Abstract base class for fonts and font variations.

::: {#description .classref-introduction-group .section}
## Description

Abstract base class for different font types. It has methods for drawing
text and font character introspection.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------------- ----------------------------------------------------- --------------------------
  :ref:\`Array\<class_Array\>\`\[:ref:\`Font\<class_Font\>\`\]   :ref:\`fallbacks\<class_Font_property_fallbacks\>\`   `[]`{.docutils .literal}
  -------------------------------------------------------------- ----------------------------------------------------- --------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`                                     :ref:\`draw_char\<class_Font_method_draw_char\>\`(canvas_item: :ref:\`RID\<class_RID\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, char: :ref:\`int\<class_int\>\`, font_size: :ref:\`int\<class_int\>\`, modulate: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), oversampling: :ref:\`float\<class_float\>\` = 0.0) \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`draw_char_outline\<class_Font_method_draw_char_outline\>\`(canvas_item: :ref:\`RID\<class_RID\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, char: :ref:\`int\<class_int\>\`, font_size: :ref:\`int\<class_int\>\`, size: :ref:\`int\<class_int\>\` = -1, modulate: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), oversampling: :ref:\`float\<class_float\>\` = 0.0) \|const\|
  \|void\|                                                          :ref:\`draw_multiline_string\<class_Font_method_draw_multiline_string\>\`(canvas_item: :ref:\`RID\<class_RID\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, text: :ref:\`String\<class_String\>\`, alignment: :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\` = 0, width: :ref:\`float\<class_float\>\` = -1, font_size: :ref:\`int\<class_int\>\` = 16, max_lines: :ref:\`int\<class_int\>\` = -1, modulate: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), brk_flags: \|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\] = 3, justification_flags: \|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\] = 3, direction: :ref:\`Direction\<enum_TextServer_Direction\>\` = 0, orientation: :ref:\`Orientation\<enum_TextServer_Orientation\>\` = 0, oversampling: :ref:\`float\<class_float\>\` = 0.0) \|const\|
  \|void\|                                                          :ref:\`draw_multiline_string_outline\<class_Font_method_draw_multiline_string_outline\>\`(canvas_item: :ref:\`RID\<class_RID\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, text: :ref:\`String\<class_String\>\`, alignment: :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\` = 0, width: :ref:\`float\<class_float\>\` = -1, font_size: :ref:\`int\<class_int\>\` = 16, max_lines: :ref:\`int\<class_int\>\` = -1, size: :ref:\`int\<class_int\>\` = 1, modulate: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), brk_flags: \|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\] = 3, justification_flags: \|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\] = 3, direction: :ref:\`Direction\<enum_TextServer_Direction\>\` = 0, orientation: :ref:\`Orientation\<enum_TextServer_Orientation\>\` = 0, oversampling: :ref:\`float\<class_float\>\` = 0.0) \|const\|
  \|void\|                                                          :ref:\`draw_string\<class_Font_method_draw_string\>\`(canvas_item: :ref:\`RID\<class_RID\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, text: :ref:\`String\<class_String\>\`, alignment: :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\` = 0, width: :ref:\`float\<class_float\>\` = -1, font_size: :ref:\`int\<class_int\>\` = 16, modulate: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), justification_flags: \|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\] = 3, direction: :ref:\`Direction\<enum_TextServer_Direction\>\` = 0, orientation: :ref:\`Orientation\<enum_TextServer_Orientation\>\` = 0, oversampling: :ref:\`float\<class_float\>\` = 0.0) \|const\|
  \|void\|                                                          :ref:\`draw_string_outline\<class_Font_method_draw_string_outline\>\`(canvas_item: :ref:\`RID\<class_RID\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, text: :ref:\`String\<class_String\>\`, alignment: :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\` = 0, width: :ref:\`float\<class_float\>\` = -1, font_size: :ref:\`int\<class_int\>\` = 16, size: :ref:\`int\<class_int\>\` = 1, modulate: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), justification_flags: \|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\] = 3, direction: :ref:\`Direction\<enum_TextServer_Direction\>\` = 0, orientation: :ref:\`Orientation\<enum_TextServer_Orientation\>\` = 0, oversampling: :ref:\`float\<class_float\>\` = 0.0) \|const\|
  :ref:\`RID\<class_RID\>\`                                         :ref:\`find_variation\<class_Font_method_find_variation\>\`(variation_coordinates: :ref:\`Dictionary\<class_Dictionary\>\`, face_index: :ref:\`int\<class_int\>\` = 0, strength: :ref:\`float\<class_float\>\` = 0.0, transform: :ref:\`Transform2D\<class_Transform2D\>\` = Transform2D(1, 0, 0, 1, 0, 0), spacing_top: :ref:\`int\<class_int\>\` = 0, spacing_bottom: :ref:\`int\<class_int\>\` = 0, spacing_space: :ref:\`int\<class_int\>\` = 0, spacing_glyph: :ref:\`int\<class_int\>\` = 0, baseline_offset: :ref:\`float\<class_float\>\` = 0.0) \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`get_ascent\<class_Font_method_get_ascent\>\`(font_size: :ref:\`int\<class_int\>\` = 16) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                 :ref:\`get_char_size\<class_Font_method_get_char_size\>\`(char: :ref:\`int\<class_int\>\`, font_size: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`get_descent\<class_Font_method_get_descent\>\`(font_size: :ref:\`int\<class_int\>\` = 16) \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_face_count\<class_Font_method_get_face_count\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                   :ref:\`get_font_name\<class_Font_method_get_font_name\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_font_stretch\<class_Font_method_get_font_stretch\>\`() \|const\|
  \|bitfield\|\[:ref:\`FontStyle\<enum_TextServer_FontStyle\>\`\]   :ref:\`get_font_style\<class_Font_method_get_font_style\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                   :ref:\`get_font_style_name\<class_Font_method_get_font_style_name\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_font_weight\<class_Font_method_get_font_weight\>\`() \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`get_height\<class_Font_method_get_height\>\`(font_size: :ref:\`int\<class_int\>\` = 16) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                 :ref:\`get_multiline_string_size\<class_Font_method_get_multiline_string_size\>\`(text: :ref:\`String\<class_String\>\`, alignment: :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\` = 0, width: :ref:\`float\<class_float\>\` = -1, font_size: :ref:\`int\<class_int\>\` = 16, max_lines: :ref:\`int\<class_int\>\` = -1, brk_flags: \|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\] = 3, justification_flags: \|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\] = 3, direction: :ref:\`Direction\<enum_TextServer_Direction\>\` = 0, orientation: :ref:\`Orientation\<enum_TextServer_Orientation\>\` = 0) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                           :ref:\`get_opentype_features\<class_Font_method_get_opentype_features\>\`() \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                           :ref:\`get_ot_name_strings\<class_Font_method_get_ot_name_strings\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\]        :ref:\`get_rids\<class_Font_method_get_rids\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                         :ref:\`get_spacing\<class_Font_method_get_spacing\>\`(spacing: :ref:\`SpacingType\<enum_TextServer_SpacingType\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                 :ref:\`get_string_size\<class_Font_method_get_string_size\>\`(text: :ref:\`String\<class_String\>\`, alignment: :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\` = 0, width: :ref:\`float\<class_float\>\` = -1, font_size: :ref:\`int\<class_int\>\` = 16, justification_flags: \|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\] = 3, direction: :ref:\`Direction\<enum_TextServer_Direction\>\` = 0, orientation: :ref:\`Orientation\<enum_TextServer_Orientation\>\` = 0) \|const\|
  :ref:\`String\<class_String\>\`                                   :ref:\`get_supported_chars\<class_Font_method_get_supported_chars\>\`() \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                           :ref:\`get_supported_feature_list\<class_Font_method_get_supported_feature_list\>\`() \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                           :ref:\`get_supported_variation_list\<class_Font_method_get_supported_variation_list\>\`() \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`get_underline_position\<class_Font_method_get_underline_position\>\`(font_size: :ref:\`int\<class_int\>\` = 16) \|const\|
  :ref:\`float\<class_float\>\`                                     :ref:\`get_underline_thickness\<class_Font_method_get_underline_thickness\>\`(font_size: :ref:\`int\<class_int\>\` = 16) \|const\|
  :ref:\`bool\<class_bool\>\`                                       :ref:\`has_char\<class_Font_method_has_char\>\`(char: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                       :ref:\`is_language_supported\<class_Font_method_is_language_supported\>\`(language: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                       :ref:\`is_script_supported\<class_Font_method_is_script_supported\>\`(script: :ref:\`String\<class_String\>\`) \|const\|
  \|void\|                                                          :ref:\`set_cache_capacity\<class_Font_method_set_cache_capacity\>\`(single_line: :ref:\`int\<class_int\>\`, multi_line: :ref:\`int\<class_int\>\`)
  ----------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Array\<class_Array\>\`\[:ref:\`Font\<class_Font\>\`\]
**fallbacks** = `[]`{.docutils .literal}
:ref:\`🔗\<class_Font_property_fallbacks\>\`

- \|void\| **set_fallbacks**(value:
  :ref:\`Array\<class_Array\>\`\[:ref:\`Font\<class_Font\>\`\])
- :ref:\`Array\<class_Array\>\`\[:ref:\`Font\<class_Font\>\`\]
  **get_fallbacks**()

Array of fallback **Font**s to use as a substitute if a glyph is not
found in this current **Font**.

If this array is empty in a
:ref:\`FontVariation\<class_FontVariation\>\`, the
:ref:\`FontVariation.base_font\<class_FontVariation_property_base_font\>\`\'s
fallbacks are used instead.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **draw_char**(canvas_item:
:ref:\`RID\<class_RID\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, char:
:ref:\`int\<class_int\>\`, font_size: :ref:\`int\<class_int\>\`,
modulate: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1),
oversampling: :ref:\`float\<class_float\>\` = 0.0) \|const\|
:ref:\`🔗\<class_Font_method_draw_char\>\`

Draw a single Unicode character `char`{.docutils .literal} into a canvas
item using the font, at a given position, with `modulate`{.docutils
.literal} color. `pos`{.docutils .literal} specifies the baseline, not
the top. To draw from the top, *ascent* must be added to the Y axis. If
`oversampling`{.docutils .literal} is greater than zero, it is used as
font oversampling factor, otherwise viewport oversampling settings are
used.

**Note:** Do not use this function to draw strings character by
character, use :ref:\`draw_string()\<class_Font_method_draw_string\>\`
or :ref:\`TextLine\<class_TextLine\>\` instead.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **draw_char_outline**(canvas_item:
:ref:\`RID\<class_RID\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, char:
:ref:\`int\<class_int\>\`, font_size: :ref:\`int\<class_int\>\`, size:
:ref:\`int\<class_int\>\` = -1, modulate: :ref:\`Color\<class_Color\>\`
= Color(1, 1, 1, 1), oversampling: :ref:\`float\<class_float\>\` = 0.0)
\|const\| :ref:\`🔗\<class_Font_method_draw_char_outline\>\`

Draw a single Unicode character `char`{.docutils .literal} outline into
a canvas item using the font, at a given position, with
`modulate`{.docutils .literal} color and `size`{.docutils .literal}
outline size. `pos`{.docutils .literal} specifies the baseline, not the
top. To draw from the top, *ascent* must be added to the Y axis. If
`oversampling`{.docutils .literal} is greater than zero, it is used as
font oversampling factor, otherwise viewport oversampling settings are
used.

**Note:** Do not use this function to draw strings character by
character, use :ref:\`draw_string()\<class_Font_method_draw_string\>\`
or :ref:\`TextLine\<class_TextLine\>\` instead.

------------------------------------------------------------------------

\|void\| **draw_multiline_string**(canvas_item:
:ref:\`RID\<class_RID\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, text:
:ref:\`String\<class_String\>\`, alignment:
:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\` =
0, width: :ref:\`float\<class_float\>\` = -1, font_size:
:ref:\`int\<class_int\>\` = 16, max_lines: :ref:\`int\<class_int\>\` =
-1, modulate: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1),
brk_flags:
\|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\]
= 3, justification_flags:
\|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\]
= 3, direction: :ref:\`Direction\<enum_TextServer_Direction\>\` = 0,
orientation: :ref:\`Orientation\<enum_TextServer_Orientation\>\` = 0,
oversampling: :ref:\`float\<class_float\>\` = 0.0) \|const\|
:ref:\`🔗\<class_Font_method_draw_multiline_string\>\`

Breaks `text`{.docutils .literal} into lines using rules specified by
`brk_flags`{.docutils .literal} and draws it into a canvas item using
the font, at a given position, with `modulate`{.docutils .literal}
color, optionally clipping the width and aligning horizontally.
`pos`{.docutils .literal} specifies the baseline of the first line, not
the top. To draw from the top, *ascent* must be added to the Y axis. If
`oversampling`{.docutils .literal} is greater than zero, it is used as
font oversampling factor, otherwise viewport oversampling settings are
used.

See also
:ref:\`CanvasItem.draw_multiline_string()\<class_CanvasItem_method_draw_multiline_string\>\`.

------------------------------------------------------------------------

\|void\| **draw_multiline_string_outline**(canvas_item:
:ref:\`RID\<class_RID\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, text:
:ref:\`String\<class_String\>\`, alignment:
:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\` =
0, width: :ref:\`float\<class_float\>\` = -1, font_size:
:ref:\`int\<class_int\>\` = 16, max_lines: :ref:\`int\<class_int\>\` =
-1, size: :ref:\`int\<class_int\>\` = 1, modulate:
:ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), brk_flags:
\|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\]
= 3, justification_flags:
\|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\]
= 3, direction: :ref:\`Direction\<enum_TextServer_Direction\>\` = 0,
orientation: :ref:\`Orientation\<enum_TextServer_Orientation\>\` = 0,
oversampling: :ref:\`float\<class_float\>\` = 0.0) \|const\|
:ref:\`🔗\<class_Font_method_draw_multiline_string_outline\>\`

Breaks `text`{.docutils .literal} to the lines using rules specified by
`brk_flags`{.docutils .literal} and draws text outline into a canvas
item using the font, at a given position, with `modulate`{.docutils
.literal} color and `size`{.docutils .literal} outline size, optionally
clipping the width and aligning horizontally. `pos`{.docutils .literal}
specifies the baseline of the first line, not the top. To draw from the
top, *ascent* must be added to the Y axis. If `oversampling`{.docutils
.literal} is greater than zero, it is used as font oversampling factor,
otherwise viewport oversampling settings are used.

See also
:ref:\`CanvasItem.draw_multiline_string_outline()\<class_CanvasItem_method_draw_multiline_string_outline\>\`.

------------------------------------------------------------------------

\|void\| **draw_string**(canvas_item: :ref:\`RID\<class_RID\>\`, pos:
:ref:\`Vector2\<class_Vector2\>\`, text:
:ref:\`String\<class_String\>\`, alignment:
:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\` =
0, width: :ref:\`float\<class_float\>\` = -1, font_size:
:ref:\`int\<class_int\>\` = 16, modulate: :ref:\`Color\<class_Color\>\`
= Color(1, 1, 1, 1), justification_flags:
\|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\]
= 3, direction: :ref:\`Direction\<enum_TextServer_Direction\>\` = 0,
orientation: :ref:\`Orientation\<enum_TextServer_Orientation\>\` = 0,
oversampling: :ref:\`float\<class_float\>\` = 0.0) \|const\|
:ref:\`🔗\<class_Font_method_draw_string\>\`

Draw `text`{.docutils .literal} into a canvas item using the font, at a
given position, with `modulate`{.docutils .literal} color, optionally
clipping the width and aligning horizontally. `pos`{.docutils .literal}
specifies the baseline, not the top. To draw from the top, *ascent* must
be added to the Y axis. If `oversampling`{.docutils .literal} is greater
than zero, it is used as font oversampling factor, otherwise viewport
oversampling settings are used.

See also
:ref:\`CanvasItem.draw_string()\<class_CanvasItem_method_draw_string\>\`.

------------------------------------------------------------------------

\|void\| **draw_string_outline**(canvas_item: :ref:\`RID\<class_RID\>\`,
pos: :ref:\`Vector2\<class_Vector2\>\`, text:
:ref:\`String\<class_String\>\`, alignment:
:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\` =
0, width: :ref:\`float\<class_float\>\` = -1, font_size:
:ref:\`int\<class_int\>\` = 16, size: :ref:\`int\<class_int\>\` = 1,
modulate: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1),
justification_flags:
\|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\]
= 3, direction: :ref:\`Direction\<enum_TextServer_Direction\>\` = 0,
orientation: :ref:\`Orientation\<enum_TextServer_Orientation\>\` = 0,
oversampling: :ref:\`float\<class_float\>\` = 0.0) \|const\|
:ref:\`🔗\<class_Font_method_draw_string_outline\>\`

Draw `text`{.docutils .literal} outline into a canvas item using the
font, at a given position, with `modulate`{.docutils .literal} color and
`size`{.docutils .literal} outline size, optionally clipping the width
and aligning horizontally. `pos`{.docutils .literal} specifies the
baseline, not the top. To draw from the top, *ascent* must be added to
the Y axis. If `oversampling`{.docutils .literal} is greater than zero,
it is used as font oversampling factor, otherwise viewport oversampling
settings are used.

See also
:ref:\`CanvasItem.draw_string_outline()\<class_CanvasItem_method_draw_string_outline\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **find_variation**(variation_coordinates:
:ref:\`Dictionary\<class_Dictionary\>\`, face_index:
:ref:\`int\<class_int\>\` = 0, strength: :ref:\`float\<class_float\>\` =
0.0, transform: :ref:\`Transform2D\<class_Transform2D\>\` =
Transform2D(1, 0, 0, 1, 0, 0), spacing_top: :ref:\`int\<class_int\>\` =
0, spacing_bottom: :ref:\`int\<class_int\>\` = 0, spacing_space:
:ref:\`int\<class_int\>\` = 0, spacing_glyph: :ref:\`int\<class_int\>\`
= 0, baseline_offset: :ref:\`float\<class_float\>\` = 0.0) \|const\|
:ref:\`🔗\<class_Font_method_find_variation\>\`

Returns :ref:\`TextServer\<class_TextServer\>\` RID of the font cache
for specific variation.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_ascent**(font_size:
:ref:\`int\<class_int\>\` = 16) \|const\|
:ref:\`🔗\<class_Font_method_get_ascent\>\`

Returns the average font ascent (number of pixels above the baseline).

**Note:** Real ascent of the string is context-dependent and can be
significantly different from the value returned by this function. Use it
only as rough estimate (e.g. as the ascent of empty line).

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_char_size**(char:
:ref:\`int\<class_int\>\`, font_size: :ref:\`int\<class_int\>\`)
\|const\| :ref:\`🔗\<class_Font_method_get_char_size\>\`

Returns the size of a character. Does not take kerning into account.

**Note:** Do not use this function to calculate width of the string
character by character, use
:ref:\`get_string_size()\<class_Font_method_get_string_size\>\` or
:ref:\`TextLine\<class_TextLine\>\` instead. The height returned is the
font height (see also
:ref:\`get_height()\<class_Font_method_get_height\>\`) and has no
relation to the glyph height.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_descent**(font_size:
:ref:\`int\<class_int\>\` = 16) \|const\|
:ref:\`🔗\<class_Font_method_get_descent\>\`

Returns the average font descent (number of pixels below the baseline).

**Note:** Real descent of the string is context-dependent and can be
significantly different from the value returned by this function. Use it
only as rough estimate (e.g. as the descent of empty line).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_face_count**() \|const\|
:ref:\`🔗\<class_Font_method_get_face_count\>\`

Returns number of faces in the TrueType / OpenType collection.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_font_name**() \|const\|
:ref:\`🔗\<class_Font_method_get_font_name\>\`

Returns font family name.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_font_stretch**() \|const\|
:ref:\`🔗\<class_Font_method_get_font_stretch\>\`

Returns font stretch amount, compared to a normal width. A percentage
value between `50%`{.docutils .literal} and `200%`{.docutils .literal}.

------------------------------------------------------------------------

\|bitfield\|\[:ref:\`FontStyle\<enum_TextServer_FontStyle\>\`\]
**get_font_style**() \|const\|
:ref:\`🔗\<class_Font_method_get_font_style\>\`

Returns font style flags.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_font_style_name**() \|const\|
:ref:\`🔗\<class_Font_method_get_font_style_name\>\`

Returns font style name.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_font_weight**() \|const\|
:ref:\`🔗\<class_Font_method_get_font_weight\>\`

Returns weight (boldness) of the font. A value in the
[`100...999`{.docutils .literal}](.pre) range, normal font weight is
`400`{.docutils .literal}, bold font weight is `700`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_height**(font_size:
:ref:\`int\<class_int\>\` = 16) \|const\|
:ref:\`🔗\<class_Font_method_get_height\>\`

Returns the total average font height (ascent plus descent) in pixels.

**Note:** Real height of the string is context-dependent and can be
significantly different from the value returned by this function. Use it
only as rough estimate (e.g. as the height of empty line).

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_multiline_string_size**(text:
:ref:\`String\<class_String\>\`, alignment:
:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\` =
0, width: :ref:\`float\<class_float\>\` = -1, font_size:
:ref:\`int\<class_int\>\` = 16, max_lines: :ref:\`int\<class_int\>\` =
-1, brk_flags:
\|bitfield\|\[:ref:\`LineBreakFlag\<enum_TextServer_LineBreakFlag\>\`\]
= 3, justification_flags:
\|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\]
= 3, direction: :ref:\`Direction\<enum_TextServer_Direction\>\` = 0,
orientation: :ref:\`Orientation\<enum_TextServer_Orientation\>\` = 0)
\|const\| :ref:\`🔗\<class_Font_method_get_multiline_string_size\>\`

Returns the size of a bounding box of a string broken into the lines,
taking kerning and advance into account.

See also
:ref:\`draw_multiline_string()\<class_Font_method_draw_multiline_string\>\`.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **get_opentype_features**()
\|const\| :ref:\`🔗\<class_Font_method_get_opentype_features\>\`

Returns a set of OpenType feature tags. More info: [OpenType feature
tags](https://docs.microsoft.com/en-us/typography/opentype/spec/featuretags){.reference
.external}.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **get_ot_name_strings**()
\|const\| :ref:\`🔗\<class_Font_method_get_ot_name_strings\>\`

Returns :ref:\`Dictionary\<class_Dictionary\>\` with OpenType font name
strings (localized font names, version, description, license
information, sample text, etc.).

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`RID\<class_RID\>\`\]
**get_rids**() \|const\| :ref:\`🔗\<class_Font_method_get_rids\>\`

Returns :ref:\`Array\<class_Array\>\` of valid **Font**
:ref:\`RID\<class_RID\>\`s, which can be passed to the
:ref:\`TextServer\<class_TextServer\>\` methods.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_spacing**(spacing:
:ref:\`SpacingType\<enum_TextServer_SpacingType\>\`) \|const\|
:ref:\`🔗\<class_Font_method_get_spacing\>\`

Returns the amount of spacing for the given `spacing`{.docutils
.literal} type.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_string_size**(text:
:ref:\`String\<class_String\>\`, alignment:
:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\` =
0, width: :ref:\`float\<class_float\>\` = -1, font_size:
:ref:\`int\<class_int\>\` = 16, justification_flags:
\|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\]
= 3, direction: :ref:\`Direction\<enum_TextServer_Direction\>\` = 0,
orientation: :ref:\`Orientation\<enum_TextServer_Orientation\>\` = 0)
\|const\| :ref:\`🔗\<class_Font_method_get_string_size\>\`

Returns the size of a bounding box of a single-line string, taking
kerning, advance and subpixel positioning into account. See also
:ref:\`get_multiline_string_size()\<class_Font_method_get_multiline_string_size\>\`
and :ref:\`draw_string()\<class_Font_method_draw_string\>\`.

For example, to get the string size as displayed by a single-line Label,
use:

**Note:** Since kerning, advance and subpixel positioning are taken into
account by
:ref:\`get_string_size()\<class_Font_method_get_string_size\>\`, using
separate :ref:\`get_string_size()\<class_Font_method_get_string_size\>\`
calls on substrings of a string then adding the results together will
return a different result compared to using a single
:ref:\`get_string_size()\<class_Font_method_get_string_size\>\` call on
the full string.

**Note:** Real height of the string is context-dependent and can be
significantly different from the value returned by
:ref:\`get_height()\<class_Font_method_get_height\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_supported_chars**() \|const\|
:ref:\`🔗\<class_Font_method_get_supported_chars\>\`

Returns a string containing all the characters available in the font.

If a given character is included in more than one font data source, it
appears only once in the returned string.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **get_supported_feature_list**()
\|const\| :ref:\`🔗\<class_Font_method_get_supported_feature_list\>\`

Returns list of OpenType features supported by font.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**get_supported_variation_list**() \|const\|
:ref:\`🔗\<class_Font_method_get_supported_variation_list\>\`

Returns list of supported [variation
coordinates](https://docs.microsoft.com/en-us/typography/opentype/spec/dvaraxisreg){.reference
.external}, each coordinate is returned as
`tag: Vector3i(min_value,max_value,default_value)`{.docutils .literal}.

Font variations allow for continuous change of glyph characteristics
along some given design axis, such as weight, width or slant.

To print available variation axes of a variable font:

``` literal-block

var fv = FontVariation.new()
fv.base_font = load("res://RobotoFlex.ttf")
var variation_list = fv.get_supported_variation_list()
for tag in variation_list:
    var name = TextServerManager.get_primary_interface().tag_to_name(tag)
    var values = variation_list[tag]
    print("variation axis: %s (%d)\n\tmin, max, default: %s" % [name, tag, values])
```

**Note:** To set and get variation coordinates of a
:ref:\`FontVariation\<class_FontVariation\>\`, use
:ref:\`FontVariation.variation_opentype\<class_FontVariation_property_variation_opentype\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_underline_position**(font_size:
:ref:\`int\<class_int\>\` = 16) \|const\|
:ref:\`🔗\<class_Font_method_get_underline_position\>\`

Returns average pixel offset of the underline below the baseline.

**Note:** Real underline position of the string is context-dependent and
can be significantly different from the value returned by this function.
Use it only as rough estimate.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_underline_thickness**(font_size:
:ref:\`int\<class_int\>\` = 16) \|const\|
:ref:\`🔗\<class_Font_method_get_underline_thickness\>\`

Returns average thickness of the underline.

**Note:** Real underline thickness of the string is context-dependent
and can be significantly different from the value returned by this
function. Use it only as rough estimate.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_char**(char:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Font_method_has_char\>\`

Returns `true`{.docutils .literal} if a Unicode `char`{.docutils
.literal} is available in the font.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_language_supported**(language:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_Font_method_is_language_supported\>\`

Returns `true`{.docutils .literal} if the font supports the given
language (as a [ISO
639](https://en.wikipedia.org/wiki/ISO_639-1){.reference .external}
code).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_script_supported**(script:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_Font_method_is_script_supported\>\`

Returns `true`{.docutils .literal} if the font supports the given script
(as a [ISO 15924](https://en.wikipedia.org/wiki/ISO_15924){.reference
.external} code).

------------------------------------------------------------------------

\|void\| **set_cache_capacity**(single_line: :ref:\`int\<class_int\>\`,
multi_line: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_Font_method_set_cache_capacity\>\`

Sets LRU cache capacity for `draw_*`{.docutils .literal} methods.
:::
::::::::
:::::::::
