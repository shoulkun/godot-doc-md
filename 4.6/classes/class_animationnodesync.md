:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#animationnodesync .section}
[]{#class-animationnodesync}

# AnimationNodeSync

**Inherits:** :ref:\`AnimationNode\<class_AnimationNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`AnimationNodeAdd2\<class_AnimationNodeAdd2\>\`,
:ref:\`AnimationNodeAdd3\<class_AnimationNodeAdd3\>\`,
:ref:\`AnimationNodeBlend2\<class_AnimationNodeBlend2\>\`,
:ref:\`AnimationNodeBlend3\<class_AnimationNodeBlend3\>\`,
:ref:\`AnimationNodeOneShot\<class_AnimationNodeOneShot\>\`,
:ref:\`AnimationNodeSub2\<class_AnimationNodeSub2\>\`,
:ref:\`AnimationNodeTransition\<class_AnimationNodeTransition\>\`

Base class for :ref:\`AnimationNode\<class_AnimationNode\>\`s with
multiple input ports that must be synchronized.

::: {#description .classref-introduction-group .section}
## Description

An animation node used to combine, mix, or blend two or more animations
together while keeping them synchronized within an
:ref:\`AnimationTree\<class_AnimationTree\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using AnimationTree \<../tutorials/animation/animation_tree\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- -------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`sync\<class_AnimationNodeSync_property_sync\>\`   `false`{.docutils .literal}
  ----------------------------- -------------------------------------------------------- -----------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **sync** = `false`{.docutils .literal}
:ref:\`🔗\<class_AnimationNodeSync_property_sync\>\`

- \|void\| **set_use_sync**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_using_sync**()

If `false`{.docutils .literal}, the blended animations\' frame are
stopped when the blend value is `0`{.docutils .literal}.

If `true`{.docutils .literal}, forcing the blended animations to advance
frame.
:::
:::::::
::::::::
