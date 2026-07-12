:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#editorfeatureprofile .section}
[]{#class-editorfeatureprofile}

# EditorFeatureProfile

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

An editor feature profile which can be used to disable specific
features.

::: {#description .classref-introduction-group .section}
## Description

An editor feature profile can be used to disable specific features of
the Godot editor. When disabled, the features won\'t appear in the
editor, which makes the editor less cluttered. This is useful in
education settings to reduce confusion or when working in a team. For
example, artists and level designers could use a feature profile that
disables the script editor to avoid accidentally making changes to files
they aren\'t supposed to edit.

To manage editor feature profiles visually, use **Editor \> Manage
Feature Profiles\...** at the top of the editor window.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`String\<class_String\>\`              :ref:\`get_feature_name\<class_EditorFeatureProfile_method_get_feature_name\>\`(feature: :ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\`)
  :ref:\`bool\<class_bool\>\`                  :ref:\`is_class_disabled\<class_EditorFeatureProfile_method_is_class_disabled\>\`(class_name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                  :ref:\`is_class_editor_disabled\<class_EditorFeatureProfile_method_is_class_editor_disabled\>\`(class_name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                  :ref:\`is_class_property_disabled\<class_EditorFeatureProfile_method_is_class_property_disabled\>\`(class_name: :ref:\`StringName\<class_StringName\>\`, property: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                  :ref:\`is_feature_disabled\<class_EditorFeatureProfile_method_is_feature_disabled\>\`(feature: :ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\`) \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`load_from_file\<class_EditorFeatureProfile_method_load_from_file\>\`(path: :ref:\`String\<class_String\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`save_to_file\<class_EditorFeatureProfile_method_save_to_file\>\`(path: :ref:\`String\<class_String\>\`)
  \|void\|                                     :ref:\`set_disable_class\<class_EditorFeatureProfile_method_set_disable_class\>\`(class_name: :ref:\`StringName\<class_StringName\>\`, disable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                     :ref:\`set_disable_class_editor\<class_EditorFeatureProfile_method_set_disable_class_editor\>\`(class_name: :ref:\`StringName\<class_StringName\>\`, disable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                     :ref:\`set_disable_class_property\<class_EditorFeatureProfile_method_set_disable_class_property\>\`(class_name: :ref:\`StringName\<class_StringName\>\`, property: :ref:\`StringName\<class_StringName\>\`, disable: :ref:\`bool\<class_bool\>\`)
  \|void\|                                     :ref:\`set_disable_feature\<class_EditorFeatureProfile_method_set_disable_feature\>\`(feature: :ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\`, disable: :ref:\`bool\<class_bool\>\`)
  -------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Feature**: :ref:\`🔗\<enum_EditorFeatureProfile_Feature\>\`

:ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\` **FEATURE_3D** =
`0`{.docutils .literal}

The 3D editor. If this feature is disabled, the 3D editor won\'t display
but 3D nodes will still display in the Create New Node dialog.

:ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\` **FEATURE_SCRIPT**
= `1`{.docutils .literal}

The Script tab, which contains the script editor and class reference
browser. If this feature is disabled, the Script tab won\'t display.

:ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\`
**FEATURE_ASSET_LIB** = `2`{.docutils .literal}

The AssetLib tab. If this feature is disabled, the AssetLib tab won\'t
display.

:ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\`
**FEATURE_SCENE_TREE** = `3`{.docutils .literal}

Scene tree editing. If this feature is disabled, the Scene tree dock
will still be visible but will be read-only.

:ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\`
**FEATURE_NODE_DOCK** = `4`{.docutils .literal}

**Deprecated:** Replaced by the Signals and Groups docks.

The Node dock. If this feature is disabled, signals and groups won\'t be
visible and modifiable from the editor.

:ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\`
**FEATURE_FILESYSTEM_DOCK** = `5`{.docutils .literal}

The FileSystem dock. If this feature is disabled, the FileSystem dock
won\'t be visible.

:ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\`
**FEATURE_IMPORT_DOCK** = `6`{.docutils .literal}

The Import dock. If this feature is disabled, the Import dock won\'t be
visible.

:ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\`
**FEATURE_HISTORY_DOCK** = `7`{.docutils .literal}

The History dock. If this feature is disabled, the History dock won\'t
be visible.

:ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\` **FEATURE_GAME** =
`8`{.docutils .literal}

The Game tab, which allows embedding the game window and selecting nodes
by clicking inside of it. If this feature is disabled, the Game tab
won\'t display.

:ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\`
**FEATURE_SIGNALS_DOCK** = `9`{.docutils .literal}

The Signals dock. If this feature is disabled, signals won\'t be visible
and modifiable from the editor.

:ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\`
**FEATURE_GROUPS_DOCK** = `10`{.docutils .literal}

The Groups dock. If this feature is disabled, groups won\'t be visible
and modifiable from the editor.

:ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\` **FEATURE_MAX** =
`11`{.docutils .literal}

Represents the size of the
:ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\` enum.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`String\<class_String\>\` **get_feature_name**(feature:
:ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\`)
:ref:\`🔗\<class_EditorFeatureProfile_method_get_feature_name\>\`

Returns the specified `feature`{.docutils .literal}\'s human-readable
name.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_class_disabled**(class_name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_EditorFeatureProfile_method_is_class_disabled\>\`

Returns `true`{.docutils .literal} if the class specified by
`class_name`{.docutils .literal} is disabled. When disabled, the class
won\'t appear in the Create New Node dialog.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_class_editor_disabled**(class_name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_EditorFeatureProfile_method_is_class_editor_disabled\>\`

Returns `true`{.docutils .literal} if editing for the class specified by
`class_name`{.docutils .literal} is disabled. When disabled, the class
will still appear in the Create New Node dialog but the Inspector will
be read-only when selecting a node that extends the class.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_class_property_disabled**(class_name:
:ref:\`StringName\<class_StringName\>\`, property:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_EditorFeatureProfile_method_is_class_property_disabled\>\`

Returns `true`{.docutils .literal} if `property`{.docutils .literal} is
disabled in the class specified by `class_name`{.docutils .literal}.
When a property is disabled, it won\'t appear in the Inspector when
selecting a node that extends the class specified by
`class_name`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_feature_disabled**(feature:
:ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\`) \|const\|
:ref:\`🔗\<class_EditorFeatureProfile_method_is_feature_disabled\>\`

Returns `true`{.docutils .literal} if the `feature`{.docutils .literal}
is disabled. When a feature is disabled, it will disappear from the
editor entirely.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **load_from_file**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorFeatureProfile_method_load_from_file\>\`

Loads an editor feature profile from a file. The file must follow the
JSON format obtained by using the feature profile manager\'s **Export**
button or the
:ref:\`save_to_file()\<class_EditorFeatureProfile_method_save_to_file\>\`
method.

**Note:** Feature profiles created via the user interface are loaded
from the `feature_profiles`{.docutils .literal} directory, as a file
with the `.profile`{.docutils .literal} extension. The editor
configuration folder can be found by using
:ref:\`EditorPaths.get_config_dir()\<class_EditorPaths_method_get_config_dir\>\`.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **save_to_file**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorFeatureProfile_method_save_to_file\>\`

Saves the editor feature profile to a file in JSON format. It can then
be imported using the feature profile manager\'s **Import** button or
the
:ref:\`load_from_file()\<class_EditorFeatureProfile_method_load_from_file\>\`
method.

**Note:** Feature profiles created via the user interface are saved in
the `feature_profiles`{.docutils .literal} directory, as a file with the
`.profile`{.docutils .literal} extension. The editor configuration
folder can be found by using
:ref:\`EditorPaths.get_config_dir()\<class_EditorPaths_method_get_config_dir\>\`.

------------------------------------------------------------------------

\|void\| **set_disable_class**(class_name:
:ref:\`StringName\<class_StringName\>\`, disable:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_EditorFeatureProfile_method_set_disable_class\>\`

If `disable`{.docutils .literal} is `true`{.docutils .literal}, disables
the class specified by `class_name`{.docutils .literal}. When disabled,
the class won\'t appear in the Create New Node dialog.

------------------------------------------------------------------------

\|void\| **set_disable_class_editor**(class_name:
:ref:\`StringName\<class_StringName\>\`, disable:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_EditorFeatureProfile_method_set_disable_class_editor\>\`

If `disable`{.docutils .literal} is `true`{.docutils .literal}, disables
editing for the class specified by `class_name`{.docutils .literal}.
When disabled, the class will still appear in the Create New Node dialog
but the Inspector will be read-only when selecting a node that extends
the class.

------------------------------------------------------------------------

\|void\| **set_disable_class_property**(class_name:
:ref:\`StringName\<class_StringName\>\`, property:
:ref:\`StringName\<class_StringName\>\`, disable:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_EditorFeatureProfile_method_set_disable_class_property\>\`

If `disable`{.docutils .literal} is `true`{.docutils .literal}, disables
editing for `property`{.docutils .literal} in the class specified by
`class_name`{.docutils .literal}. When a property is disabled, it won\'t
appear in the Inspector when selecting a node that extends the class
specified by `class_name`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_disable_feature**(feature:
:ref:\`Feature\<enum_EditorFeatureProfile_Feature\>\`, disable:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_EditorFeatureProfile_method_set_disable_feature\>\`

If `disable`{.docutils .literal} is `true`{.docutils .literal}, disables
the editor feature specified in `feature`{.docutils .literal}. When a
feature is disabled, it will disappear from the editor entirely.
:::
:::::::
::::::::
