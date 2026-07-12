:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#textmesh .section}
[]{#class-textmesh}

# TextMesh

**Inherits:** :ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\` **\<**
:ref:\`Mesh\<class_Mesh\>\` **\<** :ref:\`Resource\<class_Resource\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Generate a :ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\` from the text.

::: {#description .classref-introduction-group .section}
## Description

Generate a :ref:\`PrimitiveMesh\<class_PrimitiveMesh\>\` from the text.

TextMesh can be generated only when using dynamic fonts with vector
glyph contours. Bitmap fonts (including bitmap data in the
TrueType/OpenType containers, like color emoji fonts) are not supported.

The UV layout is arranged in 4 horizontal strips, top to bottom: 40% of
the height for the front face, 40% for the back face, 10% for the outer
edges and 10% for the inner edges.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`3D text \<../tutorials/3d/3d_text\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------- -------------------------------------
  :ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\`                             :ref:\`autowrap_mode\<class_TextMesh_property_autowrap_mode\>\`                                                   `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                     :ref:\`curve_step\<class_TextMesh_property_curve_step\>\`                                                         `0.5`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                     :ref:\`depth\<class_TextMesh_property_depth\>\`                                                                   `0.05`{.docutils .literal}
  :ref:\`Font\<class_Font\>\`                                                       :ref:\`font\<class_TextMesh_property_font\>\`                                                                      
  :ref:\`int\<class_int\>\`                                                         :ref:\`font_size\<class_TextMesh_property_font_size\>\`                                                           `16`{.docutils .literal}
  :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`            :ref:\`horizontal_alignment\<class_TextMesh_property_horizontal_alignment\>\`                                     `1`{.docutils .literal}
  \|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\]   :ref:\`justification_flags\<class_TextMesh_property_justification_flags\>\`                                       `163`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                                   :ref:\`language\<class_TextMesh_property_language\>\`                                                             `""`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                     :ref:\`line_spacing\<class_TextMesh_property_line_spacing\>\`                                                     `0.0`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                                 :ref:\`offset\<class_TextMesh_property_offset\>\`                                                                 `Vector2(0, 0)`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                     :ref:\`pixel_size\<class_TextMesh_property_pixel_size\>\`                                                         `0.01`{.docutils .literal}
  :ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`             :ref:\`structured_text_bidi_override\<class_TextMesh_property_structured_text_bidi_override\>\`                   `0`{.docutils .literal}
  :ref:\`Array\<class_Array\>\`                                                     :ref:\`structured_text_bidi_override_options\<class_TextMesh_property_structured_text_bidi_override_options\>\`   `[]`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                                   :ref:\`text\<class_TextMesh_property_text\>\`                                                                     `""`{.docutils .literal}
  :ref:\`Direction\<enum_TextServer_Direction\>\`                                   :ref:\`text_direction\<class_TextMesh_property_text_direction\>\`                                                 `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                       :ref:\`uppercase\<class_TextMesh_property_uppercase\>\`                                                           `false`{.docutils .literal}
  :ref:\`VerticalAlignment\<enum_@GlobalScope_VerticalAlignment\>\`                :ref:\`vertical_alignment\<class_TextMesh_property_vertical_alignment\>\`                                         `1`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                                     :ref:\`width\<class_TextMesh_property_width\>\`                                                                   `500.0`{.docutils .literal}
  --------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------- -------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\` **autowrap_mode**
= `0`{.docutils .literal}
:ref:\`🔗\<class_TextMesh_property_autowrap_mode\>\`

- \|void\| **set_autowrap_mode**(value:
  :ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\`)
- :ref:\`AutowrapMode\<enum_TextServer_AutowrapMode\>\`
  **get_autowrap_mode**()

If set to something other than
:ref:\`TextServer.AUTOWRAP_OFF\<class_TextServer_constant_AUTOWRAP_OFF\>\`,
the text gets wrapped inside the node\'s bounding rectangle. If you
resize the node, it will change its height automatically to show all the
text.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **curve_step** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_TextMesh_property_curve_step\>\`

- \|void\| **set_curve_step**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_curve_step**()

Step (in pixels) used to approximate Bézier curves. Lower values result
in smoother curves, but is slower to generate and render. Consider
adjusting this according to the font size and the typical viewing
distance.

**Note:** Changing this property will regenerate the mesh, which is a
slow operation, especially with large font sizes and long texts.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **depth** = `0.05`{.docutils .literal}
:ref:\`🔗\<class_TextMesh_property_depth\>\`

- \|void\| **set_depth**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_depth**()

Depths of the mesh, if set to `0.0`{.docutils .literal} only front
surface, is generated, and UV layout is changed to use full texture for
the front face only.

------------------------------------------------------------------------

:ref:\`Font\<class_Font\>\` **font**
:ref:\`🔗\<class_TextMesh_property_font\>\`

- \|void\| **set_font**(value: :ref:\`Font\<class_Font\>\`)
- :ref:\`Font\<class_Font\>\` **get_font**()

Font configuration used to display text.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_size** = `16`{.docutils .literal}
:ref:\`🔗\<class_TextMesh_property_font_size\>\`

- \|void\| **set_font_size**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_font_size**()

Font size of the **TextMesh**\'s text. This property works in tandem
with :ref:\`pixel_size\<class_TextMesh_property_pixel_size\>\`. Higher
values will result in a more detailed font, regardless of
:ref:\`curve_step\<class_TextMesh_property_curve_step\>\` and
:ref:\`pixel_size\<class_TextMesh_property_pixel_size\>\`. Consider
keeping this value below 63 (inclusive) for good performance, and adjust
:ref:\`pixel_size\<class_TextMesh_property_pixel_size\>\` as needed to
enlarge text.

**Note:** Changing this property will regenerate the mesh, which is a
slow operation, especially with large font sizes and long texts. To
change the text\'s size in real-time efficiently, change the node\'s
:ref:\`Node3D.scale\<class_Node3D_property_scale\>\` instead.

------------------------------------------------------------------------

:ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
**horizontal_alignment** = `1`{.docutils .literal}
:ref:\`🔗\<class_TextMesh_property_horizontal_alignment\>\`

- \|void\| **set_horizontal_alignment**(value:
  :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`)
