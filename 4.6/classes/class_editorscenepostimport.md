:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#editorscenepostimport .section}
[]{#class-editorscenepostimport}

# EditorScenePostImport

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Post-processes scenes after import.

::: {#description .classref-introduction-group .section}
## Description

Imported scenes can be automatically modified right after import by
setting their **Custom Script** Import property to a `tool`{.docutils
.literal} script that inherits from this class.

The
:ref:\`_post_import()\<class_EditorScenePostImport_private_method__post_import\>\`
callback receives the imported scene\'s root node and returns the
modified version of the scene:
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Importing 3D scenes: Configuration: Using import scripts for
  automation](../tutorials/assets_pipeline/importing_3d_scenes/import_configuration.html#using-import-scripts-for-automation){.reference
  .external}
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------- -------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Object\<class_Object\>\`   :ref:\`_post_import\<class_EditorScenePostImport_private_method__post_import\>\`(scene: :ref:\`Node\<class_Node\>\`) \|virtual\|
  :ref:\`String\<class_String\>\`   :ref:\`get_source_file\<class_EditorScenePostImport_method_get_source_file\>\`() \|const\|
  --------------------------------- -------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Object\<class_Object\>\` **_post_import**(scene:
:ref:\`Node\<class_Node\>\`) \|virtual\|
:ref:\`🔗\<class_EditorScenePostImport_private_method__post_import\>\`

Called after the scene was imported. This method must return the
modified version of the scene.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_source_file**() \|const\|
:ref:\`🔗\<class_EditorScenePostImport_method_get_source_file\>\`

Returns the source file path which got imported (e.g.
[`res://scene.dae`{.docutils .literal}](.pre)).
:::
:::::::
::::::::
