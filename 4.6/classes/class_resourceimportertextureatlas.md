::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#resourceimportertextureatlas .section}
[]{#class-resourceimportertextureatlas}

# ResourceImporterTextureAtlas

**Inherits:** :ref:\`ResourceImporter\<class_ResourceImporter\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Imports a collection of textures from a PNG image into an optimized
:ref:\`AtlasTexture\<class_AtlasTexture\>\` for 2D rendering.

::: {#description .classref-introduction-group .section}
## Description

This imports a collection of textures from a PNG image into an
:ref:\`AtlasTexture\<class_AtlasTexture\>\` or 2D
:ref:\`ArrayMesh\<class_ArrayMesh\>\`. This can be used to save memory
when importing 2D animations from spritesheets. Texture atlases are only
supported in 2D rendering, not 3D. See also
:ref:\`ResourceImporterTexture\<class_ResourceImporterTexture\>\` and
:ref:\`ResourceImporterLayeredTexture\<class_ResourceImporterLayeredTexture\>\`.

**Note:** **ResourceImporterTextureAtlas** does not handle importing
:ref:\`TileSetAtlasSource\<class_TileSetAtlasSource\>\`, which is
created using the :ref:\`TileSet\<class_TileSet\>\` editor instead.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- --------------------------------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`String\<class_String\>\`   :ref:\`atlas_file\<class_ResourceImporterTextureAtlas_property_atlas_file\>\`                                         `""`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`       :ref:\`crop_to_region\<class_ResourceImporterTextureAtlas_property_crop_to_region\>\`                                 `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`         :ref:\`import_mode\<class_ResourceImporterTextureAtlas_property_import_mode\>\`                                       `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`       :ref:\`trim_alpha_border_from_region\<class_ResourceImporterTextureAtlas_property_trim_alpha_border_from_region\>\`   `true`{.docutils .literal}
  --------------------------------- --------------------------------------------------------------------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **atlas_file** = `""`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterTextureAtlas_property_atlas_file\>\`

Path to the atlas spritesheet. This *must* be set to valid path to a PNG
image. Otherwise, the atlas will fail to import.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **crop_to_region** = `false`{.docutils
.literal}
:ref:\`🔗\<class_ResourceImporterTextureAtlas_property_crop_to_region\>\`

If `true`{.docutils .literal}, discards empty areas from the atlas. This
only affects final sprite positioning, not storage. See also
:ref:\`trim_alpha_border_from_region\<class_ResourceImporterTextureAtlas_property_trim_alpha_border_from_region\>\`.

**Note:** Only effective if
:ref:\`import_mode\<class_ResourceImporterTextureAtlas_property_import_mode\>\`
is **Region**.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **import_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterTextureAtlas_property_import_mode\>\`

**Region:** Imports the atlas in an
:ref:\`AtlasTexture\<class_AtlasTexture\>\` resource, which is rendered
as a rectangle. This is fast to render, but transparent areas still have
to be rendered if they can\'t be trimmed effectively by
:ref:\`trim_alpha_border_from_region\<class_ResourceImporterTextureAtlas_property_trim_alpha_border_from_region\>\`.
This can reduce performance when rendering large sprites on screen.

**Mesh:** Imports the atlas as an :ref:\`ArrayMesh\<class_ArrayMesh\>\`
resource, keeping the original bitmap visible (but rendered as a
polygon). This can be used to reduce fill rate when rendering large
transparent sprites, at the cost of slower rendering if there are little
to no transparent areas in the sprite.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **trim_alpha_border_from_region** =
`true`{.docutils .literal}
:ref:\`🔗\<class_ResourceImporterTextureAtlas_property_trim_alpha_border_from_region\>\`

If `true`{.docutils .literal}, trims the region to exclude fully
transparent pixels using a clipping rectangle (which is never rotated).
This can be used to save memory. See also
:ref:\`crop_to_region\<class_ResourceImporterTextureAtlas_property_crop_to_region\>\`.

**Note:** Only effective if
:ref:\`import_mode\<class_ResourceImporterTextureAtlas_property_import_mode\>\`
is **Region**.
:::
::::::
:::::::
