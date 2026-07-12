::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#resourceimportersvg .section}
[]{#class-resourceimportersvg}

# ResourceImporterSVG

**Inherits:** :ref:\`ResourceImporter\<class_ResourceImporter\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Imports an SVG file as an automatically scalable texture for use in UI
elements and 2D rendering.

::: {#description .classref-introduction-group .section}
## Description

This importer imports :ref:\`DPITexture\<class_DPITexture\>\` resources.
See also
:ref:\`ResourceImporterTexture\<class_ResourceImporterTexture\>\` and
:ref:\`ResourceImporterImage\<class_ResourceImporterImage\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------- ---------------------------------------------------------------------- ----------------------------
  :ref:\`float\<class_float\>\`             :ref:\`base_scale\<class_ResourceImporterSVG_property_base_scale\>\`   `1.0`{.docutils .literal}
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`color_map\<class_ResourceImporterSVG_property_color_map\>\`     `{}`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`               :ref:\`compress\<class_ResourceImporterSVG_property_compress\>\`       `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`             :ref:\`saturation\<class_ResourceImporterSVG_property_saturation\>\`   `1.0`{.docutils .literal}
  ----------------------------------------- ---------------------------------------------------------------------- ----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **base_scale** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterSVG_property_base_scale\>\`

Texture scale. `1.0`{.docutils .literal} is the original SVG size.
Higher values result in a larger image.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **color_map** = `{}`{.docutils
.literal} :ref:\`🔗\<class_ResourceImporterSVG_property_color_map\>\`

If set, remaps texture colors according to
:ref:\`Color\<class_Color\>\`-:ref:\`Color\<class_Color\>\` map.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **compress** = `true`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterSVG_property_compress\>\`

If `true`{.docutils .literal}, uses lossless compression for the SVG
source.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **saturation** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterSVG_property_saturation\>\`

Overrides texture saturation.
:::
::::::
:::::::
