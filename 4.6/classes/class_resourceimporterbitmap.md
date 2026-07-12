:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#resourceimporterbitmap .section}
[]{#class-resourceimporterbitmap}

# ResourceImporterBitMap

**Inherits:** :ref:\`ResourceImporter\<class_ResourceImporter\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Imports a :ref:\`BitMap\<class_BitMap\>\` resource (2D array of boolean
values).

::: {#description .classref-introduction-group .section}
## Description

:ref:\`BitMap\<class_BitMap\>\` resources are typically used as click
masks in :ref:\`TextureButton\<class_TextureButton\>\` and
:ref:\`TouchScreenButton\<class_TouchScreenButton\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Importing images
  \<../tutorials/assets_pipeline/importing_images\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- --------------------------------------------------------------------------- ---------------------------
  :ref:\`int\<class_int\>\`       :ref:\`create_from\<class_ResourceImporterBitMap_property_create_from\>\`   `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`threshold\<class_ResourceImporterBitMap_property_threshold\>\`       `0.5`{.docutils .literal}
  ------------------------------- --------------------------------------------------------------------------- ---------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **create_from** = `0`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterBitMap_property_create_from\>\`

The data source to use for generating the bitmap.

**Black & White:** Pixels whose HSV value is greater than the
:ref:\`threshold\<class_ResourceImporterBitMap_property_threshold\>\`
will be considered as \"enabled\" (bit is `true`{.docutils .literal}).
If the pixel is lower than or equal to the threshold, it will be
considered as \"disabled\" (bit is `false`{.docutils .literal}).

**Alpha:** Pixels whose alpha value is greater than the
:ref:\`threshold\<class_ResourceImporterBitMap_property_threshold\>\`
will be considered as \"enabled\" (bit is `true`{.docutils .literal}).
If the pixel is lower than or equal to the threshold, it will be
considered as \"disabled\" (bit is `false`{.docutils .literal}).

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **threshold** = `0.5`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterBitMap_property_threshold\>\`

The threshold to use to determine which bits should be considered
enabled or disabled. See also
:ref:\`create_from\<class_ResourceImporterBitMap_property_create_from\>\`.
:::
:::::::
::::::::
