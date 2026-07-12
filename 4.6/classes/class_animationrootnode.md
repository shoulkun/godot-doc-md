:::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::: {#animationrootnode .section}
[]{#class-animationrootnode}

# AnimationRootNode

**Inherits:** :ref:\`AnimationNode\<class_AnimationNode\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`AnimationNodeAnimation\<class_AnimationNodeAnimation\>\`,
:ref:\`AnimationNodeBlendSpace1D\<class_AnimationNodeBlendSpace1D\>\`,
:ref:\`AnimationNodeBlendSpace2D\<class_AnimationNodeBlendSpace2D\>\`,
:ref:\`AnimationNodeBlendTree\<class_AnimationNodeBlendTree\>\`,
:ref:\`AnimationNodeStateMachine\<class_AnimationNodeStateMachine\>\`

Base class for :ref:\`AnimationNode\<class_AnimationNode\>\`s that hold
one or multiple composite animations. Usually used for
:ref:\`AnimationTree.tree_root\<class_AnimationTree_property_tree_root\>\`.

::: {#description .classref-introduction-group .section}
## Description

**AnimationRootNode** is a base class for
:ref:\`AnimationNode\<class_AnimationNode\>\`s that hold a complete
animation. A complete animation refers to the output of an
:ref:\`AnimationNodeOutput\<class_AnimationNodeOutput\>\` in an
:ref:\`AnimationNodeBlendTree\<class_AnimationNodeBlendTree\>\` or the
output of another **AnimationRootNode**. Used for
:ref:\`AnimationTree.tree_root\<class_AnimationTree_property_tree_root\>\`
or in other **AnimationRootNode**s.

Examples of built-in root nodes include
:ref:\`AnimationNodeBlendTree\<class_AnimationNodeBlendTree\>\` (allows
blending nodes between each other using various modes),
:ref:\`AnimationNodeStateMachine\<class_AnimationNodeStateMachine\>\`
(allows to configure blending and transitions between nodes using a
state machine pattern),
:ref:\`AnimationNodeBlendSpace2D\<class_AnimationNodeBlendSpace2D\>\`
(allows linear blending between **three**
:ref:\`AnimationNode\<class_AnimationNode\>\`s),
:ref:\`AnimationNodeBlendSpace1D\<class_AnimationNodeBlendSpace1D\>\`
(allows linear blending only between **two**
:ref:\`AnimationNode\<class_AnimationNode\>\`s).
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using AnimationTree \<../tutorials/animation/animation_tree\>\`
:::
:::::
::::::
