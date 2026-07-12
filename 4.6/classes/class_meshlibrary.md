:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#meshlibrary .section}
[]{#class-meshlibrary}

# MeshLibrary

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Library of meshes.

::: {#description .classref-introduction-group .section}
## Description

A library of meshes. Contains a list of :ref:\`Mesh\<class_Mesh\>\`
resources, each with a name and ID. Each item can also include collision
and navigation shapes. This resource is used in
:ref:\`GridMap\<class_GridMap\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [3D Kinematic Character
  Demo](https://godotengine.org/asset-library/asset/2739){.reference
  .external}
- [3D Platformer
  Demo](https://godotengine.org/asset-library/asset/2748){.reference
  .external}
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                     :ref:\`clear\<class_MeshLibrary_method_clear\>\`()
  \|void\|                                                                     :ref:\`create_item\<class_MeshLibrary_method_create_item\>\`(id: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                                    :ref:\`find_item_by_name\<class_MeshLibrary_method_find_item_by_name\>\`(name: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`PackedInt32Array\<class_PackedInt32Array\>\`                          :ref:\`get_item_list\<class_MeshLibrary_method_get_item_list\>\`() \|const\|
  :ref:\`Mesh\<class_Mesh\>\`                                                  :ref:\`get_item_mesh\<class_MeshLibrary_method_get_item_mesh\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`ShadowCastingSetting\<enum_RenderingServer_ShadowCastingSetting\>\`   :ref:\`get_item_mesh_cast_shadow\<class_MeshLibrary_method_get_item_mesh_cast_shadow\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Transform3D\<class_Transform3D\>\`                                    :ref:\`get_item_mesh_transform\<class_MeshLibrary_method_get_item_mesh_transform\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                                              :ref:\`get_item_name\<class_MeshLibrary_method_get_item_name\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                    :ref:\`get_item_navigation_layers\<class_MeshLibrary_method_get_item_navigation_layers\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`NavigationMesh\<class_NavigationMesh\>\`                              :ref:\`get_item_navigation_mesh\<class_MeshLibrary_method_get_item_navigation_mesh\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Transform3D\<class_Transform3D\>\`                                    :ref:\`get_item_navigation_mesh_transform\<class_MeshLibrary_method_get_item_navigation_mesh_transform\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`                                        :ref:\`get_item_preview\<class_MeshLibrary_method_get_item_preview\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`                                                :ref:\`get_item_shapes\<class_MeshLibrary_method_get_item_shapes\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                    :ref:\`get_last_unused_item_id\<class_MeshLibrary_method_get_last_unused_item_id\>\`() \|const\|
  \|void\|                                                                     :ref:\`remove_item\<class_MeshLibrary_method_remove_item\>\`(id: :ref:\`int\<class_int\>\`)
  \|void\|                                                                     :ref:\`set_item_mesh\<class_MeshLibrary_method_set_item_mesh\>\`(id: :ref:\`int\<class_int\>\`, mesh: :ref:\`Mesh\<class_Mesh\>\`)
  \|void\|                                                                     :ref:\`set_item_mesh_cast_shadow\<class_MeshLibrary_method_set_item_mesh_cast_shadow\>\`(id: :ref:\`int\<class_int\>\`, shadow_casting_setting: :ref:\`ShadowCastingSetting\<enum_RenderingServer_ShadowCastingSetting\>\`)
  \|void\|                                                                     :ref:\`set_item_mesh_transform\<class_MeshLibrary_method_set_item_mesh_transform\>\`(id: :ref:\`int\<class_int\>\`, mesh_transform: :ref:\`Transform3D\<class_Transform3D\>\`)
  \|void\|                                                                     :ref:\`set_item_name\<class_MeshLibrary_method_set_item_name\>\`(id: :ref:\`int\<class_int\>\`, name: :ref:\`String\<class_String\>\`)
  \|void\|                                                                     :ref:\`set_item_navigation_layers\<class_MeshLibrary_method_set_item_navigation_layers\>\`(id: :ref:\`int\<class_int\>\`, navigation_layers: :ref:\`int\<class_int\>\`)
  \|void\|                                                                     :ref:\`set_item_navigation_mesh\<class_MeshLibrary_method_set_item_navigation_mesh\>\`(id: :ref:\`int\<class_int\>\`, navigation_mesh: :ref:\`NavigationMesh\<class_NavigationMesh\>\`)
  \|void\|                                                                     :ref:\`set_item_navigation_mesh_transform\<class_MeshLibrary_method_set_item_navigation_mesh_transform\>\`(id: :ref:\`int\<class_int\>\`, navigation_mesh: :ref:\`Transform3D\<class_Transform3D\>\`)
  \|void\|                                                                     :ref:\`set_item_preview\<class_MeshLibrary_method_set_item_preview\>\`(id: :ref:\`int\<class_int\>\`, texture: :ref:\`Texture2D\<class_Texture2D\>\`)
  \|void\|                                                                     :ref:\`set_item_shapes\<class_MeshLibrary_method_set_item_shapes\>\`(id: :ref:\`int\<class_int\>\`, shapes: :ref:\`Array\<class_Array\>\`)
  ---------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **clear**() :ref:\`🔗\<class_MeshLibrary_method_clear\>\`

Clears the library.

------------------------------------------------------------------------

\|void\| **create_item**(id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_MeshLibrary_method_create_item\>\`

Creates a new item in the library with the given ID.

You can get an unused ID from
:ref:\`get_last_unused_item_id()\<class_MeshLibrary_method_get_last_unused_item_id\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **find_item_by_name**(name:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_MeshLibrary_method_find_item_by_name\>\`

Returns the first item with the given name, or [`-1`{.docutils
.literal}](.pre) if no item is found.

------------------------------------------------------------------------

:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` **get_item_list**()
\|const\| :ref:\`🔗\<class_MeshLibrary_method_get_item_list\>\`

Returns the list of item IDs in use.

------------------------------------------------------------------------

:ref:\`Mesh\<class_Mesh\>\` **get_item_mesh**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshLibrary_method_get_item_mesh\>\`

Returns the item\'s mesh.

------------------------------------------------------------------------

:ref:\`ShadowCastingSetting\<enum_RenderingServer_ShadowCastingSetting\>\`
**get_item_mesh_cast_shadow**(id: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshLibrary_method_get_item_mesh_cast_shadow\>\`

Returns the item\'s shadow casting mode.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\`
**get_item_mesh_transform**(id: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshLibrary_method_get_item_mesh_transform\>\`

Returns the transform applied to the item\'s mesh.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_item_name**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshLibrary_method_get_item_name\>\`

Returns the item\'s name.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_item_navigation_layers**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshLibrary_method_get_item_navigation_layers\>\`

Returns the item\'s navigation layers bitmask.

------------------------------------------------------------------------

:ref:\`NavigationMesh\<class_NavigationMesh\>\`
**get_item_navigation_mesh**(id: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshLibrary_method_get_item_navigation_mesh\>\`

Returns the item\'s navigation mesh.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\`
**get_item_navigation_mesh_transform**(id: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_MeshLibrary_method_get_item_navigation_mesh_transform\>\`

Returns the transform applied to the item\'s navigation mesh.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **get_item_preview**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshLibrary_method_get_item_preview\>\`

When running in the editor, returns a generated item preview (a 3D
rendering in isometric perspective). When used in a running project,
returns the manually-defined item preview which can be set using
:ref:\`set_item_preview()\<class_MeshLibrary_method_set_item_preview\>\`.
Returns an empty :ref:\`Texture2D\<class_Texture2D\>\` if no preview was
manually set in a running project.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **get_item_shapes**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_MeshLibrary_method_get_item_shapes\>\`

Returns an item\'s collision shapes.

The array consists of each :ref:\`Shape3D\<class_Shape3D\>\` followed by
its :ref:\`Transform3D\<class_Transform3D\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_last_unused_item_id**() \|const\|
:ref:\`🔗\<class_MeshLibrary_method_get_last_unused_item_id\>\`

Gets an unused ID for a new item.

------------------------------------------------------------------------

\|void\| **remove_item**(id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_MeshLibrary_method_remove_item\>\`

Removes the item.

------------------------------------------------------------------------

\|void\| **set_item_mesh**(id: :ref:\`int\<class_int\>\`, mesh:
:ref:\`Mesh\<class_Mesh\>\`)
:ref:\`🔗\<class_MeshLibrary_method_set_item_mesh\>\`

Sets the item\'s mesh.

------------------------------------------------------------------------

\|void\| **set_item_mesh_cast_shadow**(id: :ref:\`int\<class_int\>\`,
shadow_casting_setting:
:ref:\`ShadowCastingSetting\<enum_RenderingServer_ShadowCastingSetting\>\`)
:ref:\`🔗\<class_MeshLibrary_method_set_item_mesh_cast_shadow\>\`

Sets the item\'s shadow casting mode to
`shadow_casting_setting`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_item_mesh_transform**(id: :ref:\`int\<class_int\>\`,
mesh_transform: :ref:\`Transform3D\<class_Transform3D\>\`)
:ref:\`🔗\<class_MeshLibrary_method_set_item_mesh_transform\>\`

Sets the transform to apply to the item\'s mesh.

------------------------------------------------------------------------

\|void\| **set_item_name**(id: :ref:\`int\<class_int\>\`, name:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_MeshLibrary_method_set_item_name\>\`

Sets the item\'s name.

This name is shown in the editor. It can also be used to look up the
item later using
:ref:\`find_item_by_name()\<class_MeshLibrary_method_find_item_by_name\>\`.

------------------------------------------------------------------------

\|void\| **set_item_navigation_layers**(id: :ref:\`int\<class_int\>\`,
navigation_layers: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_MeshLibrary_method_set_item_navigation_layers\>\`

Sets the item\'s navigation layers bitmask.

------------------------------------------------------------------------

\|void\| **set_item_navigation_mesh**(id: :ref:\`int\<class_int\>\`,
navigation_mesh: :ref:\`NavigationMesh\<class_NavigationMesh\>\`)
:ref:\`🔗\<class_MeshLibrary_method_set_item_navigation_mesh\>\`

Sets the item\'s navigation mesh.

------------------------------------------------------------------------

\|void\| **set_item_navigation_mesh_transform**(id:
:ref:\`int\<class_int\>\`, navigation_mesh:
:ref:\`Transform3D\<class_Transform3D\>\`)
:ref:\`🔗\<class_MeshLibrary_method_set_item_navigation_mesh_transform\>\`

Sets the transform to apply to the item\'s navigation mesh.

------------------------------------------------------------------------

\|void\| **set_item_preview**(id: :ref:\`int\<class_int\>\`, texture:
:ref:\`Texture2D\<class_Texture2D\>\`)
:ref:\`🔗\<class_MeshLibrary_method_set_item_preview\>\`

Sets a texture to use as the item\'s preview icon in the editor.

------------------------------------------------------------------------

\|void\| **set_item_shapes**(id: :ref:\`int\<class_int\>\`, shapes:
:ref:\`Array\<class_Array\>\`)
:ref:\`🔗\<class_MeshLibrary_method_set_item_shapes\>\`

Sets an item\'s collision shapes.

The array should consist of :ref:\`Shape3D\<class_Shape3D\>\` objects,
each followed by a :ref:\`Transform3D\<class_Transform3D\>\` that will
be applied to it. For shapes that should not have a transform, use
:ref:\`Transform3D.IDENTITY\<class_Transform3D_constant_IDENTITY\>\`.
:::
:::::::
::::::::
