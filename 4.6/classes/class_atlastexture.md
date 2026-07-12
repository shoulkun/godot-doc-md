::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#atlastexture .section}
[]{#class-atlastexture}

# AtlasTexture

**Inherits:** :ref:\`Texture2D\<class_Texture2D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A texture that crops out part of another Texture2D.

::: {#description .classref-introduction-group .section}
## Description

:ref:\`Texture2D\<class_Texture2D\>\` resource that draws only part of
its :ref:\`atlas\<class_AtlasTexture_property_atlas\>\` texture, as
defined by the :ref:\`region\<class_AtlasTexture_property_region\>\`. An
additional :ref:\`margin\<class_AtlasTexture_property_margin\>\` can
also be set, which is useful for small adjustments.

Multiple **AtlasTexture** resources can be cropped from the same
:ref:\`atlas\<class_AtlasTexture_property_atlas\>\`. Packing many
smaller textures into a singular large texture helps to optimize video
memory costs and render calls.

**Note:** **AtlasTexture** cannot be used in an
:ref:\`AnimatedTexture\<class_AnimatedTexture\>\`, and will not tile
properly in nodes such as :ref:\`TextureRect\<class_TextureRect\>\` or
:ref:\`Sprite2D\<class_Sprite2D\>\`. To tile an **AtlasTexture**, modify
its :ref:\`region\<class_AtlasTexture_property_region\>\` instead.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------- ----------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`atlas\<class_AtlasTexture_property_atlas\>\`                
  :ref:\`bool\<class_bool\>\`             :ref:\`filter_clip\<class_AtlasTexture_property_filter_clip\>\`   `false`{.docutils .literal}
  :ref:\`Rect2\<class_Rect2\>\`           :ref:\`margin\<class_AtlasTexture_property_margin\>\`             `Rect2(0, 0, 0, 0)`{.docutils .literal}
  :ref:\`Rect2\<class_Rect2\>\`           :ref:\`region\<class_AtlasTexture_property_region\>\`             `Rect2(0, 0, 0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`             resource_local_to_scene                                           `false`{.docutils .literal} (overrides :ref:\`Resource\<class_Resource_property_resource_local_to_scene\>\`)
  --------------------------------------- ----------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Texture2D\<class_Texture2D\>\` **atlas**
:ref:\`🔗\<class_AtlasTexture_property_atlas\>\`

- \|void\| **set_atlas**(value: :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_atlas**()

The texture that contains the atlas. Can be any type inheriting from
:ref:\`Texture2D\<class_Texture2D\>\`, including another
**AtlasTexture**.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **filter_clip** = `false`{.docutils
.literal} :ref:\`🔗\<class_AtlasTexture_property_filter_clip\>\`

- \|void\| **set_filter_clip**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **has_filter_clip**()

If `true`{.docutils .literal}, the area outside of the
:ref:\`region\<class_AtlasTexture_property_region\>\` is clipped to
avoid bleeding of the surrounding texture pixels.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **margin** = `Rect2(0, 0, 0, 0)`{.docutils
.literal} :ref:\`🔗\<class_AtlasTexture_property_margin\>\`

- \|void\| **set_margin**(value: :ref:\`Rect2\<class_Rect2\>\`)
- :ref:\`Rect2\<class_Rect2\>\` **get_margin**()

The margin around the
:ref:\`region\<class_AtlasTexture_property_region\>\`. Useful for small
adjustments. If the :ref:\`Rect2.size\<class_Rect2_property_size\>\` of
this property (\"w\" and \"h\" in the editor) is set, the drawn texture
is resized to fit within the margin.

------------------------------------------------------------------------

:ref:\`Rect2\<class_Rect2\>\` **region** = `Rect2(0, 0, 0, 0)`{.docutils
.literal} :ref:\`🔗\<class_AtlasTexture_property_region\>\`

- \|void\| **set_region**(value: :ref:\`Rect2\<class_Rect2\>\`)
- :ref:\`Rect2\<class_Rect2\>\` **get_region**()

The region used to draw the
:ref:\`atlas\<class_AtlasTexture_property_atlas\>\`. If either dimension
of the region\'s size is `0`{.docutils .literal}, the value from
:ref:\`atlas\<class_AtlasTexture_property_atlas\>\` size will be used
for that axis instead.

**Note:** The image size is always an integer, so the actual region size
is rounded down.
:::
::::::
:::::::
