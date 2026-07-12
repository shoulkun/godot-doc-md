:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#texturelayeredrd .section}
[]{#class-texturelayeredrd}

# TextureLayeredRD

**Inherits:** :ref:\`TextureLayered\<class_TextureLayered\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`Texture2DArrayRD\<class_Texture2DArrayRD\>\`,
:ref:\`TextureCubemapArrayRD\<class_TextureCubemapArrayRD\>\`,
:ref:\`TextureCubemapRD\<class_TextureCubemapRD\>\`

Abstract base class for layered texture RD types.

::: {#description .classref-introduction-group .section}
## Description

Base class for :ref:\`Texture2DArrayRD\<class_Texture2DArrayRD\>\`,
:ref:\`TextureCubemapRD\<class_TextureCubemapRD\>\` and
:ref:\`TextureCubemapArrayRD\<class_TextureCubemapArrayRD\>\`. Cannot be
used directly, but contains all the functions necessary for accessing
the derived resource types.

**Note:** **TextureLayeredRD** is intended for low-level usage with
:ref:\`RenderingDevice\<class_RenderingDevice\>\`. For most use cases,
use :ref:\`TextureLayered\<class_TextureLayered\>\` instead.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Compute Texture
  demo](https://godotengine.org/asset-library/asset/2764){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- ---------------------------------------------------------------------------
  :ref:\`RID\<class_RID\>\`   :ref:\`texture_rd_rid\<class_TextureLayeredRD_property_texture_rd_rid\>\`
  --------------------------- ---------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`RID\<class_RID\>\` **texture_rd_rid**
:ref:\`🔗\<class_TextureLayeredRD_property_texture_rd_rid\>\`

- \|void\| **set_texture_rd_rid**(value: :ref:\`RID\<class_RID\>\`)
- :ref:\`RID\<class_RID\>\` **get_texture_rd_rid**()

The RID of the texture object created on the
:ref:\`RenderingDevice\<class_RenderingDevice\>\`.
:::
:::::::
::::::::
