:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#texture2drd .section}
[]{#class-texture2drd}

# Texture2DRD

**Inherits:** :ref:\`Texture2D\<class_Texture2D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Texture for 2D that is bound to a texture created on the
:ref:\`RenderingDevice\<class_RenderingDevice\>\`.

::: {#description .classref-introduction-group .section}
## Description

This texture class allows you to use a 2D texture created directly on
the :ref:\`RenderingDevice\<class_RenderingDevice\>\` as a texture for
materials, meshes, etc.

**Note:** **Texture2DRD** is intended for low-level usage with
:ref:\`RenderingDevice\<class_RenderingDevice\>\`. For most use cases,
use :ref:\`Texture2D\<class_Texture2D\>\` instead.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Compute Texture
  demo](https://godotengine.org/asset-library/asset/2764){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ---------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   resource_local_to_scene                                                `false`{.docutils .literal} (overrides :ref:\`Resource\<class_Resource_property_resource_local_to_scene\>\`)
  :ref:\`RID\<class_RID\>\`     :ref:\`texture_rd_rid\<class_Texture2DRD_property_texture_rd_rid\>\`    
  ----------------------------- ---------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`RID\<class_RID\>\` **texture_rd_rid**
:ref:\`🔗\<class_Texture2DRD_property_texture_rd_rid\>\`

- \|void\| **set_texture_rd_rid**(value: :ref:\`RID\<class_RID\>\`)
- :ref:\`RID\<class_RID\>\` **get_texture_rd_rid**()

The RID of the texture object created on the
:ref:\`RenderingDevice\<class_RenderingDevice\>\`.
:::
:::::::
::::::::
