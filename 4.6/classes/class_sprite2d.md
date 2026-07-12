::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#sprite2d .section}
[]{#class-sprite2d}

# Sprite2D

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

General-purpose sprite node.

::: {#description .classref-introduction-group .section}
## Description

A node that displays a 2D texture. The texture displayed can be a region
from a larger atlas texture, or a frame from a sprite sheet animation.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Instancing
  Demo](https://godotengine.org/asset-library/asset/2716){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------- ------------------------------------------------------------------------------------------- -----------------------------------------
  :ref:\`bool\<class_bool\>\`             :ref:\`centered\<class_Sprite2D_property_centered\>\`                                       `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`             :ref:\`flip_h\<class_Sprite2D_property_flip_h\>\`                                           `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`             :ref:\`flip_v\<class_Sprite2D_property_flip_v\>\`                                           `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`frame\<class_Sprite2D_property_frame\>\`                                             `0`{.docutils .literal}
  :ref:\`Vector2i\<class_Vector2i\>\`     :ref:\`frame_coords\<class_Sprite2D_property_frame_coords\>\`                               `Vector2i(0, 0)`{.docutils .literal}
  :ref:\`int\<class_int\>\`               :ref:\`hframes\<class_Sprite2D_property_hframes\>\`                                         `1`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`       :ref:\`offset\<class_Sprite2D_property_offset\>\`                                           `Vector2(0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`             :ref:\`region_enabled\<class_Sprite2D_property_region_enabled\>\`                           `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`             :ref:\`region_filter_clip_enabled\<class_Sprite2D_property_region_filter_clip_enabled\>\`   `false`{.docutils .literal}
  :ref:\`Rect2\<class_Rect2\>\`           :ref:\`region_rect\<class_Sprite2D_property_region_rect\>\`                                 `Rect2(0, 0, 0, 0)`{.docutils .literal}
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`texture\<class_Sprite2D_property_texture\>\`                                          
  :ref:\`int\<class_int\>\`               :ref:\`vframes\<class_Sprite2D_property_vframes\>\`                                         `1`{.docutils .literal}
  --------------------------------------- ------------------------------------------------------------------------------------------- -----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- ---------------------------------------------------------------------------------------------------------------------
  :ref:\`Rect2\<class_Rect2\>\`   :ref:\`get_rect\<class_Sprite2D_method_get_rect\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`     :ref:\`is_pixel_opaque\<class_Sprite2D_method_is_pixel_opaque\>\`(pos: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  ------------------------------- ---------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**frame_changed**() :ref:\`🔗\<class_Sprite2D_signal_frame_changed\>\`

Emitted when the :ref:\`frame\<class_Sprite2D_property_frame\>\`
changes.

------------------------------------------------------------------------

**texture_changed**()
:ref:\`🔗\<class_Sprite2D_signal_texture_changed\>\`

Emitted when the :ref:\`texture\<class_Sprite2D_property_texture\>\`
changes.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **centered** = `true`{.docutils .literal}
:ref:\`🔗\<class_Sprite2D_property_centered\>\`

- \|void\| **set_centered**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_centered**()

If `true`{.docutils .literal}, texture is centered.

**Note:** For games with a pixel art aesthetic, textures may appear
deformed when centered. This is caused by their position being between
pixels. To prevent this, set this property to `false`{.docutils
.literal}, or consider enabling
:ref:\`ProjectSettings.rendering/2d/snap/snap_2d_vertices_to_pixel\<class_ProjectSettings_property_rendering/2d/snap/snap_2d_vertices_to_pixel\>\`
and
:ref:\`ProjectSettings.rendering/2d/snap/snap_2d_transforms_to_pixel\<class_ProjectSettings_property_rendering/2d/snap/snap_2d_transforms_to_pixel\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **flip_h** = `false`{.docutils .literal}
:ref:\`🔗\<class_Sprite2D_property_flip_h\>\`

- \|void\| **set_flip_h**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_flipped_h**()

If `true`{.docutils .literal}, texture is flipped horizontally.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **flip_v** = `false`{.docutils .literal}
:ref:\`🔗\<class_Sprite2D_property_flip_v\>\`

- \|void\| **set_flip_v**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_flipped_v**()

If `true`{.docutils .literal}, texture is flipped vertically.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **frame** = `0`{.docutils .literal}
:ref:\`🔗\<class_Sprite2D_property_frame\>\`

- \|void\| **set_frame**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_frame**()

Current frame to display from sprite sheet.
:ref:\`hframes\<class_Sprite2D_property_hframes\>\` or
:ref:\`vframes\<class_Sprite2D_property_vframes\>\` must be greater
than 1. This property is automatically adjusted when
:ref:\`hframes\<class_Sprite2D_property_hframes\>\` or
:ref:\`vframes\<class_Sprite2D_property_vframes\>\` are changed to keep
pointing to the same visual frame (same column and row). If that\'s
impossible, this value is reset to `0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **frame_coords** =
`Vector2i(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Sprite2D_property_frame_coords\>\`

- \|void\| **set_frame_coords**(value:
  :ref:\`Vector2i\<class_Vector2i\>\`)
- :ref:\`Vector2i\<class_Vector2i\>\` **get_frame_coords**()

Coordinates of the frame to display from sprite sheet. This is as an
alias for the :ref:\`frame\<class_Sprite2D_property_frame\>\` property.
:ref:\`hframes\<class_Sprite2D_property_hframes\>\` or
:ref:\`vframes\<class_Sprite2D_property_vframes\>\` must be greater than
1.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **hframes** = `1`{.docutils .literal}
:ref:\`🔗\<class_Sprite2D_property_hframes\>\`

- \|void\| **set_hframes**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_hframes**()

The number of columns in the sprite sheet. When this property is
changed, :ref:\`frame\<class_Sprite2D_property_frame\>\` is adjusted so
that the same visual frame is maintained (same row and column). If
that\'s impossible, :ref:\`frame\<class_Sprite2D_property_frame\>\` is
reset to `0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **offset** = `Vector2(0, 0)`{.docutils
.literal} :ref:\`🔗\<class_Sprite2D_property_offset\>\`

- \|void\| **set_offset**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_offset**()

The texture\'s drawing offset.

**Note:** When you increase
:ref:\`offset\<class_Sprite2D_property_offset\>\`.y in Sprite2D, the
sprite moves downward on screen (i.e., +Y is down).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **region_enabled** = `false`{.docutils
.literal} :ref:\`🔗\<class_Sprite2D_property_region_enabled\>\`

- \|void\| **set_region_enabled**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_region_enabled**()

If `true`{.docutils .literal}, texture is cut from a larger atlas
texture. See
:ref:\`region_rect\<class_Sprite2D_property_region_rect\>\`.

**Note:** When using a custom :ref:\`Shader\<class_Shader\>\` on a
**Sprite2D**, the `UV`{.docutils .literal} shader built-in will refer to
the entire texture space. Use the `REGION_RECT`{.docutils .literal}
built-in to get the currently visible region defined in
:ref:\`region_rect\<class_Sprite2D_property_region_rect\>\` instead. See
:doc:\`CanvasItem shaders
\<../tutorials/shaders/shader_reference/canvas_item_shader\>\` for
details.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **region_filter_clip_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_Sprite2D_property_region_filter_clip_enabled\>\`

- \|void\| **set_region_filter_clip_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_region_filter_clip_enabled**()

If `true`{.docutils .literal}, the area outside of the
:ref:\`region_rect\<class_Sprite2D_property_region_rect\>\` is clipped
to avoid bleeding of the surrounding texture pixels.
:ref:\`region_enabled\<class_Sprite2D_property_region_enabled\>\` must
be `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **region_rect** =
`Rect2(0, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Sprite2D_property_region_rect\>\`

- \|void\| **set_region_rect**(value: :ref:\`Rect2\<class_Rect2\>\`)
- :ref:\`Rect2\<class_Rect2\>\` **get_region_rect**()

The region of the atlas texture to display.
:ref:\`region_enabled\<class_Sprite2D_property_region_enabled\>\` must
be `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture**
:ref:\`🔗\<class_Sprite2D_property_texture\>\`

- \|void\| **set_texture**(value: :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**()

:ref:\`Texture2D\<class_Texture2D\>\` object to draw.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **vframes** = `1`{.docutils .literal}
:ref:\`🔗\<class_Sprite2D_property_vframes\>\`

- \|void\| **set_vframes**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_vframes**()

The number of rows in the sprite sheet. When this property is changed,
:ref:\`frame\<class_Sprite2D_property_frame\>\` is adjusted so that the
same visual frame is maintained (same row and column). If that\'s
impossible, :ref:\`frame\<class_Sprite2D_property_frame\>\` is reset to
`0`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Rect2\<class_Rect2\>\` **get_rect**() \|const\|
:ref:\`🔗\<class_Sprite2D_method_get_rect\>\`

Returns a :ref:\`Rect2\<class_Rect2\>\` representing the Sprite2D\'s
boundary in local coordinates.

**Example:** Detect if the Sprite2D was clicked:

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_pixel_opaque**(pos:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Sprite2D_method_is_pixel_opaque\>\`

Returns `true`{.docutils .literal} if the pixel at the given position is
opaque, `false`{.docutils .literal} otherwise. Also returns
`false`{.docutils .literal} if the given position is out of bounds or
this sprite\'s :ref:\`texture\<class_Sprite2D_property_texture\>\` is
`null`{.docutils .literal}. `pos`{.docutils .literal} is in local
coordinates.
:::
::::::::::
:::::::::::
