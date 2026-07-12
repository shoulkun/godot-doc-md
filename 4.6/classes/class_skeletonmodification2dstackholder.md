::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#skeletonmodification2dstackholder .section}
[]{#class-skeletonmodification2dstackholder}

# SkeletonModification2DStackHolder

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`SkeletonModification2D\<class_SkeletonModification2D\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A modification that holds and executes a
:ref:\`SkeletonModificationStack2D\<class_SkeletonModificationStack2D\>\`.

::: {#description .classref-introduction-group .section}
## Description

This :ref:\`SkeletonModification2D\<class_SkeletonModification2D\>\`
holds a reference to a
:ref:\`SkeletonModificationStack2D\<class_SkeletonModificationStack2D\>\`,
allowing you to use multiple modification stacks on a single
:ref:\`Skeleton2D\<class_Skeleton2D\>\`.

**Note:** The modifications in the held
:ref:\`SkeletonModificationStack2D\<class_SkeletonModificationStack2D\>\`
will only be executed if their execution mode matches the execution mode
of the SkeletonModification2DStackHolder.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`SkeletonModificationStack2D\<class_SkeletonModificationStack2D\>\`   :ref:\`get_held_modification_stack\<class_SkeletonModification2DStackHolder_method_get_held_modification_stack\>\`() \|const\|
  \|void\|                                                                    :ref:\`set_held_modification_stack\<class_SkeletonModification2DStackHolder_method_set_held_modification_stack\>\`(held_modification_stack: :ref:\`SkeletonModificationStack2D\<class_SkeletonModificationStack2D\>\`)
  --------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`SkeletonModificationStack2D\<class_SkeletonModificationStack2D\>\`
**get_held_modification_stack**() \|const\|
:ref:\`🔗\<class_SkeletonModification2DStackHolder_method_get_held_modification_stack\>\`

Returns the
:ref:\`SkeletonModificationStack2D\<class_SkeletonModificationStack2D\>\`
that this modification is holding.

------------------------------------------------------------------------

\|void\| **set_held_modification_stack**(held_modification_stack:
:ref:\`SkeletonModificationStack2D\<class_SkeletonModificationStack2D\>\`)
:ref:\`🔗\<class_SkeletonModification2DStackHolder_method_set_held_modification_stack\>\`

Sets the
:ref:\`SkeletonModificationStack2D\<class_SkeletonModificationStack2D\>\`
that this modification is holding. This modification stack will then be
executed when this modification is executed.
:::
::::::
:::::::
