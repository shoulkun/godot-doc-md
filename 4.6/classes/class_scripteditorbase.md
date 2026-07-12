:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#scripteditorbase .section}
[]{#class-scripteditorbase}

# ScriptEditorBase

**Inherits:** :ref:\`VBoxContainer\<class_VBoxContainer\>\` **\<**
:ref:\`BoxContainer\<class_BoxContainer\>\` **\<**
:ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Base editor for editing scripts in the
:ref:\`ScriptEditor\<class_ScriptEditor\>\`.

::: {#description .classref-introduction-group .section}
## Description

Base editor for editing scripts in the
:ref:\`ScriptEditor\<class_ScriptEditor\>\`. This does not include
documentation items.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                            :ref:\`add_syntax_highlighter\<class_ScriptEditorBase_method_add_syntax_highlighter\>\`(highlighter: :ref:\`EditorSyntaxHighlighter\<class_EditorSyntaxHighlighter\>\`)
  :ref:\`Control\<class_Control\>\`   :ref:\`get_base_editor\<class_ScriptEditorBase_method_get_base_editor\>\`() \|const\|
  ----------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**edited_script_changed**()
:ref:\`🔗\<class_ScriptEditorBase_signal_edited_script_changed\>\`

Emitted after script validation.

------------------------------------------------------------------------

**go_to_help**(what: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ScriptEditorBase_signal_go_to_help\>\`

Emitted when the user requests a specific documentation page.

------------------------------------------------------------------------

**go_to_method**(script: :ref:\`Object\<class_Object\>\`, method:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ScriptEditorBase_signal_go_to_method\>\`

Emitted when the user requests to view a specific method of a script,
similar to
:ref:\`request_open_script_at_line\<class_ScriptEditorBase_signal_request_open_script_at_line\>\`.

------------------------------------------------------------------------

**name_changed**()
:ref:\`🔗\<class_ScriptEditorBase_signal_name_changed\>\`

Emitted after script validation or when the edited resource has changed.

------------------------------------------------------------------------

**replace_in_files_requested**(text: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ScriptEditorBase_signal_replace_in_files_requested\>\`

Emitted when the user request to find and replace text in the file
system.

------------------------------------------------------------------------

**request_help**(topic: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ScriptEditorBase_signal_request_help\>\`

Emitted when the user requests contextual help.

------------------------------------------------------------------------

**request_open_script_at_line**(script: :ref:\`Object\<class_Object\>\`,
line: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ScriptEditorBase_signal_request_open_script_at_line\>\`

Emitted when the user requests to view a specific line of a script,
similar to
:ref:\`go_to_method\<class_ScriptEditorBase_signal_go_to_method\>\`.

------------------------------------------------------------------------

**request_save_history**()
:ref:\`🔗\<class_ScriptEditorBase_signal_request_save_history\>\`

Emitted when the user contextual goto and the item is in the same
script.

------------------------------------------------------------------------

**request_save_previous_state**(state:
:ref:\`Dictionary\<class_Dictionary\>\`)
:ref:\`🔗\<class_ScriptEditorBase_signal_request_save_previous_state\>\`

Emitted when the user changes current script or moves caret by 10 or
more columns within the same script.

------------------------------------------------------------------------

**search_in_files_requested**(text: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_ScriptEditorBase_signal_search_in_files_requested\>\`

Emitted when the user request to search text in the file system.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_syntax_highlighter**(highlighter:
:ref:\`EditorSyntaxHighlighter\<class_EditorSyntaxHighlighter\>\`)
:ref:\`🔗\<class_ScriptEditorBase_method_add_syntax_highlighter\>\`

Adds an
:ref:\`EditorSyntaxHighlighter\<class_EditorSyntaxHighlighter\>\` to the
open script.

------------------------------------------------------------------------

:ref:\`Control\<class_Control\>\` **get_base_editor**() \|const\|
:ref:\`🔗\<class_ScriptEditorBase_method_get_base_editor\>\`

Returns the underlying :ref:\`Control\<class_Control\>\` used for
editing scripts. For text scripts, this is a
:ref:\`CodeEdit\<class_CodeEdit\>\`.
:::
:::::::
::::::::
