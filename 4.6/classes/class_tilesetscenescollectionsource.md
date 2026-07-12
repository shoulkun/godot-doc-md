::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#tilesetscenescollectionsource .section}
[]{#class-tilesetscenescollectionsource}

# TileSetScenesCollectionSource

**Inherits:** :ref:\`TileSetSource\<class_TileSetSource\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Exposes a set of scenes as tiles for a :ref:\`TileSet\<class_TileSet\>\`
resource.

::: {#description .classref-introduction-group .section}
## Description

When placed on a :ref:\`TileMapLayer\<class_TileMapLayer\>\`, tiles from
**TileSetScenesCollectionSource** will automatically instantiate an
associated scene at the cell\'s position in the TileMapLayer.

Scenes are instantiated as children of the
:ref:\`TileMapLayer\<class_TileMapLayer\>\` after it enters the tree, at
the end of the frame (their creation is deferred). If you add/remove a
scene tile in the :ref:\`TileMapLayer\<class_TileMapLayer\>\` that is
already inside the tree, the :ref:\`TileMapLayer\<class_TileMapLayer\>\`
will automatically instantiate/free the scene accordingly.

**Note:** Scene tiles all occupy one tile slot and instead use alternate
tile ID to identify scene index.
:ref:\`TileSetSource.get_tiles_count()\<class_TileSetSource_method_get_tiles_count\>\`
will always return `1`{.docutils .literal}. Use
:ref:\`get_scene_tiles_count()\<class_TileSetScenesCollectionSource_method_get_scene_tiles_count\>\`
to get a number of scenes in a **TileSetScenesCollectionSource**.

Use this code if you want to find the scene path at a given tile in
:ref:\`TileMapLayer\<class_TileMapLayer\>\`:
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                   :ref:\`create_scene_tile\<class_TileSetScenesCollectionSource_method_create_scene_tile\>\`(packed_scene: :ref:\`PackedScene\<class_PackedScene\>\`, id_override: :ref:\`int\<class_int\>\` = -1)
  :ref:\`int\<class_int\>\`                   :ref:\`get_next_scene_tile_id\<class_TileSetScenesCollectionSource_method_get_next_scene_tile_id\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                 :ref:\`get_scene_tile_display_placeholder\<class_TileSetScenesCollectionSource_method_get_scene_tile_display_placeholder\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                   :ref:\`get_scene_tile_id\<class_TileSetScenesCollectionSource_method_get_scene_tile_id\>\`(index: :ref:\`int\<class_int\>\`)
  :ref:\`PackedScene\<class_PackedScene\>\`   :ref:\`get_scene_tile_scene\<class_TileSetScenesCollectionSource_method_get_scene_tile_scene\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                   :ref:\`get_scene_tiles_count\<class_TileSetScenesCollectionSource_method_get_scene_tiles_count\>\`()
  :ref:\`bool\<class_bool\>\`                 :ref:\`has_scene_tile_id\<class_TileSetScenesCollectionSource_method_has_scene_tile_id\>\`(id: :ref:\`int\<class_int\>\`)
  \|void\|                                    :ref:\`remove_scene_tile\<class_TileSetScenesCollectionSource_method_remove_scene_tile\>\`(id: :ref:\`int\<class_int\>\`)
  \|void\|                                    :ref:\`set_scene_tile_display_placeholder\<class_TileSetScenesCollectionSource_method_set_scene_tile_display_placeholder\>\`(id: :ref:\`int\<class_int\>\`, display_placeholder: :ref:\`bool\<class_bool\>\`)
  \|void\|                                    :ref:\`set_scene_tile_id\<class_TileSetScenesCollectionSource_method_set_scene_tile_id\>\`(id: :ref:\`int\<class_int\>\`, new_id: :ref:\`int\<class_int\>\`)
  \|void\|                                    :ref:\`set_scene_tile_scene\<class_TileSetScenesCollectionSource_method_set_scene_tile_scene\>\`(id: :ref:\`int\<class_int\>\`, packed_scene: :ref:\`PackedScene\<class_PackedScene\>\`)
  ------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **create_scene_tile**(packed_scene:
:ref:\`PackedScene\<class_PackedScene\>\`, id_override:
:ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_TileSetScenesCollectionSource_method_create_scene_tile\>\`

Creates a scene-based tile out of the given scene.

Returns a newly generated unique ID.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_next_scene_tile_id**() \|const\|
:ref:\`🔗\<class_TileSetScenesCollectionSource_method_get_next_scene_tile_id\>\`

Returns the scene ID a following call to
:ref:\`create_scene_tile()\<class_TileSetScenesCollectionSource_method_create_scene_tile\>\`
would return.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_scene_tile_display_placeholder**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TileSetScenesCollectionSource_method_get_scene_tile_display_placeholder\>\`

Returns whether the scene tile with `id`{.docutils .literal} displays a
placeholder in the editor.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_scene_tile_id**(index:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TileSetScenesCollectionSource_method_get_scene_tile_id\>\`

Returns the scene tile ID of the scene tile at `index`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`PackedScene\<class_PackedScene\>\` **get_scene_tile_scene**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_TileSetScenesCollectionSource_method_get_scene_tile_scene\>\`

Returns the :ref:\`PackedScene\<class_PackedScene\>\` resource of scene
tile with `id`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_scene_tiles_count**()
:ref:\`🔗\<class_TileSetScenesCollectionSource_method_get_scene_tiles_count\>\`

Returns the number or scene tiles this TileSet source has.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_scene_tile_id**(id:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TileSetScenesCollectionSource_method_has_scene_tile_id\>\`

Returns whether this TileSet source has a scene tile with `id`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **remove_scene_tile**(id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TileSetScenesCollectionSource_method_remove_scene_tile\>\`

Remove the scene tile with `id`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_scene_tile_display_placeholder**(id:
:ref:\`int\<class_int\>\`, display_placeholder:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TileSetScenesCollectionSource_method_set_scene_tile_display_placeholder\>\`

Sets whether or not the scene tile with `id`{.docutils .literal} should
display a placeholder in the editor. This might be useful for scenes
that are not visible.

------------------------------------------------------------------------

\|void\| **set_scene_tile_id**(id: :ref:\`int\<class_int\>\`, new_id:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_TileSetScenesCollectionSource_method_set_scene_tile_id\>\`

Changes a scene tile\'s ID from `id`{.docutils .literal} to
`new_id`{.docutils .literal}. This will fail if there is already a tile
with an ID equal to `new_id`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_scene_tile_scene**(id: :ref:\`int\<class_int\>\`,
packed_scene: :ref:\`PackedScene\<class_PackedScene\>\`)
:ref:\`🔗\<class_TileSetScenesCollectionSource_method_set_scene_tile_scene\>\`

Assigns a :ref:\`PackedScene\<class_PackedScene\>\` resource to the
scene tile with `id`{.docutils .literal}. This will fail if the scene
does not extend :ref:\`CanvasItem\<class_CanvasItem\>\`, as positioning
properties are needed to place the scene on the
:ref:\`TileMapLayer\<class_TileMapLayer\>\`.
:::
::::::
:::::::
