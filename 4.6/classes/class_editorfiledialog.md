::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#editorfiledialog .section}
[]{#class-editorfiledialog}

# EditorFileDialog

**Inherits:** :ref:\`FileDialog\<class_FileDialog\>\` **\<**
:ref:\`ConfirmationDialog\<class_ConfirmationDialog\>\` **\<**
:ref:\`AcceptDialog\<class_AcceptDialog\>\` **\<**
:ref:\`Window\<class_Window\>\` **\<**
:ref:\`Viewport\<class_Viewport\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

A modified version of :ref:\`FileDialog\<class_FileDialog\>\` used by
the editor.

::: {#description .classref-introduction-group .section}
## Description

**EditorFileDialog** is a :ref:\`FileDialog\<class_FileDialog\>\`
tweaked to work in the editor. It automatically handles favorite and
recent directory lists, and synchronizes some properties with their
corresponding editor settings.

**EditorFileDialog** will automatically show a native dialog based on
the
:ref:\`EditorSettings.interface/editor/use_native_file_dialogs\<class_EditorSettings_property_interface/editor/use_native_file_dialogs\>\`
editor setting and ignores
:ref:\`FileDialog.use_native_dialog\<class_FileDialog_property_use_native_dialog\>\`.

**Note:** **EditorFileDialog** is invisible by default. To make it
visible, call one of the `popup_*`{.docutils .literal} methods from
:ref:\`Window\<class_Window\>\` on the node, such as
:ref:\`Window.popup_centered_clamped()\<class_Window_method_popup_centered_clamped\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ------------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`disable_overwrite_warning\<class_EditorFileDialog_property_disable_overwrite_warning\>\`   `false`{.docutils .literal}
  ----------------------------- ------------------------------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`add_side_menu\<class_EditorFileDialog_method_add_side_menu\>\`(menu: :ref:\`Control\<class_Control\>\`, title: :ref:\`String\<class_String\>\` = \"\")
  ---------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **disable_overwrite_warning** =
`false`{.docutils .literal}
:ref:\`🔗\<class_EditorFileDialog_property_disable_overwrite_warning\>\`

- \|void\| **set_disable_overwrite_warning**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_overwrite_warning_disabled**()

**Deprecated:** Use
:ref:\`FileDialog.overwrite_warning_enabled\<class_FileDialog_property_overwrite_warning_enabled\>\`
instead.

If `true`{.docutils .literal}, the **EditorFileDialog** will not warn
the user before overwriting files.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_side_menu**(menu: :ref:\`Control\<class_Control\>\`,
title: :ref:\`String\<class_String\>\` = \"\")
:ref:\`🔗\<class_EditorFileDialog_method_add_side_menu\>\`

**Deprecated:** This feature is no longer supported.

This method is kept for compatibility and does nothing. As an
alternative, you can display another dialog after showing the file
dialog.
:::
::::::::
:::::::::
