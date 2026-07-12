:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#charfxtransform .section}
[]{#class-charfxtransform}

# CharFXTransform

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Controls how an individual character will be displayed in a
:ref:\`RichTextEffect\<class_RichTextEffect\>\`.

::: {#description .classref-introduction-group .section}
## Description

By setting various properties on this object, you can control how
individual characters will be displayed in a
:ref:\`RichTextEffect\<class_RichTextEffect\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`BBCode in RichTextLabel
  \<../tutorials/ui/bbcode_in_richtextlabel\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------- -------------------------------------------------------------------------- -----------------------------------------------------
  :ref:\`Color\<class_Color\>\`               :ref:\`color\<class_CharFXTransform_property_color\>\`                     `Color(0, 0, 0, 1)`{.docutils .literal}
  :ref:\`float\<class_float\>\`               :ref:\`elapsed_time\<class_CharFXTransform_property_elapsed_time\>\`       `0.0`{.docutils .literal}
  :ref:\`Dictionary\<class_Dictionary\>\`     :ref:\`env\<class_CharFXTransform_property_env\>\`                         `{}`{.docutils .literal}
  :ref:\`RID\<class_RID\>\`                   :ref:\`font\<class_CharFXTransform_property_font\>\`                       `RID()`{.docutils .literal}
  :ref:\`int\<class_int\>\`                   :ref:\`glyph_count\<class_CharFXTransform_property_glyph_count\>\`         `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                   :ref:\`glyph_flags\<class_CharFXTransform_property_glyph_flags\>\`         `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                   :ref:\`glyph_index\<class_CharFXTransform_property_glyph_index\>\`         `0`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`           :ref:\`offset\<class_CharFXTransform_property_offset\>\`                   `Vector2(0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                 :ref:\`outline\<class_CharFXTransform_property_outline\>\`                 `false`{.docutils .literal}
  :ref:\`Vector2i\<class_Vector2i\>\`         :ref:\`range\<class_CharFXTransform_property_range\>\`                     `Vector2i(0, 0)`{.docutils .literal}
  :ref:\`int\<class_int\>\`                   :ref:\`relative_index\<class_CharFXTransform_property_relative_index\>\`   `0`{.docutils .literal}
  :ref:\`Transform2D\<class_Transform2D\>\`   :ref:\`transform\<class_CharFXTransform_property_transform\>\`             `Transform2D(1, 0, 0, 1, 0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                 :ref:\`visible\<class_CharFXTransform_property_visible\>\`                 `true`{.docutils .literal}
  ------------------------------------------- -------------------------------------------------------------------------- -----------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Color\<class_Color\>\` **color** = `Color(0, 0, 0, 1)`{.docutils
.literal} :ref:\`🔗\<class_CharFXTransform_property_color\>\`

- \|void\| **set_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_color**()

The color the character will be drawn with.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **elapsed_time** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_CharFXTransform_property_elapsed_time\>\`

- \|void\| **set_elapsed_time**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_elapsed_time**()

The time elapsed since the :ref:\`RichTextLabel\<class_RichTextLabel\>\`
was added to the scene tree (in seconds). Time stops when the
:ref:\`RichTextLabel\<class_RichTextLabel\>\` is paused (see
:ref:\`Node.process_mode\<class_Node_property_process_mode\>\`). Resets
when the text in the :ref:\`RichTextLabel\<class_RichTextLabel\>\` is
changed.

**Note:** Time still passes while the
:ref:\`RichTextLabel\<class_RichTextLabel\>\` is hidden.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **env** = `{}`{.docutils
.literal} :ref:\`🔗\<class_CharFXTransform_property_env\>\`

- \|void\| **set_environment**(value:
  :ref:\`Dictionary\<class_Dictionary\>\`)
- :ref:\`Dictionary\<class_Dictionary\>\` **get_environment**()

Contains the arguments passed in the opening BBCode tag. By default,
arguments are strings; if their contents match a type such as
:ref:\`bool\<class_bool\>\`, :ref:\`int\<class_int\>\` or
:ref:\`float\<class_float\>\`, they will be converted automatically.
Color codes in the form `#rrggbb`{.docutils .literal} or
`#rgb`{.docutils .literal} will be converted to an opaque
:ref:\`Color\<class_Color\>\`. String arguments may not contain spaces,
even if they\'re quoted. If present, quotes will also be present in the
final string.

For example, the opening BBCode tag
`[example foo=hello bar=true baz=42 `{.docutils
.literal}[`color=#ffffff]`{.docutils .literal}]{.pre} will map to the
following :ref:\`Dictionary\<class_Dictionary\>\`:

``` literal-block

{"foo": "hello", "bar": true, "baz": 42, "color": Color(1, 1, 1, 1)}
```

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **font** = `RID()`{.docutils .literal}
:ref:\`🔗\<class_CharFXTransform_property_font\>\`

- \|void\| **set_font**(value: :ref:\`RID\<class_RID\>\`)
- :ref:\`RID\<class_RID\>\` **get_font**()

:ref:\`TextServer\<class_TextServer\>\` RID of the font used to render
glyph, this value can be used with `TextServer.font_*`{.docutils
.literal} methods to retrieve font information.

**Note:** Read-only. Setting this property won\'t affect drawing.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **glyph_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_CharFXTransform_property_glyph_count\>\`

- \|void\| **set_glyph_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_glyph_count**()

Number of glyphs in the grapheme cluster. This value is set in the first
glyph of a cluster.

**Note:** Read-only. Setting this property won\'t affect drawing.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **glyph_flags** = `0`{.docutils .literal}
:ref:\`🔗\<class_CharFXTransform_property_glyph_flags\>\`

- \|void\| **set_glyph_flags**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_glyph_flags**()

Glyph flags. See :ref:\`GraphemeFlag\<enum_TextServer_GraphemeFlag\>\`
for more info.

**Note:** Read-only. Setting this property won\'t affect drawing.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **glyph_index** = `0`{.docutils .literal}
:ref:\`🔗\<class_CharFXTransform_property_glyph_index\>\`

- \|void\| **set_glyph_index**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_glyph_index**()

Glyph index specific to the
:ref:\`font\<class_CharFXTransform_property_font\>\`. If you want to
replace this glyph, use
:ref:\`TextServer.font_get_glyph_index()\<class_TextServer_method_font_get_glyph_index\>\`
with :ref:\`font\<class_CharFXTransform_property_font\>\` to get a new
glyph index for a single character.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **offset** = `Vector2(0, 0)`{.docutils
.literal} :ref:\`🔗\<class_CharFXTransform_property_offset\>\`

- \|void\| **set_offset**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_offset**()

The position offset the character will be drawn with (in pixels).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **outline** = `false`{.docutils .literal}
:ref:\`🔗\<class_CharFXTransform_property_outline\>\`

- \|void\| **set_outline**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_outline**()

If `true`{.docutils .literal}, FX transform is called for outline
drawing.

**Note:** Read-only. Setting this property won\'t affect drawing.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **range** =
`Vector2i(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_CharFXTransform_property_range\>\`

- \|void\| **set_range**(value: :ref:\`Vector2i\<class_Vector2i\>\`)
- :ref:\`Vector2i\<class_Vector2i\>\` **get_range**()

Absolute character range in the string, corresponding to the glyph.

**Note:** Read-only. Setting this property won\'t affect drawing.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **relative_index** = `0`{.docutils .literal}
:ref:\`🔗\<class_CharFXTransform_property_relative_index\>\`

- \|void\| **set_relative_index**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_relative_index**()

The character offset of the glyph, relative to the current
:ref:\`RichTextEffect\<class_RichTextEffect\>\` custom block.

**Note:** Read-only. Setting this property won\'t affect drawing.

------------------------------------------------------------------------

:ref:\`Transform2D\<class_Transform2D\>\` **transform** =
`Transform2D(1, 0, 0, 1, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_CharFXTransform_property_transform\>\`

- \|void\| **set_transform**(value:
  :ref:\`Transform2D\<class_Transform2D\>\`)
- :ref:\`Transform2D\<class_Transform2D\>\` **get_transform**()

The current transform of the current glyph. It can be overridden (for
example, by driving the position and rotation from a curve). You can
also alter the existing value to apply transforms on top of other
effects.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **visible** = `true`{.docutils .literal}
:ref:\`🔗\<class_CharFXTransform_property_visible\>\`

- \|void\| **set_visibility**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_visible**()

If `true`{.docutils .literal}, the character will be drawn. If
`false`{.docutils .literal}, the character will be hidden. Characters
around hidden characters will reflow to take the space of hidden
characters. If this is not desired, set their
:ref:\`color\<class_CharFXTransform_property_color\>\` to
`Color(1, 1, 1, 0)`{.docutils .literal} instead.
:::
:::::::
::::::::
