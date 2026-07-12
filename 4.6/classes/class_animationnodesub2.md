:::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::: {#animationnodesub2 .section}
[]{#class-animationnodesub2}

# AnimationNodeSub2

**Inherits:** :ref:\`AnimationNodeSync\<class_AnimationNodeSync\>\`
**\<** :ref:\`AnimationNode\<class_AnimationNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Blends two animations subtractively inside of an
:ref:\`AnimationNodeBlendTree\<class_AnimationNodeBlendTree\>\`.

::: {#description .classref-introduction-group .section}
## Description

A resource to add to an
:ref:\`AnimationNodeBlendTree\<class_AnimationNodeBlendTree\>\`. Blends
two animations subtractively based on the amount value.

This animation node is usually used for pre-calculation to cancel out
any extra poses from the animation for the \"add\" animation source in
:ref:\`AnimationNodeAdd2\<class_AnimationNodeAdd2\>\` or
:ref:\`AnimationNodeAdd3\<class_AnimationNodeAdd3\>\`.

In general, the blend value should be in the `[0.0, 1.0]`{.docutils
.literal} range, but values outside of this range can be used for
amplified or inverted animations.

**Note:** This calculation is different from using a negative value in
:ref:\`AnimationNodeAdd2\<class_AnimationNodeAdd2\>\`, since the
transformation matrices do not satisfy the commutative law.
**AnimationNodeSub2** multiplies the transformation matrix of the
inverted animation from the left side, while negative
:ref:\`AnimationNodeAdd2\<class_AnimationNodeAdd2\>\` multiplies it from
the right side.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`AnimationTree \<../tutorials/animation/animation_tree\>\`
:::
:::::
::::::
