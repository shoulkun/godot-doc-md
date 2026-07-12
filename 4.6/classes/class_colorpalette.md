::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#colorpalette .section}
[]{#class-colorpalette}

# ColorPalette

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A resource class for managing a palette of colors, which can be loaded
and saved using :ref:\`ColorPicker\<class_ColorPicker\>\`.

::: {#description .classref-introduction-group .section}
## Description

The **ColorPalette** resource is designed to store and manage a
collection of colors. This resource is useful in scenarios where a
predefined set of colors is required, such as for creating themes,
designing user interfaces, or managing game assets. The built-in
:ref:\`ColorPicker\<class_ColorPicker\>\` control can also make use of
**ColorPalette** without additional code.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------- ------------------------------------------------------- ------------------------------------------
  :ref:\`PackedColorArray\<class_PackedColorArray\>\`   :ref:\`colors\<class_ColorPalette_property_colors\>\`   `PackedColorArray()`{.docutils .literal}
  ----------------------------------------------------- ------------------------------------------------------- ------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`PackedColorArray\<class_PackedColorArray\>\` **colors** =
`PackedColorArray()`{.docutils .literal}
:ref:\`🔗\<class_ColorPalette_property_colors\>\`

- \|void\| **set_colors**(value:
  :ref:\`PackedColorArray\<class_PackedColorArray\>\`)
- :ref:\`PackedColorArray\<class_PackedColorArray\>\` **get_colors**()

A :ref:\`PackedColorArray\<class_PackedColorArray\>\` containing the
colors in the palette.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedColorArray\<class_PackedColorArray\>\` for more details.
:::
::::::
:::::::
