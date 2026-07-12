::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#skeletonmodification2dtwoboneik .section}
[]{#class-skeletonmodification2dtwoboneik}

# SkeletonModification2DTwoBoneIK

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`SkeletonModification2D\<class_SkeletonModification2D\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A modification that rotates two bones using the law of cosines to reach
the target.

::: {#description .classref-introduction-group .section}
## Description

This :ref:\`SkeletonModification2D\<class_SkeletonModification2D\>\`
uses an algorithm typically called TwoBoneIK. This algorithm works by
leveraging the law of cosines and the lengths of the bones to figure out
what rotation the bones currently have, and what rotation they need to
make a complete triangle, where the first bone, the second bone, and the
target form the three vertices of the triangle. Because the algorithm
works by making a triangle, it can only operate on two bones.

TwoBoneIK is great for arms, legs, and really any joints that can be
represented by just two bones that bend to reach a target. This solver
is more lightweight than
:ref:\`SkeletonModification2DFABRIK\<class_SkeletonModification2DFABRIK\>\`,
but gives similar, natural looking results.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- ------------------------------------------------------------------------------------------------------------ --------------------------------------------
  :ref:\`bool\<class_bool\>\`           :ref:\`flip_bend_direction\<class_SkeletonModification2DTwoBoneIK_property_flip_bend_direction\>\`           `false`{.docutils .literal}
  :ref:\`float\<class_float\>\`         :ref:\`target_maximum_distance\<class_SkeletonModification2DTwoBoneIK_property_target_maximum_distance\>\`   `0.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`         :ref:\`target_minimum_distance\<class_SkeletonModification2DTwoBoneIK_property_target_minimum_distance\>\`   `0.0`{.docutils .literal}
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`target_nodepath\<class_SkeletonModification2DTwoBoneIK_property_target_nodepath\>\`                   [`NodePath("")`{.docutils .literal}](.pre)
  ------------------------------------- ------------------------------------------------------------------------------------------------------------ --------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`get_joint_one_bone2d_node\<class_SkeletonModification2DTwoBoneIK_method_get_joint_one_bone2d_node\>\`() \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`get_joint_one_bone_idx\<class_SkeletonModification2DTwoBoneIK_method_get_joint_one_bone_idx\>\`() \|const\|
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`get_joint_two_bone2d_node\<class_SkeletonModification2DTwoBoneIK_method_get_joint_two_bone2d_node\>\`() \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`get_joint_two_bone_idx\<class_SkeletonModification2DTwoBoneIK_method_get_joint_two_bone_idx\>\`() \|const\|
  \|void\|                              :ref:\`set_joint_one_bone2d_node\<class_SkeletonModification2DTwoBoneIK_method_set_joint_one_bone2d_node\>\`(bone2d_node: :ref:\`NodePath\<class_NodePath\>\`)
  \|void\|                              :ref:\`set_joint_one_bone_idx\<class_SkeletonModification2DTwoBoneIK_method_set_joint_one_bone_idx\>\`(bone_idx: :ref:\`int\<class_int\>\`)
  \|void\|                              :ref:\`set_joint_two_bone2d_node\<class_SkeletonModification2DTwoBoneIK_method_set_joint_two_bone2d_node\>\`(bone2d_node: :ref:\`NodePath\<class_NodePath\>\`)
  \|void\|                              :ref:\`set_joint_two_bone_idx\<class_SkeletonModification2DTwoBoneIK_method_set_joint_two_bone_idx\>\`(bone_idx: :ref:\`int\<class_int\>\`)
  ------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **flip_bend_direction** = `false`{.docutils
.literal}
:ref:\`🔗\<class_SkeletonModification2DTwoBoneIK_property_flip_bend_direction\>\`

- \|void\| **set_flip_bend_direction**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_flip_bend_direction**()

If `true`{.docutils .literal}, the bones in the modification will bend
outward as opposed to inwards when contracting. If `false`{.docutils
.literal}, the bones will bend inwards when contracting.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **target_maximum_distance** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_SkeletonModification2DTwoBoneIK_property_target_maximum_distance\>\`

- \|void\| **set_target_maximum_distance**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_target_maximum_distance**()

The maximum distance the target can be at. If the target is farther than
this distance, the modification will solve as if it\'s at this maximum
distance. When set to `0`{.docutils .literal}, the modification will
solve without distance constraints.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **target_minimum_distance** =
`0.0`{.docutils .literal}
:ref:\`🔗\<class_SkeletonModification2DTwoBoneIK_property_target_minimum_distance\>\`

- \|void\| **set_target_minimum_distance**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_target_minimum_distance**()

The minimum distance the target can be at. If the target is closer than
this distance, the modification will solve as if it\'s at this minimum
distance. When set to `0`{.docutils .literal}, the modification will
solve without distance constraints.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **target_nodepath** =
[`NodePath("")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_SkeletonModification2DTwoBoneIK_property_target_nodepath\>\`

- \|void\| **set_target_node**(value:
  :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_target_node**()

The NodePath to the node that is the target for the TwoBoneIK
modification. This node is what the modification will use when bending
the :ref:\`Bone2D\<class_Bone2D\>\` nodes.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`NodePath\<class_NodePath\>\` **get_joint_one_bone2d_node**()
\|const\|
:ref:\`🔗\<class_SkeletonModification2DTwoBoneIK_method_get_joint_one_bone2d_node\>\`

Returns the :ref:\`Bone2D\<class_Bone2D\>\` node that is being used as
the first bone in the TwoBoneIK modification.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_joint_one_bone_idx**() \|const\|
:ref:\`🔗\<class_SkeletonModification2DTwoBoneIK_method_get_joint_one_bone_idx\>\`

Returns the index of the :ref:\`Bone2D\<class_Bone2D\>\` node that is
being used as the first bone in the TwoBoneIK modification.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **get_joint_two_bone2d_node**()
\|const\|
:ref:\`🔗\<class_SkeletonModification2DTwoBoneIK_method_get_joint_two_bone2d_node\>\`

Returns the :ref:\`Bone2D\<class_Bone2D\>\` node that is being used as
the second bone in the TwoBoneIK modification.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_joint_two_bone_idx**() \|const\|
:ref:\`🔗\<class_SkeletonModification2DTwoBoneIK_method_get_joint_two_bone_idx\>\`

Returns the index of the :ref:\`Bone2D\<class_Bone2D\>\` node that is
being used as the second bone in the TwoBoneIK modification.

------------------------------------------------------------------------

\|void\| **set_joint_one_bone2d_node**(bone2d_node:
:ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_SkeletonModification2DTwoBoneIK_method_set_joint_one_bone2d_node\>\`

Sets the :ref:\`Bone2D\<class_Bone2D\>\` node that is being used as the
first bone in the TwoBoneIK modification.

------------------------------------------------------------------------

\|void\| **set_joint_one_bone_idx**(bone_idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SkeletonModification2DTwoBoneIK_method_set_joint_one_bone_idx\>\`

Sets the index of the :ref:\`Bone2D\<class_Bone2D\>\` node that is being
used as the first bone in the TwoBoneIK modification.

------------------------------------------------------------------------

\|void\| **set_joint_two_bone2d_node**(bone2d_node:
:ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_SkeletonModification2DTwoBoneIK_method_set_joint_two_bone2d_node\>\`

Sets the :ref:\`Bone2D\<class_Bone2D\>\` node that is being used as the
second bone in the TwoBoneIK modification.

------------------------------------------------------------------------

\|void\| **set_joint_two_bone_idx**(bone_idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SkeletonModification2DTwoBoneIK_method_set_joint_two_bone_idx\>\`

Sets the index of the :ref:\`Bone2D\<class_Bone2D\>\` node that is being
used as the second bone in the TwoBoneIK modification.
:::
::::::::
:::::::::
