::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#meshinstance2d .section}
[]{#class-meshinstance2d}

# MeshInstance2D

**Inherits:** :ref:\`Node2D\<class_Node2D\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Node used for displaying a :ref:\`Mesh\<class_Mesh\>\` in 2D.

::: {#description .classref-introduction-group .section}
## Description

Node used for displaying a :ref:\`Mesh\<class_Mesh\>\` in 2D. This can
be faster to render compared to displaying a
:ref:\`Sprite2D\<class_Sprite2D\>\` node with large transparent areas,
especially if the node takes up a lot of space on screen at high
viewport resolutions. This is because using a mesh designed to fit the
sprite\'s opaque areas will reduce GPU fill rate utilization (at the
cost of increased vertex processing utilization).

When a :ref:\`Mesh\<class_Mesh\>\` has to be instantiated more than
thousands of times close to each other, consider using a
:ref:\`MultiMesh\<class_MultiMesh\>\` in a
:ref:\`MultiMeshInstance2D\<class_MultiMeshInstance2D\>\` instead.

A **MeshInstance2D** can be created from an existing
:ref:\`Sprite2D\<class_Sprite2D\>\` via a tool in the editor toolbar.
Select the :ref:\`Sprite2D\<class_Sprite2D\>\` node, then choose
**Sprite2D \> Convert to MeshInstance2D** at the top of the 2D editor
viewport.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`2D meshes \<../tutorials/2d/2d_meshes\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------- -----------------------------------------------------------
  :ref:\`Mesh\<class_Mesh\>\`             :ref:\`mesh\<class_MeshInstance2D_property_mesh\>\`
  :ref:\`Texture2D\<class_Texture2D\>\`   :ref:\`texture\<class_MeshInstance2D_property_texture\>\`
  --------------------------------------- -----------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**texture_changed**()
:ref:\`🔗\<class_MeshInstance2D_signal_texture_changed\>\`

Emitted when the
:ref:\`texture\<class_MeshInstance2D_property_texture\>\` is changed.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Mesh\<class_Mesh\>\` **mesh**
:ref:\`🔗\<class_MeshInstance2D_property_mesh\>\`

- \|void\| **set_mesh**(value: :ref:\`Mesh\<class_Mesh\>\`)
- :ref:\`Mesh\<class_Mesh\>\` **get_mesh**()

The :ref:\`Mesh\<class_Mesh\>\` that will be drawn by the
**MeshInstance2D**.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **texture**
:ref:\`🔗\<class_MeshInstance2D_property_texture\>\`

- \|void\| **set_texture**(value: :ref:\`Texture2D\<class_Texture2D\>\`)
- :ref:\`Texture2D\<class_Texture2D\>\` **get_texture**()

The :ref:\`Texture2D\<class_Texture2D\>\` that will be used if using the
default :ref:\`CanvasItemMaterial\<class_CanvasItemMaterial\>\`. Can be
accessed as `TEXTURE`{.docutils .literal} in CanvasItem shader.
:::
::::::::
:::::::::
