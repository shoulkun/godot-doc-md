::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#fontvariation .section}
[]{#class-fontvariation}

# FontVariation

**Inherits:** :ref:\`Font\<class_Font\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A variation of a font with additional settings.

::: {#description .classref-introduction-group .section}
## Description

Provides OpenType variations, simulated bold / slant, and additional
font settings like OpenType features and extra spacing.

To use simulated bold font variant:

To set the coordinate of multiple variation axes:

``` literal-block

var fv = FontVariation.new();
var ts = TextServerManager.get_primary_interface()
fv.base_font = load("res://BarlowCondensed-Regular.ttf")
fv.variation_opentype = { ts.name_to_tag("wght"): 900, ts.name_to_tag("custom_hght"): 900 }
```
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------- ------------------------------------------------------------------------------------ -----------------------------------------------------
  :ref:\`Font\<class_Font\>\`                 :ref:\`base_font\<class_FontVariation_property_base_font\>\`                          
  :ref:\`float\<class_float\>\`               :ref:\`baseline_offset\<class_FontVariation_property_baseline_offset\>\`             `0.0`{.docutils .literal}
  :ref:\`Dictionary\<class_Dictionary\>\`     :ref:\`opentype_features\<class_FontVariation_property_opentype_features\>\`         `{}`{.docutils .literal}
  :ref:\`int\<class_int\>\`                   :ref:\`spacing_bottom\<class_FontVariation_property_spacing_bottom\>\`               `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                   :ref:\`spacing_glyph\<class_FontVariation_property_spacing_glyph\>\`                 `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                   :ref:\`spacing_space\<class_FontVariation_property_spacing_space\>\`                 `0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                   :ref:\`spacing_top\<class_FontVariation_property_spacing_top\>\`                     `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`               :ref:\`variation_embolden\<class_FontVariation_property_variation_embolden\>\`       `0.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                   :ref:\`variation_face_index\<class_FontVariation_property_variation_face_index\>\`   `0`{.docutils .literal}
  :ref:\`Dictionary\<class_Dictionary\>\`     :ref:\`variation_opentype\<class_FontVariation_property_variation_opentype\>\`       `{}`{.docutils .literal}
  :ref:\`Transform2D\<class_Transform2D\>\`   :ref:\`variation_transform\<class_FontVariation_property_variation_transform\>\`     `Transform2D(1, 0, 0, 1, 0, 0)`{.docutils .literal}
  ------------------------------------------- ------------------------------------------------------------------------------------ -----------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`set_spacing\<class_FontVariation_method_set_spacing\>\`(spacing: :ref:\`SpacingType\<enum_TextServer_SpacingType\>\`, value: :ref:\`int\<class_int\>\`)
  ---------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Font\<class_Font\>\` **base_font**
:ref:\`🔗\<class_FontVariation_property_base_font\>\`

- \|void\| **set_base_font**(value: :ref:\`Font\<class_Font\>\`)
- :ref:\`Font\<class_Font\>\` **get_base_font**()

Base font used to create a variation. If not set, default
:ref:\`Theme\<class_Theme\>\` font is used.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **baseline_offset** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_FontVariation_property_baseline_offset\>\`

- \|void\| **set_baseline_offset**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_baseline_offset**()

Extra baseline offset (as a fraction of font height).

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **opentype_features** =
`{}`{.docutils .literal}
:ref:\`🔗\<class_FontVariation_property_opentype_features\>\`

- \|void\| **set_opentype_features**(value:
  :ref:\`Dictionary\<class_Dictionary\>\`)
- :ref:\`Dictionary\<class_Dictionary\>\` **get_opentype_features**()

A set of OpenType feature tags. More info: [OpenType feature
tags](https://docs.microsoft.com/en-us/typography/opentype/spec/featuretags){.reference
.external}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **spacing_bottom** = `0`{.docutils .literal}
:ref:\`🔗\<class_FontVariation_property_spacing_bottom\>\`

- \|void\| **set_spacing**(spacing:
  :ref:\`SpacingType\<enum_TextServer_SpacingType\>\`, value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_spacing**()

Extra spacing at the bottom of the line in pixels.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **spacing_glyph** = `0`{.docutils .literal}
:ref:\`🔗\<class_FontVariation_property_spacing_glyph\>\`

- \|void\| **set_spacing**(spacing:
  :ref:\`SpacingType\<enum_TextServer_SpacingType\>\`, value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_spacing**()

Extra spacing between graphical glyphs.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **spacing_space** = `0`{.docutils .literal}
:ref:\`🔗\<class_FontVariation_property_spacing_space\>\`

- \|void\| **set_spacing**(spacing:
  :ref:\`SpacingType\<enum_TextServer_SpacingType\>\`, value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_spacing**()

Extra width of the space glyphs.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **spacing_top** = `0`{.docutils .literal}
:ref:\`🔗\<class_FontVariation_property_spacing_top\>\`

- \|void\| **set_spacing**(spacing:
  :ref:\`SpacingType\<enum_TextServer_SpacingType\>\`, value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_spacing**()

Extra spacing at the top of the line in pixels.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **variation_embolden** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_FontVariation_property_variation_embolden\>\`

- \|void\| **set_variation_embolden**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_variation_embolden**()

If is not equal to zero, emboldens the font outlines. Negative values
reduce the outline thickness.

**Note:** Emboldened fonts might have self-intersecting outlines, which
will prevent MSDF fonts and :ref:\`TextMesh\<class_TextMesh\>\` from
working correctly.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **variation_face_index** = `0`{.docutils
.literal}
:ref:\`🔗\<class_FontVariation_property_variation_face_index\>\`

- \|void\| **set_variation_face_index**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_variation_face_index**()

Active face index in the TrueType / OpenType collection file.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **variation_opentype** =
`{}`{.docutils .literal}
:ref:\`🔗\<class_FontVariation_property_variation_opentype\>\`

- \|void\| **set_variation_opentype**(value:
  :ref:\`Dictionary\<class_Dictionary\>\`)
- :ref:\`Dictionary\<class_Dictionary\>\` **get_variation_opentype**()

Font OpenType variation coordinates. More info: [OpenType variation
tags](https://docs.microsoft.com/en-us/typography/opentype/spec/dvaraxisreg){.reference
.external}.

**Note:** This :ref:\`Dictionary\<class_Dictionary\>\` uses OpenType
tags as keys. Variation axes can be identified both by tags
(:ref:\`int\<class_int\>\`, e.g. `0x77678674`{.docutils .literal}) and
names (:ref:\`String\<class_String\>\`, e.g. `wght`{.docutils
.literal}). Some axes might be accessible by multiple names. For
example, `wght`{.docutils .literal} refers to the same axis as
`weight`{.docutils .literal}. Tags on the other hand are unique. To
convert between names and tags, use
:ref:\`TextServer.name_to_tag()\<class_TextServer_method_name_to_tag\>\`
and
:ref:\`TextServer.tag_to_name()\<class_TextServer_method_tag_to_name\>\`.

**Note:** To get available variation axes of a font, use
:ref:\`Font.get_supported_variation_list()\<class_Font_method_get_supported_variation_list\>\`.

------------------------------------------------------------------------

:ref:\`Transform2D\<class_Transform2D\>\` **variation_transform** =
`Transform2D(1, 0, 0, 1, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_FontVariation_property_variation_transform\>\`

- \|void\| **set_variation_transform**(value:
  :ref:\`Transform2D\<class_Transform2D\>\`)
- :ref:\`Transform2D\<class_Transform2D\>\`
  **get_variation_transform**()

2D transform, applied to the font outlines, can be used for slanting,
flipping and rotating glyphs.

For example, to simulate italic typeface by slanting, apply the
following transform
`Transform2D(1.0, slant, 0.0, 1.0, 0.0, 0.0)`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **set_spacing**(spacing:
:ref:\`SpacingType\<enum_TextServer_SpacingType\>\`, value:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_FontVariation_method_set_spacing\>\`

Sets the spacing for `spacing`{.docutils .literal} to `value`{.docutils
.literal} in pixels (not relative to the font size).
:::
::::::::
:::::::::
