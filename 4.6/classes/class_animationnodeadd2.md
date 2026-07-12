:::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::: {#animationnodeadd2 .section}
[]{#class-animationnodeadd2}

# AnimationNodeAdd2

**Inherits:** :ref:\`AnimationNodeSync\<class_AnimationNodeSync\>\`
**\<** :ref:\`AnimationNode\<class_AnimationNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Blends two animations additively inside of an
:ref:\`AnimationNodeBlendTree\<class_AnimationNodeBlendTree\>\`.

::: {#description .classref-introduction-group .section}
## Description

A resource to add to an
:ref:\`AnimationNodeBlendTree\<class_AnimationNodeBlendTree\>\`. Blends
two animations additively based on the amount value.

If the amount is greater than `1.0`{.docutils .literal}, the animation
connected to \"in\" port is blended with the amplified animation
connected to \"add\" port.

If the amount is less than `0.0`{.docutils .literal}, the animation
connected to \"in\" port is blended with the inverted animation
connected to \"add\" port.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using AnimationTree \<../tutorials/animation/animation_tree\>\`
:::
:::::
::::::
