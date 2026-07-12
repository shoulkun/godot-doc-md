::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#gridmapeditorplugin .section}
[]{#class-gridmapeditorplugin}

# GridMapEditorPlugin

**Inherits:** :ref:\`EditorPlugin\<class_EditorPlugin\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Editor for :ref:\`GridMap\<class_GridMap\>\` nodes.

::: {#description .classref-introduction-group .section}
## Description

GridMapEditorPlugin provides access to the
:ref:\`GridMap\<class_GridMap\>\` editor functionality.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                            :ref:\`clear_selection\<class_GridMapEditorPlugin_method_clear_selection\>\`()
  :ref:\`GridMap\<class_GridMap\>\`   :ref:\`get_current_grid_map\<class_GridMapEditorPlugin_method_get_current_grid_map\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`       :ref:\`get_selected_cells\<class_GridMapEditorPlugin_method_get_selected_cells\>\`() \|const\|
  :ref:\`int\<class_int\>\`           :ref:\`get_selected_palette_item\<class_GridMapEditorPlugin_method_get_selected_palette_item\>\`() \|const\|
  :ref:\`AABB\<class_AABB\>\`         :ref:\`get_selection\<class_GridMapEditorPlugin_method_get_selection\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`         :ref:\`has_selection\<class_GridMapEditorPlugin_method_has_selection\>\`() \|const\|
  \|void\|                            :ref:\`set_selected_palette_item\<class_GridMapEditorPlugin_method_set_selected_palette_item\>\`(item: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                            :ref:\`set_selection\<class_GridMapEditorPlugin_method_set_selection\>\`(begin: :ref:\`Vector3i\<class_Vector3i\>\`, end: :ref:\`Vector3i\<class_Vector3i\>\`)
  ----------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **clear_selection**()
:ref:\`🔗\<class_GridMapEditorPlugin_method_clear_selection\>\`

Deselects any currently selected cells.

------------------------------------------------------------------------

:ref:\`GridMap\<class_GridMap\>\` **get_current_grid_map**() \|const\|
:ref:\`🔗\<class_GridMapEditorPlugin_method_get_current_grid_map\>\`

Returns the :ref:\`GridMap\<class_GridMap\>\` node currently edited by
the grid map editor.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **get_selected_cells**() \|const\|
:ref:\`🔗\<class_GridMapEditorPlugin_method_get_selected_cells\>\`

Returns an array of :ref:\`Vector3i\<class_Vector3i\>\`s with the
selected cells\' coordinates.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_selected_palette_item**() \|const\|
:ref:\`🔗\<class_GridMapEditorPlugin_method_get_selected_palette_item\>\`

Returns the index of the selected
:ref:\`MeshLibrary\<class_MeshLibrary\>\` item in the grid map editor\'s
palette or [`-1`{.docutils .literal}](.pre) if no item is selected.

**Note:** The indices might not be in the same order as they appear in
the editor\'s interface.

------------------------------------------------------------------------

:ref:\`AABB\<class_AABB\>\` **get_selection**() \|const\|
:ref:\`🔗\<class_GridMapEditorPlugin_method_get_selection\>\`

Returns the cell coordinate bounds of the current selection. Use
:ref:\`has_selection()\<class_GridMapEditorPlugin_method_has_selection\>\`
to check if there is an active selection.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_selection**() \|const\|
:ref:\`🔗\<class_GridMapEditorPlugin_method_has_selection\>\`

Returns `true`{.docutils .literal} if there are selected cells.

------------------------------------------------------------------------

\|void\| **set_selected_palette_item**(item: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_GridMapEditorPlugin_method_set_selected_palette_item\>\`

Selects the :ref:\`MeshLibrary\<class_MeshLibrary\>\` item with the
given index in the grid map editor\'s palette. If a negative index is
given, no item will be selected. If a value greater than the last index
is given, the last item will be selected.

**Note:** The indices might not be in the same order as they appear in
the editor\'s interface.

------------------------------------------------------------------------

\|void\| **set_selection**(begin: :ref:\`Vector3i\<class_Vector3i\>\`,
end: :ref:\`Vector3i\<class_Vector3i\>\`)
:ref:\`🔗\<class_GridMapEditorPlugin_method_set_selection\>\`

Selects the cells inside the given bounds from `begin`{.docutils
.literal} to `end`{.docutils .literal}.
:::
::::::
:::::::
