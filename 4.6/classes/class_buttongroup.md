:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#buttongroup .section}
[]{#class-buttongroup}

# ButtonGroup

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A group of buttons that doesn\'t allow more than one button to be
pressed at a time.

::: {#description .classref-introduction-group .section}
## Description

A group of :ref:\`BaseButton\<class_BaseButton\>\`-derived buttons. The
buttons in a **ButtonGroup** are treated like radio buttons: No more
than one button can be pressed at a time. Some types of buttons (such as
:ref:\`CheckBox\<class_CheckBox\>\`) may have a special appearance in
this state.

Every member of a **ButtonGroup** should have
:ref:\`BaseButton.toggle_mode\<class_BaseButton_property_toggle_mode\>\`
set to `true`{.docutils .literal}.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- -------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`allow_unpress\<class_ButtonGroup_property_allow_unpress\>\`   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   resource_local_to_scene                                              `true`{.docutils .literal} (overrides :ref:\`Resource\<class_Resource_property_resource_local_to_scene\>\`)
  ----------------------------- -------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- ------------------------------------------------------------------------------
  :ref:\`Array\<class_Array\>\`\[:ref:\`BaseButton\<class_BaseButton\>\`\]   :ref:\`get_buttons\<class_ButtonGroup_method_get_buttons\>\`()
  :ref:\`BaseButton\<class_BaseButton\>\`                                    :ref:\`get_pressed_button\<class_ButtonGroup_method_get_pressed_button\>\`()
  -------------------------------------------------------------------------- ------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**pressed**(button: :ref:\`BaseButton\<class_BaseButton\>\`)
:ref:\`🔗\<class_ButtonGroup_signal_pressed\>\`

Emitted when one of the buttons of the group is pressed.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **allow_unpress** = `false`{.docutils
.literal} :ref:\`🔗\<class_ButtonGroup_property_allow_unpress\>\`

- \|void\| **set_allow_unpress**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_allow_unpress**()

If `true`{.docutils .literal}, it is possible to unpress all buttons in
this **ButtonGroup**.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Array\<class_Array\>\`\[:ref:\`BaseButton\<class_BaseButton\>\`\]
**get_buttons**() :ref:\`🔗\<class_ButtonGroup_method_get_buttons\>\`

Returns an :ref:\`Array\<class_Array\>\` of
:ref:\`Button\<class_Button\>\`s who have this as their **ButtonGroup**
(see
:ref:\`BaseButton.button_group\<class_BaseButton_property_button_group\>\`).

------------------------------------------------------------------------

:ref:\`BaseButton\<class_BaseButton\>\` **get_pressed_button**()
:ref:\`🔗\<class_ButtonGroup_method_get_pressed_button\>\`

Returns the current pressed button.
:::
:::::::::
::::::::::
