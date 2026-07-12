:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#spritebase3d .section}
[]{#class-spritebase3d}

# SpriteBase3D

**Inherits:** :ref:\`GeometryInstance3D\<class_GeometryInstance3D\>\`
**\<** :ref:\`VisualInstance3D\<class_VisualInstance3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`AnimatedSprite3D\<class_AnimatedSprite3D\>\`,
:ref:\`Sprite3D\<class_Sprite3D\>\`

2D sprite node in 3D environment.

::: {#description .classref-introduction-group .section}
## Description

A node that displays 2D texture information in a 3D environment. See
also :ref:\`Sprite3D\<class_Sprite3D\>\` where many other properties are
defined.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------------------- ----------------------------------------------------------------------------------------- -----------------------------------------
  :ref:\`float\<class_float\>\`                                         :ref:\`alpha_antialiasing_edge\<class_SpriteBase3D_property_alpha_antialiasing_edge\>\`   `0.0`{.docutils .literal}
  :ref:\`AlphaAntiAliasing\<enum_BaseMaterial3D_AlphaAntiAliasing\>\`   :ref:\`alpha_antialiasing_mode\<class_SpriteBase3D_property_alpha_antialiasing_mode\>\`   `0`{.docutils .literal}
  :ref:\`AlphaCutMode\<enum_SpriteBase3D_AlphaCutMode\>\`               :ref:\`alpha_cut\<class_SpriteBase3D_property_alpha_cut\>\`                               `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`alpha_hash_scale\<class_SpriteBase3D_property_alpha_hash_scale\>\`                 `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`alpha_scissor_threshold\<class_SpriteBase3D_property_alpha_scissor_threshold\>\`   `0.5`{.docutils .literal}
  :ref:\`Axis\<enum_Vector3_Axis\>\`                                    :ref:\`axis\<class_SpriteBase3D_property_axis\>\`                                         `2`{.docutils .literal}
  :ref:\`BillboardMode\<enum_BaseMaterial3D_BillboardMode\>\`           :ref:\`billboard\<class_SpriteBase3D_property_billboard\>\`                               `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`centered\<class_SpriteBase3D_property_centered\>\`                                 `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`double_sided\<class_SpriteBase3D_property_double_sided\>\`                         `true`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`fixed_size\<class_SpriteBase3D_property_fixed_size\>\`                             `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`flip_h\<class_SpriteBase3D_property_flip_h\>\`                                     `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`flip_v\<class_SpriteBase3D_property_flip_v\>\`                                     `false`{.docutils .literal}
  :ref:\`Color\<class_Color\>\`                                         :ref:\`modulate\<class_SpriteBase3D_property_modulate\>\`                                 `Color(1, 1, 1, 1)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`no_depth_test\<class_SpriteBase3D_property_no_depth_test\>\`                       `false`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                                     :ref:\`offset\<class_SpriteBase3D_property_offset\>\`                                     `Vector2(0, 0)`{.docutils .literal}
  :ref:\`float\<class_float\>\`                                         :ref:\`pixel_size\<class_SpriteBase3D_property_pixel_size\>\`                             `0.01`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                             :ref:\`render_priority\<class_SpriteBase3D_property_render_priority\>\`                   `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`shaded\<class_SpriteBase3D_property_shaded\>\`                                     `false`{.docutils .literal}
  :ref:\`TextureFilter\<enum_BaseMaterial3D_TextureFilter\>\`           :ref:\`texture_filter\<class_SpriteBase3D_property_texture_filter\>\`                     `3`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                           :ref:\`transparent\<class_SpriteBase3D_property_transparent\>\`                           `true`{.docutils .literal}
  --------------------------------------------------------------------- ----------------------------------------------------------------------------------------- -----------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`TriangleMesh\<class_TriangleMesh\>\`   :ref:\`generate_triangle_mesh\<class_SpriteBase3D_method_generate_triangle_mesh\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                   :ref:\`get_draw_flag\<class_SpriteBase3D_method_get_draw_flag\>\`(flag: :ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\`) \|const\|
  :ref:\`Rect2\<class_Rect2\>\`                 :ref:\`get_item_rect\<class_SpriteBase3D_method_get_item_rect\>\`() \|const\|
  \|void\|                                      :ref:\`set_draw_flag\<class_SpriteBase3D_method_set_draw_flag\>\`(flag: :ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  --------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **DrawFlags**: :ref:\`🔗\<enum_SpriteBase3D_DrawFlags\>\`

:ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\` **FLAG_TRANSPARENT** =
`0`{.docutils .literal}

If set, the texture\'s transparency and the opacity are used to make
those parts of the sprite invisible.

:ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\` **FLAG_SHADED** =
`1`{.docutils .literal}

If set, lights in the environment affect the sprite.

:ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\` **FLAG_DOUBLE_SIDED**
= `2`{.docutils .literal}

If set, texture can be seen from the back as well. If not, the texture
is invisible when looking at it from behind.

:ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\`
**FLAG_DISABLE_DEPTH_TEST** = `3`{.docutils .literal}

Disables the depth test, so this object is drawn on top of all others.
However, objects drawn after it in the draw order may cover it.

:ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\` **FLAG_FIXED_SIZE** =
`4`{.docutils .literal}

Label is scaled by depth so that it always appears the same size on
screen.

:ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\` **FLAG_MAX** =
`5`{.docutils .literal}

Represents the size of the
:ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\` enum.

------------------------------------------------------------------------

enum **AlphaCutMode**: :ref:\`🔗\<enum_SpriteBase3D_AlphaCutMode\>\`

:ref:\`AlphaCutMode\<enum_SpriteBase3D_AlphaCutMode\>\`
**ALPHA_CUT_DISABLED** = `0`{.docutils .literal}

This mode performs standard alpha blending. It can display translucent
areas, but transparency sorting issues may be visible when multiple
transparent materials are overlapping.

:ref:\`AlphaCutMode\<enum_SpriteBase3D_AlphaCutMode\>\`
**ALPHA_CUT_DISCARD** = `1`{.docutils .literal}

This mode only allows fully transparent or fully opaque pixels. Harsh
edges will be visible unless some form of screen-space antialiasing is
enabled (see
:ref:\`ProjectSettings.rendering/anti_aliasing/quality/screen_space_aa\<class_ProjectSettings_property_rendering/anti_aliasing/quality/screen_space_aa\>\`).
On the bright side, this mode doesn\'t suffer from transparency sorting
issues when multiple transparent materials are overlapping. This mode is
also known as *alpha testing* or *1-bit transparency*.

:ref:\`AlphaCutMode\<enum_SpriteBase3D_AlphaCutMode\>\`
**ALPHA_CUT_OPAQUE_PREPASS** = `2`{.docutils .literal}

This mode draws fully opaque pixels in the depth prepass. This is slower
than
:ref:\`ALPHA_CUT_DISABLED\<class_SpriteBase3D_constant_ALPHA_CUT_DISABLED\>\`
or
:ref:\`ALPHA_CUT_DISCARD\<class_SpriteBase3D_constant_ALPHA_CUT_DISCARD\>\`,
but it allows displaying translucent areas and smooth edges while using
proper sorting.

:ref:\`AlphaCutMode\<enum_SpriteBase3D_AlphaCutMode\>\`
**ALPHA_CUT_HASH** = `3`{.docutils .literal}

This mode draws cuts off all values below a spatially-deterministic
threshold, the rest will remain opaque.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **alpha_antialiasing_edge** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_SpriteBase3D_property_alpha_antialiasing_edge\>\`

- \|void\| **set_alpha_antialiasing_edge**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_alpha_antialiasing_edge**()

Threshold at which antialiasing will be applied on the alpha channel.

------------------------------------------------------------------------

:ref:\`AlphaAntiAliasing\<enum_BaseMaterial3D_AlphaAntiAliasing\>\`
**alpha_antialiasing_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_SpriteBase3D_property_alpha_antialiasing_mode\>\`

- \|void\| **set_alpha_antialiasing**(value:
  :ref:\`AlphaAntiAliasing\<enum_BaseMaterial3D_AlphaAntiAliasing\>\`)
- :ref:\`AlphaAntiAliasing\<enum_BaseMaterial3D_AlphaAntiAliasing\>\`
  **get_alpha_antialiasing**()

The type of alpha antialiasing to apply.

------------------------------------------------------------------------

:ref:\`AlphaCutMode\<enum_SpriteBase3D_AlphaCutMode\>\` **alpha_cut** =
`0`{.docutils .literal}
:ref:\`🔗\<class_SpriteBase3D_property_alpha_cut\>\`

- \|void\| **set_alpha_cut_mode**(value:
  :ref:\`AlphaCutMode\<enum_SpriteBase3D_AlphaCutMode\>\`)
- :ref:\`AlphaCutMode\<enum_SpriteBase3D_AlphaCutMode\>\`
  **get_alpha_cut_mode**()

The alpha cutting mode to use for the sprite.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **alpha_hash_scale** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_SpriteBase3D_property_alpha_hash_scale\>\`

- \|void\| **set_alpha_hash_scale**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_alpha_hash_scale**()

The hashing scale for Alpha Hash. Recommended values between
`0`{.docutils .literal} and `2`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **alpha_scissor_threshold** =
`0.5`{.docutils .literal}
:ref:\`🔗\<class_SpriteBase3D_property_alpha_scissor_threshold\>\`

- \|void\| **set_alpha_scissor_threshold**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_alpha_scissor_threshold**()

Threshold at which the alpha scissor will discard values.

------------------------------------------------------------------------

:ref:\`Axis\<enum_Vector3_Axis\>\` **axis** = `2`{.docutils .literal}
:ref:\`🔗\<class_SpriteBase3D_property_axis\>\`

- \|void\| **set_axis**(value: :ref:\`Axis\<enum_Vector3_Axis\>\`)
- :ref:\`Axis\<enum_Vector3_Axis\>\` **get_axis**()

The direction in which the front of the texture faces.

------------------------------------------------------------------------

:ref:\`BillboardMode\<enum_BaseMaterial3D_BillboardMode\>\`
**billboard** = `0`{.docutils .literal}
:ref:\`🔗\<class_SpriteBase3D_property_billboard\>\`

- \|void\| **set_billboard_mode**(value:
  :ref:\`BillboardMode\<enum_BaseMaterial3D_BillboardMode\>\`)
- :ref:\`BillboardMode\<enum_BaseMaterial3D_BillboardMode\>\`
  **get_billboard_mode**()

The billboard mode to use for the sprite.

**Note:** When billboarding is enabled and the material also casts
shadows, billboards will face **the** camera in the scene when rendering
shadows. In scenes with multiple cameras, the intended shadow cannot be
determined and this will result in undefined behavior. See [GitHub Pull
Request
#72638](https://github.com/godotengine/godot/pull/72638){.reference
.external} for details.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **centered** = `true`{.docutils .literal}
:ref:\`🔗\<class_SpriteBase3D_property_centered\>\`

- \|void\| **set_centered**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_centered**()

If `true`{.docutils .literal}, texture will be centered.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **double_sided** = `true`{.docutils
.literal} :ref:\`🔗\<class_SpriteBase3D_property_double_sided\>\`

- \|void\| **set_draw_flag**(flag:
  :ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\`, enabled:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_draw_flag**(flag:
  :ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\`) \|const\|

If `true`{.docutils .literal}, texture can be seen from the back as
well, if `false`{.docutils .literal}, it is invisible when looking at it
from behind.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **fixed_size** = `false`{.docutils .literal}
:ref:\`🔗\<class_SpriteBase3D_property_fixed_size\>\`

- \|void\| **set_draw_flag**(flag:
  :ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\`, enabled:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_draw_flag**(flag:
  :ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\`) \|const\|

If `true`{.docutils .literal}, the texture is rendered at the same size
regardless of distance. The texture\'s size on screen is the same as if
the camera was `1.0`{.docutils .literal} units away from the texture\'s
origin, regardless of the actual distance from the camera. The
:ref:\`Camera3D\<class_Camera3D\>\`\'s field of view (or
:ref:\`Camera3D.size\<class_Camera3D_property_size\>\` when in
orthogonal/frustum mode) still affects the size the sprite is drawn at.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **flip_h** = `false`{.docutils .literal}
:ref:\`🔗\<class_SpriteBase3D_property_flip_h\>\`

- \|void\| **set_flip_h**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_flipped_h**()

If `true`{.docutils .literal}, texture is flipped horizontally.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **flip_v** = `false`{.docutils .literal}
:ref:\`🔗\<class_SpriteBase3D_property_flip_v\>\`

- \|void\| **set_flip_v**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_flipped_v**()

If `true`{.docutils .literal}, texture is flipped vertically.

------------------------------------------------------------------------

:ref:\`Color\<class_Color\>\` **modulate** =
`Color(1, 1, 1, 1)`{.docutils .literal}
:ref:\`🔗\<class_SpriteBase3D_property_modulate\>\`

- \|void\| **set_modulate**(value: :ref:\`Color\<class_Color\>\`)
- :ref:\`Color\<class_Color\>\` **get_modulate**()

A color value used to *multiply* the texture\'s colors. Can be used for
mood-coloring or to simulate the color of ambient light.

**Note:** Unlike
:ref:\`CanvasItem.modulate\<class_CanvasItem_property_modulate\>\` for
2D, colors with values above `1.0`{.docutils .literal} (overbright) are
not supported.

**Note:** If a
:ref:\`GeometryInstance3D.material_override\<class_GeometryInstance3D_property_material_override\>\`
is defined on the **SpriteBase3D**, the material override must be
configured to take vertex colors into account for albedo. Otherwise, the
color defined in
:ref:\`modulate\<class_SpriteBase3D_property_modulate\>\` will be
ignored. For a :ref:\`BaseMaterial3D\<class_BaseMaterial3D\>\`,
:ref:\`BaseMaterial3D.vertex_color_use_as_albedo\<class_BaseMaterial3D_property_vertex_color_use_as_albedo\>\`
must be `true`{.docutils .literal}. For a
:ref:\`ShaderMaterial\<class_ShaderMaterial\>\`,
`ALBEDO *= COLOR.rgb;`{.docutils .literal} must be inserted in the
shader\'s `fragment()`{.docutils .literal} function.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **no_depth_test** = `false`{.docutils
.literal} :ref:\`🔗\<class_SpriteBase3D_property_no_depth_test\>\`

- \|void\| **set_draw_flag**(flag:
  :ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\`, enabled:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_draw_flag**(flag:
  :ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\`) \|const\|

If `true`{.docutils .literal}, depth testing is disabled and the object
will be drawn in render order.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **offset** = `Vector2(0, 0)`{.docutils
.literal} :ref:\`🔗\<class_SpriteBase3D_property_offset\>\`

- \|void\| **set_offset**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_offset**()

The texture\'s drawing offset.

**Note:** When you increase
:ref:\`offset\<class_SpriteBase3D_property_offset\>\`.y in Sprite3D, the
sprite moves upward in world space (i.e., +Y is up).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **pixel_size** = `0.01`{.docutils
.literal} :ref:\`🔗\<class_SpriteBase3D_property_pixel_size\>\`

- \|void\| **set_pixel_size**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_pixel_size**()

The size of one pixel\'s width on the sprite to scale it in 3D.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **render_priority** = `0`{.docutils .literal}
:ref:\`🔗\<class_SpriteBase3D_property_render_priority\>\`

- \|void\| **set_render_priority**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_render_priority**()

Sets the render priority for the sprite. Higher priority objects will be
sorted in front of lower priority objects.

**Note:** This only applies if
:ref:\`alpha_cut\<class_SpriteBase3D_property_alpha_cut\>\` is set to
:ref:\`ALPHA_CUT_DISABLED\<class_SpriteBase3D_constant_ALPHA_CUT_DISABLED\>\`
(default value).

**Note:** This only applies to sorting of transparent objects. This will
not impact how transparent objects are sorted relative to opaque
objects. This is because opaque objects are not sorted, while
transparent objects are sorted from back to front (subject to priority).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **shaded** = `false`{.docutils .literal}
:ref:\`🔗\<class_SpriteBase3D_property_shaded\>\`

- \|void\| **set_draw_flag**(flag:
  :ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\`, enabled:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_draw_flag**(flag:
  :ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\`) \|const\|

If `true`{.docutils .literal}, the :ref:\`Light3D\<class_Light3D\>\` in
the :ref:\`Environment\<class_Environment\>\` has effects on the sprite.

------------------------------------------------------------------------

:ref:\`TextureFilter\<enum_BaseMaterial3D_TextureFilter\>\`
**texture_filter** = `3`{.docutils .literal}
:ref:\`🔗\<class_SpriteBase3D_property_texture_filter\>\`

- \|void\| **set_texture_filter**(value:
  :ref:\`TextureFilter\<enum_BaseMaterial3D_TextureFilter\>\`)
- :ref:\`TextureFilter\<enum_BaseMaterial3D_TextureFilter\>\`
  **get_texture_filter**()

Filter flags for the texture.

**Note:** Linear filtering may cause artifacts around the edges, which
are especially noticeable on opaque textures. To prevent this, use
textures with transparent or identical colors around the edges.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **transparent** = `true`{.docutils .literal}
:ref:\`🔗\<class_SpriteBase3D_property_transparent\>\`

- \|void\| **set_draw_flag**(flag:
  :ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\`, enabled:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_draw_flag**(flag:
  :ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\`) \|const\|

If `true`{.docutils .literal}, the texture\'s transparency and the
opacity are used to make those parts of the sprite invisible.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`TriangleMesh\<class_TriangleMesh\>\` **generate_triangle_mesh**()
\|const\|
:ref:\`🔗\<class_SpriteBase3D_method_generate_triangle_mesh\>\`

Returns a :ref:\`TriangleMesh\<class_TriangleMesh\>\` with the sprite\'s
vertices following its current configuration (such as its
:ref:\`axis\<class_SpriteBase3D_property_axis\>\` and
:ref:\`pixel_size\<class_SpriteBase3D_property_pixel_size\>\`).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_draw_flag**(flag:
:ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\`) \|const\|
:ref:\`🔗\<class_SpriteBase3D_method_get_draw_flag\>\`

Returns the value of the specified flag.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **get_item_rect**() \|const\|
:ref:\`🔗\<class_SpriteBase3D_method_get_item_rect\>\`

Returns the rectangle representing this sprite.

------------------------------------------------------------------------

\|void\| **set_draw_flag**(flag:
:ref:\`DrawFlags\<enum_SpriteBase3D_DrawFlags\>\`, enabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SpriteBase3D_method_set_draw_flag\>\`

If `true`{.docutils .literal}, the specified flag will be enabled.
:::
:::::::::
::::::::::
