::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#editorinterface .section}
[]{#class-editorinterface}

# EditorInterface

**Inherits:** :ref:\`Object\<class_Object\>\`

Godot editor\'s interface.

::: {#description .classref-introduction-group .section}
## Description

**EditorInterface** gives you control over Godot editor\'s window. It
allows customizing the window, saving and (re-)loading scenes, rendering
mesh previews, inspecting and editing resources and objects, and
provides access to :ref:\`EditorSettings\<class_EditorSettings\>\`,
:ref:\`EditorFileSystem\<class_EditorFileSystem\>\`,
:ref:\`EditorResourcePreview\<class_EditorResourcePreview\>\`,
:ref:\`ScriptEditor\<class_ScriptEditor\>\`, the editor viewport, and
information about scenes.

**Note:** This class shouldn\'t be instantiated directly. Instead,
access the singleton directly by its name.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ----------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`distraction_free_mode\<class_EditorInterface_property_distraction_free_mode\>\`
  :ref:\`bool\<class_bool\>\`   :ref:\`movie_maker_enabled\<class_EditorInterface_property_movie_maker_enabled\>\`
  ----------------------------- ----------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------------ ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                 :ref:\`add_root_node\<class_EditorInterface_method_add_root_node\>\`(node: :ref:\`Node\<class_Node\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                               :ref:\`close_scene\<class_EditorInterface_method_close_scene\>\`()
  \|void\|                                                                 :ref:\`edit_node\<class_EditorInterface_method_edit_node\>\`(node: :ref:\`Node\<class_Node\>\`)
  \|void\|                                                                 :ref:\`edit_resource\<class_EditorInterface_method_edit_resource\>\`(resource: :ref:\`Resource\<class_Resource\>\`)
  \|void\|                                                                 :ref:\`edit_script\<class_EditorInterface_method_edit_script\>\`(script: :ref:\`Script\<class_Script\>\`, line: :ref:\`int\<class_int\>\` = -1, column: :ref:\`int\<class_int\>\` = 0, grab_focus: :ref:\`bool\<class_bool\>\` = true)
  :ref:\`Control\<class_Control\>\`                                        :ref:\`get_base_control\<class_EditorInterface_method_get_base_control\>\`() \|const\|
  :ref:\`EditorCommandPalette\<class_EditorCommandPalette\>\`              :ref:\`get_command_palette\<class_EditorInterface_method_get_command_palette\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                          :ref:\`get_current_directory\<class_EditorInterface_method_get_current_directory\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                          :ref:\`get_current_feature_profile\<class_EditorInterface_method_get_current_feature_profile\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                          :ref:\`get_current_path\<class_EditorInterface_method_get_current_path\>\`() \|const\|
  :ref:\`Node\<class_Node\>\`                                              :ref:\`get_edited_scene_root\<class_EditorInterface_method_get_edited_scene_root\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                          :ref:\`get_editor_language\<class_EditorInterface_method_get_editor_language\>\`() \|const\|
  :ref:\`VBoxContainer\<class_VBoxContainer\>\`                            :ref:\`get_editor_main_screen\<class_EditorInterface_method_get_editor_main_screen\>\`() \|const\|
  :ref:\`EditorPaths\<class_EditorPaths\>\`                                :ref:\`get_editor_paths\<class_EditorInterface_method_get_editor_paths\>\`() \|const\|
  :ref:\`float\<class_float\>\`                                            :ref:\`get_editor_scale\<class_EditorInterface_method_get_editor_scale\>\`() \|const\|
  :ref:\`EditorSettings\<class_EditorSettings\>\`                          :ref:\`get_editor_settings\<class_EditorInterface_method_get_editor_settings\>\`() \|const\|
  :ref:\`Theme\<class_Theme\>\`                                            :ref:\`get_editor_theme\<class_EditorInterface_method_get_editor_theme\>\`() \|const\|
  :ref:\`EditorToaster\<class_EditorToaster\>\`                            :ref:\`get_editor_toaster\<class_EditorInterface_method_get_editor_toaster\>\`() \|const\|
  :ref:\`EditorUndoRedoManager\<class_EditorUndoRedoManager\>\`            :ref:\`get_editor_undo_redo\<class_EditorInterface_method_get_editor_undo_redo\>\`() \|const\|
  :ref:\`SubViewport\<class_SubViewport\>\`                                :ref:\`get_editor_viewport_2d\<class_EditorInterface_method_get_editor_viewport_2d\>\`() \|const\|
  :ref:\`SubViewport\<class_SubViewport\>\`                                :ref:\`get_editor_viewport_3d\<class_EditorInterface_method_get_editor_viewport_3d\>\`(idx: :ref:\`int\<class_int\>\` = 0) \|const\|
  :ref:\`FileSystemDock\<class_FileSystemDock\>\`                          :ref:\`get_file_system_dock\<class_EditorInterface_method_get_file_system_dock\>\`() \|const\|
  :ref:\`EditorInspector\<class_EditorInspector\>\`                        :ref:\`get_inspector\<class_EditorInterface_method_get_inspector\>\`() \|const\|
  :ref:\`float\<class_float\>\`                                            :ref:\`get_node_3d_rotate_snap\<class_EditorInterface_method_get_node_3d_rotate_snap\>\`() \|const\|
  :ref:\`float\<class_float\>\`                                            :ref:\`get_node_3d_scale_snap\<class_EditorInterface_method_get_node_3d_scale_snap\>\`() \|const\|
  :ref:\`float\<class_float\>\`                                            :ref:\`get_node_3d_translate_snap\<class_EditorInterface_method_get_node_3d_translate_snap\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Node\<class_Node\>\`\]             :ref:\`get_open_scene_roots\<class_EditorInterface_method_get_open_scene_roots\>\`() \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                    :ref:\`get_open_scenes\<class_EditorInterface_method_get_open_scenes\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                          :ref:\`get_playing_scene\<class_EditorInterface_method_get_playing_scene\>\`() \|const\|
  :ref:\`EditorFileSystem\<class_EditorFileSystem\>\`                      :ref:\`get_resource_filesystem\<class_EditorInterface_method_get_resource_filesystem\>\`() \|const\|
  :ref:\`EditorResourcePreview\<class_EditorResourcePreview\>\`            :ref:\`get_resource_previewer\<class_EditorInterface_method_get_resource_previewer\>\`() \|const\|
  :ref:\`ScriptEditor\<class_ScriptEditor\>\`                              :ref:\`get_script_editor\<class_EditorInterface_method_get_script_editor\>\`() \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                    :ref:\`get_selected_paths\<class_EditorInterface_method_get_selected_paths\>\`() \|const\|
  :ref:\`EditorSelection\<class_EditorSelection\>\`                        :ref:\`get_selection\<class_EditorInterface_method_get_selection\>\`() \|const\|
  \|void\|                                                                 :ref:\`inspect_object\<class_EditorInterface_method_inspect_object\>\`(object: :ref:\`Object\<class_Object\>\`, for_property: :ref:\`String\<class_String\>\` = \"\", inspector_only: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`bool\<class_bool\>\`                                              :ref:\`is_multi_window_enabled\<class_EditorInterface_method_is_multi_window_enabled\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                              :ref:\`is_node_3d_snap_enabled\<class_EditorInterface_method_is_node_3d_snap_enabled\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                              :ref:\`is_object_edited\<class_EditorInterface_method_is_object_edited\>\`(object: :ref:\`Object\<class_Object\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                              :ref:\`is_playing_scene\<class_EditorInterface_method_is_playing_scene\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                              :ref:\`is_plugin_enabled\<class_EditorInterface_method_is_plugin_enabled\>\`(plugin: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Texture2D\<class_Texture2D\>\`\]   :ref:\`make_mesh_previews\<class_EditorInterface_method_make_mesh_previews\>\`(meshes: :ref:\`Array\<class_Array\>\`\[:ref:\`Mesh\<class_Mesh\>\`\], preview_size: :ref:\`int\<class_int\>\`)
  \|void\|                                                                 :ref:\`mark_scene_as_unsaved\<class_EditorInterface_method_mark_scene_as_unsaved\>\`()
  \|void\|                                                                 :ref:\`open_scene_from_path\<class_EditorInterface_method_open_scene_from_path\>\`(scene_filepath: :ref:\`String\<class_String\>\`, set_inherited: :ref:\`bool\<class_bool\>\` = false)
  \|void\|                                                                 :ref:\`play_current_scene\<class_EditorInterface_method_play_current_scene\>\`()
  \|void\|                                                                 :ref:\`play_custom_scene\<class_EditorInterface_method_play_custom_scene\>\`(scene_filepath: :ref:\`String\<class_String\>\`)
  \|void\|                                                                 :ref:\`play_main_scene\<class_EditorInterface_method_play_main_scene\>\`()
  \|void\|                                                                 :ref:\`popup_create_dialog\<class_EditorInterface_method_popup_create_dialog\>\`(callback: :ref:\`Callable\<class_Callable\>\`, base_type: :ref:\`StringName\<class_StringName\>\` = \"\", current_type: :ref:\`String\<class_String\>\` = \"\", dialog_title: :ref:\`String\<class_String\>\` = \"\", type_blocklist: :ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\] = \[\])
  \|void\|                                                                 :ref:\`popup_dialog\<class_EditorInterface_method_popup_dialog\>\`(dialog: :ref:\`Window\<class_Window\>\`, rect: :ref:\`Rect2i\<class_Rect2i\>\` = Rect2i(0, 0, 0, 0))
  \|void\|                                                                 :ref:\`popup_dialog_centered\<class_EditorInterface_method_popup_dialog_centered\>\`(dialog: :ref:\`Window\<class_Window\>\`, minsize: :ref:\`Vector2i\<class_Vector2i\>\` = Vector2i(0, 0))
  \|void\|                                                                 :ref:\`popup_dialog_centered_clamped\<class_EditorInterface_method_popup_dialog_centered_clamped\>\`(dialog: :ref:\`Window\<class_Window\>\`, minsize: :ref:\`Vector2i\<class_Vector2i\>\` = Vector2i(0, 0), fallback_ratio: :ref:\`float\<class_float\>\` = 0.75)
  \|void\|                                                                 :ref:\`popup_dialog_centered_ratio\<class_EditorInterface_method_popup_dialog_centered_ratio\>\`(dialog: :ref:\`Window\<class_Window\>\`, ratio: :ref:\`float\<class_float\>\` = 0.8)
  \|void\|                                                                 :ref:\`popup_method_selector\<class_EditorInterface_method_popup_method_selector\>\`(object: :ref:\`Object\<class_Object\>\`, callback: :ref:\`Callable\<class_Callable\>\`, current_value: :ref:\`String\<class_String\>\` = \"\")
  \|void\|                                                                 :ref:\`popup_node_selector\<class_EditorInterface_method_popup_node_selector\>\`(callback: :ref:\`Callable\<class_Callable\>\`, valid_types: :ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\] = \[\], current_value: :ref:\`Node\<class_Node\>\` = null)
  \|void\|                                                                 :ref:\`popup_property_selector\<class_EditorInterface_method_popup_property_selector\>\`(object: :ref:\`Object\<class_Object\>\`, callback: :ref:\`Callable\<class_Callable\>\`, type_filter: :ref:\`PackedInt32Array\<class_PackedInt32Array\>\` = PackedInt32Array(), current_value: :ref:\`String\<class_String\>\` = \"\")
  \|void\|                                                                 :ref:\`popup_quick_open\<class_EditorInterface_method_popup_quick_open\>\`(callback: :ref:\`Callable\<class_Callable\>\`, base_types: :ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\] = \[\])
  \|void\|                                                                 :ref:\`reload_scene_from_path\<class_EditorInterface_method_reload_scene_from_path\>\`(scene_filepath: :ref:\`String\<class_String\>\`)
  \|void\|                                                                 :ref:\`restart_editor\<class_EditorInterface_method_restart_editor\>\`(save: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                                                                 :ref:\`save_all_scenes\<class_EditorInterface_method_save_all_scenes\>\`()
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                               :ref:\`save_scene\<class_EditorInterface_method_save_scene\>\`()
  \|void\|                                                                 :ref:\`save_scene_as\<class_EditorInterface_method_save_scene_as\>\`(path: :ref:\`String\<class_String\>\`, with_preview: :ref:\`bool\<class_bool\>\` = true)
  \|void\|                                                                 :ref:\`select_file\<class_EditorInterface_method_select_file\>\`(file: :ref:\`String\<class_String\>\`)
  \|void\|                                                                 :ref:\`set_current_feature_profile\<class_EditorInterface_method_set_current_feature_profile\>\`(profile_name: :ref:\`String\<class_String\>\`)
  \|void\|                                                                 :ref:\`set_main_screen_editor\<class_EditorInterface_method_set_main_screen_editor\>\`(name: :ref:\`String\<class_String\>\`)
  \|void\|                                                                 :ref:\`set_object_edited\<class_EditorInterface_method_set_object_edited\>\`(object: :ref:\`Object\<class_Object\>\`, edited: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                 :ref:\`set_plugin_enabled\<class_EditorInterface_method_set_plugin_enabled\>\`(plugin: :ref:\`String\<class_String\>\`, enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                 :ref:\`stop_playing_scene\<class_EditorInterface_method_stop_playing_scene\>\`()
  ------------------------------------------------------------------------ ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **distraction_free_mode**
:ref:\`🔗\<class_EditorInterface_property_distraction_free_mode\>\`

- \|void\| **set_distraction_free_mode**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_distraction_free_mode_enabled**()

If `true`{.docutils .literal}, enables distraction-free mode which hides
side docks to increase the space available for the main view.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **movie_maker_enabled**
:ref:\`🔗\<class_EditorInterface_property_movie_maker_enabled\>\`

- \|void\| **set_movie_maker_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_movie_maker_enabled**()

If `true`{.docutils .literal}, the Movie Maker mode is enabled in the
editor. See :ref:\`MovieWriter\<class_MovieWriter\>\` for more
information.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_root_node**(node: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_EditorInterface_method_add_root_node\>\`

Makes `node`{.docutils .literal} root of the currently opened scene.
Only works if the scene is empty. If the `node`{.docutils .literal} is a
scene instance, an inheriting scene will be created.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **close_scene**()
:ref:\`🔗\<class_EditorInterface_method_close_scene\>\`

Closes the currently active scene, discarding any pending changes in the
process. Returns
:ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` on success
or
:ref:\`@GlobalScope.ERR_DOES_NOT_EXIST\<class_@GlobalScope_constant_ERR_DOES_NOT_EXIST\>\`
if there is no scene to close.

------------------------------------------------------------------------

\|void\| **edit_node**(node: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_EditorInterface_method_edit_node\>\`

Edits the given :ref:\`Node\<class_Node\>\`. The node will be also
selected if it\'s inside the scene tree.

------------------------------------------------------------------------

\|void\| **edit_resource**(resource:
:ref:\`Resource\<class_Resource\>\`)
:ref:\`🔗\<class_EditorInterface_method_edit_resource\>\`

Edits the given :ref:\`Resource\<class_Resource\>\`. If the resource is
a :ref:\`Script\<class_Script\>\` you can also edit it with
:ref:\`edit_script()\<class_EditorInterface_method_edit_script\>\` to
specify the line and column position.

------------------------------------------------------------------------

\|void\| **edit_script**(script: :ref:\`Script\<class_Script\>\`, line:
:ref:\`int\<class_int\>\` = -1, column: :ref:\`int\<class_int\>\` = 0,
grab_focus: :ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_EditorInterface_method_edit_script\>\`

Edits the given :ref:\`Script\<class_Script\>\`. The line and column on
which to open the script can also be specified. The script will be open
with the user-configured editor for the script\'s language which may be
an external editor.

------------------------------------------------------------------------

:ref:\`Control\<class_Control\>\` **get_base_control**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_base_control\>\`

Returns the main container of Godot editor\'s window. For example, you
can use it to retrieve the size of the container and place your controls
accordingly.

**Warning:** Removing and freeing this node will render the editor
useless and may cause a crash.

------------------------------------------------------------------------

:ref:\`EditorCommandPalette\<class_EditorCommandPalette\>\`
**get_command_palette**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_command_palette\>\`

Returns the editor\'s
:ref:\`EditorCommandPalette\<class_EditorCommandPalette\>\` instance.

**Warning:** Removing and freeing this node will render a part of the
editor useless and may cause a crash.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_current_directory**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_current_directory\>\`

Returns the current directory being viewed in the
:ref:\`FileSystemDock\<class_FileSystemDock\>\`. If a file is selected,
its base directory will be returned using
:ref:\`String.get_base_dir()\<class_String_method_get_base_dir\>\`
instead.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_current_feature_profile**()
\|const\|
:ref:\`🔗\<class_EditorInterface_method_get_current_feature_profile\>\`

Returns the name of the currently activated feature profile. If the
default profile is currently active, an empty string is returned
instead.

In order to get a reference to the
:ref:\`EditorFeatureProfile\<class_EditorFeatureProfile\>\`, you must
load the feature profile using
:ref:\`EditorFeatureProfile.load_from_file()\<class_EditorFeatureProfile_method_load_from_file\>\`.

**Note:** Feature profiles created via the user interface are loaded
from the `feature_profiles`{.docutils .literal} directory, as a file
with the `.profile`{.docutils .literal} extension. The editor
configuration folder can be found by using
:ref:\`EditorPaths.get_config_dir()\<class_EditorPaths_method_get_config_dir\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_current_path**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_current_path\>\`

Returns the current path being viewed in the
:ref:\`FileSystemDock\<class_FileSystemDock\>\`.

------------------------------------------------------------------------

:ref:\`Node\<class_Node\>\` **get_edited_scene_root**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_edited_scene_root\>\`

Returns the edited (current) scene\'s root :ref:\`Node\<class_Node\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_editor_language**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_editor_language\>\`

Returns the language currently used for the editor interface.

------------------------------------------------------------------------

:ref:\`VBoxContainer\<class_VBoxContainer\>\`
**get_editor_main_screen**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_editor_main_screen\>\`

Returns the editor control responsible for main screen plugins and
tools. Use it with plugins that implement
:ref:\`EditorPlugin._has_main_screen()\<class_EditorPlugin_private_method__has_main_screen\>\`.

**Note:** This node is a :ref:\`VBoxContainer\<class_VBoxContainer\>\`,
which means that if you add a :ref:\`Control\<class_Control\>\` child to
it, you need to set the child\'s
:ref:\`Control.size_flags_vertical\<class_Control_property_size_flags_vertical\>\`
to
:ref:\`Control.SIZE_EXPAND_FILL\<class_Control_constant_SIZE_EXPAND_FILL\>\`
to make it use the full available space.

**Warning:** Removing and freeing this node will render a part of the
editor useless and may cause a crash.

------------------------------------------------------------------------

:ref:\`EditorPaths\<class_EditorPaths\>\` **get_editor_paths**()
\|const\| :ref:\`🔗\<class_EditorInterface_method_get_editor_paths\>\`

Returns the :ref:\`EditorPaths\<class_EditorPaths\>\` singleton.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_editor_scale**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_editor_scale\>\`

Returns the actual scale of the editor UI (`1.0`{.docutils .literal}
being 100% scale). This can be used to adjust position and dimensions of
the UI added by plugins.

**Note:** This value is set via the
:ref:\`EditorSettings.interface/editor/display_scale\<class_EditorSettings_property_interface/editor/display_scale\>\`
and
:ref:\`EditorSettings.interface/editor/custom_display_scale\<class_EditorSettings_property_interface/editor/custom_display_scale\>\`
settings. The editor must be restarted for changes to be properly
applied.

------------------------------------------------------------------------

:ref:\`EditorSettings\<class_EditorSettings\>\`
**get_editor_settings**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_editor_settings\>\`

Returns the editor\'s :ref:\`EditorSettings\<class_EditorSettings\>\`
instance.

------------------------------------------------------------------------

:ref:\`Theme\<class_Theme\>\` **get_editor_theme**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_editor_theme\>\`

Returns the editor\'s :ref:\`Theme\<class_Theme\>\`.

**Note:** When creating custom editor UI, prefer accessing theme items
directly from your GUI nodes using the `get_theme_*`{.docutils .literal}
methods.

------------------------------------------------------------------------

:ref:\`EditorToaster\<class_EditorToaster\>\` **get_editor_toaster**()
\|const\| :ref:\`🔗\<class_EditorInterface_method_get_editor_toaster\>\`

Returns the editor\'s :ref:\`EditorToaster\<class_EditorToaster\>\`.

------------------------------------------------------------------------

:ref:\`EditorUndoRedoManager\<class_EditorUndoRedoManager\>\`
**get_editor_undo_redo**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_editor_undo_redo\>\`

Returns the editor\'s
:ref:\`EditorUndoRedoManager\<class_EditorUndoRedoManager\>\`.

------------------------------------------------------------------------

:ref:\`SubViewport\<class_SubViewport\>\` **get_editor_viewport_2d**()
\|const\|
:ref:\`🔗\<class_EditorInterface_method_get_editor_viewport_2d\>\`

Returns the 2D editor :ref:\`SubViewport\<class_SubViewport\>\`. It does
not have a camera. Instead, the view transforms are done directly and
can be accessed with
:ref:\`Viewport.global_canvas_transform\<class_Viewport_property_global_canvas_transform\>\`.

------------------------------------------------------------------------

:ref:\`SubViewport\<class_SubViewport\>\`
**get_editor_viewport_3d**(idx: :ref:\`int\<class_int\>\` = 0) \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_editor_viewport_3d\>\`

Returns the specified 3D editor
:ref:\`SubViewport\<class_SubViewport\>\`, from `0`{.docutils .literal}
to `3`{.docutils .literal}. The viewport can be used to access the
active editor cameras with
:ref:\`Viewport.get_camera_3d()\<class_Viewport_method_get_camera_3d\>\`.

------------------------------------------------------------------------

:ref:\`FileSystemDock\<class_FileSystemDock\>\`
**get_file_system_dock**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_file_system_dock\>\`

Returns the editor\'s :ref:\`FileSystemDock\<class_FileSystemDock\>\`
instance.

**Warning:** Removing and freeing this node will render a part of the
editor useless and may cause a crash.

------------------------------------------------------------------------

:ref:\`EditorInspector\<class_EditorInspector\>\` **get_inspector**()
\|const\| :ref:\`🔗\<class_EditorInterface_method_get_inspector\>\`

Returns the editor\'s :ref:\`EditorInspector\<class_EditorInspector\>\`
instance.

**Warning:** Removing and freeing this node will render a part of the
editor useless and may cause a crash.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_node_3d_rotate_snap**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_node_3d_rotate_snap\>\`

Returns the amount of degrees the 3D editor\'s rotational snapping is
set to.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_node_3d_scale_snap**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_node_3d_scale_snap\>\`

Returns the amount of units the 3D editor\'s scale snapping is set to.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_node_3d_translate_snap**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_node_3d_translate_snap\>\`

Returns the amount of units the 3D editor\'s translation snapping is set
to.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Node\<class_Node\>\`\]
**get_open_scene_roots**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_open_scene_roots\>\`

Returns an array with references to the root nodes of the currently
opened scenes.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_open_scenes**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_open_scenes\>\`

Returns an array with the file paths of the currently opened scenes.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_playing_scene**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_playing_scene\>\`

Returns the name of the scene that is being played. If no scene is
currently being played, returns an empty string.

------------------------------------------------------------------------

:ref:\`EditorFileSystem\<class_EditorFileSystem\>\`
**get_resource_filesystem**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_resource_filesystem\>\`

Returns the editor\'s
:ref:\`EditorFileSystem\<class_EditorFileSystem\>\` instance.

------------------------------------------------------------------------

:ref:\`EditorResourcePreview\<class_EditorResourcePreview\>\`
**get_resource_previewer**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_resource_previewer\>\`

Returns the editor\'s
:ref:\`EditorResourcePreview\<class_EditorResourcePreview\>\` instance.

------------------------------------------------------------------------

:ref:\`ScriptEditor\<class_ScriptEditor\>\` **get_script_editor**()
\|const\| :ref:\`🔗\<class_EditorInterface_method_get_script_editor\>\`

Returns the editor\'s :ref:\`ScriptEditor\<class_ScriptEditor\>\`
instance.

**Warning:** Removing and freeing this node will render a part of the
editor useless and may cause a crash.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**get_selected_paths**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_get_selected_paths\>\`

Returns an array containing the paths of the currently selected files
(and directories) in the
:ref:\`FileSystemDock\<class_FileSystemDock\>\`.

------------------------------------------------------------------------

:ref:\`EditorSelection\<class_EditorSelection\>\` **get_selection**()
\|const\| :ref:\`🔗\<class_EditorInterface_method_get_selection\>\`

Returns the editor\'s :ref:\`EditorSelection\<class_EditorSelection\>\`
instance.

------------------------------------------------------------------------

\|void\| **inspect_object**(object: :ref:\`Object\<class_Object\>\`,
for_property: :ref:\`String\<class_String\>\` = \"\", inspector_only:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_EditorInterface_method_inspect_object\>\`

Shows the given property on the given `object`{.docutils .literal} in
the editor\'s Inspector dock. If `inspector_only`{.docutils .literal} is
`true`{.docutils .literal}, plugins will not attempt to edit
`object`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_multi_window_enabled**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_is_multi_window_enabled\>\`

Returns `true`{.docutils .literal} if multiple window support is enabled
in the editor. Multiple window support is enabled if *all* of these
statements are true:

- :ref:\`EditorSettings.interface/multi_window/enable\<class_EditorSettings_property_interface/multi_window/enable\>\`
  is `true`{.docutils .literal}.
- :ref:\`EditorSettings.interface/editor/single_window_mode\<class_EditorSettings_property_interface/editor/single_window_mode\>\`
  is `false`{.docutils .literal}.
- :ref:\`Viewport.gui_embed_subwindows\<class_Viewport_property_gui_embed_subwindows\>\`
  is `false`{.docutils .literal}. This is forced to `true`{.docutils
  .literal} on platforms that don\'t support multiple windows such as
  Web, or when the [`--single-window`{.docutils .literal}](.pre)
  :doc:\`command line argument
  \<../tutorials/editor/command_line_tutorial\>\` is used.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_node_3d_snap_enabled**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_is_node_3d_snap_enabled\>\`

Returns `true`{.docutils .literal} if the 3D editor currently has
snapping mode enabled, and `false`{.docutils .literal} otherwise.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_object_edited**(object:
:ref:\`Object\<class_Object\>\`) \|const\|
:ref:\`🔗\<class_EditorInterface_method_is_object_edited\>\`

Returns `true`{.docutils .literal} if the object has been marked as
edited through
:ref:\`set_object_edited()\<class_EditorInterface_method_set_object_edited\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_playing_scene**() \|const\|
:ref:\`🔗\<class_EditorInterface_method_is_playing_scene\>\`

Returns `true`{.docutils .literal} if a scene is currently being played,
`false`{.docutils .literal} otherwise. Paused scenes are considered as
being played.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_plugin_enabled**(plugin:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_EditorInterface_method_is_plugin_enabled\>\`

Returns `true`{.docutils .literal} if the specified `plugin`{.docutils
.literal} is enabled. The plugin name is the same as its directory name.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Texture2D\<class_Texture2D\>\`\]
**make_mesh_previews**(meshes:
:ref:\`Array\<class_Array\>\`\[:ref:\`Mesh\<class_Mesh\>\`\],
preview_size: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_EditorInterface_method_make_mesh_previews\>\`

Returns mesh previews rendered at the given size as an
:ref:\`Array\<class_Array\>\` of :ref:\`Texture2D\<class_Texture2D\>\`s.

------------------------------------------------------------------------

\|void\| **mark_scene_as_unsaved**()
:ref:\`🔗\<class_EditorInterface_method_mark_scene_as_unsaved\>\`

Marks the current scene tab as unsaved.

------------------------------------------------------------------------

\|void\| **open_scene_from_path**(scene_filepath:
:ref:\`String\<class_String\>\`, set_inherited:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_EditorInterface_method_open_scene_from_path\>\`

Opens the scene at the given path. If `set_inherited`{.docutils
.literal} is `true`{.docutils .literal}, creates a new inherited scene.

------------------------------------------------------------------------

\|void\| **play_current_scene**()
:ref:\`🔗\<class_EditorInterface_method_play_current_scene\>\`

Plays the currently active scene.

------------------------------------------------------------------------

\|void\| **play_custom_scene**(scene_filepath:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorInterface_method_play_custom_scene\>\`

Plays the scene specified by its filepath.

------------------------------------------------------------------------

\|void\| **play_main_scene**()
:ref:\`🔗\<class_EditorInterface_method_play_main_scene\>\`

Plays the main scene.

------------------------------------------------------------------------

\|void\| **popup_create_dialog**(callback:
:ref:\`Callable\<class_Callable\>\`, base_type:
:ref:\`StringName\<class_StringName\>\` = \"\", current_type:
:ref:\`String\<class_String\>\` = \"\", dialog_title:
:ref:\`String\<class_String\>\` = \"\", type_blocklist:
:ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]
= \[\]) :ref:\`🔗\<class_EditorInterface_method_popup_create_dialog\>\`

**Experimental:** This method may be changed or removed in future
versions.

Pops up an editor dialog for creating an object.

The `callback`{.docutils .literal} must take a single argument of type
:ref:\`String\<class_String\>\`, which will contain the type name of the
selected object (or the script path of the type, if the type is created
from a script), or be an empty string if no item is selected.

The `base_type`{.docutils .literal} specifies the base type of objects
to display. For example, if you set this to \"Resource\", all types
derived from :ref:\`Resource\<class_Resource\>\` will display in the
create dialog.

The `current_type`{.docutils .literal} will be passed in the search box
of the create dialog, and the specified type can be immediately selected
when the dialog pops up. If the `current_type`{.docutils .literal} is
not derived from `base_type`{.docutils .literal}, there will be no
result of the type in the dialog.

The `dialog_title`{.docutils .literal} allows you to define a custom
title for the dialog. This is useful if you want to accurately hint the
usage of the dialog. If the `dialog_title`{.docutils .literal} is an
empty string, the dialog will use \"Create New \'Base Type\'\" as the
default title.

The `type_blocklist`{.docutils .literal} contains a list of type names,
and the types in the blocklist will be hidden from the create dialog.

**Note:** Trying to list the base type in the `type_blocklist`{.docutils
.literal} will hide all types derived from the base type from the create
dialog.

------------------------------------------------------------------------

\|void\| **popup_dialog**(dialog: :ref:\`Window\<class_Window\>\`, rect:
:ref:\`Rect2i\<class_Rect2i\>\` = Rect2i(0, 0, 0, 0))
:ref:\`🔗\<class_EditorInterface_method_popup_dialog\>\`

Pops up the `dialog`{.docutils .literal} in the editor UI with
:ref:\`Window.popup_exclusive()\<class_Window_method_popup_exclusive\>\`.
The dialog must have no current parent, otherwise the method fails.

See also
:ref:\`Window.set_unparent_when_invisible()\<class_Window_method_set_unparent_when_invisible\>\`.

------------------------------------------------------------------------

\|void\| **popup_dialog_centered**(dialog:
:ref:\`Window\<class_Window\>\`, minsize:
:ref:\`Vector2i\<class_Vector2i\>\` = Vector2i(0, 0))
:ref:\`🔗\<class_EditorInterface_method_popup_dialog_centered\>\`

Pops up the `dialog`{.docutils .literal} in the editor UI with
:ref:\`Window.popup_exclusive_centered()\<class_Window_method_popup_exclusive_centered\>\`.
The dialog must have no current parent, otherwise the method fails.

See also
:ref:\`Window.set_unparent_when_invisible()\<class_Window_method_set_unparent_when_invisible\>\`.

------------------------------------------------------------------------

\|void\| **popup_dialog_centered_clamped**(dialog:
:ref:\`Window\<class_Window\>\`, minsize:
:ref:\`Vector2i\<class_Vector2i\>\` = Vector2i(0, 0), fallback_ratio:
:ref:\`float\<class_float\>\` = 0.75)
:ref:\`🔗\<class_EditorInterface_method_popup_dialog_centered_clamped\>\`

Pops up the `dialog`{.docutils .literal} in the editor UI with
:ref:\`Window.popup_exclusive_centered_clamped()\<class_Window_method_popup_exclusive_centered_clamped\>\`.
The dialog must have no current parent, otherwise the method fails.

See also
:ref:\`Window.set_unparent_when_invisible()\<class_Window_method_set_unparent_when_invisible\>\`.

------------------------------------------------------------------------

\|void\| **popup_dialog_centered_ratio**(dialog:
:ref:\`Window\<class_Window\>\`, ratio: :ref:\`float\<class_float\>\` =
0.8)
:ref:\`🔗\<class_EditorInterface_method_popup_dialog_centered_ratio\>\`

Pops up the `dialog`{.docutils .literal} in the editor UI with
:ref:\`Window.popup_exclusive_centered_ratio()\<class_Window_method_popup_exclusive_centered_ratio\>\`.
The dialog must have no current parent, otherwise the method fails.

See also
:ref:\`Window.set_unparent_when_invisible()\<class_Window_method_set_unparent_when_invisible\>\`.

------------------------------------------------------------------------

\|void\| **popup_method_selector**(object:
:ref:\`Object\<class_Object\>\`, callback:
:ref:\`Callable\<class_Callable\>\`, current_value:
:ref:\`String\<class_String\>\` = \"\")
:ref:\`🔗\<class_EditorInterface_method_popup_method_selector\>\`

Pops up an editor dialog for selecting a method from `object`{.docutils
.literal}. The `callback`{.docutils .literal} must take a single
argument of type :ref:\`String\<class_String\>\` which will contain the
name of the selected method or be empty if the dialog is canceled. If
`current_value`{.docutils .literal} is provided, the method will be
selected automatically in the method list, if it exists.

------------------------------------------------------------------------

\|void\| **popup_node_selector**(callback:
:ref:\`Callable\<class_Callable\>\`, valid_types:
:ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]
= \[\], current_value: :ref:\`Node\<class_Node\>\` = null)
:ref:\`🔗\<class_EditorInterface_method_popup_node_selector\>\`

Pops up an editor dialog for selecting a :ref:\`Node\<class_Node\>\`
from the edited scene. The `callback`{.docutils .literal} must take a
single argument of type :ref:\`NodePath\<class_NodePath\>\`. It is
called on the selected :ref:\`NodePath\<class_NodePath\>\` or the empty
path `^""`{.docutils .literal} if the dialog is canceled. If
`valid_types`{.docutils .literal} is provided, the dialog will only show
Nodes that match one of the listed Node types. If
`current_value`{.docutils .literal} is provided, the Node will be
automatically selected in the tree, if it exists.

**Example:** Display the node selection dialog as soon as this node is
added to the tree for the first time:

``` literal-block

func _ready():
    if Engine.is_editor_hint():
        EditorInterface.popup_node_selector(_on_node_selected, ["Button"])

func _on_node_selected(node_path):
    if node_path.is_empty():
        print("node selection canceled")
    else:
        print("selected ", node_path)
```

------------------------------------------------------------------------

\|void\| **popup_property_selector**(object:
:ref:\`Object\<class_Object\>\`, callback:
:ref:\`Callable\<class_Callable\>\`, type_filter:
:ref:\`PackedInt32Array\<class_PackedInt32Array\>\` =
PackedInt32Array(), current_value: :ref:\`String\<class_String\>\` =
\"\")
:ref:\`🔗\<class_EditorInterface_method_popup_property_selector\>\`

Pops up an editor dialog for selecting properties from
`object`{.docutils .literal}. The `callback`{.docutils .literal} must
take a single argument of type :ref:\`NodePath\<class_NodePath\>\`. It
is called on the selected property path (see
:ref:\`NodePath.get_as_property_path()\<class_NodePath_method_get_as_property_path\>\`)
or the empty path `^""`{.docutils .literal} if the dialog is canceled.
If `type_filter`{.docutils .literal} is provided, the dialog will only
show properties that match one of the listed
:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\` values. If
`current_value`{.docutils .literal} is provided, the property will be
selected automatically in the property list, if it exists.

``` literal-block

func _ready():
    if Engine.is_editor_hint():
        EditorInterface.popup_property_selector(this, _on_property_selected, [TYPE_INT])

func _on_property_selected(property_path):
    if property_path.is_empty():
        print("property selection canceled")
    else:
        print("selected ", property_path)
```

------------------------------------------------------------------------

\|void\| **popup_quick_open**(callback:
:ref:\`Callable\<class_Callable\>\`, base_types:
:ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]
= \[\]) :ref:\`🔗\<class_EditorInterface_method_popup_quick_open\>\`

Pops up an editor dialog for quick selecting a resource file. The
`callback`{.docutils .literal} must take a single argument of type
:ref:\`String\<class_String\>\` which will contain the path of the
selected resource or be empty if the dialog is canceled. If
`base_types`{.docutils .literal} is provided, the dialog will only show
resources that match these types. Only types deriving from
:ref:\`Resource\<class_Resource\>\` are supported.

------------------------------------------------------------------------

\|void\| **reload_scene_from_path**(scene_filepath:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorInterface_method_reload_scene_from_path\>\`

Reloads the scene at the given path.

------------------------------------------------------------------------

\|void\| **restart_editor**(save: :ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_EditorInterface_method_restart_editor\>\`

Restarts the editor. This closes the editor and then opens the same
project. If `save`{.docutils .literal} is `true`{.docutils .literal},
the project will be saved before restarting.

------------------------------------------------------------------------

\|void\| **save_all_scenes**()
:ref:\`🔗\<class_EditorInterface_method_save_all_scenes\>\`

Saves all opened scenes in the editor.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **save_scene**()
:ref:\`🔗\<class_EditorInterface_method_save_scene\>\`

Saves the currently active scene. Returns either
:ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` or
:ref:\`@GlobalScope.ERR_CANT_CREATE\<class_@GlobalScope_constant_ERR_CANT_CREATE\>\`.

------------------------------------------------------------------------

\|void\| **save_scene_as**(path: :ref:\`String\<class_String\>\`,
with_preview: :ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_EditorInterface_method_save_scene_as\>\`

Saves the currently active scene as a file at `path`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **select_file**(file: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorInterface_method_select_file\>\`

Selects the file, with the path provided by `file`{.docutils .literal},
in the FileSystem dock.

------------------------------------------------------------------------

\|void\| **set_current_feature_profile**(profile_name:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorInterface_method_set_current_feature_profile\>\`

Selects and activates the specified feature profile with the given
`profile_name`{.docutils .literal}. Set `profile_name`{.docutils
.literal} to an empty string to reset to the default feature profile.

A feature profile can be created programmatically using the
:ref:\`EditorFeatureProfile\<class_EditorFeatureProfile\>\` class.

**Note:** The feature profile that gets activated must be located in the
`feature_profiles`{.docutils .literal} directory, as a file with the
`.profile`{.docutils .literal} extension. If a profile could not be
found, an error occurs. The editor configuration folder can be found by
using
:ref:\`EditorPaths.get_config_dir()\<class_EditorPaths_method_get_config_dir\>\`.

------------------------------------------------------------------------

\|void\| **set_main_screen_editor**(name:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorInterface_method_set_main_screen_editor\>\`

Sets the editor\'s current main screen to the one specified in
`name`{.docutils .literal}. `name`{.docutils .literal} must match the
title of the tab in question exactly (e.g. `2D`{.docutils .literal},
`3D`{.docutils .literal}, `Script`{.docutils .literal}, `Game`{.docutils
.literal}, or `AssetLib`{.docutils .literal} for default tabs).

------------------------------------------------------------------------

\|void\| **set_object_edited**(object: :ref:\`Object\<class_Object\>\`,
edited: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_EditorInterface_method_set_object_edited\>\`

If `edited`{.docutils .literal} is `true`{.docutils .literal}, the
object is marked as edited.

**Note:** This is primarily used by the editor for
:ref:\`Resource\<class_Resource\>\` based objects to track their
modified state. For example, any changes to an open scene, a resource in
the inspector, or an edited script will cause this method to be called
with `true`{.docutils .literal}. Saving the scene, script, or resource
resets the edited state by calling this method with `false`{.docutils
.literal}.

**Note:** Each call to this method increments the object\'s edited
version. This is used to track changes in the editor and to trigger when
thumbnails should be regenerated for resources.

------------------------------------------------------------------------

\|void\| **set_plugin_enabled**(plugin: :ref:\`String\<class_String\>\`,
enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_EditorInterface_method_set_plugin_enabled\>\`

Sets the enabled status of a plugin. The plugin name is the same as its
directory name.

------------------------------------------------------------------------

\|void\| **stop_playing_scene**()
:ref:\`🔗\<class_EditorInterface_method_stop_playing_scene\>\`

Stops the scene that is currently playing.
:::
::::::::
:::::::::
