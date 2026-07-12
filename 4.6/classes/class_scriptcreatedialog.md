::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#scriptcreatedialog .section}
[]{#class-scriptcreatedialog}

# ScriptCreateDialog

**Inherits:** :ref:\`ConfirmationDialog\<class_ConfirmationDialog\>\`
**\<** :ref:\`AcceptDialog\<class_AcceptDialog\>\` **\<**
:ref:\`Window\<class_Window\>\` **\<**
:ref:\`Viewport\<class_Viewport\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

Godot editor\'s popup dialog for creating new
:ref:\`Script\<class_Script\>\` files.

::: {#description .classref-introduction-group .section}
## Description

The **ScriptCreateDialog** creates script files according to a given
template for a given scripting language. The standard use is to
configure its fields prior to calling one of the
:ref:\`Window.popup()\<class_Window_method_popup\>\` methods.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- ------------------- ----------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`       dialog_hide_on_ok   `false`{.docutils .literal} (overrides :ref:\`AcceptDialog\<class_AcceptDialog_property_dialog_hide_on_ok\>\`)
  :ref:\`String\<class_String\>\`   ok_button_text      `"Create"`{.docutils .literal} (overrides :ref:\`AcceptDialog\<class_AcceptDialog_property_ok_button_text\>\`)
  :ref:\`String\<class_String\>\`   title               `"Attach Node Script"`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_title\>\`)
  --------------------------------- ------------------- ----------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|   :ref:\`config\<class_ScriptCreateDialog_method_config\>\`(inherits: :ref:\`String\<class_String\>\`, path: :ref:\`String\<class_String\>\`, built_in_enabled: :ref:\`bool\<class_bool\>\` = true, load_enabled: :ref:\`bool\<class_bool\>\` = true)
  ---------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**script_created**(script: :ref:\`Script\<class_Script\>\`)
:ref:\`🔗\<class_ScriptCreateDialog_signal_script_created\>\`

Emitted when the user clicks the OK button.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **config**(inherits: :ref:\`String\<class_String\>\`, path:
:ref:\`String\<class_String\>\`, built_in_enabled:
:ref:\`bool\<class_bool\>\` = true, load_enabled:
:ref:\`bool\<class_bool\>\` = true)
:ref:\`🔗\<class_ScriptCreateDialog_method_config\>\`

Prefills required fields to configure the ScriptCreateDialog for use.
:::
::::::::
:::::::::
