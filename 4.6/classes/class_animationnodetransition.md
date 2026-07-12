:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#animationnodetransition .section}
[]{#class-animationnodetransition}

# AnimationNodeTransition

**Inherits:** :ref:\`AnimationNodeSync\<class_AnimationNodeSync\>\`
**\<** :ref:\`AnimationNode\<class_AnimationNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A transition within an :ref:\`AnimationTree\<class_AnimationTree\>\`
connecting two :ref:\`AnimationNode\<class_AnimationNode\>\`s.

::: {#description .classref-introduction-group .section}
## Description

Simple state machine for cases which don\'t require a more advanced
:ref:\`AnimationNodeStateMachine\<class_AnimationNodeStateMachine\>\`.
Animations can be connected to the inputs and transition times can be
specified.

After setting the request and changing the animation playback, the
transition node automatically clears the request on the next process
frame by setting its `transition_request`{.docutils .literal} value to
empty.

**Note:** When using a cross-fade, `current_state`{.docutils .literal}
and `current_index`{.docutils .literal} change to the next state
immediately after the cross-fade begins.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using AnimationTree \<../tutorials/animation/animation_tree\>\`
- [3D Platformer
  Demo](https://godotengine.org/asset-library/asset/2748){.reference
  .external}
- [Third Person Shooter (TPS)
  Demo](https://godotengine.org/asset-library/asset/2710){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------------------------------------------ -----------------------------
  :ref:\`bool\<class_bool\>\`     :ref:\`allow_transition_to_self\<class_AnimationNodeTransition_property_allow_transition_to_self\>\`   `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`       :ref:\`input_count\<class_AnimationNodeTransition_property_input_count\>\`                             `0`{.docutils .literal}
  :ref:\`Curve\<class_Curve\>\`   :ref:\`xfade_curve\<class_AnimationNodeTransition_property_xfade_curve\>\`                              
  :ref:\`float\<class_float\>\`   :ref:\`xfade_time\<class_AnimationNodeTransition_property_xfade_time\>\`                               `0.0`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------------------------------------------ -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`is_input_loop_broken_at_end\<class_AnimationNodeTransition_method_is_input_loop_broken_at_end\>\`(input: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`   :ref:\`is_input_reset\<class_AnimationNodeTransition_method_is_input_reset\>\`(input: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`   :ref:\`is_input_set_as_auto_advance\<class_AnimationNodeTransition_method_is_input_set_as_auto_advance\>\`(input: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                      :ref:\`set_input_as_auto_advance\<class_AnimationNodeTransition_method_set_input_as_auto_advance\>\`(input: :ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                      :ref:\`set_input_break_loop_at_end\<class_AnimationNodeTransition_method_set_input_break_loop_at_end\>\`(input: :ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
  \|void\|                      :ref:\`set_input_reset\<class_AnimationNodeTransition_method_set_input_reset\>\`(input: :ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
  ----------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **allow_transition_to_self** =
`false`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeTransition_property_allow_transition_to_self\>\`

- \|void\| **set_allow_transition_to_self**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_allow_transition_to_self**()

If `true`{.docutils .literal}, allows transition to the self state. When
the reset option is enabled in input, the animation is restarted. If
`false`{.docutils .literal}, nothing happens on the transition to the
self state.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **input_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeTransition_property_input_count\>\`

- \|void\| **set_input_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_input_count**()

The number of enabled input ports for this animation node.

------------------------------------------------------------------------

:ref:\`Curve\<class_Curve\>\` **xfade_curve**
:ref:\`🔗\<class_AnimationNodeTransition_property_xfade_curve\>\`

- \|void\| **set_xfade_curve**(value: :ref:\`Curve\<class_Curve\>\`)
- :ref:\`Curve\<class_Curve\>\` **get_xfade_curve**()

Determines how cross-fading between animations is eased. If empty, the
transition will be linear. Should be a unit
:ref:\`Curve\<class_Curve\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **xfade_time** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeTransition_property_xfade_time\>\`

- \|void\| **set_xfade_time**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_xfade_time**()

Cross-fading time (in seconds) between each animation connected to the
inputs.

**Note:** **AnimationNodeTransition** transitions the current state
immediately after the start of the fading. The precise remaining time
can only be inferred from the main animation. When
:ref:\`AnimationNodeOutput\<class_AnimationNodeOutput\>\` is considered
as the most upstream, so the
:ref:\`xfade_time\<class_AnimationNodeTransition_property_xfade_time\>\`
is not scaled depending on the downstream delta. See also
:ref:\`AnimationNodeOneShot.fadeout_time\<class_AnimationNodeOneShot_property_fadeout_time\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **is_input_loop_broken_at_end**(input:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AnimationNodeTransition_method_is_input_loop_broken_at_end\>\`

Returns whether the animation breaks the loop at the end of the loop
cycle for transition.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_input_reset**(input:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AnimationNodeTransition_method_is_input_reset\>\`

Returns whether the animation restarts when the animation transitions
from the other animation.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_input_set_as_auto_advance**(input:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AnimationNodeTransition_method_is_input_set_as_auto_advance\>\`

Returns `true`{.docutils .literal} if auto-advance is enabled for the
given `input`{.docutils .literal} index.

------------------------------------------------------------------------

\|void\| **set_input_as_auto_advance**(input: :ref:\`int\<class_int\>\`,
enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_AnimationNodeTransition_method_set_input_as_auto_advance\>\`

Enables or disables auto-advance for the given `input`{.docutils
.literal} index. If enabled, state changes to the next input after
playing the animation once. If enabled for the last input state, it
loops to the first.

------------------------------------------------------------------------

\|void\| **set_input_break_loop_at_end**(input:
:ref:\`int\<class_int\>\`, enable: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_AnimationNodeTransition_method_set_input_break_loop_at_end\>\`

If `true`{.docutils .literal}, breaks the loop at the end of the loop
cycle for transition, even if the animation is looping.

------------------------------------------------------------------------

\|void\| **set_input_reset**(input: :ref:\`int\<class_int\>\`, enable:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_AnimationNodeTransition_method_set_input_reset\>\`

If `true`{.docutils .literal}, the destination animation is restarted
when the animation transitions.
:::
:::::::::
::::::::::
