github_url
:   hide

# TextLine {#class_TextLine}

**Inherits:** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Holds a line of text.

## Description

Abstraction over [TextServer](#class_TextServer) for handling a single line of text.

## Properties

## Methods

------------------------------------------------------------------------

## Property Descriptions

::: {#class_TextLine_property_alignment}
:::

[HorizontalAlignment](#enum_@GlobalScope_HorizontalAlignment) **alignment** = `0` [🔗](#class_TextLine_property_alignment)

- void (No return value.) **set_horizontal_alignment**(value: [HorizontalAlignment](#enum_@GlobalScope_HorizontalAlignment))
- [HorizontalAlignment](#enum_@GlobalScope_HorizontalAlignment) **get_horizontal_alignment**()

Sets text alignment within the line as if the line was horizontal.

------------------------------------------------------------------------

::: {#class_TextLine_property_direction}
:::

[Direction](#enum_TextServer_Direction) **direction** = `0` [🔗](#class_TextLine_property_direction)

- void (No return value.) **set_direction**(value: [Direction](#enum_TextServer_Direction))
- [Direction](#enum_TextServer_Direction) **get_direction**()

Text writing direction.

------------------------------------------------------------------------

::: {#class_TextLine_property_ellipsis_char}
:::

[String](#class_String) **ellipsis_char** = `"…"` [🔗](#class_TextLine_property_ellipsis_char)

- void (No return value.) **set_ellipsis_char**(value: [String](#class_String))
- [String](#class_String) **get_ellipsis_char**()

Ellipsis character used for text clipping.

------------------------------------------------------------------------

::: {#class_TextLine_property_flags}
:::

BitField (This value is an integer composed as a bitmask of the following flags.)\[[JustificationFlag](#enum_TextServer_JustificationFlag)\] **flags** = `3` [🔗](#class_TextLine_property_flags)

- void (No return value.) **set_flags**(value: BitField (This value is an integer composed as a bitmask of the following flags.)\[[JustificationFlag](#enum_TextServer_JustificationFlag)\])
- BitField (This value is an integer composed as a bitmask of the following flags.)\[[JustificationFlag](#enum_TextServer_JustificationFlag)\] **get_flags**()

Line alignment rules. For more info see [TextServer](#class_TextServer).

------------------------------------------------------------------------

::: {#class_TextLine_property_orientation}
:::

[Orientation](#enum_TextServer_Orientation) **orientation** = `0` [🔗](#class_TextLine_property_orientation)

- void (No return value.) **set_orientation**(value: [Orientation](#enum_TextServer_Orientation))
- [Orientation](#enum_TextServer_Orientation) **get_orientation**()

Text orientation.

------------------------------------------------------------------------

::: {#class_TextLine_property_preserve_control}
:::

[bool](#class_bool) **preserve_control** = `false` [🔗](#class_TextLine_property_preserve_control)

- void (No return value.) **set_preserve_control**(value: [bool](#class_bool))
- [bool](#class_bool) **get_preserve_control**()

If set to `true` text will display control characters.

------------------------------------------------------------------------

::: {#class_TextLine_property_preserve_invalid}
:::

[bool](#class_bool) **preserve_invalid** = `true` [🔗](#class_TextLine_property_preserve_invalid)

- void (No return value.) **set_preserve_invalid**(value: [bool](#class_bool))
- [bool](#class_bool) **get_preserve_invalid**()

If set to `true` text will display invalid characters.

------------------------------------------------------------------------

::: {#class_TextLine_property_text_overrun_behavior}
:::

[OverrunBehavior](#enum_TextServer_OverrunBehavior) **text_overrun_behavior** = `3` [🔗](#class_TextLine_property_text_overrun_behavior)

- void (No return value.) **set_text_overrun_behavior**(value: [OverrunBehavior](#enum_TextServer_OverrunBehavior))
- [OverrunBehavior](#enum_TextServer_OverrunBehavior) **get_text_overrun_behavior**()

The clipping behavior when the text exceeds the text line\'s set width.

------------------------------------------------------------------------

::: {#class_TextLine_property_width}
:::

[float](#class_float) **width** = `-1.0` [🔗](#class_TextLine_property_width)

- void (No return value.) **set_width**(value: [float](#class_float))
- [float](#class_float) **get_width**()

Text line width.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_TextLine_method_add_object}
:::

[bool](#class_bool) **add_object**(key: [Variant](#class_Variant), size: [Vector2](#class_Vector2), inline_align: [InlineAlignment](#enum_@GlobalScope_InlineAlignment) = 5, length: [int](#class_int) = 1, baseline: [float](#class_float) = 0.0) [🔗](#class_TextLine_method_add_object)

Adds inline object to the text buffer, `key` must be unique. In the text, object is represented as `length` object replacement characters.

------------------------------------------------------------------------

::: {#class_TextLine_method_add_string}
:::

[bool](#class_bool) **add_string**(text: [String](#class_String), font: [Font](#class_Font), font_size: [int](#class_int), language: [String](#class_String) = \"\", meta: [Variant](#class_Variant) = null) [🔗](#class_TextLine_method_add_string)

Adds text span and font to draw it.

------------------------------------------------------------------------

::: {#class_TextLine_method_clear}
:::

void (No return value.) **clear**() [🔗](#class_TextLine_method_clear)

Clears text line (removes text and inline objects).

------------------------------------------------------------------------

::: {#class_TextLine_method_draw}
:::

void (No return value.) **draw**(canvas: [RID](#class_RID), pos: [Vector2](#class_Vector2), color: [Color](#class_Color) = Color(1, 1, 1, 1), oversampling: [float](#class_float) = 0.0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TextLine_method_draw)

Draw text into a canvas item at a given position, with `color`. `pos` specifies the top left corner of the bounding box. If `oversampling` is greater than zero, it is used as font oversampling factor, otherwise viewport oversampling settings are used.

------------------------------------------------------------------------

::: {#class_TextLine_method_draw_outline}
:::

void (No return value.) **draw_outline**(canvas: [RID](#class_RID), pos: [Vector2](#class_Vector2), outline_size: [int](#class_int) = 1, color: [Color](#class_Color) = Color(1, 1, 1, 1), oversampling: [float](#class_float) = 0.0) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TextLine_method_draw_outline)

Draw text into a canvas item at a given position, with `color`. `pos` specifies the top left corner of the bounding box. If `oversampling` is greater than zero, it is used as font oversampling factor, otherwise viewport oversampling settings are used.

------------------------------------------------------------------------

::: {#class_TextLine_method_duplicate}
:::

[TextLine](#class_TextLine) **duplicate**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TextLine_method_duplicate)

Duplicates this **TextLine**.

------------------------------------------------------------------------

::: {#class_TextLine_method_get_inferred_direction}
:::

[Direction](#enum_TextServer_Direction) **get_inferred_direction**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TextLine_method_get_inferred_direction)

Returns the text writing direction inferred by the BiDi algorithm.

------------------------------------------------------------------------

::: {#class_TextLine_method_get_line_ascent}
:::

[float](#class_float) **get_line_ascent**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TextLine_method_get_line_ascent)

Returns the text ascent (number of pixels above the baseline for horizontal layout or to the left of baseline for vertical).

------------------------------------------------------------------------

::: {#class_TextLine_method_get_line_descent}
:::

[float](#class_float) **get_line_descent**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TextLine_method_get_line_descent)

Returns the text descent (number of pixels below the baseline for horizontal layout or to the right of baseline for vertical).

------------------------------------------------------------------------

::: {#class_TextLine_method_get_line_underline_position}
:::

[float](#class_float) **get_line_underline_position**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TextLine_method_get_line_underline_position)

Returns pixel offset of the underline below the baseline.

------------------------------------------------------------------------

::: {#class_TextLine_method_get_line_underline_thickness}
:::

[float](#class_float) **get_line_underline_thickness**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TextLine_method_get_line_underline_thickness)

Returns thickness of the underline.

------------------------------------------------------------------------

::: {#class_TextLine_method_get_line_width}
:::

[float](#class_float) **get_line_width**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TextLine_method_get_line_width)

Returns width (for horizontal layout) or height (for vertical) of the text.

------------------------------------------------------------------------

::: {#class_TextLine_method_get_object_rect}
:::

[Rect2](#class_Rect2) **get_object_rect**(key: [Variant](#class_Variant)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TextLine_method_get_object_rect)

Returns bounding rectangle of the inline object.

------------------------------------------------------------------------

::: {#class_TextLine_method_get_objects}
:::

[Array](#class_Array) **get_objects**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TextLine_method_get_objects)

Returns array of inline objects.

------------------------------------------------------------------------

::: {#class_TextLine_method_get_rid}
:::

[RID](#class_RID) **get_rid**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TextLine_method_get_rid)

Returns TextServer buffer RID.

------------------------------------------------------------------------

::: {#class_TextLine_method_get_size}
:::

[Vector2](#class_Vector2) **get_size**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TextLine_method_get_size)

Returns size of the bounding box of the text.

------------------------------------------------------------------------

::: {#class_TextLine_method_has_object}
:::

[bool](#class_bool) **has_object**(key: [Variant](#class_Variant)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TextLine_method_has_object)

Returns `true` if an object with `key` is embedded in this line.

------------------------------------------------------------------------

::: {#class_TextLine_method_hit_test}
:::

[int](#class_int) **hit_test**(coords: [float](#class_float)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_TextLine_method_hit_test)

Returns caret character offset at the specified pixel offset at the baseline. This function always returns a valid position.

------------------------------------------------------------------------

::: {#class_TextLine_method_resize_object}
:::

[bool](#class_bool) **resize_object**(key: [Variant](#class_Variant), size: [Vector2](#class_Vector2), inline_align: [InlineAlignment](#enum_@GlobalScope_InlineAlignment) = 5, baseline: [float](#class_float) = 0.0) [🔗](#class_TextLine_method_resize_object)

Sets new size and alignment of embedded object.

------------------------------------------------------------------------

::: {#class_TextLine_method_set_bidi_override}
:::

void (No return value.) **set_bidi_override**(override: [Array](#class_Array)) [🔗](#class_TextLine_method_set_bidi_override)

Overrides BiDi for the structured text.

Override ranges should cover full source text without overlaps. BiDi algorithm will be used on each range separately.

------------------------------------------------------------------------

::: {#class_TextLine_method_tab_align}
:::

void (No return value.) **tab_align**(tab_stops: [PackedFloat32Array](#class_PackedFloat32Array)) [🔗](#class_TextLine_method_tab_align)

Aligns text to the given tab-stops.
