:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#editorimportplugin .section}
[]{#class-editorimportplugin}

# EditorImportPlugin

**Inherits:** :ref:\`ResourceImporter\<class_ResourceImporter\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Registers a custom resource importer in the editor. Use the class to
parse any file and import it as a new resource type.

::: {#description .classref-introduction-group .section}
## Description

**EditorImportPlugin**s provide a way to extend the editor\'s resource
import functionality. Use them to import resources from custom files or
to provide alternatives to the editor\'s existing importers.

EditorImportPlugins work by associating with specific file extensions
and a resource type. See
:ref:\`_get_recognized_extensions()\<class_EditorImportPlugin_private_method__get_recognized_extensions\>\`
and
:ref:\`_get_resource_type()\<class_EditorImportPlugin_private_method__get_resource_type\>\`.
They may optionally specify some import presets that affect the import
process. EditorImportPlugins are responsible for creating the resources
and saving them in the `.godot/imported`{.docutils .literal} directory
(see
:ref:\`ProjectSettings.application/config/use_hidden_project_data_directory\<class_ProjectSettings_property_application/config/use_hidden_project_data_directory\>\`).

Below is an example EditorImportPlugin that imports a
:ref:\`Mesh\<class_Mesh\>\` from a file with the extension \".special\"
or \".spec\":

To use **EditorImportPlugin**, register it using the
:ref:\`EditorPlugin.add_import_plugin()\<class_EditorPlugin_method_add_import_plugin\>\`
method first.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Import plugins \<../tutorials/plugins/editor/import_plugins\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_can_import_threaded\<class_EditorImportPlugin_private_method__can_import_threaded\>\`() \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_get_format_version\<class_EditorImportPlugin_private_method__get_format_version\>\`() \|virtual\| \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`_get_import_options\<class_EditorImportPlugin_private_method__get_import_options\>\`(path: :ref:\`String\<class_String\>\`, preset_index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_get_import_order\<class_EditorImportPlugin_private_method__get_import_order\>\`() \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_importer_name\<class_EditorImportPlugin_private_method__get_importer_name\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_get_option_visibility\<class_EditorImportPlugin_private_method__get_option_visibility\>\`(path: :ref:\`String\<class_String\>\`, option_name: :ref:\`StringName\<class_StringName\>\`, options: :ref:\`Dictionary\<class_Dictionary\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_get_preset_count\<class_EditorImportPlugin_private_method__get_preset_count\>\`() \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_preset_name\<class_EditorImportPlugin_private_method__get_preset_name\>\`(preset_index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`float\<class_float\>\`                                              :ref:\`_get_priority\<class_EditorImportPlugin_private_method__get_priority\>\`() \|virtual\| \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`_get_recognized_extensions\<class_EditorImportPlugin_private_method__get_recognized_extensions\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_resource_type\<class_EditorImportPlugin_private_method__get_resource_type\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_save_extension\<class_EditorImportPlugin_private_method__get_save_extension\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_visible_name\<class_EditorImportPlugin_private_method__get_visible_name\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                 :ref:\`_import\<class_EditorImportPlugin_private_method__import\>\`(source_file: :ref:\`String\<class_String\>\`, save_path: :ref:\`String\<class_String\>\`, options: :ref:\`Dictionary\<class_Dictionary\>\`, platform_variants: :ref:\`Array\<class_Array\>\`\[:ref:\`String\<class_String\>\`\], gen_files: :ref:\`Array\<class_Array\>\`\[:ref:\`String\<class_String\>\`\]) \|virtual\| \|required\| \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                 :ref:\`append_import_external_resource\<class_EditorImportPlugin_method_append_import_external_resource\>\`(path: :ref:\`String\<class_String\>\`, custom_options: :ref:\`Dictionary\<class_Dictionary\>\` = {}, custom_importer: :ref:\`String\<class_String\>\` = \"\", generator_parameters: :ref:\`Variant\<class_Variant\>\` = null)
  -------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **_can_import_threaded**() \|virtual\|
\|const\|
:ref:\`🔗\<class_EditorImportPlugin_private_method__can_import_threaded\>\`

Tells whether this importer can be run in parallel on threads, or, on
the contrary, it\'s only safe for the editor to call it from the main
thread, for one file at a time.

If this importer\'s implementation is thread-safe and can be run in
parallel, override this with `true`{.docutils .literal} to optimize for
concurrency.

If not overridden, returns `false`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_format_version**() \|virtual\|
\|const\|
:ref:\`🔗\<class_EditorImportPlugin_private_method__get_format_version\>\`

Gets the format version of this importer. Increment this version when
making incompatible changes to the format of the imported resources.

If not overridden, the format version is `0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**_get_import_options**(path: :ref:\`String\<class_String\>\`,
preset_index: :ref:\`int\<class_int\>\`) \|virtual\| \|required\|
\|const\|
:ref:\`🔗\<class_EditorImportPlugin_private_method__get_import_options\>\`

Gets the options and default values for the preset at this index.
Returns an Array of Dictionaries with the following keys:
`name`{.docutils .literal}, `default_value`{.docutils .literal},
`property_hint`{.docutils .literal} (optional), `hint_string`{.docutils
.literal} (optional), `usage`{.docutils .literal} (optional).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_import_order**() \|virtual\| \|const\|
:ref:\`🔗\<class_EditorImportPlugin_private_method__get_import_order\>\`

Gets the order of this importer to be run when importing resources.
Importers with *lower* import orders will be called first, and higher
values will be called later. Use this to ensure the importer runs after
the dependencies are already imported. The default import order is
`0`{.docutils .literal} unless overridden by a specific importer. See
:ref:\`ImportOrder\<enum_ResourceImporter_ImportOrder\>\` for some
predefined values.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_importer_name**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_EditorImportPlugin_private_method__get_importer_name\>\`

Gets the unique name of the importer.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_get_option_visibility**(path:
:ref:\`String\<class_String\>\`, option_name:
:ref:\`StringName\<class_StringName\>\`, options:
:ref:\`Dictionary\<class_Dictionary\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorImportPlugin_private_method__get_option_visibility\>\`

Gets whether the import option specified by `option_name`{.docutils
.literal} should be visible in the Import dock. The default
implementation always returns `true`{.docutils .literal}, making all
options visible. This is mainly useful for hiding options that depend on
others if one of them is disabled.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_preset_count**() \|virtual\| \|const\|
:ref:\`🔗\<class_EditorImportPlugin_private_method__get_preset_count\>\`

Gets the number of initial presets defined by the plugin. Use
:ref:\`_get_import_options()\<class_EditorImportPlugin_private_method__get_import_options\>\`
to get the default options for the preset and
:ref:\`_get_preset_name()\<class_EditorImportPlugin_private_method__get_preset_name\>\`
to get the name of the preset.

By default, there are no presets.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_preset_name**(preset_index:
:ref:\`int\<class_int\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_EditorImportPlugin_private_method__get_preset_name\>\`

Gets the name of the options preset at this index.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **_get_priority**() \|virtual\| \|const\|
:ref:\`🔗\<class_EditorImportPlugin_private_method__get_priority\>\`

Gets the priority of this plugin for the recognized extension. Higher
priority plugins will be preferred. The default priority is
`1.0`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_get_recognized_extensions**() \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_EditorImportPlugin_private_method__get_recognized_extensions\>\`

Gets the list of file extensions to associate with this loader
(case-insensitive). e.g. `["obj"]`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_resource_type**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_EditorImportPlugin_private_method__get_resource_type\>\`

Gets the Godot resource type associated with this loader. e.g.
`"Mesh"`{.docutils .literal} or `"Animation"`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_save_extension**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_EditorImportPlugin_private_method__get_save_extension\>\`

Gets the extension used to save this resource in the
`.godot/imported`{.docutils .literal} directory (see
:ref:\`ProjectSettings.application/config/use_hidden_project_data_directory\<class_ProjectSettings_property_application/config/use_hidden_project_data_directory\>\`).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_visible_name**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_EditorImportPlugin_private_method__get_visible_name\>\`

Gets the name to display in the import window. You should choose this
name as a continuation to \"Import as\", e.g. \"Import as Special
Mesh\".

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **_import**(source_file:
:ref:\`String\<class_String\>\`, save_path:
:ref:\`String\<class_String\>\`, options:
:ref:\`Dictionary\<class_Dictionary\>\`, platform_variants:
:ref:\`Array\<class_Array\>\`\[:ref:\`String\<class_String\>\`\],
gen_files:
:ref:\`Array\<class_Array\>\`\[:ref:\`String\<class_String\>\`\])
\|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_EditorImportPlugin_private_method__import\>\`

Imports `source_file`{.docutils .literal} with the import
`options`{.docutils .literal} specified. Should return
:ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` if the
import is successful, other values indicate failure.

The imported resource is expected to be saved to
`save_path + "." + _get_save_extension()`{.docutils .literal}. If a
different variant is preferred for a :doc:\`feature tag
\<../tutorials/export/feature_tags\>\`, save the variant to
`save_path + "." + tag + "." + _get_save_extension()`{.docutils
.literal} and add the feature tag to `platform_variants`{.docutils
.literal}.

If additional resource files are generated in the resource filesystem
([`res://`{.docutils .literal}](.pre)), add their full path to
`gen_files`{.docutils .literal} so that the editor knows they depend on
`source_file`{.docutils .literal}.

This method must be overridden to do the actual importing work. See this
class\' description for an example of overriding this method.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**append_import_external_resource**(path:
:ref:\`String\<class_String\>\`, custom_options:
:ref:\`Dictionary\<class_Dictionary\>\` = {}, custom_importer:
:ref:\`String\<class_String\>\` = \"\", generator_parameters:
:ref:\`Variant\<class_Variant\>\` = null)
:ref:\`🔗\<class_EditorImportPlugin_method_append_import_external_resource\>\`

This function can only be called during the
:ref:\`_import()\<class_EditorImportPlugin_private_method__import\>\`
callback and it allows manually importing resources from it. This is
useful when the imported file generates external resources that require
importing (as example, images). Custom parameters for the \".import\"
file can be passed via the `custom_options`{.docutils .literal}.
Additionally, in cases where multiple importers can handle a file, the
`custom_importer`{.docutils .literal} can be specified to force a
specific one. This function performs a resource import and returns
immediately with a success or error code.
`generator_parameters`{.docutils .literal} defines optional extra
metadata which will be stored as `generator_parameters`{.docutils
.literal} in the `remap`{.docutils .literal} section of the
`.import`{.docutils .literal} file, for example to store a md5 hash of
the source data.
:::
:::::::
::::::::
