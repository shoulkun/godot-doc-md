:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#filesystemdock .section}
[]{#class-filesystemdock}

# FileSystemDock

**Inherits:** :ref:\`EditorDock\<class_EditorDock\>\` **\<**
:ref:\`MarginContainer\<class_MarginContainer\>\` **\<**
:ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Godot editor\'s dock for managing files in the project.

::: {#description .classref-introduction-group .section}
## Description

This class is available only in
:ref:\`EditorPlugin\<class_EditorPlugin\>\`s and can\'t be instantiated.
You can access it using
:ref:\`EditorInterface.get_file_system_dock()\<class_EditorInterface_method_get_file_system_dock\>\`.

While **FileSystemDock** doesn\'t expose any methods for file
manipulation, it can listen for various file-related signals.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`add_resource_tooltip_plugin\<class_FileSystemDock_method_add_resource_tooltip_plugin\>\`(plugin: :ref:\`EditorResourceTooltipPlugin\<class_EditorResourceTooltipPlugin\>\`)
  \|void\|   :ref:\`navigate_to_path\<class_FileSystemDock_method_navigate_to_path\>\`(path: :ref:\`String\<class_String\>\`)
  \|void\|   :ref:\`remove_resource_tooltip_plugin\<class_FileSystemDock_method_remove_resource_tooltip_plugin\>\`(plugin: :ref:\`EditorResourceTooltipPlugin\<class_EditorResourceTooltipPlugin\>\`)
  ---------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**display_mode_changed**()
:ref:\`🔗\<class_FileSystemDock_signal_display_mode_changed\>\`

Emitted when the user switches file display mode or split mode.

------------------------------------------------------------------------

**file_removed**(file: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_FileSystemDock_signal_file_removed\>\`

Emitted when the given `file`{.docutils .literal} was removed.

------------------------------------------------------------------------

**files_moved**(old_file: :ref:\`String\<class_String\>\`, new_file:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_FileSystemDock_signal_files_moved\>\`

Emitted when a file is moved from `old_file`{.docutils .literal} path to
`new_file`{.docutils .literal} path.

------------------------------------------------------------------------

**folder_color_changed**()
:ref:\`🔗\<class_FileSystemDock_signal_folder_color_changed\>\`

Emitted when folders change color.

------------------------------------------------------------------------

**folder_moved**(old_folder: :ref:\`String\<class_String\>\`,
new_folder: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_FileSystemDock_signal_folder_moved\>\`

Emitted when a folder is moved from `old_folder`{.docutils .literal}
path to `new_folder`{.docutils .literal} path.

------------------------------------------------------------------------

**folder_removed**(folder: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_FileSystemDock_signal_folder_removed\>\`

Emitted when the given `folder`{.docutils .literal} was removed.

------------------------------------------------------------------------

**inherit**(file: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_FileSystemDock_signal_inherit\>\`

Emitted when a new scene is created that inherits the scene at
`file`{.docutils .literal} path.

------------------------------------------------------------------------

**instantiate**(files:
:ref:\`PackedStringArray\<class_PackedStringArray\>\`)
:ref:\`🔗\<class_FileSystemDock_signal_instantiate\>\`

Emitted when the given scenes are being instantiated in the editor.

------------------------------------------------------------------------

**resource_removed**(resource: :ref:\`Resource\<class_Resource\>\`)
:ref:\`🔗\<class_FileSystemDock_signal_resource_removed\>\`

Emitted when an external `resource`{.docutils .literal} had its file
removed.

------------------------------------------------------------------------

**selection_changed**()
:ref:\`🔗\<class_FileSystemDock_signal_selection_changed\>\`

Emitted when the selection changes. Use
:ref:\`EditorInterface.get_selected_paths()\<class_EditorInterface_method_get_selected_paths\>\`
in the connected method to get the selected paths.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_resource_tooltip_plugin**(plugin:
:ref:\`EditorResourceTooltipPlugin\<class_EditorResourceTooltipPlugin\>\`)
:ref:\`🔗\<class_FileSystemDock_method_add_resource_tooltip_plugin\>\`

Registers a new
:ref:\`EditorResourceTooltipPlugin\<class_EditorResourceTooltipPlugin\>\`.

------------------------------------------------------------------------

\|void\| **navigate_to_path**(path: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_FileSystemDock_method_navigate_to_path\>\`

Sets the given `path`{.docutils .literal} as currently selected,
ensuring that the selected file/directory is visible.

------------------------------------------------------------------------

\|void\| **remove_resource_tooltip_plugin**(plugin:
:ref:\`EditorResourceTooltipPlugin\<class_EditorResourceTooltipPlugin\>\`)
:ref:\`🔗\<class_FileSystemDock_method_remove_resource_tooltip_plugin\>\`

Removes an
:ref:\`EditorResourceTooltipPlugin\<class_EditorResourceTooltipPlugin\>\`.
Fails if the plugin wasn\'t previously added.
:::
:::::::
::::::::
