::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#popup .section}
[]{#class-popup}

# Popup

**Inherits:** :ref:\`Window\<class_Window\>\` **\<**
:ref:\`Viewport\<class_Viewport\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`PopupMenu\<class_PopupMenu\>\`,
:ref:\`PopupPanel\<class_PopupPanel\>\`

Base class for contextual windows and panels with fixed position.

::: {#description .classref-introduction-group .section}
## Description

**Popup** is a base class for contextual windows and panels with fixed
position. It\'s a modal by default (see
:ref:\`Window.popup_window\<class_Window_property_popup_window\>\`) and
provides methods for implementing custom popup behavior.

**Note:** **Popup** is invisible by default. To make it visible, call
one of the `popup_*`{.docutils .literal} methods from
:ref:\`Window\<class_Window\>\` on the node, such as
:ref:\`Window.popup_centered_clamped()\<class_Window_method_popup_centered_clamped\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ------------------- ---------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   borderless          `true`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_borderless\>\`)
  :ref:\`bool\<class_bool\>\`   maximize_disabled   `true`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_maximize_disabled\>\`)
  :ref:\`bool\<class_bool\>\`   minimize_disabled   `true`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_minimize_disabled\>\`)
  :ref:\`bool\<class_bool\>\`   popup_window        `true`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_popup_window\>\`)
  :ref:\`bool\<class_bool\>\`   popup_wm_hint       `true`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_popup_wm_hint\>\`)
  :ref:\`bool\<class_bool\>\`   transient           `true`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_transient\>\`)
  :ref:\`bool\<class_bool\>\`   unresizable         `true`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_unresizable\>\`)
  :ref:\`bool\<class_bool\>\`   visible             `false`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_visible\>\`)
  :ref:\`bool\<class_bool\>\`   wrap_controls       `true`{.docutils .literal} (overrides :ref:\`Window\<class_Window_property_wrap_controls\>\`)
  ----------------------------- ------------------- ---------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**popup_hide**() :ref:\`🔗\<class_Popup_signal_popup_hide\>\`

Emitted when the popup is hidden.
:::
::::::
:::::::
