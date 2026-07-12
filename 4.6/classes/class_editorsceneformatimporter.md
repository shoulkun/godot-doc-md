::::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::::: {#editorsceneformatimporter .section}
[]{#class-editorsceneformatimporter}

# EditorSceneFormatImporter

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`EditorSceneFormatImporterBlend\<class_EditorSceneFormatImporterBlend\>\`,
:ref:\`EditorSceneFormatImporterFBX2GLTF\<class_EditorSceneFormatImporterFBX2GLTF\>\`,
:ref:\`EditorSceneFormatImporterGLTF\<class_EditorSceneFormatImporterGLTF\>\`,
:ref:\`EditorSceneFormatImporterUFBX\<class_EditorSceneFormatImporterUFBX\>\`

Imports scenes from third-parties\' 3D files.

::: {#description .classref-introduction-group .section}
## Description

**EditorSceneFormatImporter** allows to define an importer script for a
third-party 3D format.

To use **EditorSceneFormatImporter**, register it using the
:ref:\`EditorPlugin.add_scene_format_importer_plugin()\<class_EditorPlugin_method_add_scene_format_importer_plugin\>\`
method first.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`_get_extensions\<class_EditorSceneFormatImporter_private_method__get_extensions\>\`() \|virtual\| \|required\| \|const\|
  \|void\|                                                :ref:\`_get_import_options\<class_EditorSceneFormatImporter_private_method__get_import_options\>\`(path: :ref:\`String\<class_String\>\`) \|virtual\|
  :ref:\`Variant\<class_Variant\>\`                       :ref:\`_get_option_visibility\<class_EditorSceneFormatImporter_private_method__get_option_visibility\>\`(path: :ref:\`String\<class_String\>\`, for_animation: :ref:\`bool\<class_bool\>\`, option: :ref:\`String\<class_String\>\`) \|virtual\| \|const\|
  :ref:\`Object\<class_Object\>\`                         :ref:\`_import_scene\<class_EditorSceneFormatImporter_private_method__import_scene\>\`(path: :ref:\`String\<class_String\>\`, flags: :ref:\`int\<class_int\>\`, options: :ref:\`Dictionary\<class_Dictionary\>\`) \|virtual\| \|required\|
  \|void\|                                                :ref:\`add_import_option\<class_EditorSceneFormatImporter_method_add_import_option\>\`(name: :ref:\`String\<class_String\>\`, value: :ref:\`Variant\<class_Variant\>\`)
  \|void\|                                                :ref:\`add_import_option_advanced\<class_EditorSceneFormatImporter_method_add_import_option_advanced\>\`(type: :ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`, name: :ref:\`String\<class_String\>\`, default_value: :ref:\`Variant\<class_Variant\>\`, hint: :ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\` = 0, hint_string: :ref:\`String\<class_String\>\` = \"\", usage_flags: :ref:\`int\<class_int\>\` = 6)
  ------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

:::::::::: {#constants .classref-descriptions-group .section}
## Constants

**IMPORT_SCENE** = `1`{.docutils .literal}
:ref:\`🔗\<class_EditorSceneFormatImporter_constant_IMPORT_SCENE\>\`

::: {.contribute .docutils .container}
There is currently no description for this constant. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

**IMPORT_ANIMATION** = `2`{.docutils .literal}
:ref:\`🔗\<class_EditorSceneFormatImporter_constant_IMPORT_ANIMATION\>\`

::: {.contribute .docutils .container}
There is currently no description for this constant. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

**IMPORT_FAIL_ON_MISSING_DEPENDENCIES** = `4`{.docutils .literal}
:ref:\`🔗\<class_EditorSceneFormatImporter_constant_IMPORT_FAIL_ON_MISSING_DEPENDENCIES\>\`

::: {.contribute .docutils .container}
There is currently no description for this constant. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

**IMPORT_GENERATE_TANGENT_ARRAYS** = `8`{.docutils .literal}
:ref:\`🔗\<class_EditorSceneFormatImporter_constant_IMPORT_GENERATE_TANGENT_ARRAYS\>\`

::: {.contribute .docutils .container}
There is currently no description for this constant. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

**IMPORT_USE_NAMED_SKIN_BINDS** = `16`{.docutils .literal}
:ref:\`🔗\<class_EditorSceneFormatImporter_constant_IMPORT_USE_NAMED_SKIN_BINDS\>\`

::: {.contribute .docutils .container}
There is currently no description for this constant. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

**IMPORT_DISCARD_MESHES_AND_MATERIALS** = `32`{.docutils .literal}
:ref:\`🔗\<class_EditorSceneFormatImporter_constant_IMPORT_DISCARD_MESHES_AND_MATERIALS\>\`

::: {.contribute .docutils .container}
There is currently no description for this constant. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

**IMPORT_FORCE_DISABLE_MESH_COMPRESSION** = `64`{.docutils .literal}
:ref:\`🔗\<class_EditorSceneFormatImporter_constant_IMPORT_FORCE_DISABLE_MESH_COMPRESSION\>\`

::: {.contribute .docutils .container}
There is currently no description for this constant. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::
::::::::::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**_get_extensions**() \|virtual\| \|required\| \|const\|
:ref:\`🔗\<class_EditorSceneFormatImporter_private_method__get_extensions\>\`

Return supported file extensions for this scene importer.

------------------------------------------------------------------------

\|void\| **_get_import_options**(path: :ref:\`String\<class_String\>\`)
\|virtual\|
:ref:\`🔗\<class_EditorSceneFormatImporter_private_method__get_import_options\>\`

Override to add general import options. These will appear in the main
import dock on the editor. Add options via
:ref:\`add_import_option()\<class_EditorSceneFormatImporter_method_add_import_option\>\`
and
:ref:\`add_import_option_advanced()\<class_EditorSceneFormatImporter_method_add_import_option_advanced\>\`.

**Note:** All **EditorSceneFormatImporter** and
:ref:\`EditorScenePostImportPlugin\<class_EditorScenePostImportPlugin\>\`
instances will add options for all files. It is good practice to check
the file extension when `path`{.docutils .literal} is non-empty.

When the user is editing project settings, `path`{.docutils .literal}
will be empty. It is recommended to add all options when
`path`{.docutils .literal} is empty to allow the user to customize
Import Defaults.

------------------------------------------------------------------------

:ref:\`Variant\<class_Variant\>\` **_get_option_visibility**(path:
:ref:\`String\<class_String\>\`, for_animation:
:ref:\`bool\<class_bool\>\`, option: :ref:\`String\<class_String\>\`)
\|virtual\| \|const\|
:ref:\`🔗\<class_EditorSceneFormatImporter_private_method__get_option_visibility\>\`

Should return `true`{.docutils .literal} to show the given option,
`false`{.docutils .literal} to hide the given option, or
`null`{.docutils .literal} to ignore.

------------------------------------------------------------------------

:ref:\`Object\<class_Object\>\` **_import_scene**(path:
:ref:\`String\<class_String\>\`, flags: :ref:\`int\<class_int\>\`,
options: :ref:\`Dictionary\<class_Dictionary\>\`) \|virtual\|
\|required\|
:ref:\`🔗\<class_EditorSceneFormatImporter_private_method__import_scene\>\`

Perform the bulk of the scene import logic here, for example using
:ref:\`GLTFDocument\<class_GLTFDocument\>\` or
:ref:\`FBXDocument\<class_FBXDocument\>\`.

------------------------------------------------------------------------

\|void\| **add_import_option**(name: :ref:\`String\<class_String\>\`,
value: :ref:\`Variant\<class_Variant\>\`)
:ref:\`🔗\<class_EditorSceneFormatImporter_method_add_import_option\>\`

Add a specific import option (name and default value only). This
function can only be called from
:ref:\`_get_import_options()\<class_EditorSceneFormatImporter_private_method__get_import_options\>\`.

------------------------------------------------------------------------

\|void\| **add_import_option_advanced**(type:
:ref:\`Variant.Type\<enum_@GlobalScope_Variant.Type\>\`, name:
:ref:\`String\<class_String\>\`, default_value:
:ref:\`Variant\<class_Variant\>\`, hint:
:ref:\`PropertyHint\<enum_@GlobalScope_PropertyHint\>\` = 0,
hint_string: :ref:\`String\<class_String\>\` = \"\", usage_flags:
:ref:\`int\<class_int\>\` = 6)
:ref:\`🔗\<class_EditorSceneFormatImporter_method_add_import_option_advanced\>\`

Add a specific import option. This function can only be called from
:ref:\`_get_import_options()\<class_EditorSceneFormatImporter_private_method__get_import_options\>\`.
:::
::::::::::::::
:::::::::::::::
