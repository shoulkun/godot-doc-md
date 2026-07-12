:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#texture3drd .section}
[]{#class-texture3drd}

# Texture3DRD

**Inherits:** :ref:\`Texture3D\<class_Texture3D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Texture for 3D that is bound to a texture created on the
:ref:\`RenderingDevice\<class_RenderingDevice\>\`.

::: {#description .classref-introduction-group .section}
## Description

This texture class allows you to use a 3D texture created directly on
the :ref:\`RenderingDevice\<class_RenderingDevice\>\` as a texture for
materials, meshes, etc.

**Note:** **Texture3DRD** is intended for low-level usage with
:ref:\`RenderingDevice\<class_RenderingDevice\>\`. For most use cases,
use :ref:\`Texture3D\<class_Texture3D\>\` instead.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Compute Texture
  demo](https://godotengine.org/asset-library/asset/2764){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- ----------------------------------------------------------------------
  :ref:\`RID\<class_RID\>\`   :ref:\`texture_rd_rid\<class_Texture3DRD_property_texture_rd_rid\>\`
  --------------------------- ----------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`RID\<class_RID\>\` **texture_rd_rid**
:ref:\`🔗\<class_Texture3DRD_property_texture_rd_rid\>\`

- \|void\| **set_texture_rd_rid**(value: :ref:\`RID\<class_RID\>\`)
- :ref:\`RID\<class_RID\>\` **get_texture_rd_rid**()

The RID of the texture object created on the
:ref:\`RenderingDevice\<class_RenderingDevice\>\`.
:::
:::::::
::::::::
