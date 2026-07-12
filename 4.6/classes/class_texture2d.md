::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#texture2d .section}
[]{#class-texture2d}

# Texture2D

**Inherits:** :ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`AnimatedTexture\<class_AnimatedTexture\>\`,
:ref:\`AtlasTexture\<class_AtlasTexture\>\`,
:ref:\`CameraTexture\<class_CameraTexture\>\`,
:ref:\`CanvasTexture\<class_CanvasTexture\>\`,
:ref:\`CompressedTexture2D\<class_CompressedTexture2D\>\`,
:ref:\`CurveTexture\<class_CurveTexture\>\`,
:ref:\`CurveXYZTexture\<class_CurveXYZTexture\>\`,
:ref:\`DPITexture\<class_DPITexture\>\`,
:ref:\`ExternalTexture\<class_ExternalTexture\>\`,
:ref:\`GradientTexture1D\<class_GradientTexture1D\>\`,
:ref:\`GradientTexture2D\<class_GradientTexture2D\>\`,
:ref:\`ImageTexture\<class_ImageTexture\>\`,
:ref:\`MeshTexture\<class_MeshTexture\>\`,
:ref:\`NoiseTexture2D\<class_NoiseTexture2D\>\`,
:ref:\`PlaceholderTexture2D\<class_PlaceholderTexture2D\>\`,
:ref:\`PortableCompressedTexture2D\<class_PortableCompressedTexture2D\>\`,
:ref:\`Texture2DRD\<class_Texture2DRD\>\`,
:ref:\`ViewportTexture\<class_ViewportTexture\>\`

Texture for 2D and 3D.

::: {#description .classref-introduction-group .section}
## Description

A texture works by registering an image in the video hardware, which
then can be used in 3D models or 2D :ref:\`Sprite2D\<class_Sprite2D\>\`
or GUI :ref:\`Control\<class_Control\>\`.

Textures are often created by loading them from a file. See
:ref:\`@GDScript.load()\<class_@GDScript_method_load\>\`.

**Texture2D** is a base for other resources. It cannot be used directly.

**Note:** The maximum texture size is 16384×16384 pixels due to graphics
hardware limitations. Larger textures may fail to import.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                              :ref:\`_draw\<class_Texture2D_private_method__draw\>\`(to_canvas_item: :ref:\`RID\<class_RID\>\`, pos: :ref:\`Vector2\<class_Vector2\>\`, modulate: :ref:\`Color\<class_Color\>\`, transpose: :ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
  \|void\|                              :ref:\`_draw_rect\<class_Texture2D_private_method__draw_rect\>\`(to_canvas_item: :ref:\`RID\<class_RID\>\`, rect: :ref:\`Rect2\<class_Rect2\>\`, tile: :ref:\`bool\<class_bool\>\`, modulate: :ref:\`Color\<class_Color\>\`, transpose: :ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
  \|void\|                              :ref:\`_draw_rect_region\<class_Texture2D_private_method__draw_rect_region\>\`(to_canvas_item: :ref:\`RID\<class_RID\>\`, rect: :ref:\`Rect2\<class_Rect2\>\`, src_rect: :ref:\`Rect2\<class_Rect2\>\`, modulate: :ref:\`Color\<class_Color\>\`, transpose: :ref:\`bool\<class_bool\>\`, clip_uv: :ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`_get_height\<class_Texture2D_private_method__get_height\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`_get_width\<class_Texture2D_private_method__get_width\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`bool\<class_bool\>\`           :ref:\`_has_alpha\<class_Texture2D_private_method__has_alpha\>\`() \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`           :ref:\`_is_pixel_opaque\<class_Texture2D_private_method__is_pixel_opaque\>\`(x: :ref:\`int\<class_int\>\`, y: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`Resource\<class_Resource\>\`   :ref:\`create_placeholder\<class_Texture2D_method_create_placeholder\>\`() \|const\|
  \|void\|                              :ref:\`draw\<class_Texture2D_method_draw\>\`(canvas_item: :ref:\`RID\<class_RID\>\`, position: :ref:\`Vector2\<class_Vector2\>\`, modulate: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), transpose: :ref:\`bool\<class_bool\>\` = false) \|const\|
  \|void\|                              :ref:\`draw_rect\<class_Texture2D_method_draw_rect\>\`(canvas_item: :ref:\`RID\<class_RID\>\`, rect: :ref:\`Rect2\<class_Rect2\>\`, tile: :ref:\`bool\<class_bool\>\`, modulate: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), transpose: :ref:\`bool\<class_bool\>\` = false) \|const\|
  \|void\|                              :ref:\`draw_rect_region\<class_Texture2D_method_draw_rect_region\>\`(canvas_item: :ref:\`RID\<class_RID\>\`, rect: :ref:\`Rect2\<class_Rect2\>\`, src_rect: :ref:\`Rect2\<class_Rect2\>\`, modulate: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), transpose: :ref:\`bool\<class_bool\>\` = false, clip_uv: :ref:\`bool\<class_bool\>\` = true) \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`get_height\<class_Texture2D_method_get_height\>\`() \|const\|
  :ref:\`Image\<class_Image\>\`         :ref:\`get_image\<class_Texture2D_method_get_image\>\`() \|const\|
  :ref:\`Vector2\<class_Vector2\>\`     :ref:\`get_size\<class_Texture2D_method_get_size\>\`() \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`get_width\<class_Texture2D_method_get_width\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`           :ref:\`has_alpha\<class_Texture2D_method_has_alpha\>\`() \|const\|
  ------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_draw**(to_canvas_item: :ref:\`RID\<class_RID\>\`, pos:
:ref:\`Vector2\<class_Vector2\>\`, modulate:
:ref:\`Color\<class_Color\>\`, transpose: :ref:\`bool\<class_bool\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_Texture2D_private_method__draw\>\`

Called when the entire **Texture2D** is requested to be drawn over a
:ref:\`CanvasItem\<class_CanvasItem\>\`, with the top-left offset
specified in `pos`{.docutils .literal}. `modulate`{.docutils .literal}
specifies a multiplier for the colors being drawn, while
`transpose`{.docutils .literal} specifies whether drawing should be
performed in column-major order instead of row-major order (resulting in
90-degree clockwise rotation).

**Note:** This is only used in 2D rendering, not 3D.

------------------------------------------------------------------------

\|void\| **_draw_rect**(to_canvas_item: :ref:\`RID\<class_RID\>\`,
rect: :ref:\`Rect2\<class_Rect2\>\`, tile: :ref:\`bool\<class_bool\>\`,
modulate: :ref:\`Color\<class_Color\>\`, transpose:
:ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_Texture2D_private_method__draw_rect\>\`

Called when the **Texture2D** is requested to be drawn onto
:ref:\`CanvasItem\<class_CanvasItem\>\`\'s specified `rect`{.docutils
.literal}. `modulate`{.docutils .literal} specifies a multiplier for the
colors being drawn, while `transpose`{.docutils .literal} specifies
whether drawing should be performed in column-major order instead of
row-major order (resulting in 90-degree clockwise rotation).

**Note:** This is only used in 2D rendering, not 3D.

------------------------------------------------------------------------

\|void\| **_draw_rect_region**(to_canvas_item:
:ref:\`RID\<class_RID\>\`, rect: :ref:\`Rect2\<class_Rect2\>\`,
src_rect: :ref:\`Rect2\<class_Rect2\>\`, modulate:
:ref:\`Color\<class_Color\>\`, transpose: :ref:\`bool\<class_bool\>\`,
clip_uv: :ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_Texture2D_private_method__draw_rect_region\>\`

Called when a part of the **Texture2D** specified by
`src_rect`{.docutils .literal}\'s coordinates is requested to be drawn
onto :ref:\`CanvasItem\<class_CanvasItem\>\`\'s specified
`rect`{.docutils .literal}. `modulate`{.docutils .literal} specifies a
multiplier for the colors being drawn, while `transpose`{.docutils
.literal} specifies whether drawing should be performed in column-major
order instead of row-major order (resulting in 90-degree clockwise
rotation).

**Note:** This is only used in 2D rendering, not 3D.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_height**() \|virtual\| \|required\|
\|const\| :ref:\`🔗\<class_Texture2D_private_method__get_height\>\`

Called when the **Texture2D**\'s height is queried.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_width**() \|virtual\| \|required\|
\|const\| :ref:\`🔗\<class_Texture2D_private_method__get_width\>\`

Called when the **Texture2D**\'s width is queried.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_has_alpha**() \|virtual\| \|const\|
:ref:\`🔗\<class_Texture2D_private_method__has_alpha\>\`

Called when the presence of an alpha channel in the **Texture2D** is
queried.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_is_pixel_opaque**(x:
:ref:\`int\<class_int\>\`, y: :ref:\`int\<class_int\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_Texture2D_private_method__is_pixel_opaque\>\`

Called when a pixel\'s opaque state in the **Texture2D** is queried at
the specified `(x, y)`{.docutils .literal} position.

------------------------------------------------------------------------

:ref:\`Resource\<class_Resource\>\` **create_placeholder**() \|const\|
:ref:\`🔗\<class_Texture2D_method_create_placeholder\>\`

Creates a placeholder version of this resource
(:ref:\`PlaceholderTexture2D\<class_PlaceholderTexture2D\>\`).

------------------------------------------------------------------------

\|void\| **draw**(canvas_item: :ref:\`RID\<class_RID\>\`, position:
:ref:\`Vector2\<class_Vector2\>\`, modulate:
:ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), transpose:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Texture2D_method_draw\>\`

Draws the texture using a :ref:\`CanvasItem\<class_CanvasItem\>\` with
the :ref:\`RenderingServer\<class_RenderingServer\>\` API at the
specified `position`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **draw_rect**(canvas_item: :ref:\`RID\<class_RID\>\`, rect:
:ref:\`Rect2\<class_Rect2\>\`, tile: :ref:\`bool\<class_bool\>\`,
modulate: :ref:\`Color\<class_Color\>\` = Color(1, 1, 1, 1), transpose:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_Texture2D_method_draw_rect\>\`

Draws the texture using a :ref:\`CanvasItem\<class_CanvasItem\>\` with
the :ref:\`RenderingServer\<class_RenderingServer\>\` API.

------------------------------------------------------------------------

\|void\| **draw_rect_region**(canvas_item: :ref:\`RID\<class_RID\>\`,
rect: :ref:\`Rect2\<class_Rect2\>\`, src_rect:
:ref:\`Rect2\<class_Rect2\>\`, modulate: :ref:\`Color\<class_Color\>\` =
Color(1, 1, 1, 1), transpose: :ref:\`bool\<class_bool\>\` = false,
clip_uv: :ref:\`bool\<class_bool\>\` = true) \|const\|
:ref:\`🔗\<class_Texture2D_method_draw_rect_region\>\`

Draws a part of the texture using a
:ref:\`CanvasItem\<class_CanvasItem\>\` with the
:ref:\`RenderingServer\<class_RenderingServer\>\` API.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_height**() \|const\|
:ref:\`🔗\<class_Texture2D_method_get_height\>\`

Returns the texture height in pixels.

------------------------------------------------------------------------

:ref:\`Image\<class_Image\>\` **get_image**() \|const\|
:ref:\`🔗\<class_Texture2D_method_get_image\>\`

Returns an :ref:\`Image\<class_Image\>\` that is a copy of data from
this **Texture2D** (a new :ref:\`Image\<class_Image\>\` is created each
time). :ref:\`Image\<class_Image\>\`s can be accessed and manipulated
directly.

**Note:** This will return `null`{.docutils .literal} if this
**Texture2D** is invalid.

**Note:** This will fetch the texture data from the GPU, which might
cause performance problems when overused. Avoid calling
:ref:\`get_image()\<class_Texture2D_method_get_image\>\` every frame,
especially on large textures.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_size**() \|const\|
:ref:\`🔗\<class_Texture2D_method_get_size\>\`

Returns the texture size in pixels.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_width**() \|const\|
:ref:\`🔗\<class_Texture2D_method_get_width\>\`

Returns the texture width in pixels.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_alpha**() \|const\|
:ref:\`🔗\<class_Texture2D_method_has_alpha\>\`

Returns `true`{.docutils .literal} if this **Texture2D** has an alpha
channel.
:::
::::::
:::::::
