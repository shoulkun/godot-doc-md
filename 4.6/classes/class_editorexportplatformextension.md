::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#editorexportplatformextension .section}
[]{#class-editorexportplatformextension}

# EditorExportPlatformExtension

**Inherits:**
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Base class for custom
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`
implementations (plugins).

::: {#description .classref-introduction-group .section}
## Description

External :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`
implementations should inherit from this class.

To use :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`,
register it using the
:ref:\`EditorPlugin.add_export_platform()\<class_EditorPlugin_method_add_export_platform\>\`
method first.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_can_export\<class_EditorExportPlatformExtension_private_method__can_export\>\`(preset: :ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, debug: :ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
  \|void\|                                                                   :ref:\`_cleanup\<class_EditorExportPlatformExtension_private_method__cleanup\>\`() \|virtual\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                 :ref:\`_export_pack\<class_EditorExportPlatformExtension_private_method__export_pack\>\`(preset: :ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, debug: :ref:\`bool\<class_bool\>\`, path: :ref:\`String\<class_String\>\`, flags: \|bitfield\|\[:ref:\`DebugFlags\<enum_EditorExportPlatform_DebugFlags\>\`\]) \|virtual\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                 :ref:\`_export_pack_patch\<class_EditorExportPlatformExtension_private_method__export_pack_patch\>\`(preset: :ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, debug: :ref:\`bool\<class_bool\>\`, path: :ref:\`String\<class_String\>\`, patches: :ref:\`PackedStringArray\<class_PackedStringArray\>\`, flags: \|bitfield\|\[:ref:\`DebugFlags\<enum_EditorExportPlatform_DebugFlags\>\`\]) \|virtual\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                 :ref:\`_export_project\<class_EditorExportPlatformExtension_private_method__export_project\>\`(preset: :ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, debug: :ref:\`bool\<class_bool\>\`, path: :ref:\`String\<class_String\>\`, flags: \|bitfield\|\[:ref:\`DebugFlags\<enum_EditorExportPlatform_DebugFlags\>\`\]) \|virtual\| \|required\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                 :ref:\`_export_zip\<class_EditorExportPlatformExtension_private_method__export_zip\>\`(preset: :ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, debug: :ref:\`bool\<class_bool\>\`, path: :ref:\`String\<class_String\>\`, flags: \|bitfield\|\[:ref:\`DebugFlags\<enum_EditorExportPlatform_DebugFlags\>\`\]) \|virtual\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                 :ref:\`_export_zip_patch\<class_EditorExportPlatformExtension_private_method__export_zip_patch\>\`(preset: :ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, debug: :ref:\`bool\<class_bool\>\`, path: :ref:\`String\<class_String\>\`, patches: :ref:\`PackedStringArray\<class_PackedStringArray\>\`, flags: \|bitfield\|\[:ref:\`DebugFlags\<enum_EditorExportPlatform_DebugFlags\>\`\]) \|virtual\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`_get_binary_extensions\<class_EditorExportPlatformExtension_private_method__get_binary_extensions\>\`(preset: :ref:\`EditorExportPreset\<class_EditorExportPreset\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_debug_protocol\<class_EditorExportPlatformExtension_private_method__get_debug_protocol\>\`() \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_device_architecture\<class_EditorExportPlatformExtension_private_method__get_device_architecture\>\`(device: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_get_export_option_visibility\<class_EditorExportPlatformExtension_private_method__get_export_option_visibility\>\`(preset: :ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, option: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_export_option_warning\<class_EditorExportPlatformExtension_private_method__get_export_option_warning\>\`(preset: :ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, option: :ref:\`StringName\<class_StringName\>\`) \|virtual\| \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`_get_export_options\<class_EditorExportPlatformExtension_private_method__get_export_options\>\`() \|virtual\| \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`                                      :ref:\`_get_logo\<class_EditorExportPlatformExtension_private_method__get_logo\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_name\<class_EditorExportPlatformExtension_private_method__get_name\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`                                      :ref:\`_get_option_icon\<class_EditorExportPlatformExtension_private_method__get_option_icon\>\`(device: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_option_label\<class_EditorExportPlatformExtension_private_method__get_option_label\>\`(device: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_option_tooltip\<class_EditorExportPlatformExtension_private_method__get_option_tooltip\>\`(device: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_get_options_count\<class_EditorExportPlatformExtension_private_method__get_options_count\>\`() \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_options_tooltip\<class_EditorExportPlatformExtension_private_method__get_options_tooltip\>\`() \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_os_name\<class_EditorExportPlatformExtension_private_method__get_os_name\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`_get_platform_features\<class_EditorExportPlatformExtension_private_method__get_platform_features\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`_get_preset_features\<class_EditorExportPlatformExtension_private_method__get_preset_features\>\`(preset: :ref:\`EditorExportPreset\<class_EditorExportPreset\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`Texture2D\<class_Texture2D\>\`                                      :ref:\`_get_run_icon\<class_EditorExportPlatformExtension_private_method__get_run_icon\>\`() \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_has_valid_export_configuration\<class_EditorExportPlatformExtension_private_method__has_valid_export_configuration\>\`(preset: :ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, debug: :ref:\`bool\<class_bool\>\`) \|virtual\| \|required\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_has_valid_project_configuration\<class_EditorExportPlatformExtension_private_method__has_valid_project_configuration\>\`(preset: :ref:\`EditorExportPreset\<class_EditorExportPreset\>\`) \|virtual\| \|required\| \|const\|
  \|void\|                                                                   :ref:\`_initialize\<class_EditorExportPlatformExtension_private_method__initialize\>\`() \|virtual\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_is_executable\<class_EditorExportPlatformExtension_private_method__is_executable\>\`(path: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_poll_export\<class_EditorExportPlatformExtension_private_method__poll_export\>\`() \|virtual\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                                 :ref:\`_run\<class_EditorExportPlatformExtension_private_method__run\>\`(preset: :ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, device: :ref:\`int\<class_int\>\`, debug_flags: \|bitfield\|\[:ref:\`DebugFlags\<enum_EditorExportPlatform_DebugFlags\>\`\]) \|virtual\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_should_update_export_options\<class_EditorExportPlatformExtension_private_method__should_update_export_options\>\`() \|virtual\|
  :ref:\`String\<class_String\>\`                                            :ref:\`get_config_error\<class_EditorExportPlatformExtension_method_get_config_error\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`get_config_missing_templates\<class_EditorExportPlatformExtension_method_get_config_missing_templates\>\`() \|const\|
  \|void\|                                                                   :ref:\`set_config_error\<class_EditorExportPlatformExtension_method_set_config_error\>\`(error_text: :ref:\`String\<class_String\>\`) \|const\|
  \|void\|                                                                   :ref:\`set_config_missing_templates\<class_EditorExportPlatformExtension_method_set_config_missing_templates\>\`(missing_templates: :ref:\`bool\<class_bool\>\`) \|const\|
  -------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **_can_export**(preset:
:ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, debug:
:ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__can_export\>\`

Returns `true`{.docutils .literal} if the specified `preset`{.docutils
.literal} is valid and can be exported. Use
:ref:\`set_config_error()\<class_EditorExportPlatformExtension_method_set_config_error\>\`
and
:ref:\`set_config_missing_templates()\<class_EditorExportPlatformExtension_method_set_config_missing_templates\>\`
to set error details.

Usual implementations call
:ref:\`_has_valid_export_configuration()\<class_EditorExportPlatformExtension_private_method__has_valid_export_configuration\>\`
and
:ref:\`_has_valid_project_configuration()\<class_EditorExportPlatformExtension_private_method__has_valid_project_configuration\>\`
to determine if exporting is possible.

------------------------------------------------------------------------

\|void\| **_cleanup**() \|virtual\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__cleanup\>\`

Called by the editor before platform is unregistered.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **_export_pack**(preset:
:ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, debug:
:ref:\`bool\<class_bool\>\`, path: :ref:\`String\<class_String\>\`,
flags:
\|bitfield\|\[:ref:\`DebugFlags\<enum_EditorExportPlatform_DebugFlags\>\`\])
\|virtual\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__export_pack\>\`

Creates a PCK archive at `path`{.docutils .literal} for the specified
`preset`{.docutils .literal}.

This method is called when \"Export PCK/ZIP\" button is pressed in the
export dialog, with \"Export as Patch\" disabled, and PCK is selected as
a file type.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**_export_pack_patch**(preset:
:ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, debug:
:ref:\`bool\<class_bool\>\`, path: :ref:\`String\<class_String\>\`,
patches: :ref:\`PackedStringArray\<class_PackedStringArray\>\`, flags:
\|bitfield\|\[:ref:\`DebugFlags\<enum_EditorExportPlatform_DebugFlags\>\`\])
\|virtual\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__export_pack_patch\>\`

Creates a patch PCK archive at `path`{.docutils .literal} for the
specified `preset`{.docutils .literal}, containing only the files that
have changed since the last patch.

This method is called when \"Export PCK/ZIP\" button is pressed in the
export dialog, with \"Export as Patch\" enabled, and PCK is selected as
a file type.

**Note:** The patches provided in `patches`{.docutils .literal} have
already been loaded when this method is called and are merely provided
as context. When empty the patches defined in the export preset have
been loaded instead.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **_export_project**(preset:
:ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, debug:
:ref:\`bool\<class_bool\>\`, path: :ref:\`String\<class_String\>\`,
flags:
\|bitfield\|\[:ref:\`DebugFlags\<enum_EditorExportPlatform_DebugFlags\>\`\])
\|virtual\| \|required\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__export_project\>\`

Creates a full project at `path`{.docutils .literal} for the specified
`preset`{.docutils .literal}.

This method is called when \"Export\" button is pressed in the export
dialog.

This method implementation can call
:ref:\`EditorExportPlatform.save_pack()\<class_EditorExportPlatform_method_save_pack\>\`
or
:ref:\`EditorExportPlatform.save_zip()\<class_EditorExportPlatform_method_save_zip\>\`
to use default PCK/ZIP export process, or calls
:ref:\`EditorExportPlatform.export_project_files()\<class_EditorExportPlatform_method_export_project_files\>\`
and implement custom callback for processing each exported file.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **_export_zip**(preset:
:ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, debug:
:ref:\`bool\<class_bool\>\`, path: :ref:\`String\<class_String\>\`,
flags:
\|bitfield\|\[:ref:\`DebugFlags\<enum_EditorExportPlatform_DebugFlags\>\`\])
\|virtual\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__export_zip\>\`

Create a ZIP archive at `path`{.docutils .literal} for the specified
`preset`{.docutils .literal}.

This method is called when \"Export PCK/ZIP\" button is pressed in the
export dialog, with \"Export as Patch\" disabled, and ZIP is selected as
a file type.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**_export_zip_patch**(preset:
:ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, debug:
:ref:\`bool\<class_bool\>\`, path: :ref:\`String\<class_String\>\`,
patches: :ref:\`PackedStringArray\<class_PackedStringArray\>\`, flags:
\|bitfield\|\[:ref:\`DebugFlags\<enum_EditorExportPlatform_DebugFlags\>\`\])
\|virtual\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__export_zip_patch\>\`

Create a ZIP archive at `path`{.docutils .literal} for the specified
`preset`{.docutils .literal}, containing only the files that have
changed since the last patch.

This method is called when \"Export PCK/ZIP\" button is pressed in the
export dialog, with \"Export as Patch\" enabled, and ZIP is selected as
a file type.

**Note:** The patches provided in `patches`{.docutils .literal} have
already been loaded when this method is called and are merely provided
as context. When empty the patches defined in the export preset have
been loaded instead.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_get_binary_extensions**(preset:
:ref:\`EditorExportPreset\<class_EditorExportPreset\>\`) \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__get_binary_extensions\>\`

Returns array of supported binary extensions for the full project
export.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_debug_protocol**() \|virtual\|
\|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__get_debug_protocol\>\`

Returns protocol used for remote debugging. Default implementation
return [`tcp://`{.docutils .literal}](.pre).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_device_architecture**(device:
:ref:\`int\<class_int\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__get_device_architecture\>\`

Returns device architecture for one-click deploy.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_get_export_option_visibility**(preset:
:ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, option:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__get_export_option_visibility\>\`

Validates `option`{.docutils .literal} and returns visibility for the
specified `preset`{.docutils .literal}. Default implementation return
`true`{.docutils .literal} for all options.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_export_option_warning**(preset:
:ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, option:
:ref:\`StringName\<class_StringName\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__get_export_option_warning\>\`

Validates `option`{.docutils .literal} and returns warning message for
the specified `preset`{.docutils .literal}. Default implementation
return empty string for all options.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**_get_export_options**() \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__get_export_options\>\`

Returns a property list, as an :ref:\`Array\<class_Array\>\` of
dictionaries. Each :ref:\`Dictionary\<class_Dictionary\>\` must at least
contain the `name: StringName`{.docutils .literal} and
`type: Variant.Type`{.docutils .literal} entries.

Additionally, the following keys are supported:

- `hint: PropertyHint`{.docutils .literal}
- `hint_string: String`{.docutils .literal}
- `usage: PropertyUsageFlags`{.docutils .literal}
- `class_name: StringName`{.docutils .literal}
- `default_value: Variant`{.docutils .literal}, default value of the
  property.
- `update_visibility: bool`{.docutils .literal}, if set to
  `true`{.docutils .literal},
  :ref:\`_get_export_option_visibility()\<class_EditorExportPlatformExtension_private_method__get_export_option_visibility\>\`
  is called for each property when this property is changed.
- `required: bool`{.docutils .literal}, if set to `true`{.docutils
  .literal}, this property warnings are critical, and should be resolved
  to make export possible. This value is a hint for the
  :ref:\`_has_valid_export_configuration()\<class_EditorExportPlatformExtension_private_method__has_valid_export_configuration\>\`
  implementation, and not used by the engine directly.

See also
:ref:\`Object._get_property_list()\<class_Object_private_method__get_property_list\>\`.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **_get_logo**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__get_logo\>\`

Returns the platform logo displayed in the export dialog. The logo
should be 32×32 pixels, adjusted for the current editor scale (see
:ref:\`EditorInterface.get_editor_scale()\<class_EditorInterface_method_get_editor_scale\>\`).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_name**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__get_name\>\`

Returns export platform name.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **_get_option_icon**(device:
:ref:\`int\<class_int\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__get_option_icon\>\`

Returns the item icon for the specified `device`{.docutils .literal} in
the one-click deploy menu. The icon should be 16×16 pixels, adjusted for
the current editor scale (see
:ref:\`EditorInterface.get_editor_scale()\<class_EditorInterface_method_get_editor_scale\>\`).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_option_label**(device:
:ref:\`int\<class_int\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__get_option_label\>\`

Returns one-click deploy menu item label for the specified
`device`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_option_tooltip**(device:
:ref:\`int\<class_int\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__get_option_tooltip\>\`

Returns one-click deploy menu item tooltip for the specified
`device`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_options_count**() \|virtual\|
\|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__get_options_count\>\`

Returns the number of devices (or other options) available in the
one-click deploy menu.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_options_tooltip**() \|virtual\|
\|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__get_options_tooltip\>\`

Returns tooltip of the one-click deploy menu button.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_os_name**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__get_os_name\>\`

Returns target OS name.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_get_platform_features**() \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__get_platform_features\>\`

Returns array of platform specific features.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_get_preset_features**(preset:
:ref:\`EditorExportPreset\<class_EditorExportPreset\>\`) \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__get_preset_features\>\`

Returns array of platform specific features for the specified
`preset`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Texture2D\<class_Texture2D\>\` **_get_run_icon**() \|virtual\|
\|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__get_run_icon\>\`

Returns the icon of the one-click deploy menu button. The icon should be
16×16 pixels, adjusted for the current editor scale (see
:ref:\`EditorInterface.get_editor_scale()\<class_EditorInterface_method_get_editor_scale\>\`).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_has_valid_export_configuration**(preset:
:ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, debug:
:ref:\`bool\<class_bool\>\`) \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__has_valid_export_configuration\>\`

Returns `true`{.docutils .literal} if export configuration is valid.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**_has_valid_project_configuration**(preset:
:ref:\`EditorExportPreset\<class_EditorExportPreset\>\`) \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__has_valid_project_configuration\>\`

Returns `true`{.docutils .literal} if project configuration is valid.

------------------------------------------------------------------------

\|void\| **_initialize**() \|virtual\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__initialize\>\`

Initializes the plugin. Called by the editor when platform is
registered.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_is_executable**(path:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__is_executable\>\`

Returns `true`{.docutils .literal} if specified file is a valid
executable (native executable or script) for the target platform.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_poll_export**() \|virtual\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__poll_export\>\`

Returns `true`{.docutils .literal} if one-click deploy options are
changed and editor interface should be updated.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **_run**(preset:
:ref:\`EditorExportPreset\<class_EditorExportPreset\>\`, device:
:ref:\`int\<class_int\>\`, debug_flags:
\|bitfield\|\[:ref:\`DebugFlags\<enum_EditorExportPlatform_DebugFlags\>\`\])
\|virtual\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__run\>\`

This method is called when `device`{.docutils .literal} one-click deploy
menu option is selected.

Implementation should export project to a temporary location, upload and
run it on the specific `device`{.docutils .literal}, or perform another
action associated with the menu item.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_should_update_export_options**()
\|virtual\|
:ref:\`🔗\<class_EditorExportPlatformExtension_private_method__should_update_export_options\>\`

Returns `true`{.docutils .literal} if export options list is changed and
presets should be updated.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_config_error**() \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_method_get_config_error\>\`

Returns current configuration error message text. This method should be
called only from the
:ref:\`_can_export()\<class_EditorExportPlatformExtension_private_method__can_export\>\`,
:ref:\`_has_valid_export_configuration()\<class_EditorExportPlatformExtension_private_method__has_valid_export_configuration\>\`,
or
:ref:\`_has_valid_project_configuration()\<class_EditorExportPlatformExtension_private_method__has_valid_project_configuration\>\`
implementations.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_config_missing_templates**() \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_method_get_config_missing_templates\>\`

Returns `true`{.docutils .literal} is export templates are missing from
the current configuration. This method should be called only from the
:ref:\`_can_export()\<class_EditorExportPlatformExtension_private_method__can_export\>\`,
:ref:\`_has_valid_export_configuration()\<class_EditorExportPlatformExtension_private_method__has_valid_export_configuration\>\`,
or
:ref:\`_has_valid_project_configuration()\<class_EditorExportPlatformExtension_private_method__has_valid_project_configuration\>\`
implementations.

------------------------------------------------------------------------

\|void\| **set_config_error**(error_text:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_method_set_config_error\>\`

Sets current configuration error message text. This method should be
called only from the
:ref:\`_can_export()\<class_EditorExportPlatformExtension_private_method__can_export\>\`,
:ref:\`_has_valid_export_configuration()\<class_EditorExportPlatformExtension_private_method__has_valid_export_configuration\>\`,
or
:ref:\`_has_valid_project_configuration()\<class_EditorExportPlatformExtension_private_method__has_valid_project_configuration\>\`
implementations.

------------------------------------------------------------------------

\|void\| **set_config_missing_templates**(missing_templates:
:ref:\`bool\<class_bool\>\`) \|const\|
:ref:\`🔗\<class_EditorExportPlatformExtension_method_set_config_missing_templates\>\`

Set to `true`{.docutils .literal} is export templates are missing from
the current configuration. This method should be called only from the
:ref:\`_can_export()\<class_EditorExportPlatformExtension_private_method__can_export\>\`,
:ref:\`_has_valid_export_configuration()\<class_EditorExportPlatformExtension_private_method__has_valid_export_configuration\>\`,
or
:ref:\`_has_valid_project_configuration()\<class_EditorExportPlatformExtension_private_method__has_valid_project_configuration\>\`
implementations.
:::
::::::
:::::::
