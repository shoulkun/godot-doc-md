::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#confirmationdialog .section}
[]{#class-confirmationdialog}

# ConfirmationDialog

**Inherits:** :ref:\`AcceptDialog\<class_AcceptDialog\>\` **\<**
:ref:\`Window\<class_Window\>\` **\<**
:ref:\`Viewport\<class_Viewport\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`EditorCommandPalette\<class_EditorCommandPalette\>\`,
:ref:\`FileDialog\<class_FileDialog\>\`,
:ref:\`ScriptCreateDialog\<class_ScriptCreateDialog\>\`

A dialog used for confirmation of actions.

::: {#description .classref-introduction-group .section}
## Description

A dialog used for confirmation of actions. This window is similar to
:ref:\`AcceptDialog\<class_AcceptDialog\>\`, but pressing its Cancel
button can have a different outcome from pressing the OK button. The
order of the two buttons varies depending on the host OS.

To get cancel action, you can use:

**Note:** :ref:\`AcceptDialog\<class_AcceptDialog\>\` is invisible by
default. To make it visible, call one of the `popup_*`{.docutils
.literal} methods from :ref:\`Window\<class_Window\>\` on the node, such
as
:ref:\`Window.popup_centered_clamped()\<class_Window_method_popup_centered_clamped\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- ------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`String\<class_String\>\`       :ref:\`cancel_button_text\<class_ConfirmationDialog_property_cancel_button_text\>\`   `"Cancel"`{.docutils .literal}
  :ref:\`Vector2i\<class_Vector2i\>\`   min_size                                                                              `Vector2i(200, 70)`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_min_size\>\`)
  :ref:\`Vector2i\<class_Vector2i\>\`   size                                                                                  `Vector2i(200, 100)`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_size\>\`)
  :ref:\`String\<class_String\>\`       title                                                                                 `"Please `{.docutils .literal}[`Confirm..."`{.docutils .literal}](.pre) (overrides :ref:\`Window\<class_Window_property_title\>\`)
  ------------------------------------- ------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------- -----------------------------------------------------------------------------------
  :ref:\`Button\<class_Button\>\`   :ref:\`get_cancel_button\<class_ConfirmationDialog_method_get_cancel_button\>\`()
  --------------------------------- -----------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **cancel_button_text** =
`"Cancel"`{.docutils .literal}
:ref:\`🔗\<class_ConfirmationDialog_property_cancel_button_text\>\`

- \|void\| **set_cancel_button_text**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_cancel_button_text**()

The text displayed by the cancel button (see
:ref:\`get_cancel_button()\<class_ConfirmationDialog_method_get_cancel_button\>\`).
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Button\<class_Button\>\` **get_cancel_button**()
:ref:\`🔗\<class_ConfirmationDialog_method_get_cancel_button\>\`

Returns the cancel button.

**Warning:** This is a required internal node, removing and freeing it
may cause a crash. If you wish to hide it or any of its children, use
their :ref:\`CanvasItem.visible\<class_CanvasItem_property_visible\>\`
property.
:::
::::::::
:::::::::
