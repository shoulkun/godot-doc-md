:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#editortoaster .section}
[]{#class-editortoaster}

# EditorToaster

**Inherits:** :ref:\`HBoxContainer\<class_HBoxContainer\>\` **\<**
:ref:\`BoxContainer\<class_BoxContainer\>\` **\<**
:ref:\`Container\<class_Container\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Manages toast notifications within the editor.

::: {#description .classref-introduction-group .section}
## Description

This object manages the functionality and display of toast notifications
within the editor, ensuring immediate and informative alerts are
presented to the user.

**Note:** This class shouldn\'t be instantiated directly. Instead,
access the singleton using
:ref:\`EditorInterface.get_editor_toaster()\<class_EditorInterface_method_get_editor_toaster\>\`.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`push_toast\<class_EditorToaster_method_push_toast\>\`(message: :ref:\`String\<class_String\>\`, severity: :ref:\`Severity\<enum_EditorToaster_Severity\>\` = 0, tooltip: :ref:\`String\<class_String\>\` = \"\")
  ---------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Severity**: :ref:\`🔗\<enum_EditorToaster_Severity\>\`

:ref:\`Severity\<enum_EditorToaster_Severity\>\` **SEVERITY_INFO** =
`0`{.docutils .literal}

Toast will display with an INFO severity.

:ref:\`Severity\<enum_EditorToaster_Severity\>\` **SEVERITY_WARNING** =
`1`{.docutils .literal}

Toast will display with a WARNING severity and have a corresponding
color.

:ref:\`Severity\<enum_EditorToaster_Severity\>\` **SEVERITY_ERROR** =
`2`{.docutils .literal}

Toast will display with an ERROR severity and have a corresponding
color.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **push_toast**(message: :ref:\`String\<class_String\>\`,
severity: :ref:\`Severity\<enum_EditorToaster_Severity\>\` = 0, tooltip:
:ref:\`String\<class_String\>\` = \"\")
:ref:\`🔗\<class_EditorToaster_method_push_toast\>\`

Pushes a toast notification to the editor for display.
:::
:::::::
::::::::
