github_url
:   hide

# RichTextLabel {#class_RichTextLabel}

**Inherits:** [Control](#class_Control) **\<** [CanvasItem](#class_CanvasItem) **\<** [Node](#class_Node) **\<** [Object](#class_Object)

A control for displaying text that can contain different font styles, images, and basic formatting.

## Description

A control for displaying text that can contain custom fonts, images, and basic formatting. **RichTextLabel** manages these as an internal tag stack. It also adapts itself to given width/heights.

\*\*Note:\*\* [newline()](#class_RichTextLabel_method_newline), [push_paragraph()](#class_RichTextLabel_method_push_paragraph), `"\n"`, `"\r\n"`, `p` tag, and alignment tags start a new paragraph. Each paragraph is processed independently, in its own BiDi context. If you want to force line wrapping within paragraph, any other line breaking character can be used, for example, Form Feed (U+000C), Next Line (U+0085), Line Separator (U+2028).

\*\*Note:\*\* Assignments to [text](#class_RichTextLabel_property_text) clear the tag stack and reconstruct it from the property\'s contents. Any edits made to [text](#class_RichTextLabel_property_text) will erase previous edits made from other manual sources such as [append_text()](#class_RichTextLabel_method_append_text) and the `push_*` / [pop()](#class_RichTextLabel_method_pop) methods.

\*\*Note:\*\* RichTextLabel doesn\'t support entangled BBCode tags. For example, instead of using `[b]bold[i]bold italic[/b]italic[/i]`, use `[b]bold[i]bold italic[/i][/b][i]italic[/i]`.

\*\*Note:\*\* `push_*/pop_*` functions won\'t affect BBCode.

\*\*Note:\*\* While [bbcode_enabled](#class_RichTextLabel_property_bbcode_enabled) is enabled, alignment tags such as `[center]` will take priority over the [horizontal_alignment](#class_RichTextLabel_property_horizontal_alignment) setting which determines the default text alignment.

## Tutorials

- [BBCode in RichTextLabel](tutorials/ui/bbcode_in_richtextlabel.md)
- [Rich Text Label with BBCode Demo](https://godotengine.org/asset-library/asset/2774)
- [Operating System Testing Demo](https://godotengine.org/asset-library/asset/2789)

## Properties

## Methods

## Theme Properties

------------------------------------------------------------------------

## Signals

::: {#class_RichTextLabel_signal_finished}
:::

**finished**() [🔗](#class_RichTextLabel_signal_finished)

Triggered when the document is fully loaded.

\*\*Note:\*\* This can happen before the text is processed for drawing. Scrolling values may not be valid until the document is drawn for the first time after this signal.

------------------------------------------------------------------------

::: {#class_RichTextLabel_signal_meta_clicked}
:::

**meta_clicked**(meta: [Variant](#class_Variant)) [🔗](#class_RichTextLabel_signal_meta_clicked)

Triggered when the user clicks on content between meta (URL) tags. If the meta is defined in BBCode, e.g. `[url={"key": "value"}]Text[/url]`, then the parameter for this signal will always be a [String](#class_String) type. If a particular type or an object is desired, the [push_meta()](#class_RichTextLabel_method_push_meta) method must be used to manually insert the data into the tag stack. Alternatively, you can convert the [String](#class_String) input to the desired type based on its contents (such as calling [JSON.parse()](#class_JSON_method_parse) on it).

For example, the following method can be connected to [meta_clicked](#class_RichTextLabel_signal_meta_clicked) to open clicked URLs using the user\'s default web browser:

``` gdscript
# This assumes RichTextLabel's `meta_clicked` signal was connected to
# the function below using the signal connection dialog.
func _richtextlabel_on_meta_clicked(meta):
    # `meta` is of Variant type, so convert it to a String to avoid script errors at run-time.
    OS.shell_open(str(meta))
```

------------------------------------------------------------------------

::: {#class_RichTextLabel_signal_meta_hover_ended}
:::

**meta_hover_ended**(meta: [Variant](#class_Variant)) [🔗](#class_RichTextLabel_signal_meta_hover_ended)

Triggers when the mouse exits a meta tag.

------------------------------------------------------------------------

::: {#class_RichTextLabel_signal_meta_hover_started}
:::

**meta_hover_started**(meta: [Variant](#class_Variant)) [🔗](#class_RichTextLabel_signal_meta_hover_started)

Triggers when the mouse enters a meta tag.

------------------------------------------------------------------------

## Enumerations

::: {#enum_RichTextLabel_ListType}
:::

enum **ListType**: [🔗](#enum_RichTextLabel_ListType)

::: {#class_RichTextLabel_constant_LIST_NUMBERS}
:::

[ListType](#enum_RichTextLabel_ListType) **LIST_NUMBERS** = `0`

Each list item has a number marker.

::: {#class_RichTextLabel_constant_LIST_LETTERS}
:::

[ListType](#enum_RichTextLabel_ListType) **LIST_LETTERS** = `1`

Each list item has a letter marker.

::: {#class_RichTextLabel_constant_LIST_ROMAN}
:::

[ListType](#enum_RichTextLabel_ListType) **LIST_ROMAN** = `2`

Each list item has a roman number marker.

::: {#class_RichTextLabel_constant_LIST_DOTS}
:::

[ListType](#enum_RichTextLabel_ListType) **LIST_DOTS** = `3`

Each list item has a filled circle marker.

------------------------------------------------------------------------

::: {#enum_RichTextLabel_MenuItems}
:::

enum **MenuItems**: [🔗](#enum_RichTextLabel_MenuItems)

::: {#class_RichTextLabel_constant_MENU_COPY}
:::

[MenuItems](#enum_RichTextLabel_MenuItems) **MENU_COPY** = `0`

Copies the selected text.

::: {#class_RichTextLabel_constant_MENU_SELECT_ALL}
:::

[MenuItems](#enum_RichTextLabel_MenuItems) **MENU_SELECT_ALL** = `1`

Selects the whole **RichTextLabel** text.

::: {#class_RichTextLabel_constant_MENU_MAX}
:::

[MenuItems](#enum_RichTextLabel_MenuItems) **MENU_MAX** = `2`

Represents the size of the [MenuItems](#enum_RichTextLabel_MenuItems) enum.

------------------------------------------------------------------------

::: {#enum_RichTextLabel_MetaUnderline}
:::

enum **MetaUnderline**: [🔗](#enum_RichTextLabel_MetaUnderline)

::: {#class_RichTextLabel_constant_META_UNDERLINE_NEVER}
:::

[MetaUnderline](#enum_RichTextLabel_MetaUnderline) **META_UNDERLINE_NEVER** = `0`

Meta tag does not display an underline, even if [meta_underlined](#class_RichTextLabel_property_meta_underlined) is `true`.

::: {#class_RichTextLabel_constant_META_UNDERLINE_ALWAYS}
:::

[MetaUnderline](#enum_RichTextLabel_MetaUnderline) **META_UNDERLINE_ALWAYS** = `1`

If [meta_underlined](#class_RichTextLabel_property_meta_underlined) is `true`, meta tag always display an underline.

::: {#class_RichTextLabel_constant_META_UNDERLINE_ON_HOVER}
:::

[MetaUnderline](#enum_RichTextLabel_MetaUnderline) **META_UNDERLINE_ON_HOVER** = `2`

If [meta_underlined](#class_RichTextLabel_property_meta_underlined) is `true`, meta tag display an underline when the mouse cursor is over it.

------------------------------------------------------------------------

::: {#enum_RichTextLabel_ImageUpdateMask}
:::

flags **ImageUpdateMask**: [🔗](#enum_RichTextLabel_ImageUpdateMask)

::: {#class_RichTextLabel_constant_UPDATE_TEXTURE}
:::

[ImageUpdateMask](#enum_RichTextLabel_ImageUpdateMask) **UPDATE_TEXTURE** = `1`

If this bit is set, [update_image()](#class_RichTextLabel_method_update_image) changes image texture.

::: {#class_RichTextLabel_constant_UPDATE_SIZE}
:::

[ImageUpdateMask](#enum_RichTextLabel_ImageUpdateMask) **UPDATE_SIZE** = `2`

If this bit is set, [update_image()](#class_RichTextLabel_method_update_image) changes image size.

::: {#class_RichTextLabel_constant_UPDATE_COLOR}
:::

[ImageUpdateMask](#enum_RichTextLabel_ImageUpdateMask) **UPDATE_COLOR** = `4`

If this bit is set, [update_image()](#class_RichTextLabel_method_update_image) changes image color.

::: {#class_RichTextLabel_constant_UPDATE_ALIGNMENT}
:::

[ImageUpdateMask](#enum_RichTextLabel_ImageUpdateMask) **UPDATE_ALIGNMENT** = `8`

If this bit is set, [update_image()](#class_RichTextLabel_method_update_image) changes image inline alignment.

::: {#class_RichTextLabel_constant_UPDATE_REGION}
:::

[ImageUpdateMask](#enum_RichTextLabel_ImageUpdateMask) **UPDATE_REGION** = `16`

If this bit is set, [update_image()](#class_RichTextLabel_method_update_image) changes image texture region.

::: {#class_RichTextLabel_constant_UPDATE_PAD}
:::

[ImageUpdateMask](#enum_RichTextLabel_ImageUpdateMask) **UPDATE_PAD** = `32`

If this bit is set, [update_image()](#class_RichTextLabel_method_update_image) changes image padding.

::: {#class_RichTextLabel_constant_UPDATE_TOOLTIP}
:::

[ImageUpdateMask](#enum_RichTextLabel_ImageUpdateMask) **UPDATE_TOOLTIP** = `64`

If this bit is set, [update_image()](#class_RichTextLabel_method_update_image) changes image tooltip.

::: {#class_RichTextLabel_constant_UPDATE_WIDTH_UNIT}
:::

[ImageUpdateMask](#enum_RichTextLabel_ImageUpdateMask) **UPDATE_WIDTH_UNIT** = `128`

If this bit is set, [update_image()](#class_RichTextLabel_method_update_image) changes the units used to calculate image size.

------------------------------------------------------------------------

::: {#enum_RichTextLabel_ImageUnit}
:::

enum **ImageUnit**: [🔗](#enum_RichTextLabel_ImageUnit)

::: {#class_RichTextLabel_constant_IMAGE_UNIT_PIXEL}
:::

[ImageUnit](#enum_RichTextLabel_ImageUnit) **IMAGE_UNIT_PIXEL** = `0`

Images drawn with this unit will be in pixels.

::: {#class_RichTextLabel_constant_IMAGE_UNIT_PERCENT}
:::

[ImageUnit](#enum_RichTextLabel_ImageUnit) **IMAGE_UNIT_PERCENT** = `1`

Images drawn with this unit will be in percentages of the control width.

::: {#class_RichTextLabel_constant_IMAGE_UNIT_EM}
:::

[ImageUnit](#enum_RichTextLabel_ImageUnit) **IMAGE_UNIT_EM** = `2`

Images drawn with this unit will be in percentages of the surrounding font size.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_RichTextLabel_property_autowrap_mode}
:::

[AutowrapMode](#enum_TextServer_AutowrapMode) **autowrap_mode** = `3` [🔗](#class_RichTextLabel_property_autowrap_mode)

- void (No return value.) **set_autowrap_mode**(value: [AutowrapMode](#enum_TextServer_AutowrapMode))
- [AutowrapMode](#enum_TextServer_AutowrapMode) **get_autowrap_mode**()

If set to something other than [TextServer.AUTOWRAP_OFF](#class_TextServer_constant_AUTOWRAP_OFF), the text gets wrapped inside the node\'s bounding rectangle.

\*\*Note:\*\* RichTextLabels with autowrapping and [fit_content](#class_RichTextLabel_property_fit_content) enabled must have a custom maximum width configured to work correctly, either through the RichTextLabel\'s own [Control.custom_maximum_size](#class_Control_property_custom_maximum_size) or as a result of a propagated maximum size from a parent Control with [Control.propagate_maximum_size](#class_Control_property_propagate_maximum_size) enabled.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_autowrap_trim_flags}
:::

BitField (This value is an integer composed as a bitmask of the following flags.)\[[LineBreakFlag](#enum_TextServer_LineBreakFlag)\] **autowrap_trim_flags** = `192` [🔗](#class_RichTextLabel_property_autowrap_trim_flags)

- void (No return value.) **set_autowrap_trim_flags**(value: BitField (This value is an integer composed as a bitmask of the following flags.)\[[LineBreakFlag](#enum_TextServer_LineBreakFlag)\])
- BitField (This value is an integer composed as a bitmask of the following flags.)\[[LineBreakFlag](#enum_TextServer_LineBreakFlag)\] **get_autowrap_trim_flags**()

Autowrap space trimming flags. See [TextServer.BREAK_TRIM_START_EDGE_SPACES](#class_TextServer_constant_BREAK_TRIM_START_EDGE_SPACES) and [TextServer.BREAK_TRIM_END_EDGE_SPACES](#class_TextServer_constant_BREAK_TRIM_END_EDGE_SPACES) for more info.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_bbcode_enabled}
:::

[bool](#class_bool) **bbcode_enabled** = `false` [🔗](#class_RichTextLabel_property_bbcode_enabled)

- void (No return value.) **set_use_bbcode**(value: [bool](#class_bool))
- [bool](#class_bool) **is_using_bbcode**()

If `true`, the label uses BBCode formatting.

\*\*Note:\*\* This only affects the contents of [text](#class_RichTextLabel_property_text), not the tag stack.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_context_menu_enabled}
:::

[bool](#class_bool) **context_menu_enabled** = `false` [🔗](#class_RichTextLabel_property_context_menu_enabled)

- void (No return value.) **set_context_menu_enabled**(value: [bool](#class_bool))
- [bool](#class_bool) **is_context_menu_enabled**()

If `true`, a right-click displays the context menu.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_custom_effects}
:::

[Array](#class_Array) **custom_effects** = `[]` [🔗](#class_RichTextLabel_property_custom_effects)

- void (No return value.) **set_effects**(value: [Array](#class_Array))
- [Array](#class_Array) **get_effects**()

The currently installed custom effects. This is an array of [RichTextEffect](#class_RichTextEffect)s.

To add a custom effect, it\'s more convenient to use [install_effect()](#class_RichTextLabel_method_install_effect).

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_deselect_on_focus_loss_enabled}
:::

[bool](#class_bool) **deselect_on_focus_loss_enabled** = `true` [🔗](#class_RichTextLabel_property_deselect_on_focus_loss_enabled)

- void (No return value.) **set_deselect_on_focus_loss_enabled**(value: [bool](#class_bool))
- [bool](#class_bool) **is_deselect_on_focus_loss_enabled**()

If `true`, the selected text will be deselected when focus is lost.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_drag_and_drop_selection_enabled}
:::

[bool](#class_bool) **drag_and_drop_selection_enabled** = `true` [🔗](#class_RichTextLabel_property_drag_and_drop_selection_enabled)

- void (No return value.) **set_drag_and_drop_selection_enabled**(value: [bool](#class_bool))
- [bool](#class_bool) **is_drag_and_drop_selection_enabled**()

If `true`, allow drag and drop of selected text.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_fit_content}
:::

[bool](#class_bool) **fit_content** = `false` [🔗](#class_RichTextLabel_property_fit_content)

- void (No return value.) **set_fit_content**(value: [bool](#class_bool))
- [bool](#class_bool) **is_fit_content_enabled**()

If `true`, the label\'s minimum size will be automatically updated to fit its content, matching the behavior of [Label](#class_Label).

\*\*Note:\*\* RichTextLabels with autowrapping and [fit_content](#class_RichTextLabel_property_fit_content) enabled must have a custom maximum width configured to work correctly, either through the RichTextLabel\'s own [Control.custom_maximum_size](#class_Control_property_custom_maximum_size) or as a result of a propagated maximum size from a parent Control with [Control.propagate_maximum_size](#class_Control_property_propagate_maximum_size) enabled.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_hint_underlined}
:::

[bool](#class_bool) **hint_underlined** = `true` [🔗](#class_RichTextLabel_property_hint_underlined)

- void (No return value.) **set_hint_underline**(value: [bool](#class_bool))
- [bool](#class_bool) **is_hint_underlined**()

If `true`, the label underlines hint tags such as `[hint=description]{text}[/hint]`.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_horizontal_alignment}
:::

[HorizontalAlignment](#enum_@GlobalScope_HorizontalAlignment) **horizontal_alignment** = `0` [🔗](#class_RichTextLabel_property_horizontal_alignment)

- void (No return value.) **set_horizontal_alignment**(value: [HorizontalAlignment](#enum_@GlobalScope_HorizontalAlignment))
- [HorizontalAlignment](#enum_@GlobalScope_HorizontalAlignment) **get_horizontal_alignment**()

Controls the text\'s horizontal alignment. Supports left, center, right, and fill (also known as justify).

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_justification_flags}
:::

BitField (This value is an integer composed as a bitmask of the following flags.)\[[JustificationFlag](#enum_TextServer_JustificationFlag)\] **justification_flags** = `163` [🔗](#class_RichTextLabel_property_justification_flags)

- void (No return value.) **set_justification_flags**(value: BitField (This value is an integer composed as a bitmask of the following flags.)\[[JustificationFlag](#enum_TextServer_JustificationFlag)\])
- BitField (This value is an integer composed as a bitmask of the following flags.)\[[JustificationFlag](#enum_TextServer_JustificationFlag)\] **get_justification_flags**()

Line fill alignment rules.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_language}
:::

[String](#class_String) **language** = `""` [🔗](#class_RichTextLabel_property_language)

- void (No return value.) **set_language**(value: [String](#class_String))
- [String](#class_String) **get_language**()

Language code used for line-breaking and text shaping algorithms. If left empty, the current locale is used instead.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_meta_underlined}
:::

[bool](#class_bool) **meta_underlined** = `true` [🔗](#class_RichTextLabel_property_meta_underlined)

- void (No return value.) **set_meta_underline**(value: [bool](#class_bool))
- [bool](#class_bool) **is_meta_underlined**()

If `true`, the label underlines meta tags such as `[url]{text}[/url]`. These tags can call a function when clicked if [meta_clicked](#class_RichTextLabel_signal_meta_clicked) is connected to a function.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_progress_bar_delay}
:::

[int](#class_int) **progress_bar_delay** = `1000` [🔗](#class_RichTextLabel_property_progress_bar_delay)

- void (No return value.) **set_progress_bar_delay**(value: [int](#class_int))
- [int](#class_int) **get_progress_bar_delay**()

The delay after which the loading progress bar is displayed, in milliseconds. Set to `-1` to disable progress bar entirely.

\*\*Note:\*\* Progress bar is displayed only if [threaded](#class_RichTextLabel_property_threaded) is enabled.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_scroll_active}
:::

[bool](#class_bool) **scroll_active** = `true` [🔗](#class_RichTextLabel_property_scroll_active)

- void (No return value.) **set_scroll_active**(value: [bool](#class_bool))
- [bool](#class_bool) **is_scroll_active**()

If `true`, the scrollbar is visible. Setting this to `false` does not block scrolling completely. See [scroll_to_line()](#class_RichTextLabel_method_scroll_to_line).

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_scroll_following}
:::

[bool](#class_bool) **scroll_following** = `false` [🔗](#class_RichTextLabel_property_scroll_following)

- void (No return value.) **set_scroll_follow**(value: [bool](#class_bool))
- [bool](#class_bool) **is_scroll_following**()

If `true`, the window scrolls down to display new content automatically.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_scroll_following_visible_characters}
:::

[bool](#class_bool) **scroll_following_visible_characters** = `false` [🔗](#class_RichTextLabel_property_scroll_following_visible_characters)

- void (No return value.) **set_scroll_follow_visible_characters**(value: [bool](#class_bool))
- [bool](#class_bool) **is_scroll_following_visible_characters**()

If `true`, the window scrolls to display the last visible line when [visible_characters](#class_RichTextLabel_property_visible_characters) or [visible_ratio](#class_RichTextLabel_property_visible_ratio) is changed.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_selection_enabled}
:::

[bool](#class_bool) **selection_enabled** = `false` [🔗](#class_RichTextLabel_property_selection_enabled)

- void (No return value.) **set_selection_enabled**(value: [bool](#class_bool))
- [bool](#class_bool) **is_selection_enabled**()

If `true`, the label allows text selection.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_shortcut_keys_enabled}
:::

[bool](#class_bool) **shortcut_keys_enabled** = `true` [🔗](#class_RichTextLabel_property_shortcut_keys_enabled)

- void (No return value.) **set_shortcut_keys_enabled**(value: [bool](#class_bool))
- [bool](#class_bool) **is_shortcut_keys_enabled**()

If `true`, shortcut keys for context menu items are enabled, even if the context menu is disabled.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_structured_text_bidi_override}
:::

[StructuredTextParser](#enum_TextServer_StructuredTextParser) **structured_text_bidi_override** = `0` [🔗](#class_RichTextLabel_property_structured_text_bidi_override)

- void (No return value.) **set_structured_text_bidi_override**(value: [StructuredTextParser](#enum_TextServer_StructuredTextParser))
- [StructuredTextParser](#enum_TextServer_StructuredTextParser) **get_structured_text_bidi_override**()

Set BiDi algorithm override for the structured text.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_structured_text_bidi_override_options}
:::

[Array](#class_Array) **structured_text_bidi_override_options** = `[]` [🔗](#class_RichTextLabel_property_structured_text_bidi_override_options)

- void (No return value.) **set_structured_text_bidi_override_options**(value: [Array](#class_Array))
- [Array](#class_Array) **get_structured_text_bidi_override_options**()

Set additional options for BiDi override.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_tab_size}
:::

[int](#class_int) **tab_size** = `4` [🔗](#class_RichTextLabel_property_tab_size)

- void (No return value.) **set_tab_size**(value: [int](#class_int))
- [int](#class_int) **get_tab_size**()

The number of spaces associated with a single tab length. Does not affect `\t` in text tags, only indent tags.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_tab_stops}
:::

[PackedFloat32Array](#class_PackedFloat32Array) **tab_stops** = `PackedFloat32Array()` [🔗](#class_RichTextLabel_property_tab_stops)

- void (No return value.) **set_tab_stops**(value: [PackedFloat32Array](#class_PackedFloat32Array))
- [PackedFloat32Array](#class_PackedFloat32Array) **get_tab_stops**()

Aligns text to the given tab-stops.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedFloat32Array](#class_PackedFloat32Array) for more details.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_text}
:::

[String](#class_String) **text** = `""` [🔗](#class_RichTextLabel_property_text)

- void (No return value.) **set_text**(value: [String](#class_String))
- [String](#class_String) **get_text**()

The label\'s text in BBCode format. Is not representative of manual modifications to the internal tag stack. Erases changes made by other methods when edited.

\*\*Note:\*\* If [bbcode_enabled](#class_RichTextLabel_property_bbcode_enabled) is `true`, it is unadvised to use the `+=` operator with [text](#class_RichTextLabel_property_text) (e.g. `text += "some string"`) as it replaces the whole text and can cause slowdowns. It will also erase all BBCode that was added to stack using `push_*` methods. Use [append_text()](#class_RichTextLabel_method_append_text) for adding text instead, unless you absolutely need to close a tag that was opened in an earlier method call.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_text_direction}
:::

[TextDirection](#enum_Control_TextDirection) **text_direction** = `0` [🔗](#class_RichTextLabel_property_text_direction)

- void (No return value.) **set_text_direction**(value: [TextDirection](#enum_Control_TextDirection))
- [TextDirection](#enum_Control_TextDirection) **get_text_direction**()

Base text writing direction.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_threaded}
:::

[bool](#class_bool) **threaded** = `false` [🔗](#class_RichTextLabel_property_threaded)

- void (No return value.) **set_threaded**(value: [bool](#class_bool))
- [bool](#class_bool) **is_threaded**()

If `true`, text processing is done in a background thread.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_vertical_alignment}
:::

[VerticalAlignment](#enum_@GlobalScope_VerticalAlignment) **vertical_alignment** = `0` [🔗](#class_RichTextLabel_property_vertical_alignment)

- void (No return value.) **set_vertical_alignment**(value: [VerticalAlignment](#enum_@GlobalScope_VerticalAlignment))
- [VerticalAlignment](#enum_@GlobalScope_VerticalAlignment) **get_vertical_alignment**()

Controls the text\'s vertical alignment. Supports top, center, bottom, and fill.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_visible_characters}
:::

[int](#class_int) **visible_characters** = `-1` [🔗](#class_RichTextLabel_property_visible_characters)

- void (No return value.) **set_visible_characters**(value: [int](#class_int))
- [int](#class_int) **get_visible_characters**()

The number of characters to display. If set to `-1`, all characters are displayed. This can be useful when animating the text appearing in a dialog box.

\*\*Note:\*\* Setting this property updates [visible_ratio](#class_RichTextLabel_property_visible_ratio) accordingly.

\*\*Note:\*\* Characters are counted as Unicode codepoints. A single visible grapheme may contain multiple codepoints (e.g. certain emoji use three codepoints). A single codepoint may contain two UTF-16 characters, which are used in C# strings.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_visible_characters_behavior}
:::

[VisibleCharactersBehavior](#enum_TextServer_VisibleCharactersBehavior) **visible_characters_behavior** = `0` [🔗](#class_RichTextLabel_property_visible_characters_behavior)

- void (No return value.) **set_visible_characters_behavior**(value: [VisibleCharactersBehavior](#enum_TextServer_VisibleCharactersBehavior))
- [VisibleCharactersBehavior](#enum_TextServer_VisibleCharactersBehavior) **get_visible_characters_behavior**()

The clipping behavior when [visible_characters](#class_RichTextLabel_property_visible_characters) or [visible_ratio](#class_RichTextLabel_property_visible_ratio) is set.

------------------------------------------------------------------------

::: {#class_RichTextLabel_property_visible_ratio}
:::

[float](#class_float) **visible_ratio** = `1.0` [🔗](#class_RichTextLabel_property_visible_ratio)

- void (No return value.) **set_visible_ratio**(value: [float](#class_float))
- [float](#class_float) **get_visible_ratio**()

The fraction of characters to display, relative to the total number of characters (see [get_total_character_count()](#class_RichTextLabel_method_get_total_character_count)). If set to `1.0`, all characters are displayed. If set to `0.5`, only half of the characters will be displayed. This can be useful when animating the text appearing in a dialog box.

\*\*Note:\*\* Setting this property updates [visible_characters](#class_RichTextLabel_property_visible_characters) accordingly.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_RichTextLabel_method_add_hr}
:::

void (No return value.) **add_hr**(width: [int](#class_int) = 90, height: [int](#class_int) = 2, color: [Color](#class_Color) = Color(1, 1, 1, 1), alignment: [HorizontalAlignment](#enum_@GlobalScope_HorizontalAlignment) = 1, width_in_percent: [bool](#class_bool) = true, height_in_percent: [bool](#class_bool) = false) [🔗](#class_RichTextLabel_method_add_hr)

Adds a horizontal rule that can be used to separate content.

If `width_in_percent` is set, `width` values are percentages of the control width instead of pixels.

If `height_in_percent` is set, `height` values are percentages of the control width instead of pixels.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_add_image}
:::

void (No return value.) **add_image**(image: [Texture2D](#class_Texture2D), width: [float](#class_float) = 0, height: [float](#class_float) = 0, color: [Color](#class_Color) = Color(1, 1, 1, 1), inline_align: [InlineAlignment](#enum_@GlobalScope_InlineAlignment) = 5, region: [Rect2](#class_Rect2) = Rect2(0, 0, 0, 0), key: [Variant](#class_Variant) = null, pad: [bool](#class_bool) = false, tooltip: [String](#class_String) = \"\", width_unit: [ImageUnit](#enum_RichTextLabel_ImageUnit) = 0, height_unit: [ImageUnit](#enum_RichTextLabel_ImageUnit) = 0, alt_text: [String](#class_String) = \"\") [🔗](#class_RichTextLabel_method_add_image)

Adds an image\'s opening and closing tags to the tag stack, optionally providing a `width` and `height` to resize the image, a `color` to tint the image and a `region` to only use parts of the image.

If `width` or `height` is set to 0, the image size will be adjusted in order to keep the original aspect ratio.

If `width` and `height` are not set, but `region` is, the region\'s rect will be used.

`key` is an optional identifier, that can be used to modify the image via [update_image()](#class_RichTextLabel_method_update_image).

If `pad` is set, and the image is smaller than the size specified by `width` and `height`, the image padding is added to match the size instead of upscaling.

Parameters `width_unit` and `height_unit` determine the units used to calculate the image width and height, respectively.

`alt_text` is used as the image description for assistive apps.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_add_text}
:::

void (No return value.) **add_text**(text: [String](#class_String)) [🔗](#class_RichTextLabel_method_add_text)

Adds raw non-BBCode-parsed text to the tag stack.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_append_text}
:::

void (No return value.) **append_text**(bbcode: [String](#class_String)) [🔗](#class_RichTextLabel_method_append_text)

Parses `bbcode` and adds tags to the tag stack as needed.

\*\*Note:\*\* Using this method, you can\'t close a tag that was opened in a previous [append_text()](#class_RichTextLabel_method_append_text) call. This is done to improve performance, especially when updating large RichTextLabels since rebuilding the whole BBCode every time would be slower. If you absolutely need to close a tag in a future method call, append the [text](#class_RichTextLabel_property_text) instead of using [append_text()](#class_RichTextLabel_method_append_text).

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_clear}
:::

void (No return value.) **clear**() [🔗](#class_RichTextLabel_method_clear)

Clears the tag stack, causing the label to display nothing.

\*\*Note:\*\* This method does not affect [text](#class_RichTextLabel_property_text), and its contents will show again if the label is redrawn. However, setting [text](#class_RichTextLabel_property_text) to an empty [String](#class_String) also clears the stack.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_deselect}
:::

void (No return value.) **deselect**() [🔗](#class_RichTextLabel_method_deselect)

Clears the current selection.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_character_line}
:::

[int](#class_int) **get_character_line**(character: [int](#class_int)) [🔗](#class_RichTextLabel_method_get_character_line)

Returns the line number of the character position provided. Line and character numbers are both zero-indexed.

\*\*Note:\*\* If [threaded](#class_RichTextLabel_property_threaded) is enabled, this method returns a value for the loaded part of the document. Use [is_finished()](#class_RichTextLabel_method_is_finished) or [finished](#class_RichTextLabel_signal_finished) to determine whether document is fully loaded.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_character_paragraph}
:::

[int](#class_int) **get_character_paragraph**(character: [int](#class_int)) [🔗](#class_RichTextLabel_method_get_character_paragraph)

Returns the paragraph number of the character position provided. Paragraph and character numbers are both zero-indexed.

\*\*Note:\*\* If [threaded](#class_RichTextLabel_property_threaded) is enabled, this method returns a value for the loaded part of the document. Use [is_finished()](#class_RichTextLabel_method_is_finished) or [finished](#class_RichTextLabel_signal_finished) to determine whether document is fully loaded.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_content_height}
:::

[int](#class_int) **get_content_height**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_get_content_height)

Returns the height of the content.

\*\*Note:\*\* This method always returns the full content size, and is not affected by [visible_ratio](#class_RichTextLabel_property_visible_ratio) and [visible_characters](#class_RichTextLabel_property_visible_characters). To get the visible content size, use [get_visible_content_rect()](#class_RichTextLabel_method_get_visible_content_rect).

\*\*Note:\*\* If [threaded](#class_RichTextLabel_property_threaded) is enabled, this method returns a value for the loaded part of the document. Use [is_finished()](#class_RichTextLabel_method_is_finished) or [finished](#class_RichTextLabel_signal_finished) to determine whether document is fully loaded.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_content_width}
:::

[int](#class_int) **get_content_width**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_get_content_width)

Returns the width of the content.

\*\*Note:\*\* This method always returns the full content size, and is not affected by [visible_ratio](#class_RichTextLabel_property_visible_ratio) and [visible_characters](#class_RichTextLabel_property_visible_characters). To get the visible content size, use [get_visible_content_rect()](#class_RichTextLabel_method_get_visible_content_rect).

\*\*Note:\*\* If [threaded](#class_RichTextLabel_property_threaded) is enabled, this method returns a value for the loaded part of the document. Use [is_finished()](#class_RichTextLabel_method_is_finished) or [finished](#class_RichTextLabel_signal_finished) to determine whether document is fully loaded.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_line_count}
:::

[int](#class_int) **get_line_count**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_get_line_count)

Returns the total number of lines in the text. Wrapped text is counted as multiple lines.

\*\*Note:\*\* If [threaded](#class_RichTextLabel_property_threaded) is enabled, this method returns a value for the loaded part of the document. Use [is_finished()](#class_RichTextLabel_method_is_finished) or [finished](#class_RichTextLabel_signal_finished) to determine whether document is fully loaded.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_line_height}
:::

[int](#class_int) **get_line_height**(line: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_get_line_height)

Returns the height of the line found at the provided index.

\*\*Note:\*\* If [threaded](#class_RichTextLabel_property_threaded) is enabled, this method returns a value for the loaded part of the document. Use [is_finished()](#class_RichTextLabel_method_is_finished) or [finished](#class_RichTextLabel_signal_finished) to determine whether the document is fully loaded.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_line_offset}
:::

[float](#class_float) **get_line_offset**(line: [int](#class_int)) [🔗](#class_RichTextLabel_method_get_line_offset)

Returns the vertical offset of the line found at the provided index.

\*\*Note:\*\* If [threaded](#class_RichTextLabel_property_threaded) is enabled, this method returns a value for the loaded part of the document. Use [is_finished()](#class_RichTextLabel_method_is_finished) or [finished](#class_RichTextLabel_signal_finished) to determine whether document is fully loaded.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_line_range}
:::

[Vector2i](#class_Vector2i) **get_line_range**(line: [int](#class_int)) [🔗](#class_RichTextLabel_method_get_line_range)

Returns the indexes of the first and last visible characters for the given `line`, as a [Vector2i](#class_Vector2i).

\*\*Note:\*\* If [visible_characters_behavior](#class_RichTextLabel_property_visible_characters_behavior) is set to [TextServer.VC_CHARS_BEFORE_SHAPING](#class_TextServer_constant_VC_CHARS_BEFORE_SHAPING) only visible wrapped lines are counted.

\*\*Note:\*\* If [threaded](#class_RichTextLabel_property_threaded) is enabled, this method returns a value for the loaded part of the document. Use [is_finished()](#class_RichTextLabel_method_is_finished) or [finished](#class_RichTextLabel_signal_finished) to determine whether document is fully loaded.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_line_width}
:::

[int](#class_int) **get_line_width**(line: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_get_line_width)

Returns the width of the line found at the provided index.

\*\*Note:\*\* If [threaded](#class_RichTextLabel_property_threaded) is enabled, this method returns a value for the loaded part of the document. Use [is_finished()](#class_RichTextLabel_method_is_finished) or [finished](#class_RichTextLabel_signal_finished) to determine whether the document is fully loaded.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_menu}
:::

[PopupMenu](#class_PopupMenu) **get_menu**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_get_menu)

Returns the [PopupMenu](#class_PopupMenu) of this **RichTextLabel**. By default, this menu is displayed when right-clicking on the **RichTextLabel**.

You can add custom menu items or remove standard ones. Make sure your IDs don\'t conflict with the standard ones (see [MenuItems](#enum_RichTextLabel_MenuItems)). For example:

``` gdscript
func _ready():
    var menu = get_menu()
    # Remove "Select All" item.
    menu.remove_item(MENU_SELECT_ALL)
    # Add custom items.
    menu.add_separator()
    menu.add_item("Duplicate Text", MENU_MAX + 1)
    # Connect callback.
    menu.id_pressed.connect(_on_item_pressed)

func _on_item_pressed(id):
    if id == MENU_MAX + 1:
        add_text("\n" + get_parsed_text())
```

``` csharp
public override void _Ready()
{
    var menu = GetMenu();
    // Remove "Select All" item.
    menu.RemoveItem(RichTextLabel.MenuItems.SelectAll);
    // Add custom items.
    menu.AddSeparator();
    menu.AddItem("Duplicate Text", RichTextLabel.MenuItems.Max + 1);
    // Add event handler.
    menu.IdPressed += OnItemPressed;
}

public void OnItemPressed(int id)
{
    if (id == TextEdit.MenuItems.Max + 1)
    {
        AddText("\n" + GetParsedText());
    }
}
```

\*\*Warning:\*\* This is a required internal node, removing and freeing it may cause a crash. If you wish to hide it or any of its children, use their [Window.visible](#class_Window_property_visible) property.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_paragraph_count}
:::

[int](#class_int) **get_paragraph_count**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_get_paragraph_count)

Returns the total number of paragraphs (newlines or `p` tags in the tag stack\'s text tags). Considers wrapped text as one paragraph.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_paragraph_offset}
:::

[float](#class_float) **get_paragraph_offset**(paragraph: [int](#class_int)) [🔗](#class_RichTextLabel_method_get_paragraph_offset)

Returns the vertical offset of the paragraph found at the provided index.

\*\*Note:\*\* If [threaded](#class_RichTextLabel_property_threaded) is enabled, this method returns a value for the loaded part of the document. Use [is_finished()](#class_RichTextLabel_method_is_finished) or [finished](#class_RichTextLabel_signal_finished) to determine whether document is fully loaded.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_parsed_text}
:::

[String](#class_String) **get_parsed_text**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_get_parsed_text)

Returns the text without BBCode mark-up.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_selected_text}
:::

[String](#class_String) **get_selected_text**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_get_selected_text)

Returns the current selection text. Does not include BBCodes.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_selection_from}
:::

[int](#class_int) **get_selection_from**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_get_selection_from)

Returns the current selection first character index if a selection is active, `-1` otherwise. Does not include BBCodes.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_selection_line_offset}
:::

[float](#class_float) **get_selection_line_offset**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_get_selection_line_offset)

Returns the current selection vertical line offset if a selection is active, `-1.0` otherwise.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_selection_to}
:::

[int](#class_int) **get_selection_to**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_get_selection_to)

Returns the current selection last character index if a selection is active, `-1` otherwise. Does not include BBCodes.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_total_character_count}
:::

[int](#class_int) **get_total_character_count**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_get_total_character_count)

Returns the total number of characters from text tags. Does not include BBCodes.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_v_scroll_bar}
:::

[VScrollBar](#class_VScrollBar) **get_v_scroll_bar**() [🔗](#class_RichTextLabel_method_get_v_scroll_bar)

Returns the vertical scrollbar.

\*\*Warning:\*\* This is a required internal node, removing and freeing it may cause a crash. If you wish to hide it or any of its children, use their [CanvasItem.visible](#class_CanvasItem_property_visible) property.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_visible_content_rect}
:::

[Rect2i](#class_Rect2i) **get_visible_content_rect**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_get_visible_content_rect)

Returns the bounding rectangle of the visible content.

\*\*Note:\*\* This method returns a correct value only after the label has been drawn.

``` gdscript
extends RichTextLabel

@export var background_panel: Panel

func _ready():
    await draw
    background_panel.position = get_visible_content_rect().position
    background_panel.size = get_visible_content_rect().size
```

``` csharp
public partial class TestLabel : RichTextLabel
{
    [Export]
    public Panel BackgroundPanel { get; set; }

    public override async void _Ready()
    {
        await ToSignal(this, Control.SignalName.Draw);
        BackgroundGPanel.Position = GetVisibleContentRect().Position;
        BackgroundPanel.Size = GetVisibleContentRect().Size;
    }
}
```

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_visible_line_count}
:::

[int](#class_int) **get_visible_line_count**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_get_visible_line_count)

Returns the number of visible lines.

\*\*Note:\*\* This method returns a correct value only after the label has been drawn.

\*\*Note:\*\* If [threaded](#class_RichTextLabel_property_threaded) is enabled, this method returns a value for the loaded part of the document. Use [is_finished()](#class_RichTextLabel_method_is_finished) or [finished](#class_RichTextLabel_signal_finished) to determine whether document is fully loaded.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_get_visible_paragraph_count}
:::

[int](#class_int) **get_visible_paragraph_count**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_get_visible_paragraph_count)

Returns the number of visible paragraphs. A paragraph is considered visible if at least one of its lines is visible.

\*\*Note:\*\* This method returns a correct value only after the label has been drawn.

\*\*Note:\*\* If [threaded](#class_RichTextLabel_property_threaded) is enabled, this method returns a value for the loaded part of the document. Use [is_finished()](#class_RichTextLabel_method_is_finished) or [finished](#class_RichTextLabel_signal_finished) to determine whether document is fully loaded.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_install_effect}
:::

void (No return value.) **install_effect**(effect: [Variant](#class_Variant)) [🔗](#class_RichTextLabel_method_install_effect)

Installs a custom effect. This can also be done in the Inspector through the [custom_effects](#class_RichTextLabel_property_custom_effects) property. `effect` should be a valid [RichTextEffect](#class_RichTextEffect).

\*\*Example:\*\* With the following script extending from [RichTextEffect](#class_RichTextEffect):

    # effect.gd
    class_name MyCustomEffect
    extends RichTextEffect

    var bbcode = "my_custom_effect"

    # ...

The above effect can be installed in **RichTextLabel** from a script:

    # rich_text_label.gd
    extends RichTextLabel

    func _ready():
        install_effect(MyCustomEffect.new())

        # Alternatively, if not using `class_name` in the script that extends RichTextEffect:
        install_effect(preload("res://effect.gd").new())

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_invalidate_paragraph}
:::

[bool](#class_bool) **invalidate_paragraph**(paragraph: [int](#class_int)) [🔗](#class_RichTextLabel_method_invalidate_paragraph)

Invalidates `paragraph` and all subsequent paragraphs cache.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_is_finished}
:::

[bool](#class_bool) **is_finished**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_is_finished)

If [threaded](#class_RichTextLabel_property_threaded) is enabled, returns `true` if the background thread has finished text processing, otherwise always return `true`.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_is_menu_visible}
:::

[bool](#class_bool) **is_menu_visible**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_is_menu_visible)

Returns whether the menu is visible. Use this instead of `get_menu().visible` to improve performance (so the creation of the menu is avoided).

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_is_ready}
:::

[bool](#class_bool) **is_ready**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RichTextLabel_method_is_ready)

**Deprecated:** Use [is_finished()](#class_RichTextLabel_method_is_finished) instead.

If [threaded](#class_RichTextLabel_property_threaded) is enabled, returns `true` if the background thread has finished text processing, otherwise always return `true`.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_menu_option}
:::

void (No return value.) **menu_option**(option: [int](#class_int)) [🔗](#class_RichTextLabel_method_menu_option)

Executes a given action as defined in the [MenuItems](#enum_RichTextLabel_MenuItems) enum.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_newline}
:::

void (No return value.) **newline**() [🔗](#class_RichTextLabel_method_newline)

Adds a newline tag to the tag stack.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_parse_bbcode}
:::

void (No return value.) **parse_bbcode**(bbcode: [String](#class_String)) [🔗](#class_RichTextLabel_method_parse_bbcode)

The assignment version of [append_text()](#class_RichTextLabel_method_append_text). Clears the tag stack and inserts the new content.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_parse_expressions_for_values}
:::

[Dictionary](#class_Dictionary) **parse_expressions_for_values**(expressions: [PackedStringArray](#class_PackedStringArray)) [🔗](#class_RichTextLabel_method_parse_expressions_for_values)

Parses BBCode parameter `expressions` into a dictionary.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_pop}
:::

void (No return value.) **pop**() [🔗](#class_RichTextLabel_method_pop)

Terminates the current tag. Use after `push_*` methods to close BBCodes manually. Does not need to follow `add_*` methods.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_pop_all}
:::

void (No return value.) **pop_all**() [🔗](#class_RichTextLabel_method_pop_all)

Terminates all tags opened by `push_*` methods.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_pop_context}
:::

void (No return value.) **pop_context**() [🔗](#class_RichTextLabel_method_pop_context)

Terminates tags opened after the last [push_context()](#class_RichTextLabel_method_push_context) call (including context marker), or all tags if there\'s no context marker on the stack.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_bgcolor}
:::

void (No return value.) **push_bgcolor**(bgcolor: [Color](#class_Color)) [🔗](#class_RichTextLabel_method_push_bgcolor)

Adds a `[bgcolor]` tag to the tag stack.

\*\*Note:\*\* The background color has padding applied by default, which is controlled using [text_highlight_h_padding](#class_RichTextLabel_theme_constant_text_highlight_h_padding) and [text_highlight_v_padding](#class_RichTextLabel_theme_constant_text_highlight_v_padding). This can lead to overlapping highlights if background colors are placed on neighboring lines/columns, so consider setting those theme items to `0` if you want to avoid this.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_bold}
:::

void (No return value.) **push_bold**() [🔗](#class_RichTextLabel_method_push_bold)

Adds a `[font]` tag with a bold font to the tag stack. This is the same as adding a `[b]` tag if not currently in a `[i]` tag.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_bold_italics}
:::

void (No return value.) **push_bold_italics**() [🔗](#class_RichTextLabel_method_push_bold_italics)

Adds a `[font]` tag with a bold italics font to the tag stack.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_cell}
:::

void (No return value.) **push_cell**() [🔗](#class_RichTextLabel_method_push_cell)

Adds a `[cell]` tag to the tag stack. Must be inside a `[table]` tag. See [push_table()](#class_RichTextLabel_method_push_table) for details. Use [set_table_column_expand()](#class_RichTextLabel_method_set_table_column_expand) to set column expansion ratio, [set_cell_border_color()](#class_RichTextLabel_method_set_cell_border_color) to set cell border, [set_cell_row_background_color()](#class_RichTextLabel_method_set_cell_row_background_color) to set cell background, [set_cell_size_override()](#class_RichTextLabel_method_set_cell_size_override) to override cell size, and [set_cell_padding()](#class_RichTextLabel_method_set_cell_padding) to set padding.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_color}
:::

void (No return value.) **push_color**(color: [Color](#class_Color)) [🔗](#class_RichTextLabel_method_push_color)

Adds a `[color]` tag to the tag stack.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_context}
:::

void (No return value.) **push_context**() [🔗](#class_RichTextLabel_method_push_context)

Adds a context marker to the tag stack. See [pop_context()](#class_RichTextLabel_method_pop_context).

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_customfx}
:::

void (No return value.) **push_customfx**(effect: [RichTextEffect](#class_RichTextEffect), env: [Dictionary](#class_Dictionary)) [🔗](#class_RichTextLabel_method_push_customfx)

Adds a custom effect tag to the tag stack. The effect does not need to be in [custom_effects](#class_RichTextLabel_property_custom_effects). The environment is directly passed to the effect.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_dropcap}
:::

void (No return value.) **push_dropcap**(string: [String](#class_String), font: [Font](#class_Font), size: [int](#class_int), dropcap_margins: [Rect2](#class_Rect2) = Rect2(0, 0, 0, 0), color: [Color](#class_Color) = Color(1, 1, 1, 1), outline_size: [int](#class_int) = 0, outline_color: [Color](#class_Color) = Color(0, 0, 0, 0)) [🔗](#class_RichTextLabel_method_push_dropcap)

Adds a `[dropcap]` tag to the tag stack. Drop cap (dropped capital) is a decorative element at the beginning of a paragraph that is larger than the rest of the text.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_fgcolor}
:::

void (No return value.) **push_fgcolor**(fgcolor: [Color](#class_Color)) [🔗](#class_RichTextLabel_method_push_fgcolor)

Adds a `[fgcolor]` tag to the tag stack.

\*\*Note:\*\* The foreground color has padding applied by default, which is controlled using [text_highlight_h_padding](#class_RichTextLabel_theme_constant_text_highlight_h_padding) and [text_highlight_v_padding](#class_RichTextLabel_theme_constant_text_highlight_v_padding). This can lead to overlapping highlights if foreground colors are placed on neighboring lines/columns, so consider setting those theme items to `0` if you want to avoid this.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_font}
:::

void (No return value.) **push_font**(font: [Font](#class_Font), font_size: [int](#class_int) = 0) [🔗](#class_RichTextLabel_method_push_font)

Adds a `[font]` tag to the tag stack. Overrides default fonts for its duration.

Passing `0` to `font_size` will use the existing default font size.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_font_size}
:::

void (No return value.) **push_font_size**(font_size: [int](#class_int)) [🔗](#class_RichTextLabel_method_push_font_size)

Adds a `[font_size]` tag to the tag stack. Overrides default font size for its duration.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_hint}
:::

void (No return value.) **push_hint**(description: [String](#class_String)) [🔗](#class_RichTextLabel_method_push_hint)

Adds a `[hint]` tag to the tag stack. Same as BBCode `[hint=something]{text}[/hint]`.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_indent}
:::

void (No return value.) **push_indent**(level: [int](#class_int)) [🔗](#class_RichTextLabel_method_push_indent)

Adds an `[indent]` tag to the tag stack. Multiplies `level` by current [tab_size](#class_RichTextLabel_property_tab_size) to determine new margin length.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_italics}
:::

void (No return value.) **push_italics**() [🔗](#class_RichTextLabel_method_push_italics)

Adds a `[font]` tag with an italics font to the tag stack. This is the same as adding an `[i]` tag if not currently in a `[b]` tag.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_language}
:::

void (No return value.) **push_language**(language: [String](#class_String)) [🔗](#class_RichTextLabel_method_push_language)

Adds language code used for text shaping algorithm and Open-Type font features.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_list}
:::

void (No return value.) **push_list**(level: [int](#class_int), type: [ListType](#enum_RichTextLabel_ListType), capitalize: [bool](#class_bool), bullet: [String](#class_String) = \"•\") [🔗](#class_RichTextLabel_method_push_list)

Adds `[ol]` or `[ul]` tag to the tag stack. Multiplies `level` by current [tab_size](#class_RichTextLabel_property_tab_size) to determine new margin length.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_meta}
:::

void (No return value.) **push_meta**(data: [Variant](#class_Variant), underline_mode: [MetaUnderline](#enum_RichTextLabel_MetaUnderline) = 1, tooltip: [String](#class_String) = \"\") [🔗](#class_RichTextLabel_method_push_meta)

Adds a meta tag to the tag stack. Similar to the BBCode `[url=something]{text}[/url]`, but supports non-[String](#class_String) metadata types.

If [meta_underlined](#class_RichTextLabel_property_meta_underlined) is `true`, meta tags display an underline. This behavior can be customized with `underline_mode`.

\*\*Note:\*\* Meta tags do nothing by default when clicked. To assign behavior when clicked, connect [meta_clicked](#class_RichTextLabel_signal_meta_clicked) to a function that is called when the meta tag is clicked.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_mono}
:::

void (No return value.) **push_mono**() [🔗](#class_RichTextLabel_method_push_mono)

Adds a `[font]` tag with a monospace font to the tag stack.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_normal}
:::

void (No return value.) **push_normal**() [🔗](#class_RichTextLabel_method_push_normal)

Adds a `[font]` tag with a normal font to the tag stack.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_outline_color}
:::

void (No return value.) **push_outline_color**(color: [Color](#class_Color)) [🔗](#class_RichTextLabel_method_push_outline_color)

Adds a `[outline_color]` tag to the tag stack. Adds text outline for its duration.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_outline_size}
:::

void (No return value.) **push_outline_size**(outline_size: [int](#class_int)) [🔗](#class_RichTextLabel_method_push_outline_size)

Adds a `[outline_size]` tag to the tag stack. Overrides default text outline size for its duration.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_paragraph}
:::

void (No return value.) **push_paragraph**(alignment: [HorizontalAlignment](#enum_@GlobalScope_HorizontalAlignment), base_direction: [TextDirection](#enum_Control_TextDirection) = 0, language: [String](#class_String) = \"\", st_parser: [StructuredTextParser](#enum_TextServer_StructuredTextParser) = 0, justification_flags: BitField (This value is an integer composed as a bitmask of the following flags.)\[[JustificationFlag](#enum_TextServer_JustificationFlag)\] = 163, tab_stops: [PackedFloat32Array](#class_PackedFloat32Array) = PackedFloat32Array()) [🔗](#class_RichTextLabel_method_push_paragraph)

Adds a `[p]` tag to the tag stack.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_strikethrough}
:::

void (No return value.) **push_strikethrough**(color: [Color](#class_Color) = Color(0, 0, 0, 0)) [🔗](#class_RichTextLabel_method_push_strikethrough)

Adds a `[s]` tag to the tag stack. If `color`\'s alpha value is `0.0`, the current font\'s color with its alpha multiplied by [strikethrough_alpha](#class_RichTextLabel_theme_constant_strikethrough_alpha) is used.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_table}
:::

void (No return value.) **push_table**(columns: [int](#class_int), inline_align: [InlineAlignment](#enum_@GlobalScope_InlineAlignment) = 0, align_to_row: [int](#class_int) = -1, name: [String](#class_String) = \"\") [🔗](#class_RichTextLabel_method_push_table)

Adds a `[table=columns,inline_align]` tag to the tag stack. Use [set_table_column_expand()](#class_RichTextLabel_method_set_table_column_expand) to set column expansion ratio. Use [push_cell()](#class_RichTextLabel_method_push_cell) to add cells. `name` is used as the table name for assistive apps.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_push_underline}
:::

void (No return value.) **push_underline**(color: [Color](#class_Color) = Color(0, 0, 0, 0)) [🔗](#class_RichTextLabel_method_push_underline)

Adds a `[u]` tag to the tag stack. If `color`\'s alpha value is `0.0`, the current font\'s color with its alpha multiplied by [underline_alpha](#class_RichTextLabel_theme_constant_underline_alpha) is used.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_reload_effects}
:::

void (No return value.) **reload_effects**() [🔗](#class_RichTextLabel_method_reload_effects)

Reloads custom effects. Useful when [custom_effects](#class_RichTextLabel_property_custom_effects) is modified manually.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_remove_paragraph}
:::

[bool](#class_bool) **remove_paragraph**(paragraph: [int](#class_int), no_invalidate: [bool](#class_bool) = false) [🔗](#class_RichTextLabel_method_remove_paragraph)

Removes a paragraph of content from the label. Returns `true` if the paragraph exists.

The `paragraph` argument is the index of the paragraph to remove, it can take values in the interval `[0, get_paragraph_count() - 1]`.

If `no_invalidate` is set to `true`, cache for the subsequent paragraphs is not invalidated. Use it for faster updates if deleted paragraph is fully self-contained (have no unclosed tags), or this call is part of the complex edit operation and [invalidate_paragraph()](#class_RichTextLabel_method_invalidate_paragraph) will be called at the end of operation.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_scroll_to_line}
:::

void (No return value.) **scroll_to_line**(line: [int](#class_int)) [🔗](#class_RichTextLabel_method_scroll_to_line)

Scrolls the window\'s top line to match `line`.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_scroll_to_paragraph}
:::

void (No return value.) **scroll_to_paragraph**(paragraph: [int](#class_int)) [🔗](#class_RichTextLabel_method_scroll_to_paragraph)

Scrolls the window\'s top line to match first line of the `paragraph`.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_scroll_to_selection}
:::

void (No return value.) **scroll_to_selection**() [🔗](#class_RichTextLabel_method_scroll_to_selection)

Scrolls to the beginning of the current selection.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_select_all}
:::

void (No return value.) **select_all**() [🔗](#class_RichTextLabel_method_select_all)

Select all the text.

If [selection_enabled](#class_RichTextLabel_property_selection_enabled) is `false`, no selection will occur.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_set_cell_border_color}
:::

void (No return value.) **set_cell_border_color**(color: [Color](#class_Color)) [🔗](#class_RichTextLabel_method_set_cell_border_color)

Sets color of a table cell border.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_set_cell_padding}
:::

void (No return value.) **set_cell_padding**(padding: [Rect2](#class_Rect2)) [🔗](#class_RichTextLabel_method_set_cell_padding)

Sets inner padding of a table cell.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_set_cell_row_background_color}
:::

void (No return value.) **set_cell_row_background_color**(odd_row_bg: [Color](#class_Color), even_row_bg: [Color](#class_Color)) [🔗](#class_RichTextLabel_method_set_cell_row_background_color)

Sets color of a table cell. Separate colors for alternating rows can be specified.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_set_cell_size_override}
:::

void (No return value.) **set_cell_size_override**(min_size: [Vector2](#class_Vector2), max_size: [Vector2](#class_Vector2)) [🔗](#class_RichTextLabel_method_set_cell_size_override)

Sets minimum and maximum size overrides for a table cell.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_set_table_column_expand}
:::

void (No return value.) **set_table_column_expand**(column: [int](#class_int), expand: [bool](#class_bool), ratio: [int](#class_int) = 1, shrink: [bool](#class_bool) = true) [🔗](#class_RichTextLabel_method_set_table_column_expand)

Edits the selected column\'s expansion options. If `expand` is `true`, the column expands in proportion to its expansion ratio versus the other columns\' ratios.

For example, 2 columns with ratios 3 and 4 plus 70 pixels in available width would expand 30 and 40 pixels, respectively.

If `expand` is `false`, the column will not contribute to the total ratio.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_set_table_column_name}
:::

void (No return value.) **set_table_column_name**(column: [int](#class_int), name: [String](#class_String)) [🔗](#class_RichTextLabel_method_set_table_column_name)

Sets table column name for assistive apps.

------------------------------------------------------------------------

::: {#class_RichTextLabel_method_update_image}
:::

void (No return value.) **update_image**(key: [Variant](#class_Variant), mask: BitField (This value is an integer composed as a bitmask of the following flags.)\[[ImageUpdateMask](#enum_RichTextLabel_ImageUpdateMask)\], image: [Texture2D](#class_Texture2D), width: [float](#class_float) = 0, height: [float](#class_float) = 0, color: [Color](#class_Color) = Color(1, 1, 1, 1), inline_align: [InlineAlignment](#enum_@GlobalScope_InlineAlignment) = 5, region: [Rect2](#class_Rect2) = Rect2(0, 0, 0, 0), pad: [bool](#class_bool) = false, tooltip: [String](#class_String) = \"\", width_unit: [ImageUnit](#enum_RichTextLabel_ImageUnit) = 0, height_unit: [ImageUnit](#enum_RichTextLabel_ImageUnit) = 0) [🔗](#class_RichTextLabel_method_update_image)

Updates the existing images with the key `key`. Only properties specified by `mask` bits are updated. See [add_image()](#class_RichTextLabel_method_add_image).

------------------------------------------------------------------------

## Theme Property Descriptions

::: {#class_RichTextLabel_theme_color_default_color}
:::

[Color](#class_Color) **default_color** = `Color(1, 1, 1, 1)` [🔗](#class_RichTextLabel_theme_color_default_color)

The default text color.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_color_font_outline_color}
:::

[Color](#class_Color) **font_outline_color** = `Color(0, 0, 0, 1)` [🔗](#class_RichTextLabel_theme_color_font_outline_color)

The default tint of text outline.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_color_font_selected_color}
:::

[Color](#class_Color) **font_selected_color** = `Color(0, 0, 0, 0)` [🔗](#class_RichTextLabel_theme_color_font_selected_color)

The color of selected text, used when [selection_enabled](#class_RichTextLabel_property_selection_enabled) is `true`. If equal to `Color(0, 0, 0, 0)`, it will be ignored.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_color_font_shadow_color}
:::

[Color](#class_Color) **font_shadow_color** = `Color(0, 0, 0, 0)` [🔗](#class_RichTextLabel_theme_color_font_shadow_color)

The color of the font\'s shadow.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_color_selection_color}
:::

[Color](#class_Color) **selection_color** = `Color(0.1, 0.1, 1, 0.8)` [🔗](#class_RichTextLabel_theme_color_selection_color)

The color of the selection box.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_color_table_border}
:::

[Color](#class_Color) **table_border** = `Color(0, 0, 0, 0)` [🔗](#class_RichTextLabel_theme_color_table_border)

The default cell border color.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_color_table_even_row_bg}
:::

[Color](#class_Color) **table_even_row_bg** = `Color(0, 0, 0, 0)` [🔗](#class_RichTextLabel_theme_color_table_even_row_bg)

The default background color for even rows.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_color_table_odd_row_bg}
:::

[Color](#class_Color) **table_odd_row_bg** = `Color(0, 0, 0, 0)` [🔗](#class_RichTextLabel_theme_color_table_odd_row_bg)

The default background color for odd rows.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_constant_line_separation}
:::

[int](#class_int) **line_separation** = `0` [🔗](#class_RichTextLabel_theme_constant_line_separation)

Additional vertical spacing between lines (in pixels), spacing is added to line descent. This value can be negative.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_constant_outline_size}
:::

[int](#class_int) **outline_size** = `0` [🔗](#class_RichTextLabel_theme_constant_outline_size)

The size of the text outline.

\*\*Note:\*\* If using a font with [FontFile.multichannel_signed_distance_field](#class_FontFile_property_multichannel_signed_distance_field) enabled, its [FontFile.msdf_pixel_range](#class_FontFile_property_msdf_pixel_range) must be set to at least *twice* the value of [outline_size](#class_RichTextLabel_theme_constant_outline_size) for outline rendering to look correct. Otherwise, the outline may appear to be cut off earlier than intended.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_constant_paragraph_separation}
:::

[int](#class_int) **paragraph_separation** = `0` [🔗](#class_RichTextLabel_theme_constant_paragraph_separation)

Additional vertical spacing between paragraphs (in pixels). Spacing is added after the last line. This value can be negative.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_constant_shadow_offset_x}
:::

[int](#class_int) **shadow_offset_x** = `1` [🔗](#class_RichTextLabel_theme_constant_shadow_offset_x)

The horizontal offset of the font\'s shadow.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_constant_shadow_offset_y}
:::

[int](#class_int) **shadow_offset_y** = `1` [🔗](#class_RichTextLabel_theme_constant_shadow_offset_y)

The vertical offset of the font\'s shadow.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_constant_shadow_outline_size}
:::

[int](#class_int) **shadow_outline_size** = `1` [🔗](#class_RichTextLabel_theme_constant_shadow_outline_size)

The size of the shadow outline.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_constant_strikethrough_alpha}
:::

[int](#class_int) **strikethrough_alpha** = `50` [🔗](#class_RichTextLabel_theme_constant_strikethrough_alpha)

The default strikethrough color transparency (percent). For strikethroughs with a custom color, this theme item is only used if the custom color\'s alpha is `0.0` (fully transparent).

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_constant_table_h_separation}
:::

[int](#class_int) **table_h_separation** = `3` [🔗](#class_RichTextLabel_theme_constant_table_h_separation)

The horizontal separation of elements in a table.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_constant_table_v_separation}
:::

[int](#class_int) **table_v_separation** = `3` [🔗](#class_RichTextLabel_theme_constant_table_v_separation)

The vertical separation of elements in a table.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_constant_text_highlight_h_padding}
:::

[int](#class_int) **text_highlight_h_padding** = `3` [🔗](#class_RichTextLabel_theme_constant_text_highlight_h_padding)

The horizontal padding around boxes drawn by the `[fgcolor]` and `[bgcolor]` tags. This does not affect the appearance of text selection. To avoid any risk of neighboring highlights overlapping each other, set this to `0` to disable padding.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_constant_text_highlight_v_padding}
:::

[int](#class_int) **text_highlight_v_padding** = `3` [🔗](#class_RichTextLabel_theme_constant_text_highlight_v_padding)

The vertical padding around boxes drawn by the `[fgcolor]` and `[bgcolor]` tags. This does not affect the appearance of text selection. To avoid any risk of neighboring highlights overlapping each other, set this to `0` to disable padding.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_constant_underline_alpha}
:::

[int](#class_int) **underline_alpha** = `50` [🔗](#class_RichTextLabel_theme_constant_underline_alpha)

The default underline color transparency (percent). For underlines with a custom color, this theme item is only used if the custom color\'s alpha is `0.0` (fully transparent).

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_font_bold_font}
:::

[Font](#class_Font) **bold_font** [🔗](#class_RichTextLabel_theme_font_bold_font)

The font used for bold text.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_font_bold_italics_font}
:::

[Font](#class_Font) **bold_italics_font** [🔗](#class_RichTextLabel_theme_font_bold_italics_font)

The font used for bold italics text.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_font_italics_font}
:::

[Font](#class_Font) **italics_font** [🔗](#class_RichTextLabel_theme_font_italics_font)

The font used for italics text.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_font_mono_font}
:::

[Font](#class_Font) **mono_font** [🔗](#class_RichTextLabel_theme_font_mono_font)

The font used for monospace text.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_font_normal_font}
:::

[Font](#class_Font) **normal_font** [🔗](#class_RichTextLabel_theme_font_normal_font)

The default text font.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_font_size_bold_font_size}
:::

[int](#class_int) **bold_font_size** [🔗](#class_RichTextLabel_theme_font_size_bold_font_size)

The font size used for bold text.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_font_size_bold_italics_font_size}
:::

[int](#class_int) **bold_italics_font_size** [🔗](#class_RichTextLabel_theme_font_size_bold_italics_font_size)

The font size used for bold italics text.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_font_size_italics_font_size}
:::

[int](#class_int) **italics_font_size** [🔗](#class_RichTextLabel_theme_font_size_italics_font_size)

The font size used for italics text.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_font_size_mono_font_size}
:::

[int](#class_int) **mono_font_size** [🔗](#class_RichTextLabel_theme_font_size_mono_font_size)

The font size used for monospace text.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_font_size_normal_font_size}
:::

[int](#class_int) **normal_font_size** [🔗](#class_RichTextLabel_theme_font_size_normal_font_size)

The default text font size.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_icon_horizontal_rule}
:::

[Texture2D](#class_Texture2D) **horizontal_rule** [🔗](#class_RichTextLabel_theme_icon_horizontal_rule)

The horizontal rule texture.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_style_focus}
:::

[StyleBox](#class_StyleBox) **focus** [🔗](#class_RichTextLabel_theme_style_focus)

The background used when the **RichTextLabel** is focused. The [focus](#class_RichTextLabel_theme_style_focus) [StyleBox](#class_StyleBox) is displayed *over* the base [StyleBox](#class_StyleBox), so a partially transparent [StyleBox](#class_StyleBox) should be used to ensure the base [StyleBox](#class_StyleBox) remains visible. A [StyleBox](#class_StyleBox) that represents an outline or an underline works well for this purpose. To disable the focus visual effect, assign a [StyleBoxEmpty](#class_StyleBoxEmpty) resource. Note that disabling the focus visual effect will harm keyboard/controller navigation usability, so this is not recommended for accessibility reasons.

------------------------------------------------------------------------

::: {#class_RichTextLabel_theme_style_normal}
:::

[StyleBox](#class_StyleBox) **normal** [🔗](#class_RichTextLabel_theme_style_normal)

The normal background for the **RichTextLabel**.
