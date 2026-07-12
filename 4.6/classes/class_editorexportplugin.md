:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#editorexportplugin .section}
[]{#class-editorexportplugin}

# EditorExportPlugin

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A script that is executed when exporting the project.

::: {#description .classref-introduction-group .section}
## Description

**EditorExportPlugin**s are automatically invoked whenever the user
exports the project. Their most common use is to determine what files
are being included in the exported project. For each plugin,
:ref:\`_export_begin()\<class_EditorExportPlugin_private_method__export_begin\>\`
is called at the beginning of the export process and then
:ref:\`_export_file()\<class_EditorExportPlugin_private_method__export_file\>\`
is called for each exported file.

To use **EditorExportPlugin**, register it using the
:ref:\`EditorPlugin.add_export_plugin()\<class_EditorPlugin_method_add_export_plugin\>\`
method first.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Export Android plugins
  \<../tutorials/platform/android/android_plugin\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_begin_customize_resources\<class_EditorExportPlugin_private_method__begin_customize_resources\>\`(platform: :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, features: :ref:\`PackedStringArray\<class_PackedStringArray\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_begin_customize_scenes\<class_EditorExportPlugin_private_method__begin_customize_scenes\>\`(platform: :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, features: :ref:\`PackedStringArray\<class_PackedStringArray\>\`) \|virtual\| \|const\|
  :ref:\`Resource\<class_Resource\>\`                                        :ref:\`_customize_resource\<class_EditorExportPlugin_private_method__customize_resource\>\`(resource: :ref:\`Resource\<class_Resource\>\`, path: :ref:\`String\<class_String\>\`) \|virtual\| \|required\|
  :ref:\`Node\<class_Node\>\`                                                :ref:\`_customize_scene\<class_EditorExportPlugin_private_method__customize_scene\>\`(scene: :ref:\`Node\<class_Node\>\`, path: :ref:\`String\<class_String\>\`) \|virtual\| \|required\|
  \|void\|                                                                   :ref:\`_end_customize_resources\<class_EditorExportPlugin_private_method__end_customize_resources\>\`() \|virtual\|
  \|void\|                                                                   :ref:\`_end_customize_scenes\<class_EditorExportPlugin_private_method__end_customize_scenes\>\`() \|virtual\|
  \|void\|                                                                   :ref:\`_export_begin\<class_EditorExportPlugin_private_method__export_begin\>\`(features: :ref:\`PackedStringArray\<class_PackedStringArray\>\`, is_debug: :ref:\`bool\<class_bool\>\`, path: :ref:\`String\<class_String\>\`, flags: :ref:\`int\<class_int\>\`) \|virtual\|
  \|void\|                                                                   :ref:\`_export_end\<class_EditorExportPlugin_private_method__export_end\>\`() \|virtual\|
  \|void\|                                                                   :ref:\`_export_file\<class_EditorExportPlugin_private_method__export_file\>\`(path: :ref:\`String\<class_String\>\`, type: :ref:\`String\<class_String\>\`, features: :ref:\`PackedStringArray\<class_PackedStringArray\>\`) \|virtual\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`_get_android_dependencies\<class_EditorExportPlugin_private_method__get_android_dependencies\>\`(platform: :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, debug: :ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`_get_android_dependencies_maven_repos\<class_EditorExportPlugin_private_method__get_android_dependencies_maven_repos\>\`(platform: :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, debug: :ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`_get_android_libraries\<class_EditorExportPlugin_private_method__get_android_libraries\>\`(platform: :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, debug: :ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_android_manifest_activity_element_contents\<class_EditorExportPlugin_private_method__get_android_manifest_activity_element_contents\>\`(platform: :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, debug: :ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_android_manifest_application_element_contents\<class_EditorExportPlugin_private_method__get_android_manifest_application_element_contents\>\`(platform: :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, debug: :ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_android_manifest_element_contents\<class_EditorExportPlugin_private_method__get_android_manifest_element_contents\>\`(platform: :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, debug: :ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`_get_customization_configuration_hash\<class_EditorExportPlugin_private_method__get_customization_configuration_hash\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`                      :ref:\`_get_export_features\<class_EditorExportPlugin_private_method__get_export_features\>\`(platform: :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, debug: :ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_get_export_option_visibility\<class_EditorExportPlugin_private_method__get_export_option_visibility\>\`(platform: :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, option: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_export_option_warning\<class_EditorExportPlugin_private_method__get_export_option_warning\>\`(platform: :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, option: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`_get_export_options\<class_EditorExportPlugin_private_method__get_export_options\>\`(platform: :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`) \|virtual\| \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`_get_export_options_overrides\<class_EditorExportPlugin_private_method__get_export_options_overrides\>\`(platform: :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`) \|virtual\| \|const\|
  :ref:\`String\<class_String\>\`                                            :ref:\`_get_name\<class_EditorExportPlugin_private_method__get_name\>\`() \|virtual\| \|required\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_should_update_export_options\<class_EditorExportPlugin_private_method__should_update_export_options\>\`(platform: :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`) \|virtual\| \|const\|
  :ref:\`bool\<class_bool\>\`                                                :ref:\`_supports_platform\<class_EditorExportPlugin_private_method__supports_platform\>\`(platform: :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`) \|virtual\| \|const\|
  :ref:\`PackedByteArray\<class_PackedByteArray\>\`                          :ref:\`_update_android_prebuilt_manifest\<class_EditorExportPlugin_private_method__update_android_prebuilt_manifest\>\`(platform: :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, manifest_data: :ref:\`PackedByteArray\<class_PackedByteArray\>\`) \|virtual\| \|const\|
  \|void\|                                                                   :ref:\`add_apple_embedded_platform_bundle_file\<class_EditorExportPlugin_method_add_apple_embedded_platform_bundle_file\>\`(path: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`add_apple_embedded_platform_cpp_code\<class_EditorExportPlugin_method_add_apple_embedded_platform_cpp_code\>\`(code: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`add_apple_embedded_platform_embedded_framework\<class_EditorExportPlugin_method_add_apple_embedded_platform_embedded_framework\>\`(path: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`add_apple_embedded_platform_framework\<class_EditorExportPlugin_method_add_apple_embedded_platform_framework\>\`(path: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`add_apple_embedded_platform_linker_flags\<class_EditorExportPlugin_method_add_apple_embedded_platform_linker_flags\>\`(flags: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`add_apple_embedded_platform_plist_content\<class_EditorExportPlugin_method_add_apple_embedded_platform_plist_content\>\`(plist_content: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`add_apple_embedded_platform_project_static_lib\<class_EditorExportPlugin_method_add_apple_embedded_platform_project_static_lib\>\`(path: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`add_file\<class_EditorExportPlugin_method_add_file\>\`(path: :ref:\`String\<class_String\>\`, file: :ref:\`PackedByteArray\<class_PackedByteArray\>\`, remap: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`add_ios_bundle_file\<class_EditorExportPlugin_method_add_ios_bundle_file\>\`(path: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`add_ios_cpp_code\<class_EditorExportPlugin_method_add_ios_cpp_code\>\`(code: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`add_ios_embedded_framework\<class_EditorExportPlugin_method_add_ios_embedded_framework\>\`(path: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`add_ios_framework\<class_EditorExportPlugin_method_add_ios_framework\>\`(path: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`add_ios_linker_flags\<class_EditorExportPlugin_method_add_ios_linker_flags\>\`(flags: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`add_ios_plist_content\<class_EditorExportPlugin_method_add_ios_plist_content\>\`(plist_content: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`add_ios_project_static_lib\<class_EditorExportPlugin_method_add_ios_project_static_lib\>\`(path: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`add_macos_plugin_file\<class_EditorExportPlugin_method_add_macos_plugin_file\>\`(path: :ref:\`String\<class_String\>\`)
  \|void\|                                                                   :ref:\`add_shared_object\<class_EditorExportPlugin_method_add_shared_object\>\`(path: :ref:\`String\<class_String\>\`, tags: :ref:\`PackedStringArray\<class_PackedStringArray\>\`, target: :ref:\`String\<class_String\>\`)
  :ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`                :ref:\`get_export_platform\<class_EditorExportPlugin_method_get_export_platform\>\`() \|const\|
  :ref:\`EditorExportPreset\<class_EditorExportPreset\>\`                    :ref:\`get_export_preset\<class_EditorExportPlugin_method_get_export_preset\>\`() \|const\|
  :ref:\`Variant\<class_Variant\>\`                                          :ref:\`get_option\<class_EditorExportPlugin_method_get_option\>\`(name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  \|void\|                                                                   :ref:\`skip\<class_EditorExportPlugin_method_skip\>\`()
  -------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **_begin_customize_resources**(platform:
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, features:
:ref:\`PackedStringArray\<class_PackedStringArray\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__begin_customize_resources\>\`

Return `true`{.docutils .literal} if this plugin will customize
resources based on the platform and features used.

When enabled,
:ref:\`_get_customization_configuration_hash()\<class_EditorExportPlugin_private_method__get_customization_configuration_hash\>\`
and
:ref:\`_customize_resource()\<class_EditorExportPlugin_private_method__customize_resource\>\`
will be called and must be implemented.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_begin_customize_scenes**(platform:
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, features:
:ref:\`PackedStringArray\<class_PackedStringArray\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__begin_customize_scenes\>\`

Return `true`{.docutils .literal} if this plugin will customize scenes
based on the platform and features used.

When enabled,
:ref:\`_get_customization_configuration_hash()\<class_EditorExportPlugin_private_method__get_customization_configuration_hash\>\`
and
:ref:\`_customize_scene()\<class_EditorExportPlugin_private_method__customize_scene\>\`
will be called and must be implemented.

**Note:**
:ref:\`_customize_scene()\<class_EditorExportPlugin_private_method__customize_scene\>\`
will only be called for scenes that have been modified since the last
export.

------------------------------------------------------------------------

:ref:\`Resource\<class_Resource\>\` **_customize_resource**(resource:
:ref:\`Resource\<class_Resource\>\`, path:
:ref:\`String\<class_String\>\`) \|virtual\| \|required\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__customize_resource\>\`

Customize a resource. If changes are made to it, return the same or a
new resource. Otherwise, return `null`{.docutils .literal}. When a new
resource is returned, `resource`{.docutils .literal} will be replaced by
a copy of the new resource.

The `path`{.docutils .literal} argument is only used when customizing an
actual file, otherwise this means that this resource is part of another
one and it will be empty.

Implementing this method is required if
:ref:\`_begin_customize_resources()\<class_EditorExportPlugin_private_method__begin_customize_resources\>\`
returns `true`{.docutils .literal}.

**Note:** When customizing any of the following types and returning
another resource, the other resource should not be skipped using
:ref:\`skip()\<class_EditorExportPlugin_method_skip\>\` in
:ref:\`_export_file()\<class_EditorExportPlugin_private_method__export_file\>\`:

- :ref:\`AtlasTexture\<class_AtlasTexture\>\`
- :ref:\`CompressedCubemap\<class_CompressedCubemap\>\`
- :ref:\`CompressedCubemapArray\<class_CompressedCubemapArray\>\`
- :ref:\`CompressedTexture2D\<class_CompressedTexture2D\>\`
- :ref:\`CompressedTexture2DArray\<class_CompressedTexture2DArray\>\`
- :ref:\`CompressedTexture3D\<class_CompressedTexture3D\>\`

------------------------------------------------------------------------

:ref:\`Node\<class_Node\>\` **_customize_scene**(scene:
:ref:\`Node\<class_Node\>\`, path: :ref:\`String\<class_String\>\`)
\|virtual\| \|required\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__customize_scene\>\`

Customize a scene. If changes are made to it, return the same or a new
scene. Otherwise, return `null`{.docutils .literal}. If a new scene is
returned, it is up to you to dispose of the old one.

Implementing this method is required if
:ref:\`_begin_customize_scenes()\<class_EditorExportPlugin_private_method__begin_customize_scenes\>\`
returns `true`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **_end_customize_resources**() \|virtual\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__end_customize_resources\>\`

This is called when the customization process for resources ends.

------------------------------------------------------------------------

\|void\| **_end_customize_scenes**() \|virtual\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__end_customize_scenes\>\`

This is called when the customization process for scenes ends.

------------------------------------------------------------------------

\|void\| **_export_begin**(features:
:ref:\`PackedStringArray\<class_PackedStringArray\>\`, is_debug:
:ref:\`bool\<class_bool\>\`, path: :ref:\`String\<class_String\>\`,
flags: :ref:\`int\<class_int\>\`) \|virtual\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__export_begin\>\`

Virtual method to be overridden by the user. It is called when the
export starts and provides all information about the export.
`features`{.docutils .literal} is the list of features for the export,
`is_debug`{.docutils .literal} is `true`{.docutils .literal} for debug
builds, `path`{.docutils .literal} is the target path for the exported
project. `flags`{.docutils .literal} is only used when running a
runnable profile, e.g. when using native run on Android.

------------------------------------------------------------------------

\|void\| **_export_end**() \|virtual\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__export_end\>\`

Virtual method to be overridden by the user. Called when the export is
finished.

------------------------------------------------------------------------

\|void\| **_export_file**(path: :ref:\`String\<class_String\>\`, type:
:ref:\`String\<class_String\>\`, features:
:ref:\`PackedStringArray\<class_PackedStringArray\>\`) \|virtual\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__export_file\>\`

Virtual method to be overridden by the user. Called for each exported
file before
:ref:\`_customize_resource()\<class_EditorExportPlugin_private_method__customize_resource\>\`
and
:ref:\`_customize_scene()\<class_EditorExportPlugin_private_method__customize_scene\>\`.
The arguments can be used to identify the file. `path`{.docutils
.literal} is the path of the file, `type`{.docutils .literal} is the
:ref:\`Resource\<class_Resource\>\` represented by the file (e.g.
:ref:\`PackedScene\<class_PackedScene\>\`), and `features`{.docutils
.literal} is the list of features for the export.

Calling :ref:\`skip()\<class_EditorExportPlugin_method_skip\>\` inside
this callback will make the file not included in the export.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_get_android_dependencies**(platform:
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, debug:
:ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__get_android_dependencies\>\`

Virtual method to be overridden by the user. This is called to retrieve
the set of Android dependencies provided by this plugin. Each returned
Android dependency should have the format of an Android remote binary
dependency: [`org.godot.example:my-plugin:0.0.0`{.docutils
.literal}](.pre)

For more information see [Android documentation on
dependencies](https://developer.android.com/build/dependencies?agpversion=4.1#dependency-types){.reference
.external}.

**Note:** Only supported on Android and requires
:ref:\`EditorExportPlatformAndroid.gradle_build/use_gradle_build\<class_EditorExportPlatformAndroid_property_gradle_build/use_gradle_build\>\`
to be enabled.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_get_android_dependencies_maven_repos**(platform:
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, debug:
:ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__get_android_dependencies_maven_repos\>\`

Virtual method to be overridden by the user. This is called to retrieve
the URLs of Maven repositories for the set of Android dependencies
provided by this plugin.

For more information see [Gradle documentation on dependency
management](https://docs.gradle.org/current/userguide/dependency_management.html#sec:maven_repo){.reference
.external}.

**Note:** Google\'s Maven repo and the Maven Central repo are already
included by default.

**Note:** Only supported on Android and requires
:ref:\`EditorExportPlatformAndroid.gradle_build/use_gradle_build\<class_EditorExportPlatformAndroid_property_gradle_build/use_gradle_build\>\`
to be enabled.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_get_android_libraries**(platform:
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, debug:
:ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__get_android_libraries\>\`

Virtual method to be overridden by the user. This is called to retrieve
the local paths of the Android libraries archive (AAR) files provided by
this plugin.

**Note:** Relative paths **must** be relative to Godot\'s
[`res://addons/`{.docutils .literal}](.pre) directory. For example, an
AAR file located under
[`res://addons/hello_world_plugin/HelloWorld.release.aar`{.docutils
.literal}](.pre) can be returned as an absolute path using
[`res://addons/hello_world_plugin/HelloWorld.release.aar`{.docutils
.literal}](.pre) or a relative path using
`hello_world_plugin/HelloWorld.release.aar`{.docutils .literal}.

