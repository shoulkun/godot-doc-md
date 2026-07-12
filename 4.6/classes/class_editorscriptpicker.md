::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#editorscriptpicker .section}
[]{#class-editorscriptpicker}

# EditorScriptPicker

**Inherits:**
:ref:\`EditorResourcePicker\<class_EditorResourcePicker\>\` **\<**
:ref:\`HBoxContainer\<class_HBoxContainer\>\` **\<**
:ref:\`BoxContainer\<class_BoxContainer\>\` **\<**
:ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Godot editor\'s control for selecting the `script`{.docutils .literal}
property of a :ref:\`Node\<class_Node\>\`.

::: {#description .classref-introduction-group .section}
## Description

Similar to :ref:\`EditorResourcePicker\<class_EditorResourcePicker\>\`
this :ref:\`Control\<class_Control\>\` node is used in the editor\'s
Inspector dock, but only to edit the `script`{.docutils .literal}
property of a :ref:\`Node\<class_Node\>\`. Default options for creating
new resources of all possible subtypes are replaced with dedicated
buttons that open the \"Attach Node Script\" dialog. Can be used with
:ref:\`EditorInspectorPlugin\<class_EditorInspectorPlugin\>\` to
recreate the same behavior.

**Note:** You must set the
:ref:\`script_owner\<class_EditorScriptPicker_property_script_owner\>\`
for the custom context menu items to work.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- -------------------------------------------------------------------------
  :ref:\`Node\<class_Node\>\`   :ref:\`script_owner\<class_EditorScriptPicker_property_script_owner\>\`
  ----------------------------- -------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Node\<class_Node\>\` **script_owner**
:ref:\`🔗\<class_EditorScriptPicker_property_script_owner\>\`

- \|void\| **set_script_owner**(value: :ref:\`Node\<class_Node\>\`)
- :ref:\`Node\<class_Node\>\` **get_script_owner**()

The owner :ref:\`Node\<class_Node\>\` of the script property that holds
the edited resource.
:::
::::::
:::::::
