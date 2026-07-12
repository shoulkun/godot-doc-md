::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#openxractionset .section}
[]{#class-openxractionset}

# OpenXRActionSet

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Collection of :ref:\`OpenXRAction\<class_OpenXRAction\>\` resources that
make up an action set.

::: {#description .classref-introduction-group .section}
## Description

Action sets in OpenXR define a collection of actions that can be
activated in unison. This allows games to easily change between
different states that require different inputs or need to reinterpret
inputs. For instance we could have an action set that is active when a
menu is open, an action set that is active when the player is freely
walking around and an action set that is active when the player is
controlling a vehicle.

Action sets can contain the same action with the same name, if such
action sets are active at the same time the action set with the highest
priority defines which binding is active.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- -------------------------------------------------------------------------- --------------------------
  :ref:\`Array\<class_Array\>\`     :ref:\`actions\<class_OpenXRActionSet_property_actions\>\`                 `[]`{.docutils .literal}
  :ref:\`String\<class_String\>\`   :ref:\`localized_name\<class_OpenXRActionSet_property_localized_name\>\`   `""`{.docutils .literal}
  :ref:\`int\<class_int\>\`         :ref:\`priority\<class_OpenXRActionSet_property_priority\>\`               `0`{.docutils .literal}
  --------------------------------- -------------------------------------------------------------------------- --------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------- ---------------------------------------------------------------------------------------------------------------------------
  \|void\|                    :ref:\`add_action\<class_OpenXRActionSet_method_add_action\>\`(action: :ref:\`OpenXRAction\<class_OpenXRAction\>\`)
  :ref:\`int\<class_int\>\`   :ref:\`get_action_count\<class_OpenXRActionSet_method_get_action_count\>\`() \|const\|
  \|void\|                    :ref:\`remove_action\<class_OpenXRActionSet_method_remove_action\>\`(action: :ref:\`OpenXRAction\<class_OpenXRAction\>\`)
  --------------------------- ---------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Array\<class_Array\>\` **actions** = `[]`{.docutils .literal}
:ref:\`🔗\<class_OpenXRActionSet_property_actions\>\`

- \|void\| **set_actions**(value: :ref:\`Array\<class_Array\>\`)
- :ref:\`Array\<class_Array\>\` **get_actions**()

Collection of actions for this action set.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **localized_name** = `""`{.docutils
.literal} :ref:\`🔗\<class_OpenXRActionSet_property_localized_name\>\`

- \|void\| **set_localized_name**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_localized_name**()

The localized name of this action set.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **priority** = `0`{.docutils .literal}
:ref:\`🔗\<class_OpenXRActionSet_property_priority\>\`

- \|void\| **set_priority**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_priority**()

The priority for this action set.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_action**(action:
:ref:\`OpenXRAction\<class_OpenXRAction\>\`)
:ref:\`🔗\<class_OpenXRActionSet_method_add_action\>\`

Add an action to this action set.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_action_count**() \|const\|
:ref:\`🔗\<class_OpenXRActionSet_method_get_action_count\>\`

Retrieve the number of actions in our action set.

------------------------------------------------------------------------

\|void\| **remove_action**(action:
:ref:\`OpenXRAction\<class_OpenXRAction\>\`)
:ref:\`🔗\<class_OpenXRActionSet_method_remove_action\>\`

Remove an action from this action set.
:::
::::::::
:::::::::
