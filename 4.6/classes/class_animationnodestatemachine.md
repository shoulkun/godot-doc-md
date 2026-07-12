::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#animationnodestatemachine .section}
[]{#class-animationnodestatemachine}

# AnimationNodeStateMachine

**Inherits:** :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`
**\<** :ref:\`AnimationNode\<class_AnimationNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A state machine with multiple
:ref:\`AnimationRootNode\<class_AnimationRootNode\>\`s, used by
:ref:\`AnimationTree\<class_AnimationTree\>\`.

::: {#description .classref-introduction-group .section}
## Description

Contains multiple :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`s
representing animation states, connected in a graph. State transitions
can be configured to happen automatically or via code, using a
shortest-path algorithm. Retrieve the
:ref:\`AnimationNodeStateMachinePlayback\<class_AnimationNodeStateMachinePlayback\>\`
object from the :ref:\`AnimationTree\<class_AnimationTree\>\` node to
control it programmatically.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using AnimationTree \<../tutorials/animation/animation_tree\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`                                                    :ref:\`allow_transition_to_self\<class_AnimationNodeStateMachine_property_allow_transition_to_self\>\`   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                                    :ref:\`reset_ends\<class_AnimationNodeStateMachine_property_reset_ends\>\`                               `false`{.docutils .literal}
  :ref:\`StateMachineType\<enum_AnimationNodeStateMachine_StateMachineType\>\`   :ref:\`state_machine_type\<class_AnimationNodeStateMachine_property_state_machine_type\>\`               `0`{.docutils .literal}
  ------------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                                    :ref:\`add_node\<class_AnimationNodeStateMachine_method_add_node\>\`(name: :ref:\`StringName\<class_StringName\>\`, node: :ref:\`AnimationNode\<class_AnimationNode\>\`, position: :ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
  \|void\|                                                                                    :ref:\`add_transition\<class_AnimationNodeStateMachine_method_add_transition\>\`(from: :ref:\`StringName\<class_StringName\>\`, to: :ref:\`StringName\<class_StringName\>\`, transition: :ref:\`AnimationNodeStateMachineTransition\<class_AnimationNodeStateMachineTransition\>\`)
  :ref:\`Vector2\<class_Vector2\>\`                                                           :ref:\`get_graph_offset\<class_AnimationNodeStateMachine_method_get_graph_offset\>\`() \|const\|
  :ref:\`AnimationNode\<class_AnimationNode\>\`                                               :ref:\`get_node\<class_AnimationNodeStateMachine_method_get_node\>\`(name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]                    :ref:\`get_node_list\<class_AnimationNodeStateMachine_method_get_node_list\>\`() \|const\|
  :ref:\`StringName\<class_StringName\>\`                                                     :ref:\`get_node_name\<class_AnimationNodeStateMachine_method_get_node_name\>\`(node: :ref:\`AnimationNode\<class_AnimationNode\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`                                                           :ref:\`get_node_position\<class_AnimationNodeStateMachine_method_get_node_position\>\`(name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`AnimationNodeStateMachineTransition\<class_AnimationNodeStateMachineTransition\>\`   :ref:\`get_transition\<class_AnimationNodeStateMachine_method_get_transition\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                                   :ref:\`get_transition_count\<class_AnimationNodeStateMachine_method_get_transition_count\>\`() \|const\|
  :ref:\`StringName\<class_StringName\>\`                                                     :ref:\`get_transition_from\<class_AnimationNodeStateMachine_method_get_transition_from\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`StringName\<class_StringName\>\`                                                     :ref:\`get_transition_to\<class_AnimationNodeStateMachine_method_get_transition_to\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                                 :ref:\`has_node\<class_AnimationNodeStateMachine_method_has_node\>\`(name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                                                 :ref:\`has_transition\<class_AnimationNodeStateMachine_method_has_transition\>\`(from: :ref:\`StringName\<class_StringName\>\`, to: :ref:\`StringName\<class_StringName\>\`) \|const\|
  \|void\|                                                                                    :ref:\`remove_node\<class_AnimationNodeStateMachine_method_remove_node\>\`(name: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                                                    :ref:\`remove_transition\<class_AnimationNodeStateMachine_method_remove_transition\>\`(from: :ref:\`StringName\<class_StringName\>\`, to: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                                                    :ref:\`remove_transition_by_index\<class_AnimationNodeStateMachine_method_remove_transition_by_index\>\`(idx: :ref:\`int\<class_int\>\`)
  \|void\|                                                                                    :ref:\`rename_node\<class_AnimationNodeStateMachine_method_rename_node\>\`(name: :ref:\`StringName\<class_StringName\>\`, new_name: :ref:\`StringName\<class_StringName\>\`)
  \|void\|                                                                                    :ref:\`replace_node\<class_AnimationNodeStateMachine_method_replace_node\>\`(name: :ref:\`StringName\<class_StringName\>\`, node: :ref:\`AnimationNode\<class_AnimationNode\>\`)
  \|void\|                                                                                    :ref:\`set_graph_offset\<class_AnimationNodeStateMachine_method_set_graph_offset\>\`(offset: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                                                                                    :ref:\`set_node_position\<class_AnimationNodeStateMachine_method_set_node_position\>\`(name: :ref:\`StringName\<class_StringName\>\`, position: :ref:\`Vector2\<class_Vector2\>\`)
  ------------------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **StateMachineType**:
:ref:\`🔗\<enum_AnimationNodeStateMachine_StateMachineType\>\`

:ref:\`StateMachineType\<enum_AnimationNodeStateMachine_StateMachineType\>\`
**STATE_MACHINE_TYPE_ROOT** = `0`{.docutils .literal}

Seeking to the beginning is treated as playing from the start state.
Transition to the end state is treated as exiting the state machine.

:ref:\`StateMachineType\<enum_AnimationNodeStateMachine_StateMachineType\>\`
**STATE_MACHINE_TYPE_NESTED** = `1`{.docutils .literal}

Seeking to the beginning is treated as seeking to the beginning of the
animation in the current state. Transition to the end state, or the
absence of transitions in each state, is treated as exiting the state
machine.

:ref:\`StateMachineType\<enum_AnimationNodeStateMachine_StateMachineType\>\`
**STATE_MACHINE_TYPE_GROUPED** = `2`{.docutils .literal}

This is a grouped state machine that can be controlled from a parent
state machine. It does not work independently. There must be a state
machine with
:ref:\`state_machine_type\<class_AnimationNodeStateMachine_property_state_machine_type\>\`
of
:ref:\`STATE_MACHINE_TYPE_ROOT\<class_AnimationNodeStateMachine_constant_STATE_MACHINE_TYPE_ROOT\>\`
or
:ref:\`STATE_MACHINE_TYPE_NESTED\<class_AnimationNodeStateMachine_constant_STATE_MACHINE_TYPE_NESTED\>\`
in the parent or ancestor.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **allow_transition_to_self** =
`false`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeStateMachine_property_allow_transition_to_self\>\`

- \|void\| **set_allow_transition_to_self**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_allow_transition_to_self**()

If `true`{.docutils .literal}, allows teleport to the self state with
:ref:\`AnimationNodeStateMachinePlayback.travel()\<class_AnimationNodeStateMachinePlayback_method_travel\>\`.
When the reset option is enabled in
:ref:\`AnimationNodeStateMachinePlayback.travel()\<class_AnimationNodeStateMachinePlayback_method_travel\>\`,
the animation is restarted. If `false`{.docutils .literal}, nothing
happens on the teleportation to the self state.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **reset_ends** = `false`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeStateMachine_property_reset_ends\>\`

- \|void\| **set_reset_ends**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **are_ends_reset**()

If `true`{.docutils .literal}, treat the cross-fade to the start and end
nodes as a blend with the RESET animation.

In most cases, when additional cross-fades are performed in the parent
:ref:\`AnimationNode\<class_AnimationNode\>\` of the state machine,
setting this property to `false`{.docutils .literal} and matching the
cross-fade time of the parent
:ref:\`AnimationNode\<class_AnimationNode\>\` and the state machine\'s
start node and end node gives good results.

------------------------------------------------------------------------

:ref:\`StateMachineType\<enum_AnimationNodeStateMachine_StateMachineType\>\`
**state_machine_type** = `0`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeStateMachine_property_state_machine_type\>\`

- \|void\| **set_state_machine_type**(value:
  :ref:\`StateMachineType\<enum_AnimationNodeStateMachine_StateMachineType\>\`)
- :ref:\`StateMachineType\<enum_AnimationNodeStateMachine_StateMachineType\>\`
  **get_state_machine_type**()

This property can define the process of transitions for different use
cases. See also
:ref:\`StateMachineType\<enum_AnimationNodeStateMachine_StateMachineType\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_node**(name: :ref:\`StringName\<class_StringName\>\`,
node: :ref:\`AnimationNode\<class_AnimationNode\>\`, position:
:ref:\`Vector2\<class_Vector2\>\` = Vector2(0, 0))
:ref:\`🔗\<class_AnimationNodeStateMachine_method_add_node\>\`

Adds a new animation node to the graph. The `position`{.docutils
.literal} is used for display in the editor.

------------------------------------------------------------------------

\|void\| **add_transition**(from:
:ref:\`StringName\<class_StringName\>\`, to:
:ref:\`StringName\<class_StringName\>\`, transition:
:ref:\`AnimationNodeStateMachineTransition\<class_AnimationNodeStateMachineTransition\>\`)
:ref:\`🔗\<class_AnimationNodeStateMachine_method_add_transition\>\`

Adds a transition between the given animation nodes.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_graph_offset**() \|const\|
:ref:\`🔗\<class_AnimationNodeStateMachine_method_get_graph_offset\>\`

Returns the draw offset of the graph. Used for display in the editor.

------------------------------------------------------------------------

:ref:\`AnimationNode\<class_AnimationNode\>\` **get_node**(name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_AnimationNodeStateMachine_method_get_node\>\`

Returns the animation node with the given name.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`StringName\<class_StringName\>\`\]
**get_node_list**() \|const\|
:ref:\`🔗\<class_AnimationNodeStateMachine_method_get_node_list\>\`

Returns a list containing the names of all animation nodes in this state
machine.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_node_name**(node:
:ref:\`AnimationNode\<class_AnimationNode\>\`) \|const\|
:ref:\`🔗\<class_AnimationNodeStateMachine_method_get_node_name\>\`

Returns the given animation node\'s name.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_node_position**(name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_AnimationNodeStateMachine_method_get_node_position\>\`

Returns the given animation node\'s coordinates. Used for display in the
editor.

------------------------------------------------------------------------

:ref:\`AnimationNodeStateMachineTransition\<class_AnimationNodeStateMachineTransition\>\`
**get_transition**(idx: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AnimationNodeStateMachine_method_get_transition\>\`

Returns the given transition.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_transition_count**() \|const\|
:ref:\`🔗\<class_AnimationNodeStateMachine_method_get_transition_count\>\`

Returns the number of connections in the graph.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_transition_from**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AnimationNodeStateMachine_method_get_transition_from\>\`

Returns the given transition\'s start node.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_transition_to**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AnimationNodeStateMachine_method_get_transition_to\>\`

Returns the given transition\'s end node.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_node**(name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_AnimationNodeStateMachine_method_has_node\>\`

Returns `true`{.docutils .literal} if the graph contains the given
animation node.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_transition**(from:
:ref:\`StringName\<class_StringName\>\`, to:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_AnimationNodeStateMachine_method_has_transition\>\`

Returns `true`{.docutils .literal} if there is a transition between the
given animation nodes.

------------------------------------------------------------------------

\|void\| **remove_node**(name: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_AnimationNodeStateMachine_method_remove_node\>\`

Deletes the given animation node from the graph.

------------------------------------------------------------------------

\|void\| **remove_transition**(from:
:ref:\`StringName\<class_StringName\>\`, to:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_AnimationNodeStateMachine_method_remove_transition\>\`

Deletes the transition between the two specified animation nodes.

------------------------------------------------------------------------

\|void\| **remove_transition_by_index**(idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_AnimationNodeStateMachine_method_remove_transition_by_index\>\`

Deletes the given transition by index.

------------------------------------------------------------------------

\|void\| **rename_node**(name: :ref:\`StringName\<class_StringName\>\`,
new_name: :ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_AnimationNodeStateMachine_method_rename_node\>\`

Renames the given animation node.

------------------------------------------------------------------------

\|void\| **replace_node**(name: :ref:\`StringName\<class_StringName\>\`,
node: :ref:\`AnimationNode\<class_AnimationNode\>\`)
:ref:\`🔗\<class_AnimationNodeStateMachine_method_replace_node\>\`

Replaces the given animation node with a new animation node.

------------------------------------------------------------------------

\|void\| **set_graph_offset**(offset: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_AnimationNodeStateMachine_method_set_graph_offset\>\`

Sets the draw offset of the graph. Used for display in the editor.

------------------------------------------------------------------------

\|void\| **set_node_position**(name:
:ref:\`StringName\<class_StringName\>\`, position:
:ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_AnimationNodeStateMachine_method_set_node_position\>\`

Sets the animation node\'s coordinates. Used for display in the editor.
:::
::::::::::
:::::::::::
