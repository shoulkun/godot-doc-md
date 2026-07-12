:::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::: {#animationnodeblend2 .section}
[]{#class-animationnodeblend2}

# AnimationNodeBlend2

**Inherits:** :ref:\`AnimationNodeSync\<class_AnimationNodeSync\>\`
**\<** :ref:\`AnimationNode\<class_AnimationNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Blends two animations linearly inside of an
:ref:\`AnimationNodeBlendTree\<class_AnimationNodeBlendTree\>\`.

::: {#description .classref-introduction-group .section}
## Description

A resource to add to an
:ref:\`AnimationNodeBlendTree\<class_AnimationNodeBlendTree\>\`. Blends
two animations linearly based on the amount value.

In general, the blend value should be in the `[0.0, 1.0]`{.docutils
.literal} range. Values outside of this range can blend amplified or
inverted animations, however,
:ref:\`AnimationNodeAdd2\<class_AnimationNodeAdd2\>\` works better for
this purpose.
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
:::::
::::::
