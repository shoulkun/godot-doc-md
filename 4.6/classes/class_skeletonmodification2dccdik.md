::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#skeletonmodification2dccdik .section}
[]{#class-skeletonmodification2dccdik}

# SkeletonModification2DCCDIK

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`SkeletonModification2D\<class_SkeletonModification2D\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A modification that uses CCDIK to manipulate a series of bones to reach
a target in 2D.

::: {#description .classref-introduction-group .section}
## Description

This :ref:\`SkeletonModification2D\<class_SkeletonModification2D\>\`
uses an algorithm called Cyclic Coordinate Descent Inverse Kinematics,
or CCDIK, to manipulate a chain of bones in a
:ref:\`Skeleton2D\<class_Skeleton2D\>\` so it reaches a defined target.

CCDIK works by rotating a set of bones, typically called a \"bone
chain\", on a single axis. Each bone is rotated to face the target from
the tip (by default), which over a chain of bones allow it to rotate
properly to reach the target. Because the bones only rotate on a single
axis, CCDIK *can* look more robotic than other IK solvers.

**Note:** The CCDIK modifier has `ccdik_joints`{.docutils .literal},
which are the data objects that hold the data for each joint in the
CCDIK chain. This is different from a bone! CCDIK joints hold the data
needed for each bone in the bone chain used by CCDIK.

CCDIK also fully supports angle constraints, allowing for more control
over how a solution is met.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- -------------------------------------------------------------------------------------------------------- --------------------------------------------
  :ref:\`int\<class_int\>\`             :ref:\`ccdik_data_chain_length\<class_SkeletonModification2DCCDIK_property_ccdik_data_chain_length\>\`   `0`{.docutils .literal}
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`target_nodepath\<class_SkeletonModification2DCCDIK_property_target_nodepath\>\`                   [`NodePath("")`{.docutils .literal}](.pre)
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`tip_nodepath\<class_SkeletonModification2DCCDIK_property_tip_nodepath\>\`                         [`NodePath("")`{.docutils .literal}](.pre)
  ------------------------------------- -------------------------------------------------------------------------------------------------------- --------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`get_ccdik_joint_bone2d_node\<class_SkeletonModification2DCCDIK_method_get_ccdik_joint_bone2d_node\>\`(joint_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`get_ccdik_joint_bone_index\<class_SkeletonModification2DCCDIK_method_get_ccdik_joint_bone_index\>\`(joint_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`           :ref:\`get_ccdik_joint_constraint_angle_invert\<class_SkeletonModification2DCCDIK_method_get_ccdik_joint_constraint_angle_invert\>\`(joint_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`         :ref:\`get_ccdik_joint_constraint_angle_max\<class_SkeletonModification2DCCDIK_method_get_ccdik_joint_constraint_angle_max\>\`(joint_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`         :ref:\`get_ccdik_joint_constraint_angle_min\<class_SkeletonModification2DCCDIK_method_get_ccdik_joint_constraint_angle_min\>\`(joint_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`           :ref:\`get_ccdik_joint_enable_constraint\<class_SkeletonModification2DCCDIK_method_get_ccdik_joint_enable_constraint\>\`(joint_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`           :ref:\`get_ccdik_joint_rotate_from_joint\<class_SkeletonModification2DCCDIK_method_get_ccdik_joint_rotate_from_joint\>\`(joint_idx: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                              :ref:\`set_ccdik_joint_bone2d_node\<class_SkeletonModification2DCCDIK_method_set_ccdik_joint_bone2d_node\>\`(joint_idx: :ref:\`int\<class_int\>\`, bone2d_nodepath: :ref:\`NodePath\<class_NodePath\>\`)
  \|void\|                              :ref:\`set_ccdik_joint_bone_index\<class_SkeletonModification2DCCDIK_method_set_ccdik_joint_bone_index\>\`(joint_idx: :ref:\`int\<class_int\>\`, bone_idx: :ref:\`int\<class_int\>\`)
  \|void\|                              :ref:\`set_ccdik_joint_constraint_angle_invert\<class_SkeletonModification2DCCDIK_method_set_ccdik_joint_constraint_angle_invert\>\`(joint_idx: :ref:\`int\<class_int\>\`, invert: :ref:\`bool\<class_bool\>\`)
  \|void\|                              :ref:\`set_ccdik_joint_constraint_angle_max\<class_SkeletonModification2DCCDIK_method_set_ccdik_joint_constraint_angle_max\>\`(joint_idx: :ref:\`int\<class_int\>\`, angle_max: :ref:\`float\<class_float\>\`)
  \|void\|                              :ref:\`set_ccdik_joint_constraint_angle_min\<class_SkeletonModification2DCCDIK_method_set_ccdik_joint_constraint_angle_min\>\`(joint_idx: :ref:\`int\<class_int\>\`, angle_min: :ref:\`float\<class_float\>\`)
  \|void\|                              :ref:\`set_ccdik_joint_enable_constraint\<class_SkeletonModification2DCCDIK_method_set_ccdik_joint_enable_constraint\>\`(joint_idx: :ref:\`int\<class_int\>\`, enable_constraint: :ref:\`bool\<class_bool\>\`)
  \|void\|                              :ref:\`set_ccdik_joint_rotate_from_joint\<class_SkeletonModification2DCCDIK_method_set_ccdik_joint_rotate_from_joint\>\`(joint_idx: :ref:\`int\<class_int\>\`, rotate_from_joint: :ref:\`bool\<class_bool\>\`)
  ------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **ccdik_data_chain_length** = `0`{.docutils
.literal}
:ref:\`🔗\<class_SkeletonModification2DCCDIK_property_ccdik_data_chain_length\>\`

- \|void\| **set_ccdik_data_chain_length**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_ccdik_data_chain_length**()

The number of CCDIK joints in the CCDIK modification.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **target_nodepath** =
[`NodePath("")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_SkeletonModification2DCCDIK_property_target_nodepath\>\`

- \|void\| **set_target_node**(value:
  :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_target_node**()

The NodePath to the node that is the target for the CCDIK modification.
This node is what the CCDIK chain will attempt to rotate the bone chain
to.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **tip_nodepath** =
[`NodePath("")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_SkeletonModification2DCCDIK_property_tip_nodepath\>\`

- \|void\| **set_tip_node**(value: :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_tip_node**()

The end position of the CCDIK chain. Typically, this should be a child
of a :ref:\`Bone2D\<class_Bone2D\>\` node attached to the final
:ref:\`Bone2D\<class_Bone2D\>\` in the CCDIK chain.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`NodePath\<class_NodePath\>\`
**get_ccdik_joint_bone2d_node**(joint_idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_SkeletonModification2DCCDIK_method_get_ccdik_joint_bone2d_node\>\`

Returns the :ref:\`Bone2D\<class_Bone2D\>\` node assigned to the CCDIK
joint at `joint_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_ccdik_joint_bone_index**(joint_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonModification2DCCDIK_method_get_ccdik_joint_bone_index\>\`

Returns the index of the :ref:\`Bone2D\<class_Bone2D\>\` node assigned
to the CCDIK joint at `joint_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**get_ccdik_joint_constraint_angle_invert**(joint_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonModification2DCCDIK_method_get_ccdik_joint_constraint_angle_invert\>\`

Returns whether the CCDIK joint at `joint_idx`{.docutils .literal} uses
an inverted joint constraint. See
:ref:\`set_ccdik_joint_constraint_angle_invert()\<class_SkeletonModification2DCCDIK_method_set_ccdik_joint_constraint_angle_invert\>\`
for details.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\`
**get_ccdik_joint_constraint_angle_max**(joint_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonModification2DCCDIK_method_get_ccdik_joint_constraint_angle_max\>\`

Returns the maximum angle constraint for the joint at
`joint_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\`
**get_ccdik_joint_constraint_angle_min**(joint_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonModification2DCCDIK_method_get_ccdik_joint_constraint_angle_min\>\`

Returns the minimum angle constraint for the joint at
`joint_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**get_ccdik_joint_enable_constraint**(joint_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonModification2DCCDIK_method_get_ccdik_joint_enable_constraint\>\`

Returns whether angle constraints on the CCDIK joint at
`joint_idx`{.docutils .literal} are enabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\`
**get_ccdik_joint_rotate_from_joint**(joint_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonModification2DCCDIK_method_get_ccdik_joint_rotate_from_joint\>\`

Returns whether the joint at `joint_idx`{.docutils .literal} is set to
rotate from the joint, `true`{.docutils .literal}, or to rotate from the
tip, `false`{.docutils .literal}. The default is to rotate from the tip.

------------------------------------------------------------------------

\|void\| **set_ccdik_joint_bone2d_node**(joint_idx:
:ref:\`int\<class_int\>\`, bone2d_nodepath:
:ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_SkeletonModification2DCCDIK_method_set_ccdik_joint_bone2d_node\>\`

Sets the :ref:\`Bone2D\<class_Bone2D\>\` node assigned to the CCDIK
joint at `joint_idx`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_ccdik_joint_bone_index**(joint_idx:
:ref:\`int\<class_int\>\`, bone_idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SkeletonModification2DCCDIK_method_set_ccdik_joint_bone_index\>\`

Sets the bone index, `bone_idx`{.docutils .literal}, of the CCDIK joint
at `joint_idx`{.docutils .literal}. When possible, this will also update
the `bone2d_node`{.docutils .literal} of the CCDIK joint based on data
provided by the linked skeleton.

------------------------------------------------------------------------

\|void\| **set_ccdik_joint_constraint_angle_invert**(joint_idx:
:ref:\`int\<class_int\>\`, invert: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SkeletonModification2DCCDIK_method_set_ccdik_joint_constraint_angle_invert\>\`

Sets whether the CCDIK joint at `joint_idx`{.docutils .literal} uses an
inverted joint constraint.

An inverted joint constraint only constraints the CCDIK joint to the
angles *outside of* the inputted minimum and maximum angles. For this
reason, it is referred to as an inverted joint constraint, as it
constraints the joint to the outside of the inputted values.

------------------------------------------------------------------------

\|void\| **set_ccdik_joint_constraint_angle_max**(joint_idx:
:ref:\`int\<class_int\>\`, angle_max: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SkeletonModification2DCCDIK_method_set_ccdik_joint_constraint_angle_max\>\`

Sets the maximum angle constraint for the joint at `joint_idx`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **set_ccdik_joint_constraint_angle_min**(joint_idx:
:ref:\`int\<class_int\>\`, angle_min: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SkeletonModification2DCCDIK_method_set_ccdik_joint_constraint_angle_min\>\`

Sets the minimum angle constraint for the joint at `joint_idx`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **set_ccdik_joint_enable_constraint**(joint_idx:
:ref:\`int\<class_int\>\`, enable_constraint:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SkeletonModification2DCCDIK_method_set_ccdik_joint_enable_constraint\>\`

Determines whether angle constraints on the CCDIK joint at
`joint_idx`{.docutils .literal} are enabled. When `true`{.docutils
.literal}, constraints will be enabled and taken into account when
solving.

------------------------------------------------------------------------

\|void\| **set_ccdik_joint_rotate_from_joint**(joint_idx:
:ref:\`int\<class_int\>\`, rotate_from_joint:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SkeletonModification2DCCDIK_method_set_ccdik_joint_rotate_from_joint\>\`

Sets whether the joint at `joint_idx`{.docutils .literal} is set to
rotate from the joint, `true`{.docutils .literal}, or to rotate from the
tip, `false`{.docutils .literal}.
:::
::::::::
:::::::::
