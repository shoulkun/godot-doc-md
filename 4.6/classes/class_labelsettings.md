::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#labelsettings .section}
[]{#class-labelsettings}

# LabelSettings

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Provides common settings to customize the text in a
:ref:\`Label\<class_Label\>\`.

::: {#description .classref-introduction-group .section}
## Description

**LabelSettings** is a resource that provides common settings to
customize the text in a :ref:\`Label\<class_Label\>\`. It will take
priority over the properties defined in
:ref:\`Control.theme\<class_Control_property_theme\>\`. The resource can
be shared between multiple labels and changed on the fly, so it\'s
convenient and flexible way to setup text style.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------- -------------------------------------------------------------------------------------- -----------------------------------------
  :ref:\`Font\<class_Font\>\`         :ref:\`font\<class_LabelSettings_property_font\>\`                                      
  :ref:\`Color\<class_Color\>\`       :ref:\`font_color\<class_LabelSettings_property_font_color\>\`                         `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`font_size\<class_LabelSettings_property_font_size\>\`                           `16`{.docutils .literal}
  :ref:\`float\<class_float\>\`       :ref:\`line_spacing\<class_LabelSettings_property_line_spacing\>\`                     `3.0`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`       :ref:\`outline_color\<class_LabelSettings_property_outline_color\>\`                   `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`outline_size\<class_LabelSettings_property_outline_size\>\`                     `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`       :ref:\`paragraph_spacing\<class_LabelSettings_property_paragraph_spacing\>\`           `0.0`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`       :ref:\`shadow_color\<class_LabelSettings_property_shadow_color\>\`                     `Color(0, 0, 0, 0)`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`shadow_offset\<class_LabelSettings_property_shadow_offset\>\`                   `Vector2(1, 1)`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`shadow_size\<class_LabelSettings_property_shadow_size\>\`                       `1`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`stacked_outline_count\<class_LabelSettings_property_stacked_outline_count\>\`   `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`           :ref:\`stacked_shadow_count\<class_LabelSettings_property_stacked_shadow_count\>\`     `0`{.docutils .literal}
  ----------------------------------- -------------------------------------------------------------------------------------- -----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                            :ref:\`add_stacked_outline\<class_LabelSettings_method_add_stacked_outline\>\`(index: :ref:\`int\<class_int\>\` = -1)
  \|void\|                            :ref:\`add_stacked_shadow\<class_LabelSettings_method_add_stacked_shadow\>\`(index: :ref:\`int\<class_int\>\` = -1)
  :ref:\`Color\<class_Color\>\`       :ref:\`get_stacked_outline_color\<class_LabelSettings_method_get_stacked_outline_color\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_stacked_outline_size\<class_LabelSettings_method_get_stacked_outline_size\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Color\<class_Color\>\`       :ref:\`get_stacked_shadow_color\<class_LabelSettings_method_get_stacked_shadow_color\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`   :ref:\`get_stacked_shadow_offset\<class_LabelSettings_method_get_stacked_shadow_offset\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_stacked_shadow_outline_size\<class_LabelSettings_method_get_stacked_shadow_outline_size\>\`(index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                            :ref:\`move_stacked_outline\<class_LabelSettings_method_move_stacked_outline\>\`(from_index: :ref:\`int\<class_int\>\`, to_position: :ref:\`int\<class_int\>\`)
  \|void\|                            :ref:\`move_stacked_shadow\<class_LabelSettings_method_move_stacked_shadow\>\`(from_index: :ref:\`int\<class_int\>\`, to_position: :ref:\`int\<class_int\>\`)
  \|void\|                            :ref:\`remove_stacked_outline\<class_LabelSettings_method_remove_stacked_outline\>\`(index: :ref:\`int\<class_int\>\`)
  \|void\|                            :ref:\`remove_stacked_shadow\<class_LabelSettings_method_remove_stacked_shadow\>\`(index: :ref:\`int\<class_int\>\`)
  \|void\|                            :ref:\`set_stacked_outline_color\<class_LabelSettings_method_set_stacked_outline_color\>\`(index: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`)
  \|void\|                            :ref:\`set_stacked_outline_size\<class_LabelSettings_method_set_stacked_outline_size\>\`(index: :ref:\`int\<class_int\>\`, size: :ref:\`int\<class_int\>\`)
  \|void\|                            :ref:\`set_stacked_shadow_color\<class_LabelSettings_method_set_stacked_shadow_color\>\`(index: :ref:\`int\<class_int\>\`, color: :ref:\`Color\<class_Color\>\`)
  \|void\|                            :ref:\`set_stacked_shadow_offset\<class_LabelSettings_method_set_stacked_shadow_offset\>\`(index: :ref:\`int\<class_int\>\`, offset: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                            :ref:\`set_stacked_shadow_outline_size\<class_LabelSettings_method_set_stacked_shadow_outline_size\>\`(index: :ref:\`int\<class_int\>\`, size: :ref:\`int\<class_int\>\`)
  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Font\<class_Font\>\` **font**
:ref:\`🔗\<class_LabelSettings_property_font\>\`

- \|void\| **set_font**(value: :ref:\`Font\<class_Font\>\`)
- :ref:\`Font\<class_Font\>\` **get_font**()

:ref:\`Font\<class_Font\>\` used for the text.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **font_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_LabelSettings_property_font_color\>\`

- \|void\| **set_font_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_font_color**()

Color of the text.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **font_size** = `16`{.docutils .literal}
:ref:\`🔗\<class_LabelSettings_property_font_size\>\`

- \|void\| **set_font_size**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_font_size**()

Size of the text.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **line_spacing** = `3.0`{.docutils
.literal} :ref:\`🔗\<class_LabelSettings_property_line_spacing\>\`

- \|void\| **set_line_spacing**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_line_spacing**()

Additional vertical spacing between lines (in pixels), spacing is added
to line descent. This value can be negative.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **outline_color** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_LabelSettings_property_outline_color\>\`

- \|void\| **set_outline_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_outline_color**()

The color of the outline.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **outline_size** = `0`{.docutils .literal}
:ref:\`🔗\<class_LabelSettings_property_outline_size\>\`

- \|void\| **set_outline_size**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_outline_size**()

Text outline size.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **paragraph_spacing** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_LabelSettings_property_paragraph_spacing\>\`

- \|void\| **set_paragraph_spacing**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_paragraph_spacing**()

Vertical space between paragraphs. Added on top of
:ref:\`line_spacing\<class_LabelSettings_property_line_spacing\>\`.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **shadow_color** =
`Color(0, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_LabelSettings_property_shadow_color\>\`

- \|void\| **set_shadow_color**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_shadow_color**()

Color of the shadow effect. If alpha is `0`{.docutils .literal}, no
shadow will be drawn.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **shadow_offset** =
`Vector2(1, 1)`{.docutils .literal}
:ref:\`🔗\<class_LabelSettings_property_shadow_offset\>\`

- \|void\| **set_shadow_offset**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_shadow_offset**()

Offset of the shadow effect, in pixels.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **shadow_size** = `1`{.docutils .literal}
:ref:\`🔗\<class_LabelSettings_property_shadow_size\>\`

- \|void\| **set_shadow_size**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_shadow_size**()

Size of the shadow effect.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **stacked_outline_count** = `0`{.docutils
.literal}
:ref:\`🔗\<class_LabelSettings_property_stacked_outline_count\>\`

- \|void\| **set_stacked_outline_count**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_stacked_outline_count**()

The number of stacked outlines.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **stacked_shadow_count** = `0`{.docutils
.literal}
:ref:\`🔗\<class_LabelSettings_property_stacked_shadow_count\>\`

- \|void\| **set_stacked_shadow_count**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_stacked_shadow_count**()

The number of stacked shadows.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_stacked_outline**(index: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_LabelSettings_method_add_stacked_outline\>\`

Adds a new stacked outline to the label at the given `index`{.docutils
.literal}. If `index`{.docutils .literal} is [`-1`{.docutils
.literal}](.pre), the new stacked outline will be added at the end of
the list.

------------------------------------------------------------------------

\|void\| **add_stacked_shadow**(index: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_LabelSettings_method_add_stacked_shadow\>\`

Adds a new stacked shadow to the label at the given `index`{.docutils
.literal}. If `index`{.docutils .literal} is [`-1`{.docutils
.literal}](.pre), the new stacked shadow will be added at the end of the
list.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_stacked_outline_color**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_LabelSettings_method_get_stacked_outline_color\>\`

Returns the color of the stacked outline at `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_stacked_outline_size**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_LabelSettings_method_get_stacked_outline_size\>\`

Returns the size of the stacked outline at `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **get_stacked_shadow_color**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_LabelSettings_method_get_stacked_shadow_color\>\`

Returns the color of the stacked shadow at `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_stacked_shadow_offset**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_LabelSettings_method_get_stacked_shadow_offset\>\`

Returns the offset of the stacked shadow at `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_stacked_shadow_outline_size**(index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_LabelSettings_method_get_stacked_shadow_outline_size\>\`

Returns the outline size of the stacked shadow at `index`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **move_stacked_outline**(from_index: :ref:\`int\<class_int\>\`,
to_position: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_LabelSettings_method_move_stacked_outline\>\`

Moves the stacked outline at index `from_index`{.docutils .literal} to
the given position `to_position`{.docutils .literal} in the array.

------------------------------------------------------------------------

\|void\| **move_stacked_shadow**(from_index: :ref:\`int\<class_int\>\`,
to_position: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_LabelSettings_method_move_stacked_shadow\>\`

Moves the stacked shadow at index `from_index`{.docutils .literal} to
the given position `to_position`{.docutils .literal} in the array.

------------------------------------------------------------------------

\|void\| **remove_stacked_outline**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_LabelSettings_method_remove_stacked_outline\>\`

Removes the stacked outline at index `index`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **remove_stacked_shadow**(index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_LabelSettings_method_remove_stacked_shadow\>\`

Removes the stacked shadow at index `index`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_stacked_outline_color**(index: :ref:\`int\<class_int\>\`,
color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_LabelSettings_method_set_stacked_outline_color\>\`

Sets the color of the stacked outline identified by the given
`index`{.docutils .literal} to `color`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_stacked_outline_size**(index: :ref:\`int\<class_int\>\`,
size: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_LabelSettings_method_set_stacked_outline_size\>\`

Sets the size of the stacked outline identified by the given
`index`{.docutils .literal} to `size`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_stacked_shadow_color**(index: :ref:\`int\<class_int\>\`,
color: :ref:\`Color\<class_Color\>\`)
:ref:\`🔗\<class_LabelSettings_method_set_stacked_shadow_color\>\`

Sets the color of the stacked shadow identified by the given
`index`{.docutils .literal} to `color`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_stacked_shadow_offset**(index: :ref:\`int\<class_int\>\`,
offset: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_LabelSettings_method_set_stacked_shadow_offset\>\`

Sets the offset of the stacked shadow identified by the given
`index`{.docutils .literal} to `offset`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_stacked_shadow_outline_size**(index:
:ref:\`int\<class_int\>\`, size: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_LabelSettings_method_set_stacked_shadow_outline_size\>\`

Sets the outline size of the stacked shadow identified by the given
`index`{.docutils .literal} to `size`{.docutils .literal}.
:::
::::::::
:::::::::
