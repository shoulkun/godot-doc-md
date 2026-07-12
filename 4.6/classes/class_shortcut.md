::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#shortcut .section}
[]{#class-shortcut}

# Shortcut

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A shortcut for binding input.

::: {#description .classref-introduction-group .section}
## Description

Shortcuts (also known as hotkeys) are containers of
:ref:\`InputEvent\<class_InputEvent\>\` resources. They are commonly
used to interact with a :ref:\`Control\<class_Control\>\` element from
an :ref:\`InputEvent\<class_InputEvent\>\`.

One shortcut can contain multiple
:ref:\`InputEvent\<class_InputEvent\>\` resources, making it possible to
trigger one action with multiple different inputs.

**Example:** Capture the :kbd:\`Ctrl + S\` shortcut using a **Shortcut**
resource:
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- --------------------------------------------------- --------------------------
  :ref:\`Array\<class_Array\>\`   :ref:\`events\<class_Shortcut_property_events\>\`   `[]`{.docutils .literal}
  ------------------------------- --------------------------------------------------- --------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------- -------------------------------------------------------------------------------------------------------------------------
  :ref:\`String\<class_String\>\`   :ref:\`get_as_text\<class_Shortcut_method_get_as_text\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`       :ref:\`has_valid_event\<class_Shortcut_method_has_valid_event\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`       :ref:\`matches_event\<class_Shortcut_method_matches_event\>\`(event: :ref:\`InputEvent\<class_InputEvent\>\`) \|const\|
  --------------------------------- -------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Array\<class_Array\>\` **events** = `[]`{.docutils .literal}
:ref:\`🔗\<class_Shortcut_property_events\>\`

- \|void\| **set_events**(value: :ref:\`Array\<class_Array\>\`)
- :ref:\`Array\<class_Array\>\` **get_events**()

The shortcut\'s :ref:\`InputEvent\<class_InputEvent\>\` array.

Generally the :ref:\`InputEvent\<class_InputEvent\>\` used is an
:ref:\`InputEventKey\<class_InputEventKey\>\`, though it can be any
:ref:\`InputEvent\<class_InputEvent\>\`, including an
:ref:\`InputEventAction\<class_InputEventAction\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`String\<class_String\>\` **get_as_text**() \|const\|
:ref:\`🔗\<class_Shortcut_method_get_as_text\>\`

Returns the shortcut\'s first valid
:ref:\`InputEvent\<class_InputEvent\>\` as a
:ref:\`String\<class_String\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_valid_event**() \|const\|
:ref:\`🔗\<class_Shortcut_method_has_valid_event\>\`

Returns whether :ref:\`events\<class_Shortcut_property_events\>\`
contains an :ref:\`InputEvent\<class_InputEvent\>\` which is valid.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **matches_event**(event:
:ref:\`InputEvent\<class_InputEvent\>\`) \|const\|
:ref:\`🔗\<class_Shortcut_method_matches_event\>\`

Returns whether any :ref:\`InputEvent\<class_InputEvent\>\` in
:ref:\`events\<class_Shortcut_property_events\>\` equals
`event`{.docutils .literal}. This uses
:ref:\`InputEvent.is_match()\<class_InputEvent_method_is_match\>\` to
compare events.
:::
::::::::
:::::::::
