:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#resourceimporterbmfont .section}
[]{#class-resourceimporterbmfont}

# ResourceImporterBMFont

**Inherits:** :ref:\`ResourceImporter\<class_ResourceImporter\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Imports a bitmap font in the BMFont (`.fnt`{.docutils .literal}) format.

::: {#description .classref-introduction-group .section}
## Description

The BMFont format is a format created by the
[BMFont](https://www.angelcode.com/products/bmfont/){.reference
.external} program. Many BMFont-compatible programs also exist, like
[BMGlyph](https://www.bmglyph.com/){.reference .external}.

Compared to
:ref:\`ResourceImporterImageFont\<class_ResourceImporterImageFont\>\`,
**ResourceImporterBMFont** supports bitmap fonts with varying glyph
widths/heights.

See also
:ref:\`ResourceImporterDynamicFont\<class_ResourceImporterDynamicFont\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Bitmap fonts - Using
  fonts](../tutorials/ui/gui_using_fonts.html#bitmap-fonts){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ----------------------------------------------------------------------------- ----------------------------
  :ref:\`bool\<class_bool\>\`     :ref:\`compress\<class_ResourceImporterBMFont_property_compress\>\`           `true`{.docutils .literal}
  :ref:\`Array\<class_Array\>\`   :ref:\`fallbacks\<class_ResourceImporterBMFont_property_fallbacks\>\`         `[]`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`scaling_mode\<class_ResourceImporterBMFont_property_scaling_mode\>\`   `2`{.docutils .literal}
  ------------------------------- ----------------------------------------------------------------------------- ----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **compress** = `true`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterBMFont_property_compress\>\`

If `true`{.docutils .literal}, uses lossless compression for the
resulting font.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **fallbacks** = `[]`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterBMFont_property_fallbacks\>\`

List of font fallbacks to use if a glyph isn\'t found in this bitmap
font. Fonts at the beginning of the array are attempted first.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **scaling_mode** = `2`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterBMFont_property_scaling_mode\>\`

Font scaling mode.
:::
:::::::
::::::::
