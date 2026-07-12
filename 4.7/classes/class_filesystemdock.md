github_url
:   hide

# FileSystemDock {#class_FileSystemDock}

**Inherits:** [EditorDock](#class_EditorDock) **\<** [MarginContainer](#class_MarginContainer) **\<** [Container](#class_Container) **\<** [Control](#class_Control) **\<** [CanvasItem](#class_CanvasItem) **\<** [Node](#class_Node) **\<** [Object](#class_Object)

Godot editor\'s dock for managing files in the project.

## Description

This class is available only in [EditorPlugin](#class_EditorPlugin)s and can\'t be instantiated. You can access it using [EditorInterface.get_file_system_dock()](#class_EditorInterface_method_get_file_system_dock).

While **FileSystemDock** doesn\'t expose any methods for file manipulation, it can listen for various file-related signals.

## Methods

------------------------------------------------------------------------

## Signals

::: {#class_FileSystemDock_signal_display_mode_changed}
:::

**display_mode_changed**() [🔗](#class_FileSystemDock_signal_display_mode_changed)

Emitted when the user switches file display mode or split mode.

------------------------------------------------------------------------

::: {#class_FileSystemDock_signal_file_removed}
:::

**file_removed**(file: [String](#class_String)) [🔗](#class_FileSystemDock_signal_file_removed)

Emitted when the given `file` was removed.

------------------------------------------------------------------------

::: {#class_FileSystemDock_signal_files_moved}
:::

**files_moved**(old_file: [String](#class_String), new_file: [String](#class_String)) [🔗](#class_FileSystemDock_signal_files_moved)

Emitted when a file is moved from `old_file` path to `new_file` path.

------------------------------------------------------------------------

::: {#class_FileSystemDock_signal_folder_color_changed}
:::

**folder_color_changed**() [🔗](#class_FileSystemDock_signal_folder_color_changed)

Emitted when folders change color.

------------------------------------------------------------------------

::: {#class_FileSystemDock_signal_folder_moved}
:::

**folder_moved**(old_folder: [String](#class_String), new_folder: [String](#class_String)) [🔗](#class_FileSystemDock_signal_folder_moved)

Emitted when a folder is moved from `old_folder` path to `new_folder` path.

------------------------------------------------------------------------

::: {#class_FileSystemDock_signal_folder_removed}
:::

**folder_removed**(folder: [String](#class_String)) [🔗](#class_FileSystemDock_signal_folder_removed)

Emitted when the given `folder` was removed.

------------------------------------------------------------------------

::: {#class_FileSystemDock_signal_inherit}
:::

**inherit**(file: [String](#class_String)) [🔗](#class_FileSystemDock_signal_inherit)

Emitted when a new scene is created that inherits the scene at `file` path.

------------------------------------------------------------------------

::: {#class_FileSystemDock_signal_instantiate}
:::

**instantiate**(files: [PackedStringArray](#class_PackedStringArray)) [🔗](#class_FileSystemDock_signal_instantiate)

Emitted when the given scenes are being instantiated in the editor.

------------------------------------------------------------------------

::: {#class_FileSystemDock_signal_resource_removed}
:::

**resource_removed**(resource: [Resource](#class_Resource)) [🔗](#class_FileSystemDock_signal_resource_removed)

Emitted when an external `resource` had its file removed.

------------------------------------------------------------------------

::: {#class_FileSystemDock_signal_selection_changed}
:::

**selection_changed**() [🔗](#class_FileSystemDock_signal_selection_changed)

Emitted when the selection changes. Use [EditorInterface.get_selected_paths()](#class_EditorInterface_method_get_selected_paths) in the connected method to get the selected paths.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_FileSystemDock_method_add_resource_tooltip_plugin}
:::

void (No return value.) **add_resource_tooltip_plugin**(plugin: [EditorResourceTooltipPlugin](#class_EditorResourceTooltipPlugin)) [🔗](#class_FileSystemDock_method_add_resource_tooltip_plugin)

Registers a new [EditorResourceTooltipPlugin](#class_EditorResourceTooltipPlugin).

------------------------------------------------------------------------

::: {#class_FileSystemDock_method_navigate_to_path}
:::

void (No return value.) **navigate_to_path**(path: [String](#class_String)) [🔗](#class_FileSystemDock_method_navigate_to_path)

Sets the given `path` as currently selected, ensuring that the selected file/directory is visible.

------------------------------------------------------------------------

::: {#class_FileSystemDock_method_remove_resource_tooltip_plugin}
:::

void (No return value.) **remove_resource_tooltip_plugin**(plugin: [EditorResourceTooltipPlugin](#class_EditorResourceTooltipPlugin)) [🔗](#class_FileSystemDock_method_remove_resource_tooltip_plugin)

Removes an [EditorResourceTooltipPlugin](#class_EditorResourceTooltipPlugin). Fails if the plugin wasn\'t previously added.
