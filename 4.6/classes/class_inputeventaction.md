:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#inputeventaction .section}
[]{#class-inputeventaction}

# InputEventAction

**Inherits:** :ref:\`InputEvent\<class_InputEvent\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

An input event type for actions.

::: {#description .classref-introduction-group .section}
## Description

Contains a generic action which can be targeted from several types of
inputs. Actions and their events can be set in the **Input Map** tab in
**Project \> Project Settings**, or with the
:ref:\`InputMap\<class_InputMap\>\` class.

**Note:** Unlike the other :ref:\`InputEvent\<class_InputEvent\>\`
subclasses which map to unique physical events, this virtual one is not
emitted by the engine. This class is useful to emit actions manually
with
:ref:\`Input.parse_input_event()\<class_Input_method_parse_input_event\>\`,
which are then received in
:ref:\`Node._input()\<class_Node_private_method__input\>\`. To check
if a physical event matches an action from the Input Map, use
:ref:\`InputEvent.is_action()\<class_InputEvent_method_is_action\>\` and
:ref:\`InputEvent.is_action_pressed()\<class_InputEvent_method_is_action_pressed\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Using InputEvent:
  Actions](../tutorials/inputs/inputevent.html#actions){.reference
  .external}
- [2D Dodge The Creeps
  Demo](https://godotengine.org/asset-library/asset/2712){.reference
  .external}
- [3D Voxel
  Demo](https://godotengine.org/asset-library/asset/2755){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------- --------------------------------------------------------------------- ----------------------------------
  :ref:\`StringName\<class_StringName\>\`   :ref:\`action\<class_InputEventAction_property_action\>\`             `&""`{.docutils .literal}
  :ref:\`int\<class_int\>\`                 :ref:\`event_index\<class_InputEventAction_property_event_index\>\`   [`-1`{.docutils .literal}](.pre)
  :ref:\`bool\<class_bool\>\`               :ref:\`pressed\<class_InputEventAction_property_pressed\>\`           `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`             :ref:\`strength\<class_InputEventAction_property_strength\>\`         `1.0`{.docutils .literal}
  ----------------------------------------- --------------------------------------------------------------------- ----------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`StringName\<class_StringName\>\` **action** = `&""`{.docutils
.literal} :ref:\`🔗\<class_InputEventAction_property_action\>\`

- \|void\| **set_action**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_action**()

The action\'s name. This is usually the name of an existing action in
the :ref:\`InputMap\<class_InputMap\>\` which you want this custom event
to match.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **event_index** = [`-1`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_InputEventAction_property_event_index\>\`

- \|void\| **set_event_index**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_event_index**()

The real event index in action this event corresponds to (from events
defined for this action in the :ref:\`InputMap\<class_InputMap\>\`). If
[`-1`{.docutils .literal}](.pre), a unique ID will be used and actions
pressed with this ID will need to be released with another
**InputEventAction**.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **pressed** = `false`{.docutils .literal}
:ref:\`🔗\<class_InputEventAction_property_pressed\>\`

- \|void\| **set_pressed**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_pressed**()

If `true`{.docutils .literal}, the action\'s state is pressed. If
`false`{.docutils .literal}, the action\'s state is released.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **strength** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_InputEventAction_property_strength\>\`

- \|void\| **set_strength**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_strength**()

The action\'s strength between 0 and 1. This value is considered as
equal to 0 if pressed is `false`{.docutils .literal}. The event strength
allows faking analog joypad motion events, by specifying how strongly
the joypad axis is bent or pressed.
:::
:::::::
::::::::
