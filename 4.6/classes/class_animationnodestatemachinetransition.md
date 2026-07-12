:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#animationnodestatemachinetransition .section}
[]{#class-animationnodestatemachinetransition}

# AnimationNodeStateMachineTransition

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A transition within an
:ref:\`AnimationNodeStateMachine\<class_AnimationNodeStateMachine\>\`
connecting two :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`s.

::: {#description .classref-introduction-group .section}
## Description

The path generated when using
:ref:\`AnimationNodeStateMachinePlayback.travel()\<class_AnimationNodeStateMachinePlayback_method_travel\>\`
is limited to the nodes connected by
**AnimationNodeStateMachineTransition**.

You can set the timing and conditions of the transition in detail.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using AnimationTree \<../tutorials/animation/animation_tree\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------ -----------------------------
  :ref:\`StringName\<class_StringName\>\`                                        :ref:\`advance_condition\<class_AnimationNodeStateMachineTransition_property_advance_condition\>\`     `&""`{.docutils .literal}
  :ref:\`String\<class_String\>\`                                                :ref:\`advance_expression\<class_AnimationNodeStateMachineTransition_property_advance_expression\>\`   `""`{.docutils .literal}
  :ref:\`AdvanceMode\<enum_AnimationNodeStateMachineTransition_AdvanceMode\>\`   :ref:\`advance_mode\<class_AnimationNodeStateMachineTransition_property_advance_mode\>\`               `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                    :ref:\`break_loop_at_end\<class_AnimationNodeStateMachineTransition_property_break_loop_at_end\>\`     `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                                      :ref:\`priority\<class_AnimationNodeStateMachineTransition_property_priority\>\`                       `1`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                    :ref:\`reset\<class_AnimationNodeStateMachineTransition_property_reset\>\`                             `true`{.docutils .literal}
  :ref:\`SwitchMode\<enum_AnimationNodeStateMachineTransition_SwitchMode\>\`     :ref:\`switch_mode\<class_AnimationNodeStateMachineTransition_property_switch_mode\>\`                 `0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`                                                  :ref:\`xfade_curve\<class_AnimationNodeStateMachineTransition_property_xfade_curve\>\`                  
  :ref:\`float\<class_float\>\`                                                  :ref:\`xfade_time\<class_AnimationNodeStateMachineTransition_property_xfade_time\>\`                   `0.0`{.docutils .literal}
  ------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------ -----------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**advance_condition_changed**()
:ref:\`🔗\<class_AnimationNodeStateMachineTransition_signal_advance_condition_changed\>\`

Emitted when
:ref:\`advance_condition\<class_AnimationNodeStateMachineTransition_property_advance_condition\>\`
is changed.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **SwitchMode**:
:ref:\`🔗\<enum_AnimationNodeStateMachineTransition_SwitchMode\>\`

:ref:\`SwitchMode\<enum_AnimationNodeStateMachineTransition_SwitchMode\>\`
**SWITCH_MODE_IMMEDIATE** = `0`{.docutils .literal}

Switch to the next state immediately. The current state will end and
blend into the beginning of the new one.

:ref:\`SwitchMode\<enum_AnimationNodeStateMachineTransition_SwitchMode\>\`
**SWITCH_MODE_SYNC** = `1`{.docutils .literal}

Switch to the next state immediately, but will seek the new state to the
playback position of the old state.

:ref:\`SwitchMode\<enum_AnimationNodeStateMachineTransition_SwitchMode\>\`
**SWITCH_MODE_AT_END** = `2`{.docutils .literal}

Wait for the current state playback to end, then switch to the beginning
of the next state animation.

------------------------------------------------------------------------

enum **AdvanceMode**:
:ref:\`🔗\<enum_AnimationNodeStateMachineTransition_AdvanceMode\>\`

:ref:\`AdvanceMode\<enum_AnimationNodeStateMachineTransition_AdvanceMode\>\`
**ADVANCE_MODE_DISABLED** = `0`{.docutils .literal}

Don\'t use this transition.

:ref:\`AdvanceMode\<enum_AnimationNodeStateMachineTransition_AdvanceMode\>\`
**ADVANCE_MODE_ENABLED** = `1`{.docutils .literal}

Only use this transition during
:ref:\`AnimationNodeStateMachinePlayback.travel()\<class_AnimationNodeStateMachinePlayback_method_travel\>\`.

:ref:\`AdvanceMode\<enum_AnimationNodeStateMachineTransition_AdvanceMode\>\`
**ADVANCE_MODE_AUTO** = `2`{.docutils .literal}

Automatically use this transition if the
:ref:\`advance_condition\<class_AnimationNodeStateMachineTransition_property_advance_condition\>\`
and
:ref:\`advance_expression\<class_AnimationNodeStateMachineTransition_property_advance_expression\>\`
checks are `true`{.docutils .literal} (if assigned).
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`StringName\<class_StringName\>\` **advance_condition** =
`&""`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeStateMachineTransition_property_advance_condition\>\`

- \|void\| **set_advance_condition**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_advance_condition**()

Turn on auto advance when this condition is set. The provided name will
become a boolean parameter on the
:ref:\`AnimationTree\<class_AnimationTree\>\` that can be controlled
from code (see [Using
AnimationTree](../tutorials/animation/animation_tree.html#controlling-from-code){.reference
.external}). For example, if
:ref:\`AnimationTree.tree_root\<class_AnimationTree_property_tree_root\>\`
is an
:ref:\`AnimationNodeStateMachine\<class_AnimationNodeStateMachine\>\`
and
:ref:\`advance_condition\<class_AnimationNodeStateMachineTransition_property_advance_condition\>\`
is set to `"idle"`{.docutils .literal}:

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **advance_expression** = `""`{.docutils
.literal}
:ref:\`🔗\<class_AnimationNodeStateMachineTransition_property_advance_expression\>\`

- \|void\| **set_advance_expression**(value:
  :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_advance_expression**()

Use an expression as a condition for state machine transitions. It is
possible to create complex animation advance conditions for switching
between states and gives much greater flexibility for creating complex
state machines by directly interfacing with the script code.

------------------------------------------------------------------------

:ref:\`AdvanceMode\<enum_AnimationNodeStateMachineTransition_AdvanceMode\>\`
**advance_mode** = `1`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeStateMachineTransition_property_advance_mode\>\`

- \|void\| **set_advance_mode**(value:
  :ref:\`AdvanceMode\<enum_AnimationNodeStateMachineTransition_AdvanceMode\>\`)
- :ref:\`AdvanceMode\<enum_AnimationNodeStateMachineTransition_AdvanceMode\>\`
  **get_advance_mode**()

Determines whether the transition should be disabled, enabled when using
:ref:\`AnimationNodeStateMachinePlayback.travel()\<class_AnimationNodeStateMachinePlayback_method_travel\>\`,
or traversed automatically if the
:ref:\`advance_condition\<class_AnimationNodeStateMachineTransition_property_advance_condition\>\`
and
:ref:\`advance_expression\<class_AnimationNodeStateMachineTransition_property_advance_expression\>\`
checks are `true`{.docutils .literal} (if assigned).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **break_loop_at_end** = `false`{.docutils
.literal}
:ref:\`🔗\<class_AnimationNodeStateMachineTransition_property_break_loop_at_end\>\`

- \|void\| **set_break_loop_at_end**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_loop_broken_at_end**()

If `true`{.docutils .literal}, breaks the loop at the end of the loop
cycle for transition, even if the animation is looping.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **priority** = `1`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeStateMachineTransition_property_priority\>\`

- \|void\| **set_priority**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_priority**()

Lower priority transitions are preferred when travelling through the
tree via
:ref:\`AnimationNodeStateMachinePlayback.travel()\<class_AnimationNodeStateMachinePlayback_method_travel\>\`
or
:ref:\`advance_mode\<class_AnimationNodeStateMachineTransition_property_advance_mode\>\`
is set to
:ref:\`ADVANCE_MODE_AUTO\<class_AnimationNodeStateMachineTransition_constant_ADVANCE_MODE_AUTO\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **reset** = `true`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeStateMachineTransition_property_reset\>\`

- \|void\| **set_reset**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_reset**()

If `true`{.docutils .literal}, the destination animation is played back
from the beginning when switched.

------------------------------------------------------------------------

:ref:\`SwitchMode\<enum_AnimationNodeStateMachineTransition_SwitchMode\>\`
**switch_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeStateMachineTransition_property_switch_mode\>\`

- \|void\| **set_switch_mode**(value:
  :ref:\`SwitchMode\<enum_AnimationNodeStateMachineTransition_SwitchMode\>\`)
- :ref:\`SwitchMode\<enum_AnimationNodeStateMachineTransition_SwitchMode\>\`
  **get_switch_mode**()

The transition type.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **xfade_curve**
:ref:\`🔗\<class_AnimationNodeStateMachineTransition_property_xfade_curve\>\`

- \|void\| **set_xfade_curve**(value: :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_xfade_curve**()

Ease curve for better control over cross-fade between this state and the
next. Should be a unit :ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **xfade_time** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeStateMachineTransition_property_xfade_time\>\`

- \|void\| **set_xfade_time**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_xfade_time**()

The time to cross-fade between this state and the next.

**Note:**
:ref:\`AnimationNodeStateMachine\<class_AnimationNodeStateMachine\>\`
transitions the current state immediately after the start of the fading.
The precise remaining time can only be inferred from the main animation.
When :ref:\`AnimationNodeOutput\<class_AnimationNodeOutput\>\` is
considered as the most upstream, so the
:ref:\`xfade_time\<class_AnimationNodeStateMachineTransition_property_xfade_time\>\`
is not scaled depending on the downstream delta. See also
:ref:\`AnimationNodeOneShot.fadeout_time\<class_AnimationNodeOneShot_property_fadeout_time\>\`.
:::
:::::::::
::::::::::
