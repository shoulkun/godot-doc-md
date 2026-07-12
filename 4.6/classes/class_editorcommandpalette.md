:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#editorcommandpalette .section}
[]{#class-editorcommandpalette}

# EditorCommandPalette

**Inherits:** :ref:\`ConfirmationDialog\<class_ConfirmationDialog\>\`
**\<** :ref:\`AcceptDialog\<class_AcceptDialog\>\` **\<**
:ref:\`Window\<class_Window\>\` **\<**
:ref:\`Viewport\<class_Viewport\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

Godot editor\'s command palette.

::: {#description .classref-introduction-group .section}
## Description

Object that holds all the available Commands and their shortcuts text.
These Commands can be accessed through **Editor \> Command Palette**
menu.

Command key names use slash delimiters to distinguish sections, for
example: `"example/command1"`{.docutils .literal} then
`example`{.docutils .literal} will be the section name.

**Note:** This class shouldn\'t be instantiated directly. Instead,
access the singleton using
:ref:\`EditorInterface.get_command_palette()\<class_EditorInterface_method_get_command_palette\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ------------------- ----------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   dialog_hide_on_ok   `false`{.docutils .literal} (overrides :ref:\`AcceptDialog\<class_AcceptDialog_property_dialog_hide_on_ok\>\`)
  ----------------------------- ------------------- ----------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`add_command\<class_EditorCommandPalette_method_add_command\>\`(command_name: :ref:\`String\<class_String\>\`, key_name: :ref:\`String\<class_String\>\`, binded_callable: :ref:\`Callable\<class_Callable\>\`, shortcut_text: :ref:\`String\<class_String\>\` = \"None\")
  \|void\|   :ref:\`remove_command\<class_EditorCommandPalette_method_remove_command\>\`(key_name: :ref:\`String\<class_String\>\`)
  ---------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_command**(command_name: :ref:\`String\<class_String\>\`,
key_name: :ref:\`String\<class_String\>\`, binded_callable:
:ref:\`Callable\<class_Callable\>\`, shortcut_text:
:ref:\`String\<class_String\>\` = \"None\")
:ref:\`🔗\<class_EditorCommandPalette_method_add_command\>\`

Adds a custom command to EditorCommandPalette.

- `command_name`{.docutils .literal}: :ref:\`String\<class_String\>\`
  (Name of the **Command**. This is displayed to the user.)
- `key_name`{.docutils .literal}: :ref:\`String\<class_String\>\` (Name
  of the key for a particular **Command**. This is used to uniquely
  identify the **Command**.)
- `binded_callable`{.docutils .literal}:
  :ref:\`Callable\<class_Callable\>\` (Callable of the **Command**. This
  will be executed when the **Command** is selected.)
- `shortcut_text`{.docutils .literal}: :ref:\`String\<class_String\>\`
  (Shortcut text of the **Command** if available.)

------------------------------------------------------------------------

\|void\| **remove_command**(key_name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_EditorCommandPalette_method_remove_command\>\`

Removes the custom command from EditorCommandPalette.

- `key_name`{.docutils .literal}: :ref:\`String\<class_String\>\` (Name
  of the key for a particular **Command**.)
:::
:::::::
::::::::