- :ref:\`HorizontalAlignment\<enum_@GlobalScope_HorizontalAlignment\>\`
  **get_horizontal_alignment**()

Controls the text\'s horizontal alignment. Supports left, center, right,
and fill (also known as justify).

------------------------------------------------------------------------

\|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\]
**justification_flags** = `163`{.docutils .literal}
:ref:\`🔗\<class_TextMesh_property_justification_flags\>\`

- \|void\| **set_justification_flags**(value:
  \|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\])
- \|bitfield\|\[:ref:\`JustificationFlag\<enum_TextServer_JustificationFlag\>\`\]
  **get_justification_flags**()

Line fill alignment rules.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **language** = `""`{.docutils .literal}
:ref:\`🔗\<class_TextMesh_property_language\>\`

- \|void\| **set_language**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_language**()

Language code used for line-breaking and text shaping algorithms. If
left empty, the current locale is used instead.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **line_spacing** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_TextMesh_property_line_spacing\>\`

- \|void\| **set_line_spacing**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_line_spacing**()

Additional vertical spacing between lines (in pixels), spacing is added
to line descent. This value can be negative.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **offset** = `Vector2(0, 0)`{.docutils
.literal} :ref:\`🔗\<class_TextMesh_property_offset\>\`

- \|void\| **set_offset**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_offset**()

The text drawing offset (in pixels).

**Note:** Changing this property will regenerate the mesh, which is a
slow operation. To change the text\'s position in real-time efficiently,
change the node\'s
:ref:\`Node3D.position\<class_Node3D_property_position\>\` instead.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **pixel_size** = `0.01`{.docutils
.literal} :ref:\`🔗\<class_TextMesh_property_pixel_size\>\`

- \|void\| **set_pixel_size**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_pixel_size**()

The size of one pixel\'s width on the text to scale it in 3D. This
property works in tandem with
:ref:\`font_size\<class_TextMesh_property_font_size\>\`.

**Note:** Changing this property will regenerate the mesh, which is a
slow operation, especially with large font sizes and long texts. To
change the text\'s size in real-time efficiently, change the node\'s
:ref:\`Node3D.scale\<class_Node3D_property_scale\>\` instead.

------------------------------------------------------------------------

:ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`
**structured_text_bidi_override** = `0`{.docutils .literal}
:ref:\`🔗\<class_TextMesh_property_structured_text_bidi_override\>\`

- \|void\| **set_structured_text_bidi_override**(value:
  :ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`)
- :ref:\`StructuredTextParser\<enum_TextServer_StructuredTextParser\>\`
  **get_structured_text_bidi_override**()

Set BiDi algorithm override for the structured text.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **structured_text_bidi_override_options**
= `[]`{.docutils .literal}
:ref:\`🔗\<class_TextMesh_property_structured_text_bidi_override_options\>\`

- \|void\| **set_structured_text_bidi_override_options**(value:
  :ref:\`Array\<class_Array\>\`)
- :ref:\`Array\<class_Array\>\`
  **get_structured_text_bidi_override_options**()

Set additional options for BiDi override.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **text** = `""`{.docutils .literal}
:ref:\`🔗\<class_TextMesh_property_text\>\`

- \|void\| **set_text**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_text**()

The text to generate mesh from.

**Note:** Due to being a :ref:\`Resource\<class_Resource\>\`, it
doesn\'t follow the rules of
:ref:\`Node.auto_translate_mode\<class_Node_property_auto_translate_mode\>\`.
If disabling translation is desired, it should be done manually with
:ref:\`Object.set_message_translation()\<class_Object_method_set_message_translation\>\`.

------------------------------------------------------------------------

:ref:\`Direction\<enum_TextServer_Direction\>\` **text_direction** =
`0`{.docutils .literal}
:ref:\`🔗\<class_TextMesh_property_text_direction\>\`

- \|void\| **set_text_direction**(value:
  :ref:\`Direction\<enum_TextServer_Direction\>\`)
- :ref:\`Direction\<enum_TextServer_Direction\>\`
  **get_text_direction**()

Base text writing direction.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **uppercase** = `false`{.docutils .literal}
:ref:\`🔗\<class_TextMesh_property_uppercase\>\`

- \|void\| **set_uppercase**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_uppercase**()

If `true`{.docutils .literal}, all the text displays as UPPERCASE.

------------------------------------------------------------------------

:ref:\`VerticalAlignment\<enum_@GlobalScope_VerticalAlignment\>\`
**vertical_alignment** = `1`{.docutils .literal}
:ref:\`🔗\<class_TextMesh_property_vertical_alignment\>\`

- \|void\| **set_vertical_alignment**(value:
  :ref:\`VerticalAlignment\<enum_@GlobalScope_VerticalAlignment\>\`)
- :ref:\`VerticalAlignment\<enum_@GlobalScope_VerticalAlignment\>\`
  **get_vertical_alignment**()

Controls the text\'s vertical alignment. Supports top, center, and
bottom.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **width** = `500.0`{.docutils .literal}
:ref:\`🔗\<class_TextMesh_property_width\>\`

- \|void\| **set_width**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_width**()

Text width (in pixels), used for fill alignment.
:::
:::::::
::::::::
