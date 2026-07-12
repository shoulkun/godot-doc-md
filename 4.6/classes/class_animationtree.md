:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#animationtree .section}
[]{#class-animationtree}

# AnimationTree

**Inherits:** :ref:\`AnimationMixer\<class_AnimationMixer\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A node used for advanced animation transitions in an
:ref:\`AnimationPlayer\<class_AnimationPlayer\>\`.

::: {#description .classref-introduction-group .section}
## Description

A node used for advanced animation transitions in an
:ref:\`AnimationPlayer\<class_AnimationPlayer\>\`.

**Note:** When linked with an
:ref:\`AnimationPlayer\<class_AnimationPlayer\>\`, several properties
and methods of the corresponding
:ref:\`AnimationPlayer\<class_AnimationPlayer\>\` will not function as
expected. Playback and transitions should be handled using only the
**AnimationTree** and its constituent
:ref:\`AnimationNode\<class_AnimationNode\>\`(s). The
:ref:\`AnimationPlayer\<class_AnimationPlayer\>\` node should be used
solely for adding, deleting, and editing animations.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using AnimationTree \<../tutorials/animation/animation_tree\>\`
- [Third Person Shooter (TPS)
  Demo](https://godotengine.org/asset-library/asset/2710){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------
  :ref:\`NodePath\<class_NodePath\>\`                                                           :ref:\`advance_expression_base_node\<class_AnimationTree_property_advance_expression_base_node\>\`   [`NodePath(".")`{.docutils .literal}](.pre)
  :ref:\`NodePath\<class_NodePath\>\`                                                           :ref:\`anim_player\<class_AnimationTree_property_anim_player\>\`                                     [`NodePath("")`{.docutils .literal}](.pre)
  :ref:\`AnimationCallbackModeDiscrete\<enum_AnimationMixer_AnimationCallbackModeDiscrete\>\`   callback_mode_discrete                                                                               `2`{.docutils .literal} (overrides :ref:\`AnimationMixer\<class_AnimationMixer_property_callback_mode_discrete\>\`)
  :ref:\`bool\<class_bool\>\`                                                                   deterministic                                                                                        `true`{.docutils .literal} (overrides :ref:\`AnimationMixer\<class_AnimationMixer_property_deterministic\>\`)
  :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`                                         :ref:\`tree_root\<class_AnimationTree_property_tree_root\>\`                                          
  --------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`AnimationProcessCallback\<enum_AnimationTree_AnimationProcessCallback\>\`   :ref:\`get_process_callback\<class_AnimationTree_method_get_process_callback\>\`() \|const\|
  \|void\|                                                                           :ref:\`set_process_callback\<class_AnimationTree_method_set_process_callback\>\`(mode: :ref:\`AnimationProcessCallback\<enum_AnimationTree_AnimationProcessCallback\>\`)
  ---------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**animation_player_changed**()
:ref:\`🔗\<class_AnimationTree_signal_animation_player_changed\>\`

Emitted when the
:ref:\`anim_player\<class_AnimationTree_property_anim_player\>\` is
changed.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **AnimationProcessCallback**:
:ref:\`🔗\<enum_AnimationTree_AnimationProcessCallback\>\`

:ref:\`AnimationProcessCallback\<enum_AnimationTree_AnimationProcessCallback\>\`
**ANIMATION_PROCESS_PHYSICS** = `0`{.docutils .literal}

**Deprecated:** See
:ref:\`AnimationMixer.ANIMATION_CALLBACK_MODE_PROCESS_PHYSICS\<class_AnimationMixer_constant_ANIMATION_CALLBACK_MODE_PROCESS_PHYSICS\>\`.

:ref:\`AnimationProcessCallback\<enum_AnimationTree_AnimationProcessCallback\>\`
**ANIMATION_PROCESS_IDLE** = `1`{.docutils .literal}

**Deprecated:** See
:ref:\`AnimationMixer.ANIMATION_CALLBACK_MODE_PROCESS_IDLE\<class_AnimationMixer_constant_ANIMATION_CALLBACK_MODE_PROCESS_IDLE\>\`.

:ref:\`AnimationProcessCallback\<enum_AnimationTree_AnimationProcessCallback\>\`
**ANIMATION_PROCESS_MANUAL** = `2`{.docutils .literal}

**Deprecated:** See
:ref:\`AnimationMixer.ANIMATION_CALLBACK_MODE_PROCESS_MANUAL\<class_AnimationMixer_constant_ANIMATION_CALLBACK_MODE_PROCESS_MANUAL\>\`.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`NodePath\<class_NodePath\>\` **advance_expression_base_node** =
[`NodePath(".")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_AnimationTree_property_advance_expression_base_node\>\`

- \|void\| **set_advance_expression_base_node**(value:
  :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\`
  **get_advance_expression_base_node**()

The path to the :ref:\`Node\<class_Node\>\` used to evaluate the
:ref:\`AnimationNode\<class_AnimationNode\>\`
:ref:\`Expression\<class_Expression\>\` if one is not explicitly
specified internally.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **anim_player** =
[`NodePath("")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_AnimationTree_property_anim_player\>\`

- \|void\| **set_animation_player**(value:
  :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_animation_player**()

The path to the :ref:\`AnimationPlayer\<class_AnimationPlayer\>\` used
for animating.

------------------------------------------------------------------------

:ref:\`AnimationRootNode\<class_AnimationRootNode\>\` **tree_root**
:ref:\`🔗\<class_AnimationTree_property_tree_root\>\`

- \|void\| **set_tree_root**(value:
  :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`)
- :ref:\`AnimationRootNode\<class_AnimationRootNode\>\`
  **get_tree_root**()

The root animation node of this **AnimationTree**. See
:ref:\`AnimationRootNode\<class_AnimationRootNode\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`AnimationProcessCallback\<enum_AnimationTree_AnimationProcessCallback\>\`
**get_process_callback**() \|const\|
:ref:\`🔗\<class_AnimationTree_method_get_process_callback\>\`

**Deprecated:** Use
:ref:\`AnimationMixer.callback_mode_process\<class_AnimationMixer_property_callback_mode_process\>\`
instead.

Returns the process notification in which to update animations.

------------------------------------------------------------------------

\|void\| **set_process_callback**(mode:
:ref:\`AnimationProcessCallback\<enum_AnimationTree_AnimationProcessCallback\>\`)
:ref:\`🔗\<class_AnimationTree_method_set_process_callback\>\`

**Deprecated:** Use
:ref:\`AnimationMixer.callback_mode_process\<class_AnimationMixer_property_callback_mode_process\>\`
instead.

Sets the process notification in which to update animations.
:::
:::::::::::
::::::::::::
