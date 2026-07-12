::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#inputeventshortcut .section}
[]{#class-inputeventshortcut}

# InputEventShortcut

**Inherits:** :ref:\`InputEvent\<class_InputEvent\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Represents a triggered keyboard :ref:\`Shortcut\<class_Shortcut\>\`.

::: {#description .classref-introduction-group .section}
## Description

InputEventShortcut is a special event that can be received in
:ref:\`Node._input()\<class_Node_private_method__input\>\`,
:ref:\`Node._shortcut_input()\<class_Node_private_method__shortcut_input\>\`,
and
:ref:\`Node._unhandled_input()\<class_Node_private_method__unhandled_input\>\`.
It is typically sent by the editor\'s Command Palette to trigger
actions, but can also be sent manually using
:ref:\`Viewport.push_input()\<class_Viewport_method_push_input\>\`.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- -----------------------------------------------------------------
  :ref:\`Shortcut\<class_Shortcut\>\`   :ref:\`shortcut\<class_InputEventShortcut_property_shortcut\>\`
  ------------------------------------- -----------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Shortcut\<class_Shortcut\>\` **shortcut**
:ref:\`🔗\<class_InputEventShortcut_property_shortcut\>\`

- \|void\| **set_shortcut**(value: :ref:\`Shortcut\<class_Shortcut\>\`)
- :ref:\`Shortcut\<class_Shortcut\>\` **get_shortcut**()

The :ref:\`Shortcut\<class_Shortcut\>\` represented by this event. Its
:ref:\`Shortcut.matches_event()\<class_Shortcut_method_matches_event\>\`
method will always return `true`{.docutils .literal} for this event.
:::
::::::
:::::::
