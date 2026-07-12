:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#multimeshinstance2d .section}
[]{#class-multimeshinstance2d}

# MultiMeshInstance2D

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Node that instances a :ref:\`MultiMesh\<class_MultiMesh\>\` in 2D.

::: {#description .classref-introduction-group .section}
## Description

**MultiMeshInstance2D** is a specialized node to instance a
:ref:\`MultiMesh\<class_MultiMesh\>\` resource in 2D. This can be faster
to render compared to displaying many
:ref:\`Sprite2D\<class_Sprite2D\>\` nodes with large transparent areas,
especially if the nodes take up a lot of space on screen at high
viewport resolutions. This is because using a mesh designed to fit the
sprites\' opaque areas will reduce GPU fill rate utilization (at the
cost of increased vertex processing utilization).

Usage is the same as
:ref:\`MultiMeshInstance3D\<class_MultiMeshInstance3D\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------- --------------------------------------------------------------------
  :ref:\`MultiMesh\<class_MultiMesh\>\`   :ref:\`multimesh\<class_MultiMeshInstance2D_property_multimesh\>\`
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`texture\<class_MultiMeshInstance2D_property_texture\>\`
  --------------------------------------- --------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**texture_changed**()
:ref:\`🔗\<class_MultiMeshInstance2D_signal_texture_changed\>\`

Emitted when the
:ref:\`texture\<class_MultiMeshInstance2D_property_texture\>\` is
changed.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`MultiMesh\<class_MultiMesh\>\` **multimesh**
:ref:\`🔗\<class_MultiMeshInstance2D_property_multimesh\>\`

- \|void\| **set_multimesh**(value:
  :ref:\`MultiMesh\<class_MultiMesh\>\`)
- :ref:\`MultiMesh\<class_MultiMesh\>\` **get_multimesh**()

The :ref:\`MultiMesh\<class_MultiMesh\>\` that will be drawn by the
**MultiMeshInstance2D**.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture**
:ref:\`🔗\<class_MultiMeshInstance2D_property_texture\>\`

- \|void\| **set_texture**(value: :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**()

The :ref:\`Texture2D\<class_Texture2D\>\` that will be used if using the
default :ref:\`CanvasItemMaterial\<class_CanvasItemMaterial\>\`. Can be
accessed as `TEXTURE`{.docutils .literal} in CanvasItem shader.
:::
:::::::
::::::::
