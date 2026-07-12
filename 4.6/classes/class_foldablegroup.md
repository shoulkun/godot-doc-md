:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#foldablegroup .section}
[]{#class-foldablegroup}

# FoldableGroup

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A group of foldable containers that doesn\'t allow more than one
container to be expanded at a time.

::: {#description .classref-introduction-group .section}
## Description

A group of :ref:\`FoldableContainer\<class_FoldableContainer\>\`-derived
nodes. Only one container can be expanded at a time.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- ------------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`allow_folding_all\<class_FoldableGroup_property_allow_folding_all\>\`   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`   resource_local_to_scene                                                        `true`{.docutils .literal} (overrides :ref:\`Resource\<class_Resource_property_resource_local_to_scene\>\`)
  ----------------------------- ------------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------
  :ref:\`Array\<class_Array\>\`\[:ref:\`FoldableContainer\<class_FoldableContainer\>\`\]   :ref:\`get_containers\<class_FoldableGroup_method_get_containers\>\`() \|const\|
  :ref:\`FoldableContainer\<class_FoldableContainer\>\`                                    :ref:\`get_expanded_container\<class_FoldableGroup_method_get_expanded_container\>\`() \|const\|
  ---------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**expanded**(container:
:ref:\`FoldableContainer\<class_FoldableContainer\>\`)
:ref:\`🔗\<class_FoldableGroup_signal_expanded\>\`

Emitted when one of the containers of the group is expanded.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **allow_folding_all** = `false`{.docutils
.literal} :ref:\`🔗\<class_FoldableGroup_property_allow_folding_all\>\`

- \|void\| **set_allow_folding_all**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_allow_folding_all**()

If `true`{.docutils .literal}, it is possible to fold all containers in
this FoldableGroup.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Array\<class_Array\>\`\[:ref:\`FoldableContainer\<class_FoldableContainer\>\`\]
**get_containers**() \|const\|
:ref:\`🔗\<class_FoldableGroup_method_get_containers\>\`

Returns an :ref:\`Array\<class_Array\>\` of
:ref:\`FoldableContainer\<class_FoldableContainer\>\`s that have this as
their FoldableGroup (see
:ref:\`FoldableContainer.foldable_group\<class_FoldableContainer_property_foldable_group\>\`).
This is equivalent to :ref:\`ButtonGroup\<class_ButtonGroup\>\` but for
FoldableContainers.

------------------------------------------------------------------------

:ref:\`FoldableContainer\<class_FoldableContainer\>\`
**get_expanded_container**() \|const\|
:ref:\`🔗\<class_FoldableGroup_method_get_expanded_container\>\`

Returns the current expanded container.
:::
:::::::::
::::::::::
