::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#editorscript .section}
[]{#class-editorscript}

# EditorScript

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Base script that can be used to add extension functions to the editor.

::: {#description .classref-introduction-group .section}
## Description

Scripts extending this class and implementing its
:ref:\`_run()\<class_EditorScript_private_method__run\>\` method can
be executed from the Script Editor\'s **File \> Run** menu option (or by
pressing :kbd:\`Ctrl + Shift + X\`) while the editor is running. This is
useful for adding custom in-editor functionality to Godot. For more
complex additions, consider using
:ref:\`EditorPlugin\<class_EditorPlugin\>\`s instead.

If a script extending this class also has a global class name, it will
be included in the editor\'s command palette.

**Note:** Extending scripts need to have `tool`{.docutils .literal} mode
enabled.

**Example:** Running the following script prints \"Hello from the Godot
Editor!\":

**Note:** EditorScript is :ref:\`RefCounted\<class_RefCounted\>\`,
meaning it is destroyed when nothing references it. This can cause
errors during asynchronous operations if there are no references to the
script.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------- ------------------------------------------------------------------------------------------------------
  \|void\|                                            :ref:\`_run\<class_EditorScript_private_method__run\>\`() \|virtual\| \|required\|
  \|void\|                                            :ref:\`add_root_node\<class_EditorScript_method_add_root_node\>\`(node: :ref:\`Node\<class_Node\>\`)
  :ref:\`EditorInterface\<class_EditorInterface\>\`   :ref:\`get_editor_interface\<class_EditorScript_method_get_editor_interface\>\`() \|const\|
  :ref:\`Node\<class_Node\>\`                         :ref:\`get_scene\<class_EditorScript_method_get_scene\>\`() \|const\|
  --------------------------------------------------- ------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_run**() \|virtual\| \|required\|
:ref:\`🔗\<class_EditorScript_private_method__run\>\`

This method is executed by the Editor when **File \> Run** is used.

------------------------------------------------------------------------

\|void\| **add_root_node**(node: :ref:\`Node\<class_Node\>\`)
:ref:\`🔗\<class_EditorScript_method_add_root_node\>\`

**Deprecated:** Use
:ref:\`EditorInterface.add_root_node()\<class_EditorInterface_method_add_root_node\>\`
instead.

Makes `node`{.docutils .literal} root of the currently opened scene.
Only works if the scene is empty. If the `node`{.docutils .literal} is a
scene instance, an inheriting scene will be created.

------------------------------------------------------------------------

:ref:\`EditorInterface\<class_EditorInterface\>\`
**get_editor_interface**() \|const\|
:ref:\`🔗\<class_EditorScript_method_get_editor_interface\>\`

**Deprecated:** :ref:\`EditorInterface\<class_EditorInterface\>\` is a
global singleton and can be accessed directly by its name.

Returns the :ref:\`EditorInterface\<class_EditorInterface\>\` singleton
instance.

------------------------------------------------------------------------

:ref:\`Node\<class_Node\>\` **get_scene**() \|const\|
:ref:\`🔗\<class_EditorScript_method_get_scene\>\`

**Deprecated:** Use
:ref:\`EditorInterface.get_edited_scene_root()\<class_EditorInterface_method_get_edited_scene_root\>\`
instead.

Returns the edited (current) scene\'s root :ref:\`Node\<class_Node\>\`.
Equivalent of
:ref:\`EditorInterface.get_edited_scene_root()\<class_EditorInterface_method_get_edited_scene_root\>\`.
:::
::::::
:::::::
