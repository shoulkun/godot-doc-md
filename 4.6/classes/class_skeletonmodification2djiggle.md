::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#skeletonmodification2djiggle .section}
[]{#class-skeletonmodification2djiggle}

# SkeletonModification2DJiggle

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`SkeletonModification2D\<class_SkeletonModification2D\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A modification that jiggles :ref:\`Bone2D\<class_Bone2D\>\` nodes as
they move towards a target.

::: {#description .classref-introduction-group .section}
## Description

This modification moves a series of bones, typically called a bone
chain, towards a target. What makes this modification special is that it
calculates the velocity and acceleration for each bone in the bone
chain, and runs a very light physics-like calculation using the inputted
values. This allows the bones to overshoot the target and \"jiggle\"
around. It can be configured to act more like a spring, or sway around
like cloth might.

This modification is useful for adding additional motion to things like
hair, the edges of clothing, and more. It has several settings to that
allow control over how the joint moves when the target moves.

**Note:** The Jiggle modifier has `jiggle_joints`{.docutils .literal},
which are the data objects that hold the data for each joint in the
Jiggle chain. This is different from than
:ref:\`Bone2D\<class_Bone2D\>\` nodes! Jiggle joints hold the data
needed for each :ref:\`Bone2D\<class_Bone2D\>\` in the bone chain used
by the Jiggle modification.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- ----------------------------------------------------------------------------------------------------------- --------------------------------------------
  :ref:\`float\<class_float\>\`         :ref:\`damping\<class_SkeletonModification2DJiggle_property_damping\>\`                                     `0.75`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`     :ref:\`gravity\<class_SkeletonModification2DJiggle_property_gravity\>\`                                     `Vector2(0, 6)`{.docutils .literal}
  :ref:\`int\<class_int\>\`             :ref:\`jiggle_data_chain_length\<class_SkeletonModification2DJiggle_property_jiggle_data_chain_length\>\`   `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`         :ref:\`mass\<class_SkeletonModification2DJiggle_property_mass\>\`                                           `0.75`{.docutils .literal}
  :ref:\`float\<class_float\>\`         :ref:\`stiffness\<class_SkeletonModification2DJiggle_property_stiffness\>\`                                 `3.0`{.docutils .literal}
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`target_nodepath\<class_SkeletonModification2DJiggle_property_target_nodepath\>\`                     [`NodePath("")`{.docutils .literal}](.pre)
  :ref:\`bool\<class_bool\>\`           :ref:\`use_gravity\<class_SkeletonModification2DJiggle_property_use_gravity\>\`                             `false`{.docutils .literal}
  ------------------------------------- ----------------------------------------------------------------------------------------------------------- --------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`             :ref:\`get_collision_mask\<class_SkeletonModification2DJiggle_method_get_collision_mask\>\`() \|const\|
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`get_jiggle_joint_bone2d_node\<class_SkeletonModification2DJiggle_method_get_jiggle_joint_bone2d_node\>\`(joint_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`             :ref:\`get_jiggle_joint_bone_index\<class_SkeletonModification2DJiggle_method_get_jiggle_joint_bone_index\>\`(joint_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`         :ref:\`get_jiggle_joint_damping\<class_SkeletonModification2DJiggle_method_get_jiggle_joint_damping\>\`(joint_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Vector2\<class_Vector2\>\`     :ref:\`get_jiggle_joint_gravity\<class_SkeletonModification2DJiggle_method_get_jiggle_joint_gravity\>\`(joint_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`         :ref:\`get_jiggle_joint_mass\<class_SkeletonModification2DJiggle_method_get_jiggle_joint_mass\>\`(joint_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`           :ref:\`get_jiggle_joint_override\<class_SkeletonModification2DJiggle_method_get_jiggle_joint_override\>\`(joint_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`         :ref:\`get_jiggle_joint_stiffness\<class_SkeletonModification2DJiggle_method_get_jiggle_joint_stiffness\>\`(joint_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`           :ref:\`get_jiggle_joint_use_gravity\<class_SkeletonModification2DJiggle_method_get_jiggle_joint_use_gravity\>\`(joint_idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`           :ref:\`get_use_colliders\<class_SkeletonModification2DJiggle_method_get_use_colliders\>\`() \|const\|
  \|void\|                              :ref:\`set_collision_mask\<class_SkeletonModification2DJiggle_method_set_collision_mask\>\`(collision_mask: :ref:\`int\<class_int\>\`)
  \|void\|                              :ref:\`set_jiggle_joint_bone2d_node\<class_SkeletonModification2DJiggle_method_set_jiggle_joint_bone2d_node\>\`(joint_idx: :ref:\`int\<class_int\>\`, bone2d_node: :ref:\`NodePath\<class_NodePath\>\`)
  \|void\|                              :ref:\`set_jiggle_joint_bone_index\<class_SkeletonModification2DJiggle_method_set_jiggle_joint_bone_index\>\`(joint_idx: :ref:\`int\<class_int\>\`, bone_idx: :ref:\`int\<class_int\>\`)
  \|void\|                              :ref:\`set_jiggle_joint_damping\<class_SkeletonModification2DJiggle_method_set_jiggle_joint_damping\>\`(joint_idx: :ref:\`int\<class_int\>\`, damping: :ref:\`float\<class_float\>\`)
  \|void\|                              :ref:\`set_jiggle_joint_gravity\<class_SkeletonModification2DJiggle_method_set_jiggle_joint_gravity\>\`(joint_idx: :ref:\`int\<class_int\>\`, gravity: :ref:\`Vector2\<class_Vector2\>\`)
  \|void\|                              :ref:\`set_jiggle_joint_mass\<class_SkeletonModification2DJiggle_method_set_jiggle_joint_mass\>\`(joint_idx: :ref:\`int\<class_int\>\`, mass: :ref:\`float\<class_float\>\`)
  \|void\|                              :ref:\`set_jiggle_joint_override\<class_SkeletonModification2DJiggle_method_set_jiggle_joint_override\>\`(joint_idx: :ref:\`int\<class_int\>\`, override: :ref:\`bool\<class_bool\>\`)
  \|void\|                              :ref:\`set_jiggle_joint_stiffness\<class_SkeletonModification2DJiggle_method_set_jiggle_joint_stiffness\>\`(joint_idx: :ref:\`int\<class_int\>\`, stiffness: :ref:\`float\<class_float\>\`)
  \|void\|                              :ref:\`set_jiggle_joint_use_gravity\<class_SkeletonModification2DJiggle_method_set_jiggle_joint_use_gravity\>\`(joint_idx: :ref:\`int\<class_int\>\`, use_gravity: :ref:\`bool\<class_bool\>\`)
  \|void\|                              :ref:\`set_use_colliders\<class_SkeletonModification2DJiggle_method_set_use_colliders\>\`(use_colliders: :ref:\`bool\<class_bool\>\`)
  ------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **damping** = `0.75`{.docutils .literal}
:ref:\`🔗\<class_SkeletonModification2DJiggle_property_damping\>\`

- \|void\| **set_damping**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_damping**()

The default amount of damping applied to the Jiggle joints, if they are
not overridden. Higher values lead to more of the calculated velocity
being applied.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **gravity** =
`Vector2(0, 6)`{.docutils .literal}
:ref:\`🔗\<class_SkeletonModification2DJiggle_property_gravity\>\`

- \|void\| **set_gravity**(value: :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_gravity**()

The default amount of gravity applied to the Jiggle joints, if they are
not overridden.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **jiggle_data_chain_length** = `0`{.docutils
.literal}
:ref:\`🔗\<class_SkeletonModification2DJiggle_property_jiggle_data_chain_length\>\`

- \|void\| **set_jiggle_data_chain_length**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_jiggle_data_chain_length**()

The amount of Jiggle joints in the Jiggle modification.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **mass** = `0.75`{.docutils .literal}
:ref:\`🔗\<class_SkeletonModification2DJiggle_property_mass\>\`

- \|void\| **set_mass**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_mass**()

The default amount of mass assigned to the Jiggle joints, if they are
not overridden. Higher values lead to faster movements and more
overshooting.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **stiffness** = `3.0`{.docutils .literal}
:ref:\`🔗\<class_SkeletonModification2DJiggle_property_stiffness\>\`

- \|void\| **set_stiffness**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_stiffness**()

The default amount of stiffness assigned to the Jiggle joints, if they
are not overridden. Higher values act more like springs, quickly moving
into the correct position.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **target_nodepath** =
[`NodePath("")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_SkeletonModification2DJiggle_property_target_nodepath\>\`

- \|void\| **set_target_node**(value:
  :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_target_node**()

The NodePath to the node that is the target for the Jiggle modification.
This node is what the Jiggle chain will attempt to rotate the bone chain
to.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_gravity** = `false`{.docutils
.literal}
:ref:\`🔗\<class_SkeletonModification2DJiggle_property_use_gravity\>\`

- \|void\| **set_use_gravity**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_use_gravity**()

Whether the gravity vector,
:ref:\`gravity\<class_SkeletonModification2DJiggle_property_gravity\>\`,
should be applied to the Jiggle joints, assuming they are not overriding
the default settings.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **get_collision_mask**() \|const\|
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_get_collision_mask\>\`

Returns the collision mask used by the Jiggle modifier when collisions
are enabled.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\`
**get_jiggle_joint_bone2d_node**(joint_idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_get_jiggle_joint_bone2d_node\>\`

Returns the :ref:\`Bone2D\<class_Bone2D\>\` node assigned to the Jiggle
joint at `joint_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_jiggle_joint_bone_index**(joint_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_get_jiggle_joint_bone_index\>\`

Returns the index of the :ref:\`Bone2D\<class_Bone2D\>\` node assigned
to the Jiggle joint at `joint_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_jiggle_joint_damping**(joint_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_get_jiggle_joint_damping\>\`

Returns the amount of damping of the Jiggle joint at
`joint_idx`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\`
**get_jiggle_joint_gravity**(joint_idx: :ref:\`int\<class_int\>\`)
\|const\|
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_get_jiggle_joint_gravity\>\`

Returns a :ref:\`Vector2\<class_Vector2\>\` representing the amount of
gravity the Jiggle joint at `joint_idx`{.docutils .literal} is
influenced by.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_jiggle_joint_mass**(joint_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_get_jiggle_joint_mass\>\`

Returns the amount of mass of the jiggle joint at `joint_idx`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_jiggle_joint_override**(joint_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_get_jiggle_joint_override\>\`

Returns a boolean that indicates whether the joint at
`joint_idx`{.docutils .literal} is overriding the default Jiggle joint
data defined in the modification.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_jiggle_joint_stiffness**(joint_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_get_jiggle_joint_stiffness\>\`

Returns the stiffness of the Jiggle joint at `joint_idx`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_jiggle_joint_use_gravity**(joint_idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_get_jiggle_joint_use_gravity\>\`

Returns a boolean that indicates whether the joint at
`joint_idx`{.docutils .literal} is using gravity or not.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_use_colliders**() \|const\|
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_get_use_colliders\>\`

Returns whether the jiggle modifier is taking physics colliders into
account when solving.

------------------------------------------------------------------------

\|void\| **set_collision_mask**(collision_mask:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_set_collision_mask\>\`

Sets the collision mask that the Jiggle modifier will use when reacting
to colliders, if the Jiggle modifier is set to take colliders into
account.

------------------------------------------------------------------------

\|void\| **set_jiggle_joint_bone2d_node**(joint_idx:
:ref:\`int\<class_int\>\`, bone2d_node:
:ref:\`NodePath\<class_NodePath\>\`)
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_set_jiggle_joint_bone2d_node\>\`

Sets the :ref:\`Bone2D\<class_Bone2D\>\` node assigned to the Jiggle
joint at `joint_idx`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_jiggle_joint_bone_index**(joint_idx:
:ref:\`int\<class_int\>\`, bone_idx: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_set_jiggle_joint_bone_index\>\`

Sets the bone index, `bone_idx`{.docutils .literal}, of the Jiggle joint
at `joint_idx`{.docutils .literal}. When possible, this will also update
the `bone2d_node`{.docutils .literal} of the Jiggle joint based on data
provided by the linked skeleton.

------------------------------------------------------------------------

\|void\| **set_jiggle_joint_damping**(joint_idx:
:ref:\`int\<class_int\>\`, damping: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_set_jiggle_joint_damping\>\`

Sets the amount of damping of the Jiggle joint at `joint_idx`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **set_jiggle_joint_gravity**(joint_idx:
:ref:\`int\<class_int\>\`, gravity: :ref:\`Vector2\<class_Vector2\>\`)
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_set_jiggle_joint_gravity\>\`

Sets the gravity vector of the Jiggle joint at `joint_idx`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **set_jiggle_joint_mass**(joint_idx: :ref:\`int\<class_int\>\`,
mass: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_set_jiggle_joint_mass\>\`

Sets the of mass of the Jiggle joint at `joint_idx`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **set_jiggle_joint_override**(joint_idx:
:ref:\`int\<class_int\>\`, override: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_set_jiggle_joint_override\>\`

Sets whether the Jiggle joint at `joint_idx`{.docutils .literal} should
override the default Jiggle joint settings. Setting this to
`true`{.docutils .literal} will make the joint use its own settings
rather than the default ones attached to the modification.

------------------------------------------------------------------------

\|void\| **set_jiggle_joint_stiffness**(joint_idx:
:ref:\`int\<class_int\>\`, stiffness: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_set_jiggle_joint_stiffness\>\`

Sets the of stiffness of the Jiggle joint at `joint_idx`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **set_jiggle_joint_use_gravity**(joint_idx:
:ref:\`int\<class_int\>\`, use_gravity: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_set_jiggle_joint_use_gravity\>\`

Sets whether the Jiggle joint at `joint_idx`{.docutils .literal} should
use gravity.

------------------------------------------------------------------------

\|void\| **set_use_colliders**(use_colliders:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SkeletonModification2DJiggle_method_set_use_colliders\>\`

If `true`{.docutils .literal}, the Jiggle modifier will take colliders
into account, keeping them from entering into these collision objects.
:::
::::::::
:::::::::
