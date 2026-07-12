:::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::: {#fabrik3d .section}
[]{#class-fabrik3d}

# FABRIK3D

**Inherits:** :ref:\`IterateIK3D\<class_IterateIK3D\>\` **\<**
:ref:\`ChainIK3D\<class_ChainIK3D\>\` **\<**
:ref:\`IKModifier3D\<class_IKModifier3D\>\` **\<**
:ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

Position based forward and backward reaching inverse kinematics solver.

::: {#description .classref-introduction-group .section}
## Description

**FABRIK3D** is position based IK, allowing precise and accurate
tracking of targets. It\'s ideal for simple chains without limitations.

The resulting twist around the forward vector will always be kept from
the previous pose.

**Note:** When the target is close to the root, it tends to produce
zig-zag patterns, resulting in unnatural visual movement.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Inverse Kinematics Returns to Godot 4.6 -
  IKModifier3D](https://godotengine.org/article/inverse-kinematics-returns-to-godot-4-6/#ikmodifier3d-and-7-child-classes){.reference
  .external}
:::
:::::
::::::
