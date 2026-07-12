::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#dpitexture .section}
[]{#class-dpitexture}

# DPITexture

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`Texture2D\<class_Texture2D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

An automatically scalable :ref:\`Texture2D\<class_Texture2D\>\` based on
an SVG image.

::: {#description .classref-introduction-group .section}
## Description

An automatically scalable :ref:\`Texture2D\<class_Texture2D\>\` based on
an SVG image. **DPITexture**s are used to automatically re-rasterize
icons and other texture based UI theme elements to match viewport scale
and font oversampling. See also
:ref:\`ProjectSettings.display/window/stretch/mode\<class_ProjectSettings_property_display/window/stretch/mode\>\`
(\"canvas_items\" mode) and
:ref:\`Viewport.oversampling_override\<class_Viewport_property_oversampling_override\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------- ------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`             :ref:\`base_scale\<class_DPITexture_property_base_scale\>\`   `1.0`{.docutils .literal}
  :ref:\`Dictionary\<class_Dictionary\>\`   :ref:\`color_map\<class_DPITexture_property_color_map\>\`     `{}`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`               resource_local_to_scene                                       `false`{.docutils .literal} (overrides :ref:\`Resource\<class_Resource_property_resource_local_to_scene\>\`)
  :ref:\`float\<class_float\>\`             :ref:\`saturation\<class_DPITexture_property_saturation\>\`   `1.0`{.docutils .literal}
  ----------------------------------------- ------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`DPITexture\<class_DPITexture\>\`   :ref:\`create_from_string\<class_DPITexture_method_create_from_string\>\`(source: :ref:\`String\<class_String\>\`, scale: :ref:\`float\<class_float\>\` = 1.0, saturation: :ref:\`float\<class_float\>\` = 1.0, color_map: :ref:\`Dictionary\<class_Dictionary\>\` = {}) \|static\|
  :ref:\`RID\<class_RID\>\`                 :ref:\`get_scaled_rid\<class_DPITexture_method_get_scaled_rid\>\`() \|const\|
  :ref:\`String\<class_String\>\`           :ref:\`get_source\<class_DPITexture_method_get_source\>\`() \|const\|
  \|void\|                                  :ref:\`set_size_override\<class_DPITexture_method_set_size_override\>\`(size: :ref:\`Vector2i\<class_Vector2i\>\`)
  \|void\|                                  :ref:\`set_source\<class_DPITexture_method_set_source\>\`(source: :ref:\`String\<class_String\>\`)
  ----------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **base_scale** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_DPITexture_property_base_scale\>\`

- \|void\| **set_base_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_base_scale**()

Texture scale. `1.0`{.docutils .literal} is the original SVG size.
Higher values result in a larger image.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **color_map** = `{}`{.docutils
.literal} :ref:\`🔗\<class_DPITexture_property_color_map\>\`

- \|void\| **set_color_map**(value:
  :ref:\`Dictionary\<class_Dictionary\>\`)
- :ref:\`Dictionary\<class_Dictionary\>\` **get_color_map**()

If set, remaps texture colors according to
:ref:\`Color\<class_Color\>\`-:ref:\`Color\<class_Color\>\` map.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **saturation** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_DPITexture_property_saturation\>\`

- \|void\| **set_saturation**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_saturation**()

Overrides texture saturation.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`DPITexture\<class_DPITexture\>\` **create_from_string**(source:
:ref:\`String\<class_String\>\`, scale: :ref:\`float\<class_float\>\` =
1.0, saturation: :ref:\`float\<class_float\>\` = 1.0, color_map:
:ref:\`Dictionary\<class_Dictionary\>\` = {}) \|static\|
:ref:\`🔗\<class_DPITexture_method_create_from_string\>\`

Creates a new **DPITexture** and initializes it by allocating and
setting the SVG data to `source`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_scaled_rid**() \|const\|
:ref:\`🔗\<class_DPITexture_method_get_scaled_rid\>\`

Returns the :ref:\`RID\<class_RID\>\` of the texture rasterized to match
the oversampling of the currently drawn canvas item.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_source**() \|const\|
:ref:\`🔗\<class_DPITexture_method_get_source\>\`

Returns this SVG texture\'s source code.

------------------------------------------------------------------------

\|void\| **set_size_override**(size:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_DPITexture_method_set_size_override\>\`

Resizes the texture to the specified dimensions.

------------------------------------------------------------------------

\|void\| **set_source**(source: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_DPITexture_method_set_source\>\`

Sets this SVG texture\'s source code.
:::
::::::::
:::::::::
