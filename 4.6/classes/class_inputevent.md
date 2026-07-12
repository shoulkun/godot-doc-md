::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#inputevent .section}
[]{#class-inputevent}

# InputEvent

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`InputEventAction\<class_InputEventAction\>\`,
:ref:\`InputEventFromWindow\<class_InputEventFromWindow\>\`,
:ref:\`InputEventJoypadButton\<class_InputEventJoypadButton\>\`,
:ref:\`InputEventJoypadMotion\<class_InputEventJoypadMotion\>\`,
:ref:\`InputEventMIDI\<class_InputEventMIDI\>\`,
:ref:\`InputEventShortcut\<class_InputEventShortcut\>\`

Abstract base class for input events.

::: {#description .classref-introduction-group .section}
## Description

Abstract base class of all types of input events. See
:ref:\`Node._input()\<class_Node_private_method__input\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using InputEvent \<../tutorials/inputs/inputevent\>\`
- :doc:\`Viewport and canvas transforms
  \<../tutorials/2d/2d_transforms\>\`
- [2D Dodge The Creeps
  Demo](https://godotengine.org/asset-library/asset/2712){.reference
  .external}
- [3D Voxel
  Demo](https://godotengine.org/asset-library/asset/2755){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- ----------------------------------------------------- -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`device\<class_InputEvent_property_device\>\`   `0`{.docutils .literal}
  --------------------------- ----------------------------------------------------- -------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`               :ref:\`accumulate\<class_InputEvent_method_accumulate\>\`(with_event: :ref:\`InputEvent\<class_InputEvent\>\`)
  :ref:\`String\<class_String\>\`           :ref:\`as_text\<class_InputEvent_method_as_text\>\`() \|const\|
  :ref:\`float\<class_float\>\`             :ref:\`get_action_strength\<class_InputEvent_method_get_action_strength\>\`(action: :ref:\`StringName\<class_StringName\>\`, exact_match: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_action\<class_InputEvent_method_is_action\>\`(action: :ref:\`StringName\<class_StringName\>\`, exact_match: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_action_pressed\<class_InputEvent_method_is_action_pressed\>\`(action: :ref:\`StringName\<class_StringName\>\`, allow_echo: :ref:\`bool\<class_bool\>\` = false, exact_match: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_action_released\<class_InputEvent_method_is_action_released\>\`(action: :ref:\`StringName\<class_StringName\>\`, exact_match: :ref:\`bool\<class_bool\>\` = false) \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_action_type\<class_InputEvent_method_is_action_type\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_canceled\<class_InputEvent_method_is_canceled\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_echo\<class_InputEvent_method_is_echo\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_match\<class_InputEvent_method_is_match\>\`(event: :ref:\`InputEvent\<class_InputEvent\>\`, exact_match: :ref:\`bool\<class_bool\>\` = true) \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_pressed\<class_InputEvent_method_is_pressed\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`               :ref:\`is_released\<class_InputEvent_method_is_released\>\`() \|const\|
  :ref:\`InputEvent\<class_InputEvent\>\`   :ref:\`xformed_by\<class_InputEvent_method_xformed_by\>\`(xform: :ref:\`Transform2D\<class_Transform2D\>\`, local_ofs: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0)) \|const\|
  ----------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**DEVICE_ID_EMULATION** = [`-1`{.docutils .literal}](.pre)
:ref:\`🔗\<class_InputEvent_constant_DEVICE_ID_EMULATION\>\`

Device ID used for emulated mouse input from a touchscreen, or for
emulated touch input from a mouse. This can be used to distinguish
emulated mouse input from physical mouse input, or emulated touch input
from physical touch input.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **device** = `0`{.docutils .literal}
:ref:\`🔗\<class_InputEvent_property_device\>\`

- \|void\| **set_device**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_device**()

The event\'s device ID.

**Note:** :ref:\`device\<class_InputEvent_property_device\>\` can be
negative for special use cases that don\'t refer to devices physically
present on the system. See
:ref:\`DEVICE_ID_EMULATION\<class_InputEvent_constant_DEVICE_ID_EMULATION\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **accumulate**(with_event:
:ref:\`InputEvent\<class_InputEvent\>\`)
:ref:\`🔗\<class_InputEvent_method_accumulate\>\`

Returns `true`{.docutils .literal} if the given input event and this
input event can be added together (only for events of type
:ref:\`InputEventMouseMotion\<class_InputEventMouseMotion\>\`).

The given input event\'s position, global position and speed will be
copied. The resulting `relative`{.docutils .literal} is a sum of both
events. Both events\' modifiers have to be identical.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **as_text**() \|const\|
:ref:\`🔗\<class_InputEvent_method_as_text\>\`

Returns a :ref:\`String\<class_String\>\` representation of the event.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_action_strength**(action:
:ref:\`StringName\<class_StringName\>\`, exact_match:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_InputEvent_method_get_action_strength\>\`

Returns a value between 0.0 and 1.0 depending on the given actions\'
state. Useful for getting the value of events of type
:ref:\`InputEventJoypadMotion\<class_InputEventJoypadMotion\>\`.

If `exact_match`{.docutils .literal} is `false`{.docutils .literal}, it
ignores additional input modifiers for
:ref:\`InputEventKey\<class_InputEventKey\>\` and
:ref:\`InputEventMouseButton\<class_InputEventMouseButton\>\` events,
and the direction for
:ref:\`InputEventJoypadMotion\<class_InputEventJoypadMotion\>\` events.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_action**(action:
:ref:\`StringName\<class_StringName\>\`, exact_match:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_InputEvent_method_is_action\>\`

Returns `true`{.docutils .literal} if this input event matches a
pre-defined action of any type.

If `exact_match`{.docutils .literal} is `false`{.docutils .literal}, it
ignores additional input modifiers for
:ref:\`InputEventKey\<class_InputEventKey\>\` and
:ref:\`InputEventMouseButton\<class_InputEventMouseButton\>\` events,
and the direction for
:ref:\`InputEventJoypadMotion\<class_InputEventJoypadMotion\>\` events.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_action_pressed**(action:
:ref:\`StringName\<class_StringName\>\`, allow_echo:
:ref:\`bool\<class_bool\>\` = false, exact_match:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_InputEvent_method_is_action_pressed\>\`

Returns `true`{.docutils .literal} if the given action matches this
event and is being pressed (and is not an echo event for
:ref:\`InputEventKey\<class_InputEventKey\>\` events, unless
`allow_echo`{.docutils .literal} is `true`{.docutils .literal}). Not
relevant for events of type
:ref:\`InputEventMouseMotion\<class_InputEventMouseMotion\>\` or
:ref:\`InputEventScreenDrag\<class_InputEventScreenDrag\>\`.

If `exact_match`{.docutils .literal} is `false`{.docutils .literal}, it
ignores additional input modifiers for
:ref:\`InputEventKey\<class_InputEventKey\>\` and
:ref:\`InputEventMouseButton\<class_InputEventMouseButton\>\` events,
and the direction for
:ref:\`InputEventJoypadMotion\<class_InputEventJoypadMotion\>\` events.

**Note:** Due to keyboard ghosting,
:ref:\`is_action_pressed()\<class_InputEvent_method_is_action_pressed\>\`
may return `false`{.docutils .literal} even if one of the action\'s keys
is pressed. See [Input
examples](../tutorials/inputs/input_examples.html#keyboard-events){.reference
.external} in the documentation for more information.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_action_released**(action:
:ref:\`StringName\<class_StringName\>\`, exact_match:
:ref:\`bool\<class_bool\>\` = false) \|const\|
:ref:\`🔗\<class_InputEvent_method_is_action_released\>\`

Returns `true`{.docutils .literal} if the given action matches this
event and is released (i.e. not pressed). Not relevant for events of
type :ref:\`InputEventMouseMotion\<class_InputEventMouseMotion\>\` or
:ref:\`InputEventScreenDrag\<class_InputEventScreenDrag\>\`.

If `exact_match`{.docutils .literal} is `false`{.docutils .literal}, it
ignores additional input modifiers for
:ref:\`InputEventKey\<class_InputEventKey\>\` and
:ref:\`InputEventMouseButton\<class_InputEventMouseButton\>\` events,
and the direction for
:ref:\`InputEventJoypadMotion\<class_InputEventJoypadMotion\>\` events.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_action_type**() \|const\|
:ref:\`🔗\<class_InputEvent_method_is_action_type\>\`

Returns `true`{.docutils .literal} if this input event\'s type is one
that can be assigned to an input action:
:ref:\`InputEventKey\<class_InputEventKey\>\`,
:ref:\`InputEventMouseButton\<class_InputEventMouseButton\>\`,
:ref:\`InputEventJoypadButton\<class_InputEventJoypadButton\>\`,
:ref:\`InputEventJoypadMotion\<class_InputEventJoypadMotion\>\`,
:ref:\`InputEventAction\<class_InputEventAction\>\`. Returns
`false`{.docutils .literal} for all other input event types.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_canceled**() \|const\|
:ref:\`🔗\<class_InputEvent_method_is_canceled\>\`

Returns `true`{.docutils .literal} if this input event has been
canceled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_echo**() \|const\|
:ref:\`🔗\<class_InputEvent_method_is_echo\>\`

Returns `true`{.docutils .literal} if this input event is an echo event
(only for events of type :ref:\`InputEventKey\<class_InputEventKey\>\`).
An echo event is a repeated key event sent when the user is holding down
the key. Any other event type returns `false`{.docutils .literal}.

**Note:** The rate at which echo events are sent is typically around 20
events per second (after holding down the key for roughly half a
second). However, the key repeat delay/speed can be changed by the user
or disabled entirely in the operating system settings. To ensure your
project works correctly on all configurations, do not assume the user
has a specific key repeat configuration in your project\'s behavior.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_match**(event:
:ref:\`InputEvent\<class_InputEvent\>\`, exact_match:
:ref:\`bool\<class_bool\>\` = true) \|const\|
:ref:\`🔗\<class_InputEvent_method_is_match\>\`

Returns `true`{.docutils .literal} if the specified `event`{.docutils
.literal} matches this event. Only valid for action events, which
include key (:ref:\`InputEventKey\<class_InputEventKey\>\`), button
(:ref:\`InputEventMouseButton\<class_InputEventMouseButton\>\` or
:ref:\`InputEventJoypadButton\<class_InputEventJoypadButton\>\`), axis
:ref:\`InputEventJoypadMotion\<class_InputEventJoypadMotion\>\`, and
action (:ref:\`InputEventAction\<class_InputEventAction\>\`) events.

If `exact_match`{.docutils .literal} is `false`{.docutils .literal}, the
check ignores additional input modifiers for
:ref:\`InputEventKey\<class_InputEventKey\>\` and
:ref:\`InputEventMouseButton\<class_InputEventMouseButton\>\` events,
and the direction for
:ref:\`InputEventJoypadMotion\<class_InputEventJoypadMotion\>\` events.

**Note:** This method only considers the event configuration (such as
the keyboard key or the joypad axis), not state information like
:ref:\`is_pressed()\<class_InputEvent_method_is_pressed\>\`,
:ref:\`is_released()\<class_InputEvent_method_is_released\>\`,
:ref:\`is_echo()\<class_InputEvent_method_is_echo\>\`, or
:ref:\`is_canceled()\<class_InputEvent_method_is_canceled\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_pressed**() \|const\|
:ref:\`🔗\<class_InputEvent_method_is_pressed\>\`

Returns `true`{.docutils .literal} if this input event is pressed. Not
relevant for events of type
:ref:\`InputEventMouseMotion\<class_InputEventMouseMotion\>\` or
:ref:\`InputEventScreenDrag\<class_InputEventScreenDrag\>\`.

**Note:** Due to keyboard ghosting,
:ref:\`is_pressed()\<class_InputEvent_method_is_pressed\>\` may return
`false`{.docutils .literal} even if one of the action\'s keys is
pressed. See [Input
examples](../tutorials/inputs/input_examples.html#keyboard-events){.reference
.external} in the documentation for more information.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_released**() \|const\|
:ref:\`🔗\<class_InputEvent_method_is_released\>\`

Returns `true`{.docutils .literal} if this input event is released. Not
relevant for events of type
:ref:\`InputEventMouseMotion\<class_InputEventMouseMotion\>\` or
:ref:\`InputEventScreenDrag\<class_InputEventScreenDrag\>\`.

------------------------------------------------------------------------

:ref:\`InputEvent\<class_InputEvent\>\` **xformed_by**(xform:
:ref:\`Transform2D\<class_Transform2D\>\`, local_ofs:
:ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0)) \|const\|
:ref:\`🔗\<class_InputEvent_method_xformed_by\>\`

Returns a copy of the given input event which has been offset by
`local_ofs`{.docutils .literal} and transformed by `xform`{.docutils
.literal}. Relevant for events of type
:ref:\`InputEventMouseButton\<class_InputEventMouseButton\>\`,
:ref:\`InputEventMouseMotion\<class_InputEventMouseMotion\>\`,
:ref:\`InputEventScreenTouch\<class_InputEventScreenTouch\>\`,
:ref:\`InputEventScreenDrag\<class_InputEventScreenDrag\>\`,
:ref:\`InputEventMagnifyGesture\<class_InputEventMagnifyGesture\>\` and
:ref:\`InputEventPanGesture\<class_InputEventPanGesture\>\`.
:::
::::::::::
:::::::::::
