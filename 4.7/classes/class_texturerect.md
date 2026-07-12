github_url
:   hide

# TextureRect {#class_TextureRect}

**Inherits:** [Control](#class_Control) **\<** [CanvasItem](#class_CanvasItem) **\<** [Node](#class_Node) **\<** [Object](#class_Object)

A control that displays a texture.

## Description

A control that displays a texture, for example an icon inside a GUI. The texture\'s placement can be controlled with the [stretch_mode](#class_TextureRect_property_stretch_mode) property. It can scale, tile, or stay centered inside its bounding rectangle.

## Tutorials

- [3D Voxel Demo](https://godotengine.org/asset-library/asset/2755)

## Properties

------------------------------------------------------------------------

## Enumerations

::: {#enum_TextureRect_ExpandMode}
:::

enum **ExpandMode**: [🔗](#enum_TextureRect_ExpandMode)

::: {#class_TextureRect_constant_EXPAND_KEEP_SIZE}
:::

[ExpandMode](#enum_TextureRect_ExpandMode) **EXPAND_KEEP_SIZE** = `0`

The minimum size will be equal to texture size, i.e. **TextureRect** can\'t be smaller than the texture.

::: {#class_TextureRect_constant_EXPAND_IGNORE_SIZE}
:::

[ExpandMode](#enum_TextureRect_ExpandMode) **EXPAND_IGNORE_SIZE** = `1`

The size of the texture won\'t be considered for minimum size calculation, so the **TextureRect** can be shrunk down past the texture size.

::: {#class_TextureRect_constant_EXPAND_FIT_WIDTH}
:::

[ExpandMode](#enum_TextureRect_ExpandMode) **EXPAND_FIT_WIDTH** = `2`

The height of the texture will be ignored. Minimum width will be equal to the current height. Useful for horizontal layouts, e.g. inside [HBoxContainer](#class_HBoxContainer).

::: {#class_TextureRect_constant_EXPAND_FIT_WIDTH_PROPORTIONAL}
:::

[ExpandMode](#enum_TextureRect_ExpandMode) **EXPAND_FIT_WIDTH_PROPORTIONAL** = `3`

Same as [EXPAND_FIT_WIDTH](#class_TextureRect_constant_EXPAND_FIT_WIDTH), but keeps texture\'s aspect ratio.

::: {#class_TextureRect_constant_EXPAND_FIT_HEIGHT}
:::

[ExpandMode](#enum_TextureRect_ExpandMode) **EXPAND_FIT_HEIGHT** = `4`

The width of the texture will be ignored. Minimum height will be equal to the current width. Useful for vertical layouts, e.g. inside [VBoxContainer](#class_VBoxContainer).

::: {#class_TextureRect_constant_EXPAND_FIT_HEIGHT_PROPORTIONAL}
:::

[ExpandMode](#enum_TextureRect_ExpandMode) **EXPAND_FIT_HEIGHT_PROPORTIONAL** = `5`

Same as [EXPAND_FIT_HEIGHT](#class_TextureRect_constant_EXPAND_FIT_HEIGHT), but keeps texture\'s aspect ratio.

------------------------------------------------------------------------

::: {#enum_TextureRect_StretchMode}
:::

enum **StretchMode**: [🔗](#enum_TextureRect_StretchMode)

::: {#class_TextureRect_constant_STRETCH_SCALE}
:::

[StretchMode](#enum_TextureRect_StretchMode) **STRETCH_SCALE** = `0`

Scale to fit the node\'s bounding rectangle.

::: {#class_TextureRect_constant_STRETCH_TILE}
:::

[StretchMode](#enum_TextureRect_StretchMode) **STRETCH_TILE** = `1`

Tile inside the node\'s bounding rectangle.

\*\*Note:\*\* [STRETCH_TILE](#class_TextureRect_constant_STRETCH_TILE) mode is not supported for [texture](#class_TextureRect_property_texture) set to an [AtlasTexture](#class_AtlasTexture) with non-zero [AtlasTexture.margin](#class_AtlasTexture_property_margin).

::: {#class_TextureRect_constant_STRETCH_KEEP}
:::

[StretchMode](#enum_TextureRect_StretchMode) **STRETCH_KEEP** = `2`

The texture keeps its original size and stays in the bounding rectangle\'s top-left corner.

::: {#class_TextureRect_constant_STRETCH_KEEP_CENTERED}
:::

[StretchMode](#enum_TextureRect_StretchMode) **STRETCH_KEEP_CENTERED** = `3`

The texture keeps its original size and stays centered in the node\'s bounding rectangle.

::: {#class_TextureRect_constant_STRETCH_KEEP_ASPECT}
:::

[StretchMode](#enum_TextureRect_StretchMode) **STRETCH_KEEP_ASPECT** = `4`

Scale the texture to fit the node\'s bounding rectangle, but maintain the texture\'s aspect ratio.

::: {#class_TextureRect_constant_STRETCH_KEEP_ASPECT_CENTERED}
:::

[StretchMode](#enum_TextureRect_StretchMode) **STRETCH_KEEP_ASPECT_CENTERED** = `5`

Scale the texture to fit the node\'s bounding rectangle, center it and maintain its aspect ratio.

::: {#class_TextureRect_constant_STRETCH_KEEP_ASPECT_COVERED}
:::

[StretchMode](#enum_TextureRect_StretchMode) **STRETCH_KEEP_ASPECT_COVERED** = `6`

Scale the texture so that the shorter side fits the bounding rectangle. The other side clips to the node\'s limits.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_TextureRect_property_expand_mode}
:::

[ExpandMode](#enum_TextureRect_ExpandMode) **expand_mode** = `0` [🔗](#class_TextureRect_property_expand_mode)

- void (No return value.) **set_expand_mode**(value: [ExpandMode](#enum_TextureRect_ExpandMode))
- [ExpandMode](#enum_TextureRect_ExpandMode) **get_expand_mode**()

**Experimental:** Using [EXPAND_FIT_WIDTH](#class_TextureRect_constant_EXPAND_FIT_WIDTH), [EXPAND_FIT_WIDTH_PROPORTIONAL](#class_TextureRect_constant_EXPAND_FIT_WIDTH_PROPORTIONAL), [EXPAND_FIT_HEIGHT](#class_TextureRect_constant_EXPAND_FIT_HEIGHT), or [EXPAND_FIT_HEIGHT_PROPORTIONAL](#class_TextureRect_constant_EXPAND_FIT_HEIGHT_PROPORTIONAL) may result in unstable behavior in some [Container](#class_Container) controls. This behavior may be re-evaluated and changed in the future.

Defines how minimum size is determined based on the texture\'s size.

------------------------------------------------------------------------

::: {#class_TextureRect_property_flip_h}
:::

[bool](#class_bool) **flip_h** = `false` [🔗](#class_TextureRect_property_flip_h)

- void (No return value.) **set_flip_h**(value: [bool](#class_bool))
- [bool](#class_bool) **is_flipped_h**()

If `true`, texture is flipped horizontally.

------------------------------------------------------------------------

::: {#class_TextureRect_property_flip_v}
:::

[bool](#class_bool) **flip_v** = `false` [🔗](#class_TextureRect_property_flip_v)

- void (No return value.) **set_flip_v**(value: [bool](#class_bool))
- [bool](#class_bool) **is_flipped_v**()

If `true`, texture is flipped vertically.

------------------------------------------------------------------------

::: {#class_TextureRect_property_stretch_mode}
:::

[StretchMode](#enum_TextureRect_StretchMode) **stretch_mode** = `0` [🔗](#class_TextureRect_property_stretch_mode)

- void (No return value.) **set_stretch_mode**(value: [StretchMode](#enum_TextureRect_StretchMode))
- [StretchMode](#enum_TextureRect_StretchMode) **get_stretch_mode**()

Controls the texture\'s behavior when resizing the node\'s bounding rectangle.

------------------------------------------------------------------------

::: {#class_TextureRect_property_texture}
:::

[Texture2D](#class_Texture2D) **texture** [🔗](#class_TextureRect_property_texture)

- void (No return value.) **set_texture**(value: [Texture2D](#class_Texture2D))
- [Texture2D](#class_Texture2D) **get_texture**()

The node\'s [Texture2D](#class_Texture2D) resource.
