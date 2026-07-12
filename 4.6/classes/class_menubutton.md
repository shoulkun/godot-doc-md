:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#menubutton .section}
[]{#class-menubutton}

# MenuButton

**Inherits:** :ref:\`Button\<class_Button\>\` **\<**
:ref:\`BaseButton\<class_BaseButton\>\` **\<**
:ref:\`Control\<class_Control\>\` **\<**
:ref:\`CanvasItem\<class_CanvasItem\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A button that brings up a :ref:\`PopupMenu\<class_PopupMenu\>\` when
clicked.

::: {#description .classref-introduction-group .section}
## Description

A button that brings up a :ref:\`PopupMenu\<class_PopupMenu\>\` when
clicked. To create new items inside this
:ref:\`PopupMenu\<class_PopupMenu\>\`, use
[`get_popup().add_item("My`{.docutils
.literal}](.pre)` Item Name")`{.docutils .literal}. You can also create
them directly from Godot editor\'s inspector.

See also :ref:\`BaseButton\<class_BaseButton\>\` which contains common
properties and methods associated with this node.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------- ----------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------
  :ref:\`ActionMode\<enum_BaseButton_ActionMode\>\`   action_mode                                                             `0`{.docutils .literal} (overrides :ref:\`BaseButton\<class_BaseButton_property_action_mode\>\`)
  :ref:\`bool\<class_bool\>\`                         flat                                                                    `true`{.docutils .literal} (overrides :ref:\`Button\<class_Button_property_flat\>\`)
  :ref:\`FocusMode\<enum_Control_FocusMode\>\`        focus_mode                                                              `3`{.docutils .literal} (overrides :ref:\`Control\<class_Control_property_focus_mode\>\`)
  :ref:\`int\<class_int\>\`                           :ref:\`item_count\<class_MenuButton_property_item_count\>\`             `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                         :ref:\`switch_on_hover\<class_MenuButton_property_switch_on_hover\>\`   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                         toggle_mode                                                             `true`{.docutils .literal} (overrides :ref:\`BaseButton\<class_BaseButton_property_toggle_mode\>\`)
  --------------------------------------------------- ----------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------- ------------------------------------------------------------------------------------------------------------------------
  :ref:\`PopupMenu\<class_PopupMenu\>\`   :ref:\`get_popup\<class_MenuButton_method_get_popup\>\`() \|const\|
  \|void\|                                :ref:\`set_disable_shortcuts\<class_MenuButton_method_set_disable_shortcuts\>\`(disabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                :ref:\`show_popup\<class_MenuButton_method_show_popup\>\`()
  --------------------------------------- ------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**about_to_popup**()
:ref:\`🔗\<class_MenuButton_signal_about_to_popup\>\`

Emitted when the :ref:\`PopupMenu\<class_PopupMenu\>\` of this
MenuButton is about to show.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **item_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_MenuButton_property_item_count\>\`

- \|void\| **set_item_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_item_count**()

The number of items currently in the list.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **switch_on_hover** = `false`{.docutils
.literal} :ref:\`🔗\<class_MenuButton_property_switch_on_hover\>\`

- \|void\| **set_switch_on_hover**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_switch_on_hover**()

If `true`{.docutils .literal}, when the cursor hovers above another
**MenuButton** within the same parent which also has
:ref:\`switch_on_hover\<class_MenuButton_property_switch_on_hover\>\`
enabled, it will close the current **MenuButton** and open the other
one.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`PopupMenu\<class_PopupMenu\>\` **get_popup**() \|const\|
:ref:\`🔗\<class_MenuButton_method_get_popup\>\`

Returns the :ref:\`PopupMenu\<class_PopupMenu\>\` contained in this
button.

**Warning:** This is a required internal node, removing and freeing it
may cause a crash. If you wish to hide it or any of its children, use
their :ref:\`Window.visible\<class_Window_property_visible\>\` property.

------------------------------------------------------------------------

\|void\| **set_disable_shortcuts**(disabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_MenuButton_method_set_disable_shortcuts\>\`

If `true`{.docutils .literal}, shortcuts are disabled and cannot be used
to trigger the button.

------------------------------------------------------------------------

\|void\| **show_popup**()
:ref:\`🔗\<class_MenuButton_method_show_popup\>\`

Adjusts popup position and sizing for the **MenuButton**, then shows the
:ref:\`PopupMenu\<class_PopupMenu\>\`. Prefer this over using
[`get_popup().popup()`{.docutils .literal}](.pre).
:::
:::::::::
::::::::::
