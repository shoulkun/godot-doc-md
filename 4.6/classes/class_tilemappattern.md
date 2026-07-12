::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#tilemappattern .section}
[]{#class-tilemappattern}

# TileMapPattern

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Holds a pattern to be copied from or pasted into
:ref:\`TileMap\<class_TileMap\>\`s.

::: {#description .classref-introduction-group .section}
## Description

This resource holds a set of cells to help bulk manipulations of
:ref:\`TileMap\<class_TileMap\>\`.

A pattern always starts at the `(0, 0)`{.docutils .literal} coordinates
and cannot have cells with negative coordinates.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                                              :ref:\`get_cell_alternative_tile\<class_TileMapPattern_method_get_cell_alternative_tile\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                    :ref:\`get_cell_atlas_coords\<class_TileMapPattern_method_get_cell_atlas_coords\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                              :ref:\`get_cell_source_id\<class_TileMapPattern_method_get_cell_source_id\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`Vector2i\<class_Vector2i\>\`                                    :ref:\`get_size\<class_TileMapPattern_method_get_size\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]   :ref:\`get_used_cells\<class_TileMapPattern_method_get_used_cells\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`has_cell\<class_TileMapPattern_method_has_cell\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                            :ref:\`is_empty\<class_TileMapPattern_method_is_empty\>\`() \|const\|
  \|void\|                                                               :ref:\`remove_cell\<class_TileMapPattern_method_remove_cell\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`, update_size: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                               :ref:\`set_cell\<class_TileMapPattern_method_set_cell\>\`(coords: :ref:\`Vector2i\<class_Vector2i\>\`, source_id: :ref:\`int\<class_int\>\` = -1, atlas_coords: :ref:\`Vector2i\<class_Vector2i\>\` = Vector2i(-1, -1), alternative_tile: :ref:\`int\<class_int\>\` = -1)
  \|void\|                                                               :ref:\`set_size\<class_TileMapPattern_method_set_size\>\`(size: :ref:\`Vector2i\<class_Vector2i\>\`)
  ---------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **get_cell_alternative_tile**(coords:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_TileMapPattern_method_get_cell_alternative_tile\>\`

Returns the tile alternative ID of the cell at `coords`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **get_cell_atlas_coords**(coords:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_TileMapPattern_method_get_cell_atlas_coords\>\`

Returns the tile atlas coordinates ID of the cell at `coords`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_cell_source_id**(coords:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_TileMapPattern_method_get_cell_source_id\>\`

Returns the tile source ID of the cell at `coords`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2i\<class_Vector2i\>\` **get_size**() \|const\|
:ref:\`🔗\<class_TileMapPattern_method_get_size\>\`

Returns the size, in cells, of the pattern.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Vector2i\<class_Vector2i\>\`\]
**get_used_cells**() \|const\|
:ref:\`🔗\<class_TileMapPattern_method_get_used_cells\>\`

Returns the list of used cell coordinates in the pattern.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_cell**(coords:
:ref:\`Vector2i\<class_Vector2i\>\`) \|const\|
:ref:\`🔗\<class_TileMapPattern_method_has_cell\>\`

Returns whether the pattern has a tile at the given coordinates.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_empty**() \|const\|
:ref:\`🔗\<class_TileMapPattern_method_is_empty\>\`

Returns whether the pattern is empty or not.

------------------------------------------------------------------------

\|void\| **remove_cell**(coords: :ref:\`Vector2i\<class_Vector2i\>\`,
update_size: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_TileMapPattern_method_remove_cell\>\`

Remove the cell at the given coordinates.

------------------------------------------------------------------------

\|void\| **set_cell**(coords: :ref:\`Vector2i\<class_Vector2i\>\`,
source_id: :ref:\`int\<class_int\>\` = -1, atlas_coords:
:ref:\`Vector2i\<class_Vector2i\>\` = Vector2i(-1, -1),
alternative_tile: :ref:\`int\<class_int\>\` = -1)
:ref:\`🔗\<class_TileMapPattern_method_set_cell\>\`

Sets the tile identifiers for the cell at coordinates `coords`{.docutils
.literal}. See
:ref:\`TileMap.set_cell()\<class_TileMap_method_set_cell\>\`.

------------------------------------------------------------------------

\|void\| **set_size**(size: :ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_TileMapPattern_method_set_size\>\`

Sets the size of the pattern.
:::
::::::
:::::::