**Note:** Only supported on Android and requires
:ref:\`EditorExportPlatformAndroid.gradle_build/use_gradle_build\<class_EditorExportPlatformAndroid_property_gradle_build/use_gradle_build\>\`
to be enabled.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\`
**_get_android_manifest_activity_element_contents**(platform:
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, debug:
:ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__get_android_manifest_activity_element_contents\>\`

Virtual method to be overridden by the user. This is used at export time
to update the contents of the `activity`{.docutils .literal} element in
the generated Android manifest.

**Note:** Only supported on Android and requires
:ref:\`EditorExportPlatformAndroid.gradle_build/use_gradle_build\<class_EditorExportPlatformAndroid_property_gradle_build/use_gradle_build\>\`
to be enabled.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\`
**_get_android_manifest_application_element_contents**(platform:
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, debug:
:ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__get_android_manifest_application_element_contents\>\`

Virtual method to be overridden by the user. This is used at export time
to update the contents of the `application`{.docutils .literal} element
in the generated Android manifest.

**Note:** Only supported on Android and requires
:ref:\`EditorExportPlatformAndroid.gradle_build/use_gradle_build\<class_EditorExportPlatformAndroid_property_gradle_build/use_gradle_build\>\`
to be enabled.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\`
**_get_android_manifest_element_contents**(platform:
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, debug:
:ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__get_android_manifest_element_contents\>\`

Virtual method to be overridden by the user. This is used at export time
to update the contents of the `manifest`{.docutils .literal} element in
the generated Android manifest.

**Note:** Only supported on Android and requires
:ref:\`EditorExportPlatformAndroid.gradle_build/use_gradle_build\<class_EditorExportPlatformAndroid_property_gradle_build/use_gradle_build\>\`
to be enabled.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_customization_configuration_hash**()
\|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__get_customization_configuration_hash\>\`

Return a hash based on the configuration passed (for both scenes and
resources). This helps keep separate caches for separate export
configurations.

Implementing this method is required if
:ref:\`_begin_customize_resources()\<class_EditorExportPlugin_private_method__begin_customize_resources\>\`
returns `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_get_export_features**(platform:
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, debug:
:ref:\`bool\<class_bool\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__get_export_features\>\`

Return a :ref:\`PackedStringArray\<class_PackedStringArray\>\` of
additional features this preset, for the given `platform`{.docutils
.literal}, should have.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_get_export_option_visibility**(platform:
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, option:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__get_export_option_visibility\>\`

Validates `option`{.docutils .literal} and returns the visibility for
the specified `platform`{.docutils .literal}. The default implementation
returns `true`{.docutils .literal} for all options.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\`
**_get_export_option_warning**(platform:
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`, option:
:ref:\`String\<class_String\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__get_export_option_warning\>\`

Check the requirements for the given `option`{.docutils .literal} and
return a non-empty warning string if they are not met.

**Note:** Use
:ref:\`get_option()\<class_EditorExportPlugin_method_get_option\>\` to
check the value of the export options.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**_get_export_options**(platform:
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__get_export_options\>\`

Return a list of export options that can be configured for this export
plugin.

Each element in the return value is a
:ref:\`Dictionary\<class_Dictionary\>\` with the following keys:

- `option`{.docutils .literal}: A dictionary with the structure
  documented by
  :ref:\`Object.get_property_list()\<class_Object_method_get_property_list\>\`,
  but all keys are optional.
- `default_value`{.docutils .literal}: The default value for this
  option.
- `update_visibility`{.docutils .literal}: An optional boolean value. If
  set to `true`{.docutils .literal}, the preset will emit
  :ref:\`Object.property_list_changed\<class_Object_signal_property_list_changed\>\`
  when the option is changed.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\`
**_get_export_options_overrides**(platform:
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__get_export_options_overrides\>\`

Return a :ref:\`Dictionary\<class_Dictionary\>\` of override values for
export options, that will be used instead of user-provided values.
Overridden options will be hidden from the user interface.

``` literal-block

class MyExportPlugin extends EditorExportPlugin:
    func _get_name() -> String:
        return "MyExportPlugin"

    func _supports_platform(platform) -> bool:
        if platform is EditorExportPlatformPC:
            # Run on all desktop platforms including Windows, MacOS and Linux.
            return true
        return false

    func _get_export_options_overrides(platform) -> Dictionary:
        # Override "Embed PCK" to always be enabled.
        return {
            "binary_format/embed_pck": true,
        }
```

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **_get_name**() \|virtual\|
\|required\| \|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__get_name\>\`

Return the name identifier of this plugin (for future identification by
the exporter). The plugins are sorted by name before exporting.

Implementing this method is required.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_should_update_export_options**(platform:
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__should_update_export_options\>\`

Return `true`{.docutils .literal} if the result of
:ref:\`_get_export_options()\<class_EditorExportPlugin_private_method__get_export_options\>\`
has changed and the export options of the preset corresponding to
`platform`{.docutils .literal} should be updated.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **_supports_platform**(platform:
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`) \|virtual\|
\|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__supports_platform\>\`

Return `true`{.docutils .literal} if the plugin supports the given
`platform`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`PackedByteArray\<class_PackedByteArray\>\`
**_update_android_prebuilt_manifest**(platform:
:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`,
manifest_data: :ref:\`PackedByteArray\<class_PackedByteArray\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_EditorExportPlugin_private_method__update_android_prebuilt_manifest\>\`

Provide access to the Android prebuilt manifest and allows the plugin to
modify it if needed.

Implementers of this virtual method should take the binary manifest data
from `manifest_data`{.docutils .literal}, copy it, modify it, and then
return it with the modifications.

If no modifications are needed, then an empty
:ref:\`PackedByteArray\<class_PackedByteArray\>\` should be returned.

------------------------------------------------------------------------

\|void\| **add_apple_embedded_platform_bundle_file**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorExportPlugin_method_add_apple_embedded_platform_bundle_file\>\`

Adds an Apple embedded platform bundle file from the given
`path`{.docutils .literal} to the exported project.

------------------------------------------------------------------------

\|void\| **add_apple_embedded_platform_cpp_code**(code:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorExportPlugin_method_add_apple_embedded_platform_cpp_code\>\`

Adds C++ code to the Apple embedded platform export. The final code is
created from the code appended by each active export plugin.

------------------------------------------------------------------------

\|void\| **add_apple_embedded_platform_embedded_framework**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorExportPlugin_method_add_apple_embedded_platform_embedded_framework\>\`

Adds a dynamic library (\*.dylib, \*.framework) to the Linking Phase in
the Apple embedded platform\'s Xcode project and embeds it into the
resulting binary.

**Note:** For static libraries (\*.a), this works in the same way as
:ref:\`add_apple_embedded_platform_framework()\<class_EditorExportPlugin_method_add_apple_embedded_platform_framework\>\`.

**Note:** This method should not be used for System libraries as they
are already present on the device.

------------------------------------------------------------------------

\|void\| **add_apple_embedded_platform_framework**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorExportPlugin_method_add_apple_embedded_platform_framework\>\`

Adds a static library (\*.a) or a dynamic library (\*.dylib,
\*.framework) to the Linking Phase to the Apple embedded platform\'s
Xcode project.

------------------------------------------------------------------------

\|void\| **add_apple_embedded_platform_linker_flags**(flags:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorExportPlugin_method_add_apple_embedded_platform_linker_flags\>\`

Adds linker flags for the Apple embedded platform export.

------------------------------------------------------------------------

\|void\| **add_apple_embedded_platform_plist_content**(plist_content:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorExportPlugin_method_add_apple_embedded_platform_plist_content\>\`

Adds additional fields to the Apple embedded platform\'s project
Info.plist file.

------------------------------------------------------------------------

\|void\| **add_apple_embedded_platform_project_static_lib**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorExportPlugin_method_add_apple_embedded_platform_project_static_lib\>\`

Adds a static library from the given `path`{.docutils .literal} to the
Apple embedded platform project.

------------------------------------------------------------------------

\|void\| **add_file**(path: :ref:\`String\<class_String\>\`, file:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`, remap:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_EditorExportPlugin_method_add_file\>\`

Adds a custom file to be exported. `path`{.docutils .literal} is the
virtual path that can be used to load the file, `file`{.docutils
.literal} is the binary data of the file.

When called inside
:ref:\`_export_file()\<class_EditorExportPlugin_private_method__export_file\>\`
and `remap`{.docutils .literal} is `true`{.docutils .literal}, the
current file will not be exported, but instead remapped to this custom
file. `remap`{.docutils .literal} is ignored when called in other
places.

`file`{.docutils .literal} will not be imported, so consider using
:ref:\`_customize_resource()\<class_EditorExportPlugin_private_method__customize_resource\>\`
to remap imported resources.

------------------------------------------------------------------------

\|void\| **add_ios_bundle_file**(path: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorExportPlugin_method_add_ios_bundle_file\>\`

**Deprecated:** Use
:ref:\`add_apple_embedded_platform_bundle_file()\<class_EditorExportPlugin_method_add_apple_embedded_platform_bundle_file\>\`
instead.

Adds an iOS bundle file from the given `path`{.docutils .literal} to the
exported project.

------------------------------------------------------------------------

\|void\| **add_ios_cpp_code**(code: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorExportPlugin_method_add_ios_cpp_code\>\`

**Deprecated:** Use
:ref:\`add_apple_embedded_platform_cpp_code()\<class_EditorExportPlugin_method_add_apple_embedded_platform_cpp_code\>\`
instead.

Adds C++ code to the iOS export. The final code is created from the code
appended by each active export plugin.

------------------------------------------------------------------------

\|void\| **add_ios_embedded_framework**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorExportPlugin_method_add_ios_embedded_framework\>\`

**Deprecated:** Use
:ref:\`add_apple_embedded_platform_embedded_framework()\<class_EditorExportPlugin_method_add_apple_embedded_platform_embedded_framework\>\`
instead.

Adds a dynamic library (\*.dylib, \*.framework) to Linking Phase in
iOS\'s Xcode project and embeds it into resulting binary.

**Note:** For static libraries (\*.a), this works the in same way as
:ref:\`add_apple_embedded_platform_framework()\<class_EditorExportPlugin_method_add_apple_embedded_platform_framework\>\`.

**Note:** This method should not be used for System libraries as they
are already present on the device.

------------------------------------------------------------------------

\|void\| **add_ios_framework**(path: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorExportPlugin_method_add_ios_framework\>\`

**Deprecated:** Use
:ref:\`add_apple_embedded_platform_framework()\<class_EditorExportPlugin_method_add_apple_embedded_platform_framework\>\`
instead.

Adds a static library (\*.a) or a dynamic library (\*.dylib,
\*.framework) to the Linking Phase to the iOS Xcode project.

------------------------------------------------------------------------

\|void\| **add_ios_linker_flags**(flags:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorExportPlugin_method_add_ios_linker_flags\>\`

**Deprecated:** Use
:ref:\`add_apple_embedded_platform_linker_flags()\<class_EditorExportPlugin_method_add_apple_embedded_platform_linker_flags\>\`
instead.

Adds linker flags for the iOS export.

------------------------------------------------------------------------

\|void\| **add_ios_plist_content**(plist_content:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorExportPlugin_method_add_ios_plist_content\>\`

**Deprecated:** Use
:ref:\`add_apple_embedded_platform_plist_content()\<class_EditorExportPlugin_method_add_apple_embedded_platform_plist_content\>\`
instead.

Adds additional fields to the iOS project Info.plist file.

------------------------------------------------------------------------

\|void\| **add_ios_project_static_lib**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorExportPlugin_method_add_ios_project_static_lib\>\`

**Deprecated:** Use
:ref:\`add_apple_embedded_platform_project_static_lib()\<class_EditorExportPlugin_method_add_apple_embedded_platform_project_static_lib\>\`
instead.

Adds a static library from the given `path`{.docutils .literal} to the
iOS project.

------------------------------------------------------------------------

\|void\| **add_macos_plugin_file**(path:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorExportPlugin_method_add_macos_plugin_file\>\`

Adds file or directory matching `path`{.docutils .literal} to
`PlugIns`{.docutils .literal} directory of macOS app bundle.

**Note:** This is useful only for macOS exports.

------------------------------------------------------------------------

\|void\| **add_shared_object**(path: :ref:\`String\<class_String\>\`,
tags: :ref:\`PackedStringArray\<class_PackedStringArray\>\`, target:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorExportPlugin_method_add_shared_object\>\`

Adds a shared object or a directory containing only shared objects with
the given `tags`{.docutils .literal} and destination `path`{.docutils
.literal}.

**Note:** In case of macOS exports, those shared objects will be added
to `Frameworks`{.docutils .literal} directory of app bundle.

In case of a directory code-sign will error if you place non code object
in directory.

------------------------------------------------------------------------

:ref:\`EditorExportPlatform\<class_EditorExportPlatform\>\`
**get_export_platform**() \|const\|
:ref:\`🔗\<class_EditorExportPlugin_method_get_export_platform\>\`

Returns currently used export platform.

------------------------------------------------------------------------

:ref:\`EditorExportPreset\<class_EditorExportPreset\>\`
**get_export_preset**() \|const\|
:ref:\`🔗\<class_EditorExportPlugin_method_get_export_preset\>\`

Returns currently used export preset.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **get_option**(name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_EditorExportPlugin_method_get_option\>\`

Returns the current value of an export option supplied by
:ref:\`_get_export_options()\<class_EditorExportPlugin_private_method__get_export_options\>\`.

------------------------------------------------------------------------

\|void\| **skip**() :ref:\`🔗\<class_EditorExportPlugin_method_skip\>\`

To be called inside
:ref:\`_export_file()\<class_EditorExportPlugin_private_method__export_file\>\`.
Skips the current file, so it\'s not included in the export.
:::
:::::::
::::::::
