::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#texturerect .section}
[]{#class-texturerect}

# TextureRect

**Inherits:** :ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A control that displays a texture.

::: {#description .classref-introduction-group .section}
## Description

A control that displays a texture, for example an icon inside a GUI. The
texture\'s placement can be controlled with the
:ref:\`stretch_mode\<class_TextureRect_property_stretch_mode\>\`
property. It can scale, tile, or stay centered inside its bounding
rectangle.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [3D Voxel
  Demo](https://godotengine.org/asset-library/asset/2755){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------ ------------------------------------------------------------------ ---------------------------------------------------------------------------------------------
  :ref:\`ExpandMode\<enum_TextureRect_ExpandMode\>\`     :ref:\`expand_mode\<class_TextureRect_property_expand_mode\>\`     `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                            :ref:\`flip_h\<class_TextureRect_property_flip_h\>\`               `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                            :ref:\`flip_v\<class_TextureRect_property_flip_v\>\`               `false`{.docutils .literal}
  :ref:\`MouseFilter\<enum_Control_MouseFilter\>\`       mouse_filter                                                       `1`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_mouse_filter\>\`)
  :ref:\`StretchMode\<enum_TextureRect_StretchMode\>\`   :ref:\`stretch_mode\<class_TextureRect_property_stretch_mode\>\`   `0`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`                  :ref:\`texture\<class_TextureRect_property_texture\>\`              
  ------------------------------------------------------ ------------------------------------------------------------------ ---------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ExpandMode**: :ref:\`🔗\<enum_TextureRect_ExpandMode\>\`

:ref:\`ExpandMode\<enum_TextureRect_ExpandMode\>\` **EXPAND_KEEP_SIZE**
= `0`{.docutils .literal}

The minimum size will be equal to texture size, i.e. **TextureRect**
can\'t be smaller than the texture.

:ref:\`ExpandMode\<enum_TextureRect_ExpandMode\>\`
**EXPAND_IGNORE_SIZE** = `1`{.docutils .literal}

The size of the texture won\'t be considered for minimum size
calculation, so the **TextureRect** can be shrunk down past the texture
size.

:ref:\`ExpandMode\<enum_TextureRect_ExpandMode\>\` **EXPAND_FIT_WIDTH**
= `2`{.docutils .literal}

The height of the texture will be ignored. Minimum width will be equal
to the current height. Useful for horizontal layouts, e.g. inside
:ref:\`HBoxContainer\<class_HBoxContainer\>\`.

:ref:\`ExpandMode\<enum_TextureRect_ExpandMode\>\`
**EXPAND_FIT_WIDTH_PROPORTIONAL** = `3`{.docutils .literal}

Same as
:ref:\`EXPAND_FIT_WIDTH\<class_TextureRect_constant_EXPAND_FIT_WIDTH\>\`,
but keeps texture\'s aspect ratio.

:ref:\`ExpandMode\<enum_TextureRect_ExpandMode\>\` **EXPAND_FIT_HEIGHT**
= `4`{.docutils .literal}

The width of the texture will be ignored. Minimum height will be equal
to the current width. Useful for vertical layouts, e.g. inside
:ref:\`VBoxContainer\<class_VBoxContainer\>\`.

:ref:\`ExpandMode\<enum_TextureRect_ExpandMode\>\`
**EXPAND_FIT_HEIGHT_PROPORTIONAL** = `5`{.docutils .literal}

Same as
:ref:\`EXPAND_FIT_HEIGHT\<class_TextureRect_constant_EXPAND_FIT_HEIGHT\>\`,
but keeps texture\'s aspect ratio.

------------------------------------------------------------------------

enum **StretchMode**: :ref:\`🔗\<enum_TextureRect_StretchMode\>\`

:ref:\`StretchMode\<enum_TextureRect_StretchMode\>\` **STRETCH_SCALE** =
`0`{.docutils .literal}

Scale to fit the node\'s bounding rectangle.

:ref:\`StretchMode\<enum_TextureRect_StretchMode\>\` **STRETCH_TILE** =
`1`{.docutils .literal}

Tile inside the node\'s bounding rectangle.

:ref:\`StretchMode\<enum_TextureRect_StretchMode\>\` **STRETCH_KEEP** =
`2`{.docutils .literal}

The texture keeps its original size and stays in the bounding
rectangle\'s top-left corner.

:ref:\`StretchMode\<enum_TextureRect_StretchMode\>\`
**STRETCH_KEEP_CENTERED** = `3`{.docutils .literal}

The texture keeps its original size and stays centered in the node\'s
bounding rectangle.

:ref:\`StretchMode\<enum_TextureRect_StretchMode\>\`
**STRETCH_KEEP_ASPECT** = `4`{.docutils .literal}

Scale the texture to fit the node\'s bounding rectangle, but maintain
the texture\'s aspect ratio.

:ref:\`StretchMode\<enum_TextureRect_StretchMode\>\`
**STRETCH_KEEP_ASPECT_CENTERED** = `5`{.docutils .literal}

Scale the texture to fit the node\'s bounding rectangle, center it and
maintain its aspect ratio.

:ref:\`StretchMode\<enum_TextureRect_StretchMode\>\`
**STRETCH_KEEP_ASPECT_COVERED** = `6`{.docutils .literal}

Scale the texture so that the shorter side fits the bounding rectangle.
The other side clips to the node\'s limits.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`ExpandMode\<enum_TextureRect_ExpandMode\>\` **expand_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_TextureRect_property_expand_mode\>\`

- \|void\| **set_expand_mode**(value:
  :ref:\`ExpandMode\<enum_TextureRect_ExpandMode\>\`)
- :ref:\`ExpandMode\<enum_TextureRect_ExpandMode\>\`
  **get_expand_mode**()

**Experimental:** Using
:ref:\`EXPAND_FIT_WIDTH\<class_TextureRect_constant_EXPAND_FIT_WIDTH\>\`,
:ref:\`EXPAND_FIT_WIDTH_PROPORTIONAL\<class_TextureRect_constant_EXPAND_FIT_WIDTH_PROPORTIONAL\>\`,
:ref:\`EXPAND_FIT_HEIGHT\<class_TextureRect_constant_EXPAND_FIT_HEIGHT\>\`,
or
:ref:\`EXPAND_FIT_HEIGHT_PROPORTIONAL\<class_TextureRect_constant_EXPAND_FIT_HEIGHT_PROPORTIONAL\>\`
may result in unstable behavior in some
:ref:\`Container\<class_Container\>\` controls. This behavior may be
re-evaluated and changed in the future.

Defines how minimum size is determined based on the texture\'s size.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **flip_h** = `false`{.docutils .literal}
:ref:\`🔗\<class_TextureRect_property_flip_h\>\`

- \|void\| **set_flip_h**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_flipped_h**()

If `true`{.docutils .literal}, texture is flipped horizontally.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **flip_v** = `false`{.docutils .literal}
:ref:\`🔗\<class_TextureRect_property_flip_v\>\`

- \|void\| **set_flip_v**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_flipped_v**()

If `true`{.docutils .literal}, texture is flipped vertically.

------------------------------------------------------------------------

:ref:\`StretchMode\<enum_TextureRect_StretchMode\>\` **stretch_mode** =
`0`{.docutils .literal}
:ref:\`🔗\<class_TextureRect_property_stretch_mode\>\`

- \|void\| **set_stretch_mode**(value:
  :ref:\`StretchMode\<enum_TextureRect_StretchMode\>\`)
- :ref:\`StretchMode\<enum_TextureRect_StretchMode\>\`
  **get_stretch_mode**()

Controls the texture\'s behavior when resizing the node\'s bounding
rectangle.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture**
:ref:\`🔗\<class_TextureRect_property_texture\>\`

- \|void\| **set_texture**(value: :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**()

The node\'s :ref:\`Texture2D\<class_Texture2D\>\` resource.
:::
::::::::
:::::::::
