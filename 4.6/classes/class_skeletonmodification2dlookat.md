::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#skeletonmodification2dlookat .section}
[]{#class-skeletonmodification2dlookat}

# SkeletonModification2DLookAt

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:**
:ref:\`SkeletonModification2D\<class_SkeletonModification2D\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A modification that rotates a :ref:\`Bone2D\<class_Bone2D\>\` node to
look at a target.

::: {#description .classref-introduction-group .section}
## Description

This :ref:\`SkeletonModification2D\<class_SkeletonModification2D\>\`
rotates a bone to look a target. This is extremely helpful for moving
character\'s head to look at the player, rotating a turret to look at a
target, or any other case where you want to make a bone rotate towards
something quickly and easily.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------- ----------------------------------------------------------------------------------------- --------------------------------------------
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`bone2d_node\<class_SkeletonModification2DLookAt_property_bone2d_node\>\`           [`NodePath("")`{.docutils .literal}](.pre)
  :ref:\`int\<class_int\>\`             :ref:\`bone_index\<class_SkeletonModification2DLookAt_property_bone_index\>\`             [`-1`{.docutils .literal}](.pre)
  :ref:\`NodePath\<class_NodePath\>\`   :ref:\`target_nodepath\<class_SkeletonModification2DLookAt_property_target_nodepath\>\`   [`NodePath("")`{.docutils .literal}](.pre)
  ------------------------------------- ----------------------------------------------------------------------------------------- --------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`float\<class_float\>\`   :ref:\`get_additional_rotation\<class_SkeletonModification2DLookAt_method_get_additional_rotation\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`     :ref:\`get_constraint_angle_invert\<class_SkeletonModification2DLookAt_method_get_constraint_angle_invert\>\`() \|const\|
  :ref:\`float\<class_float\>\`   :ref:\`get_constraint_angle_max\<class_SkeletonModification2DLookAt_method_get_constraint_angle_max\>\`() \|const\|
  :ref:\`float\<class_float\>\`   :ref:\`get_constraint_angle_min\<class_SkeletonModification2DLookAt_method_get_constraint_angle_min\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`     :ref:\`get_enable_constraint\<class_SkeletonModification2DLookAt_method_get_enable_constraint\>\`() \|const\|
  \|void\|                        :ref:\`set_additional_rotation\<class_SkeletonModification2DLookAt_method_set_additional_rotation\>\`(rotation: :ref:\`float\<class_float\>\`)
  \|void\|                        :ref:\`set_constraint_angle_invert\<class_SkeletonModification2DLookAt_method_set_constraint_angle_invert\>\`(invert: :ref:\`bool\<class_bool\>\`)
  \|void\|                        :ref:\`set_constraint_angle_max\<class_SkeletonModification2DLookAt_method_set_constraint_angle_max\>\`(angle_max: :ref:\`float\<class_float\>\`)
  \|void\|                        :ref:\`set_constraint_angle_min\<class_SkeletonModification2DLookAt_method_set_constraint_angle_min\>\`(angle_min: :ref:\`float\<class_float\>\`)
  \|void\|                        :ref:\`set_enable_constraint\<class_SkeletonModification2DLookAt_method_set_enable_constraint\>\`(enable_constraint: :ref:\`bool\<class_bool\>\`)
  ------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`NodePath\<class_NodePath\>\` **bone2d_node** =
[`NodePath("")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_SkeletonModification2DLookAt_property_bone2d_node\>\`

- \|void\| **set_bone2d_node**(value:
  :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_bone2d_node**()

The :ref:\`Bone2D\<class_Bone2D\>\` node that the modification will
operate on.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **bone_index** = [`-1`{.docutils
.literal}](.pre)
:ref:\`🔗\<class_SkeletonModification2DLookAt_property_bone_index\>\`

- \|void\| **set_bone_index**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_bone_index**()

The index of the :ref:\`Bone2D\<class_Bone2D\>\` node that the
modification will operate on.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **target_nodepath** =
[`NodePath("")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_SkeletonModification2DLookAt_property_target_nodepath\>\`

- \|void\| **set_target_node**(value:
  :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_target_node**()

The NodePath to the node that is the target for the LookAt modification.
This node is what the modification will rotate the
:ref:\`Bone2D\<class_Bone2D\>\` to.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`float\<class_float\>\` **get_additional_rotation**() \|const\|
:ref:\`🔗\<class_SkeletonModification2DLookAt_method_get_additional_rotation\>\`

Returns the amount of additional rotation that is applied after the
LookAt modification executes.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_constraint_angle_invert**() \|const\|
:ref:\`🔗\<class_SkeletonModification2DLookAt_method_get_constraint_angle_invert\>\`

Returns whether the constraints to this modification are inverted or
not.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_constraint_angle_max**() \|const\|
:ref:\`🔗\<class_SkeletonModification2DLookAt_method_get_constraint_angle_max\>\`

Returns the constraint\'s maximum allowed angle.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_constraint_angle_min**() \|const\|
:ref:\`🔗\<class_SkeletonModification2DLookAt_method_get_constraint_angle_min\>\`

Returns the constraint\'s minimum allowed angle.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_enable_constraint**() \|const\|
:ref:\`🔗\<class_SkeletonModification2DLookAt_method_get_enable_constraint\>\`

Returns `true`{.docutils .literal} if the LookAt modification is using
constraints.

------------------------------------------------------------------------

\|void\| **set_additional_rotation**(rotation:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SkeletonModification2DLookAt_method_set_additional_rotation\>\`

Sets the amount of additional rotation that is to be applied after
executing the modification. This allows for offsetting the results by
the inputted rotation amount.

------------------------------------------------------------------------

\|void\| **set_constraint_angle_invert**(invert:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SkeletonModification2DLookAt_method_set_constraint_angle_invert\>\`

When `true`{.docutils .literal}, the modification will use an inverted
joint constraint.

An inverted joint constraint only constraints the
:ref:\`Bone2D\<class_Bone2D\>\` to the angles *outside of* the inputted
minimum and maximum angles. For this reason, it is referred to as an
inverted joint constraint, as it constraints the joint to the outside of
the inputted values.

------------------------------------------------------------------------

\|void\| **set_constraint_angle_max**(angle_max:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SkeletonModification2DLookAt_method_set_constraint_angle_max\>\`

Sets the constraint\'s maximum allowed angle.

------------------------------------------------------------------------

\|void\| **set_constraint_angle_min**(angle_min:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_SkeletonModification2DLookAt_method_set_constraint_angle_min\>\`

Sets the constraint\'s minimum allowed angle.

------------------------------------------------------------------------

\|void\| **set_enable_constraint**(enable_constraint:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_SkeletonModification2DLookAt_method_set_enable_constraint\>\`

Sets whether this modification will use constraints or not. When
`true`{.docutils .literal}, constraints will be applied when solving the
LookAt modification.
:::
::::::::
:::::::::
