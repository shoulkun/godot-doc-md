::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#openxraction .section}
[]{#class-openxraction}

# OpenXRAction

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

An OpenXR action.

::: {#description .classref-introduction-group .section}
## Description

This resource defines an OpenXR action. Actions can be used both for
inputs (buttons, joysticks, triggers, etc.) and outputs (haptics).

OpenXR performs automatic conversion between action type and input type
whenever possible. An analog trigger bound to a boolean action will thus
return `false`{.docutils .literal} if the trigger is depressed and
`true`{.docutils .literal} if pressed fully.

Actions are not directly bound to specific devices, instead OpenXR
recognizes a limited number of top level paths that identify devices by
usage. We can restrict which devices an action can be bound to by these
top level paths. For instance an action that should only be used for
hand held controllers can have the top level paths \"/user/hand/left\"
and \"/user/hand/right\" associated with them. See the [reserved path
section in the OpenXR
specification](https://www.khronos.org/registry/OpenXR/specs/1.0/html/xrspec.html#semantic-path-reserved){.reference
.external} for more info on the top level paths.

Note that the name of the resource is used to register the action with.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------- ----------------------------------------------------------------------- -------------------------------------------
  :ref:\`ActionType\<enum_OpenXRAction_ActionType\>\`     :ref:\`action_type\<class_OpenXRAction_property_action_type\>\`         `1`{.docutils .literal}
  :ref:\`String\<class_String\>\`                         :ref:\`localized_name\<class_OpenXRAction_property_localized_name\>\`   `""`{.docutils .literal}
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`toplevel_paths\<class_OpenXRAction_property_toplevel_paths\>\`   `PackedStringArray()`{.docutils .literal}
  ------------------------------------------------------- ----------------------------------------------------------------------- -------------------------------------------
:::

------------------------------------------------------------------------

:::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ActionType**: :ref:\`🔗\<enum_OpenXRAction_ActionType\>\`

:ref:\`ActionType\<enum_OpenXRAction_ActionType\>\`
**OPENXR_ACTION_BOOL** = `0`{.docutils .literal}

This action provides a boolean value.

:ref:\`ActionType\<enum_OpenXRAction_ActionType\>\`
**OPENXR_ACTION_FLOAT** = `1`{.docutils .literal}

This action provides a float value between `0.0`{.docutils .literal} and
`1.0`{.docutils .literal} for any analog input such as triggers.

:ref:\`ActionType\<enum_OpenXRAction_ActionType\>\`
**OPENXR_ACTION_VECTOR2** = `2`{.docutils .literal}

This action provides a :ref:\`Vector2\<class_Vector2\>\` value and can
be bound to embedded trackpads and joysticks.

:ref:\`ActionType\<enum_OpenXRAction_ActionType\>\`
**OPENXR_ACTION_POSE** = `3`{.docutils .literal}

::: {.contribute .docutils .container}
There is currently no description for this enum. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::
::::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`ActionType\<enum_OpenXRAction_ActionType\>\` **action_type** =
`1`{.docutils .literal}
:ref:\`🔗\<class_OpenXRAction_property_action_type\>\`

- \|void\| **set_action_type**(value:
  :ref:\`ActionType\<enum_OpenXRAction_ActionType\>\`)
- :ref:\`ActionType\<enum_OpenXRAction_ActionType\>\`
  **get_action_type**()

The type of action.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **localized_name** = `""`{.docutils
.literal} :ref:\`🔗\<class_OpenXRAction_property_localized_name\>\`

- \|void\| **set_localized_name**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_localized_name**()

The localized description of this action.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\` **toplevel_paths**
= `PackedStringArray()`{.docutils .literal}
:ref:\`🔗\<class_OpenXRAction_property_toplevel_paths\>\`

- \|void\| **set_toplevel_paths**(value:
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`)
- :ref:\`PackedStringArray\<class_PackedStringArray\>\`
  **get_toplevel_paths**()

A collections of toplevel paths to which this action can be bound.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedStringArray\<class_PackedStringArray\>\` for more details.
:::
::::::::
:::::::::
