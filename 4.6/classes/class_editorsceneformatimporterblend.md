::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::: {#editorsceneformatimporterblend .section}
[]{#class-editorsceneformatimporterblend}

# EditorSceneFormatImporterBlend

**Inherits:**
:ref:\`EditorSceneFormatImporter\<class_EditorSceneFormatImporter\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Importer for Blender\'s `.blend`{.docutils .literal} scene file format.

::: {#description .classref-introduction-group .section}
## Description

Imports Blender scenes in the `.blend`{.docutils .literal} file format
through the glTF 2.0 3D import pipeline. This importer requires Blender
to be installed by the user, so that it can be used to export the scene
as glTF 2.0.

The location of the Blender binary is set via the
:ref:\`EditorSettings.filesystem/import/blender/blender_path\<class_EditorSettings_property_filesystem/import/blender/blender_path\>\`
setting.

This importer is only used if
:ref:\`ProjectSettings.filesystem/import/blender/enabled\<class_ProjectSettings_property_filesystem/import/blender/enabled\>\`
is enabled, otherwise `.blend`{.docutils .literal} files present in the
project folder are not imported.

Blend import requires Blender 3.0.

Internally, the EditorSceneFormatImporterBlend uses the Blender glTF
\"Use Original\" mode to reference external textures.
:::
::::
:::::
