::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#boneattachment3d .section}
[]{#class-boneattachment3d}

# BoneAttachment3D

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

А node that dynamically copies or overrides the 3D transform of a bone
in its parent :ref:\`Skeleton3D\<class_Skeleton3D\>\`.

::: {#description .classref-introduction-group .section}
## Description

This node selects a bone in a :ref:\`Skeleton3D\<class_Skeleton3D\>\`
and attaches to it. This means that the **BoneAttachment3D** node will
either dynamically copy or override the 3D transform of the selected
bone.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------- ----------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                                                 :ref:\`bone_idx\<class_BoneAttachment3D_property_bone_idx\>\`                             [`-1`{.docutils .literal}](.pre)
  :ref:\`String\<class_String\>\`                                           :ref:\`bone_name\<class_BoneAttachment3D_property_bone_name\>\`                           `""`{.docutils .literal}
  :ref:\`NodePath\<class_NodePath\>\`                                       :ref:\`external_skeleton\<class_BoneAttachment3D_property_external_skeleton\>\`            
  :ref:\`bool\<class_bool\>\`                                               :ref:\`override_pose\<class_BoneAttachment3D_property_override_pose\>\`                   `false`{.docutils .literal}
  :ref:\`PhysicsInterpolationMode\<enum_Node_PhysicsInterpolationMode\>\`   physics_interpolation_mode                                                                `2`{.docutils .literal} (overrides :ref:\`Node\<class_Node_property_physics_interpolation_mode\>\`)
  :ref:\`bool\<class_bool\>\`                                               :ref:\`use_external_skeleton\<class_BoneAttachment3D_property_use_external_skeleton\>\`   `false`{.docutils .literal}
  ------------------------------------------------------------------------- ----------------------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- -----------------------------------------------------------------------------------
  :ref:\`Skeleton3D\<class_Skeleton3D\>\`   :ref:\`get_skeleton\<class_BoneAttachment3D_method_get_skeleton\>\`()
  \|void\|                                  :ref:\`on_skeleton_update\<class_BoneAttachment3D_method_on_skeleton_update\>\`()
  ----------------------------------------- -----------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **bone_idx** = [`-1`{.docutils
.literal}](.pre) :ref:\`🔗\<class_BoneAttachment3D_property_bone_idx\>\`

- \|void\| **set_bone_idx**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_bone_idx**()

The index of the attached bone.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **bone_name** = `""`{.docutils .literal}
:ref:\`🔗\<class_BoneAttachment3D_property_bone_name\>\`

- \|void\| **set_bone_name**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_bone_name**()

The name of the attached bone.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **external_skeleton**
:ref:\`🔗\<class_BoneAttachment3D_property_external_skeleton\>\`

- \|void\| **set_external_skeleton**(value:
  :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_external_skeleton**()

The :ref:\`NodePath\<class_NodePath\>\` to the external
:ref:\`Skeleton3D\<class_Skeleton3D\>\` node.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **override_pose** = `false`{.docutils
.literal} :ref:\`🔗\<class_BoneAttachment3D_property_override_pose\>\`

- \|void\| **set_override_pose**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_override_pose**()

Whether the **BoneAttachment3D** node will override the bone pose of the
bone it is attached to. When set to `true`{.docutils .literal}, the
**BoneAttachment3D** node can change the pose of the bone. When set to
`false`{.docutils .literal}, the **BoneAttachment3D** will always be set
to the bone\'s transform.

**Note:** This override performs interruptively in the skeleton update
process using signals due to the old design. It may cause unintended
behavior when used at the same time with
:ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **use_external_skeleton** =
`false`{.docutils .literal}
:ref:\`🔗\<class_BoneAttachment3D_property_use_external_skeleton\>\`

- \|void\| **set_use_external_skeleton**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_use_external_skeleton**()

Whether the **BoneAttachment3D** node will use an external
:ref:\`Skeleton3D\<class_Skeleton3D\>\` node rather than attempting to
use its parent node as the :ref:\`Skeleton3D\<class_Skeleton3D\>\`. When
set to `true`{.docutils .literal}, the **BoneAttachment3D** node will
use the external :ref:\`Skeleton3D\<class_Skeleton3D\>\` node set in
:ref:\`external_skeleton\<class_BoneAttachment3D_property_external_skeleton\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Skeleton3D\<class_Skeleton3D\>\` **get_skeleton**()
:ref:\`🔗\<class_BoneAttachment3D_method_get_skeleton\>\`

Returns the parent or external :ref:\`Skeleton3D\<class_Skeleton3D\>\`
node if it exists, otherwise returns `null`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **on_skeleton_update**()
:ref:\`🔗\<class_BoneAttachment3D_method_on_skeleton_update\>\`

A function that is called automatically when the
:ref:\`Skeleton3D\<class_Skeleton3D\>\` is updated. This function is
where the **BoneAttachment3D** node updates its position so it is
correctly bound when it is *not* set to override the bone pose.
:::
::::::::
:::::::::
