github_url
:   hide

# Font {#class_Font}

**Inherits:** [Resource](#class_Resource) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

**Inherited By:** [FontFile](#class_FontFile), [FontVariation](#class_FontVariation), [SystemFont](#class_SystemFont)

Abstract base class for fonts and font variations.

## Description

Abstract base class for different font types. It has methods for drawing text and font character introspection.

## Properties

## Methods

------------------------------------------------------------------------

## Property Descriptions

::: {#class_Font_property_fallbacks}
:::

[Array](#class_Array)\[[Font](#class_Font)\] **fallbacks** = `[]` [🔗](#class_Font_property_fallbacks)

- void (No return value.) **set_fallbacks**(value: [Array](#class_Array)\[[Font](#class_Font)\])
- [Array](#class_Array)\[[Font](#class_Font)\] **get_fallbacks**()

Array of fallback **Font**s to use as a substitute if a glyph is not found in this current **Font**.

If this array is empty in a [FontVariation](#class_FontVariation), the [FontVariation.base_font](#class_FontVariation_property_base_font)\'s fallbacks are used instead.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_Font_method_draw_char}
:::

[float](#class_float) **draw_char**(canvas_item: [RID](#class_RID), pos: [Vector2](#class_Vector2), char: [int](#class_int), font_size: [int](#class_int), modulate: [Color](#class_Color) = Color(1, 1, 1, 1), oversampling: [float](#class_float) = 0.0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_draw_char)

Draw a single Unicode character `char` into a canvas item using the font, at a given position, with `modulate` color. `pos` specifies the baseline, not the top. To draw from the top, *ascent* must be added to the Y axis. If `oversampling` is greater than zero, it is used as font oversampling factor, otherwise viewport oversampling settings are used.

\*\*Note:\*\* Do not use this function to draw strings character by character, use [draw_string()](#class_Font_method_draw_string) or [TextLine](#class_TextLine) instead.

------------------------------------------------------------------------

::: {#class_Font_method_draw_char_outline}
:::

[float](#class_float) **draw_char_outline**(canvas_item: [RID](#class_RID), pos: [Vector2](#class_Vector2), char: [int](#class_int), font_size: [int](#class_int), size: [int](#class_int) = -1, modulate: [Color](#class_Color) = Color(1, 1, 1, 1), oversampling: [float](#class_float) = 0.0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_draw_char_outline)

Draw a single Unicode character `char` outline into a canvas item using the font, at a given position, with `modulate` color and `size` outline size. `pos` specifies the baseline, not the top. To draw from the top, *ascent* must be added to the Y axis. If `oversampling` is greater than zero, it is used as font oversampling factor, otherwise viewport oversampling settings are used.

\*\*Note:\*\* Do not use this function to draw strings character by character, use [draw_string()](#class_Font_method_draw_string) or [TextLine](#class_TextLine) instead.

------------------------------------------------------------------------

::: {#class_Font_method_draw_multiline_string}
:::

void (No return value.) **draw_multiline_string**(canvas_item: [RID](#class_RID), pos: [Vector2](#class_Vector2), text: [String](#class_String), alignment: [HorizontalAlignment](#enum_@GlobalScope_HorizontalAlignment) = 0, width: [float](#class_float) = -1, font_size: [int](#class_int) = 16, max_lines: [int](#class_int) = -1, modulate: [Color](#class_Color) = Color(1, 1, 1, 1), brk_flags: BitField (This value is an integer composed as a bitmask of the following flags.)\[[LineBreakFlag](#enum_TextServer_LineBreakFlag)\] = 3, justification_flags: BitField (This value is an integer composed as a bitmask of the following flags.)\[[JustificationFlag](#enum_TextServer_JustificationFlag)\] = 3, direction: [Direction](#enum_TextServer_Direction) = 0, orientation: [Orientation](#enum_TextServer_Orientation) = 0, oversampling: [float](#class_float) = 0.0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_draw_multiline_string)

Breaks `text` into lines using rules specified by `brk_flags` and draws it into a canvas item using the font, at a given position, with `modulate` color, optionally clipping the width and aligning horizontally. `pos` specifies the baseline of the first line, not the top. To draw from the top, *ascent* must be added to the Y axis. If `oversampling` is greater than zero, it is used as font oversampling factor, otherwise viewport oversampling settings are used.

See also [CanvasItem.draw_multiline_string()](#class_CanvasItem_method_draw_multiline_string).

------------------------------------------------------------------------

::: {#class_Font_method_draw_multiline_string_outline}
:::

void (No return value.) **draw_multiline_string_outline**(canvas_item: [RID](#class_RID), pos: [Vector2](#class_Vector2), text: [String](#class_String), alignment: [HorizontalAlignment](#enum_@GlobalScope_HorizontalAlignment) = 0, width: [float](#class_float) = -1, font_size: [int](#class_int) = 16, max_lines: [int](#class_int) = -1, size: [int](#class_int) = 1, modulate: [Color](#class_Color) = Color(1, 1, 1, 1), brk_flags: BitField (This value is an integer composed as a bitmask of the following flags.)\[[LineBreakFlag](#enum_TextServer_LineBreakFlag)\] = 3, justification_flags: BitField (This value is an integer composed as a bitmask of the following flags.)\[[JustificationFlag](#enum_TextServer_JustificationFlag)\] = 3, direction: [Direction](#enum_TextServer_Direction) = 0, orientation: [Orientation](#enum_TextServer_Orientation) = 0, oversampling: [float](#class_float) = 0.0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_draw_multiline_string_outline)

Breaks `text` to the lines using rules specified by `brk_flags` and draws text outline into a canvas item using the font, at a given position, with `modulate` color and `size` outline size, optionally clipping the width and aligning horizontally. `pos` specifies the baseline of the first line, not the top. To draw from the top, *ascent* must be added to the Y axis. If `oversampling` is greater than zero, it is used as font oversampling factor, otherwise viewport oversampling settings are used.

See also [CanvasItem.draw_multiline_string_outline()](#class_CanvasItem_method_draw_multiline_string_outline).

------------------------------------------------------------------------

::: {#class_Font_method_draw_string}
:::

void (No return value.) **draw_string**(canvas_item: [RID](#class_RID), pos: [Vector2](#class_Vector2), text: [String](#class_String), alignment: [HorizontalAlignment](#enum_@GlobalScope_HorizontalAlignment) = 0, width: [float](#class_float) = -1, font_size: [int](#class_int) = 16, modulate: [Color](#class_Color) = Color(1, 1, 1, 1), justification_flags: BitField (This value is an integer composed as a bitmask of the following flags.)\[[JustificationFlag](#enum_TextServer_JustificationFlag)\] = 3, direction: [Direction](#enum_TextServer_Direction) = 0, orientation: [Orientation](#enum_TextServer_Orientation) = 0, oversampling: [float](#class_float) = 0.0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_draw_string)

Draw `text` into a canvas item using the font, at a given position, with `modulate` color, optionally clipping the width and aligning horizontally. `pos` specifies the baseline, not the top. To draw from the top, *ascent* must be added to the Y axis. If `oversampling` is greater than zero, it is used as font oversampling factor, otherwise viewport oversampling settings are used.

See also [CanvasItem.draw_string()](#class_CanvasItem_method_draw_string).

------------------------------------------------------------------------

::: {#class_Font_method_draw_string_outline}
:::

void (No return value.) **draw_string_outline**(canvas_item: [RID](#class_RID), pos: [Vector2](#class_Vector2), text: [String](#class_String), alignment: [HorizontalAlignment](#enum_@GlobalScope_HorizontalAlignment) = 0, width: [float](#class_float) = -1, font_size: [int](#class_int) = 16, size: [int](#class_int) = 1, modulate: [Color](#class_Color) = Color(1, 1, 1, 1), justification_flags: BitField (This value is an integer composed as a bitmask of the following flags.)\[[JustificationFlag](#enum_TextServer_JustificationFlag)\] = 3, direction: [Direction](#enum_TextServer_Direction) = 0, orientation: [Orientation](#enum_TextServer_Orientation) = 0, oversampling: [float](#class_float) = 0.0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_draw_string_outline)

Draw `text` outline into a canvas item using the font, at a given position, with `modulate` color and `size` outline size, optionally clipping the width and aligning horizontally. `pos` specifies the baseline, not the top. To draw from the top, *ascent* must be added to the Y axis. If `oversampling` is greater than zero, it is used as font oversampling factor, otherwise viewport oversampling settings are used.

See also [CanvasItem.draw_string_outline()](#class_CanvasItem_method_draw_string_outline).

------------------------------------------------------------------------

::: {#class_Font_method_find_variation}
:::

[RID](#class_RID) **find_variation**(variation_coordinates: [Dictionary](#class_Dictionary), face_index: [int](#class_int) = 0, strength: [float](#class_float) = 0.0, transform: [Transform2D](#class_Transform2D) = Transform2D(1, 0, 0, 1, 0, 0), spacing_top: [int](#class_int) = 0, spacing_bottom: [int](#class_int) = 0, spacing_space: [int](#class_int) = 0, spacing_glyph: [int](#class_int) = 0, baseline_offset: [float](#class_float) = 0.0, palette_index: [int](#class_int) = 0, custom_colors: [PackedColorArray](#class_PackedColorArray) = PackedColorArray()) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_find_variation)

Returns [TextServer](#class_TextServer) RID of the font cache for specific variation.

------------------------------------------------------------------------

::: {#class_Font_method_get_ascent}
:::

[float](#class_float) **get_ascent**(font_size: [int](#class_int) = 16) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_ascent)

Returns the maximum font ascent (number of pixels above the baseline) of this font and all fallback fonts.

\*\*Note:\*\* Real ascent of the string is context-dependent and can be significantly different from the value returned by this function. Use it only as rough estimate (e.g. as the ascent of empty line).

------------------------------------------------------------------------

::: {#class_Font_method_get_char_size}
:::

[Vector2](#class_Vector2) **get_char_size**(char: [int](#class_int), font_size: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_char_size)

Returns the size of a character. Does not take kerning into account.

\*\*Note:\*\* Do not use this function to calculate width of the string character by character, use [get_string_size()](#class_Font_method_get_string_size) or [TextLine](#class_TextLine) instead. The height returned is the font height (see also [get_height()](#class_Font_method_get_height)) and has no relation to the glyph height.

------------------------------------------------------------------------

::: {#class_Font_method_get_descent}
:::

[float](#class_float) **get_descent**(font_size: [int](#class_int) = 16) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_descent)

Returns the maximum font descent (number of pixels below the baseline) of this font and all fallback fonts.

\*\*Note:\*\* Real descent of the string is context-dependent and can be significantly different from the value returned by this function. Use it only as rough estimate (e.g. as the descent of empty line).

------------------------------------------------------------------------

::: {#class_Font_method_get_face_count}
:::

[int](#class_int) **get_face_count**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_face_count)

Returns number of faces in the TrueType / OpenType collection.

------------------------------------------------------------------------

::: {#class_Font_method_get_font_name}
:::

[String](#class_String) **get_font_name**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_font_name)

Returns font family name.

------------------------------------------------------------------------

::: {#class_Font_method_get_font_stretch}
:::

[int](#class_int) **get_font_stretch**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_font_stretch)

Returns font stretch amount, compared to a normal width. A percentage value between `50%` and `200%`.

------------------------------------------------------------------------

::: {#class_Font_method_get_font_style}
:::

BitField (This value is an integer composed as a bitmask of the following flags.)\[[FontStyle](#enum_TextServer_FontStyle)\] **get_font_style**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_font_style)

Returns font style flags.

------------------------------------------------------------------------

::: {#class_Font_method_get_font_style_name}
:::

[String](#class_String) **get_font_style_name**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_font_style_name)

Returns font style name.

------------------------------------------------------------------------

::: {#class_Font_method_get_font_weight}
:::

[int](#class_int) **get_font_weight**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_font_weight)

Returns weight (boldness) of the font. A value in the `100...999` range, normal font weight is `400`, bold font weight is `700`.

------------------------------------------------------------------------

::: {#class_Font_method_get_height}
:::

[float](#class_float) **get_height**(font_size: [int](#class_int) = 16) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_height)

Returns the total average font height (ascent plus descent) in pixels.

\*\*Note:\*\* Real height of the string is context-dependent and can be significantly different from the value returned by this function. Use it only as rough estimate (e.g. as the height of empty line).

------------------------------------------------------------------------

::: {#class_Font_method_get_multiline_string_size}
:::

[Vector2](#class_Vector2) **get_multiline_string_size**(text: [String](#class_String), alignment: [HorizontalAlignment](#enum_@GlobalScope_HorizontalAlignment) = 0, width: [float](#class_float) = -1, font_size: [int](#class_int) = 16, max_lines: [int](#class_int) = -1, brk_flags: BitField (This value is an integer composed as a bitmask of the following flags.)\[[LineBreakFlag](#enum_TextServer_LineBreakFlag)\] = 3, justification_flags: BitField (This value is an integer composed as a bitmask of the following flags.)\[[JustificationFlag](#enum_TextServer_JustificationFlag)\] = 3, direction: [Direction](#enum_TextServer_Direction) = 0, orientation: [Orientation](#enum_TextServer_Orientation) = 0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_multiline_string_size)

Returns the size of a bounding box of a string broken into the lines, taking kerning and advance into account.

See also [draw_multiline_string()](#class_Font_method_draw_multiline_string).

------------------------------------------------------------------------

::: {#class_Font_method_get_opentype_features}
:::

[Dictionary](#class_Dictionary) **get_opentype_features**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_opentype_features)

Returns a set of OpenType feature tags. More info: [OpenType feature tags](https://docs.microsoft.com/en-us/typography/opentype/spec/featuretags).

------------------------------------------------------------------------

::: {#class_Font_method_get_ot_name_strings}
:::

[Dictionary](#class_Dictionary) **get_ot_name_strings**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_ot_name_strings)

Returns [Dictionary](#class_Dictionary) with OpenType font name strings (localized font names, version, description, license information, sample text, etc.).

------------------------------------------------------------------------

::: {#class_Font_method_get_palette_colors}
:::

[PackedColorArray](#class_PackedColorArray) **get_palette_colors**(index: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_palette_colors)

Returns the array in the predefined color palette at `index`. Palette contains all colors used to render font glyphs. Each palette has the same number of colors. Colors can be overridden using [FontVariation](#class_FontVariation).

------------------------------------------------------------------------

::: {#class_Font_method_get_palette_count}
:::

[int](#class_int) **get_palette_count**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_palette_count)

Returns the number of predefined color palettes. Palette contains all colors used to render font glyphs. Each palette has the same number of colors.

------------------------------------------------------------------------

::: {#class_Font_method_get_palette_name}
:::

[String](#class_String) **get_palette_name**(index: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_palette_name)

Returns the name of the predefined color palette at `index`. Palette contains all colors used to render font glyphs. Each palette has the same number of colors.

------------------------------------------------------------------------

::: {#class_Font_method_get_rids}
:::

[Array](#class_Array)\[[RID](#class_RID)\] **get_rids**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_rids)

Returns [Array](#class_Array) of valid **Font** [RID](#class_RID)s, which can be passed to the [TextServer](#class_TextServer) methods.

------------------------------------------------------------------------

::: {#class_Font_method_get_spacing}
:::

[int](#class_int) **get_spacing**(spacing: [SpacingType](#enum_TextServer_SpacingType)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_spacing)

Returns the amount of spacing for the given `spacing` type.

------------------------------------------------------------------------

::: {#class_Font_method_get_string_size}
:::

[Vector2](#class_Vector2) **get_string_size**(text: [String](#class_String), alignment: [HorizontalAlignment](#enum_@GlobalScope_HorizontalAlignment) = 0, width: [float](#class_float) = -1, font_size: [int](#class_int) = 16, justification_flags: BitField (This value is an integer composed as a bitmask of the following flags.)\[[JustificationFlag](#enum_TextServer_JustificationFlag)\] = 3, direction: [Direction](#enum_TextServer_Direction) = 0, orientation: [Orientation](#enum_TextServer_Orientation) = 0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_string_size)

Returns the size of a bounding box of a single-line string, taking kerning, advance and subpixel positioning into account. See also [get_multiline_string_size()](#class_Font_method_get_multiline_string_size) and [draw_string()](#class_Font_method_draw_string).

For example, to get the string size as displayed by a single-line Label, use:

``` gdscript
var string_size = $Label.get_theme_font("font").get_string_size($Label.text, HORIZONTAL_ALIGNMENT_LEFT, -1, $Label.get_theme_font_size("font_size"))
```

``` csharp
Label label = GetNode<Label>("Label");
Vector2 stringSize = label.GetThemeFont("font").GetStringSize(label.Text, HorizontalAlignment.Left, -1, label.GetThemeFontSize("font_size"));
```

\*\*Note:\*\* Since kerning, advance and subpixel positioning are taken into account by [get_string_size()](#class_Font_method_get_string_size), using separate [get_string_size()](#class_Font_method_get_string_size) calls on substrings of a string then adding the results together will return a different result compared to using a single [get_string_size()](#class_Font_method_get_string_size) call on the full string.

\*\*Note:\*\* Real height of the string is context-dependent and can be significantly different from the value returned by [get_height()](#class_Font_method_get_height).

------------------------------------------------------------------------

::: {#class_Font_method_get_supported_chars}
:::

[String](#class_String) **get_supported_chars**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_supported_chars)

Returns a string containing all the characters available in the font.

If a given character is included in more than one font data source, it appears only once in the returned string.

------------------------------------------------------------------------

::: {#class_Font_method_get_supported_feature_list}
:::

[Dictionary](#class_Dictionary) **get_supported_feature_list**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_supported_feature_list)

Returns list of OpenType features supported by font.

------------------------------------------------------------------------

::: {#class_Font_method_get_supported_variation_list}
:::

[Dictionary](#class_Dictionary) **get_supported_variation_list**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_supported_variation_list)

Returns list of supported [variation coordinates](https://docs.microsoft.com/en-us/typography/opentype/spec/dvaraxisreg), each coordinate is returned as `tag: Vector3i(min_value,max_value,default_value)`.

Font variations allow for continuous change of glyph characteristics along some given design axis, such as weight, width or slant.

To print available variation axes of a variable font:

    var fv = FontVariation.new()
    fv.base_font = load("res://RobotoFlex.ttf")
    var variation_list = fv.get_supported_variation_list()
    for tag in variation_list:
        var name = TextServerManager.get_primary_interface().tag_to_name(tag)
        var values = variation_list[tag]
        print("variation axis: %s (%d)\n\tmin, max, default: %s" % [name, tag, values])

\*\*Note:\*\* To set and get variation coordinates of a [FontVariation](#class_FontVariation), use [FontVariation.variation_opentype](#class_FontVariation_property_variation_opentype).

------------------------------------------------------------------------

::: {#class_Font_method_get_underline_position}
:::

[float](#class_float) **get_underline_position**(font_size: [int](#class_int) = 16) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_underline_position)

Returns average pixel offset of the underline below the baseline.

\*\*Note:\*\* Real underline position of the string is context-dependent and can be significantly different from the value returned by this function. Use it only as rough estimate.

------------------------------------------------------------------------

::: {#class_Font_method_get_underline_thickness}
:::

[float](#class_float) **get_underline_thickness**(font_size: [int](#class_int) = 16) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_get_underline_thickness)

Returns average thickness of the underline.

\*\*Note:\*\* Real underline thickness of the string is context-dependent and can be significantly different from the value returned by this function. Use it only as rough estimate.

------------------------------------------------------------------------

::: {#class_Font_method_has_char}
:::

[bool](#class_bool) **has_char**(char: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_has_char)

Returns `true` if a Unicode `char` is available in the font.

------------------------------------------------------------------------

::: {#class_Font_method_is_language_supported}
:::

[bool](#class_bool) **is_language_supported**(language: [String](#class_String)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_is_language_supported)

Returns `true` if the font supports the given language (as a [ISO 639](https://en.wikipedia.org/wiki/ISO_639-1) code).

------------------------------------------------------------------------

::: {#class_Font_method_is_script_supported}
:::

[bool](#class_bool) **is_script_supported**(script: [String](#class_String)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_Font_method_is_script_supported)

Returns `true` if the font supports the given script (as a [ISO 15924](https://en.wikipedia.org/wiki/ISO_15924) code).

------------------------------------------------------------------------

::: {#class_Font_method_set_cache_capacity}
:::

void (No return value.) **set_cache_capacity**(single_line: [int](#class_int), multi_line: [int](#class_int)) [🔗](#class_Font_method_set_cache_capacity)

Sets LRU cache capacity for `draw_*` methods.
