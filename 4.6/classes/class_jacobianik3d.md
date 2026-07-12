::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::: {#jacobianik3d .section}
[]{#class-jacobianik3d}

# JacobianIK3D

**Inherits:** :ref:\`IterateIK3D\<class_IterateIK3D\>\` **\<**
:ref:\`ChainIK3D\<class_ChainIK3D\>\` **\<**
:ref:\`IKModifier3D\<class_IKModifier3D\>\` **\<**
:ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\` **\<**
:ref:\`Node3D\<class_Node3D\>\` **\<** :ref:\`Node\<class_Node\>\`
**\<** :ref:\`Object\<class_Object\>\`

Jacobian transpose based inverse kinematics solver.

::: {#description .classref-introduction-group .section}
## Description

**JacobianIK3D** calculates rotations for all joints simultaneously,
producing natural and smooth movement. It is particularly suited for
biological animations.

The resulting twist around the forward vector will always be kept from
the previous pose.

**Note:** It converges more slowly than other IK solvers, leading to
gentler and less immediate tracking of targets.
:::
::::
:::::
