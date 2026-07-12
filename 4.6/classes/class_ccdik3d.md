::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::: {#ccdik3d .section}
[]{#class-ccdik3d}

# CCDIK3D

**Inherits:** :ref:\`IterateIK3D\<class_IterateIK3D\>\` **\<**
:ref:\`ChainIK3D\<class_ChainIK3D\>\` **\<**
:ref:\`IKModifier3D\<class_IKModifier3D\>\` **\<**
:ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

Rotation based cyclic coordinate descent inverse kinematics solver.

::: {#description .classref-introduction-group .section}
## Description

**CCDIK3D** is rotation based IK, enabling fast and effective tracking
even with large joint rotations. It\'s especially suitable for chains
with limitations, providing smoother and more stable target tracking
compared to :ref:\`FABRIK3D\<class_FABRIK3D\>\`.

The resulting twist around the forward vector will always be kept from
the previous pose.

**Note:** When the target is close to the root, it can cause unnatural
movement, including joint flips and oscillations.
:::
::::
:::::
