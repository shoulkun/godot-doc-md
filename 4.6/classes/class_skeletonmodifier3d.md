:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#skeletonmodifier3d .section}
[]{#class-skeletonmodifier3d}

# SkeletonModifier3D

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`BoneConstraint3D\<class_BoneConstraint3D\>\`,
:ref:\`BoneTwistDisperser3D\<class_BoneTwistDisperser3D\>\`,
:ref:\`IKModifier3D\<class_IKModifier3D\>\`,
:ref:\`LimitAngularVelocityModifier3D\<class_LimitAngularVelocityModifier3D\>\`,
:ref:\`LookAtModifier3D\<class_LookAtModifier3D\>\`,
:ref:\`ModifierBoneTarget3D\<class_ModifierBoneTarget3D\>\`,
:ref:\`PhysicalBoneSimulator3D\<class_PhysicalBoneSimulator3D\>\`,
:ref:\`RetargetModifier3D\<class_RetargetModifier3D\>\`,
:ref:\`SkeletonIK3D\<class_SkeletonIK3D\>\`,
:ref:\`SpringBoneSimulator3D\<class_SpringBoneSimulator3D\>\`,
:ref:\`XRBodyModifier3D\<class_XRBodyModifier3D\>\`,
:ref:\`XRHandModifier3D\<class_XRHandModifier3D\>\`

A node that may modify a Skeleton3D\'s bones.

::: {#description .classref-introduction-group .section}
## Description

**SkeletonModifier3D** retrieves a target
:ref:\`Skeleton3D\<class_Skeleton3D\>\` by having a
:ref:\`Skeleton3D\<class_Skeleton3D\>\` parent.

If there is an :ref:\`AnimationMixer\<class_AnimationMixer\>\`, a
modification always performs after playback process of the
:ref:\`AnimationMixer\<class_AnimationMixer\>\`.

This node should be used to implement custom IK solvers, constraints, or
skeleton physics.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Design of the Skeleton Modifier
  3D](https://godotengine.org/article/design-of-the-skeleton-modifier-3d/){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- ------------------------------------------------------------------- ----------------------------
  :ref:\`bool\<class_bool\>\`     :ref:\`active\<class_SkeletonModifier3D_property_active\>\`         `true`{.docutils .literal}
  :ref:\`float\<class_float\>\`   :ref:\`influence\<class_SkeletonModifier3D_property_influence\>\`   `1.0`{.docutils .literal}
  ------------------------------- ------------------------------------------------------------------- ----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                  :ref:\`_process_modification\<class_SkeletonModifier3D_private_method__process_modification\>\`() \|virtual\|
  \|void\|                                  :ref:\`_process_modification_with_delta\<class_SkeletonModifier3D_private_method__process_modification_with_delta\>\`(delta: :ref:\`float\<class_float\>\`) \|virtual\|
  \|void\|                                  :ref:\`_skeleton_changed\<class_SkeletonModifier3D_private_method__skeleton_changed\>\`(old_skeleton: :ref:\`Skeleton3D\<class_Skeleton3D\>\`, new_skeleton: :ref:\`Skeleton3D\<class_Skeleton3D\>\`) \|virtual\|
  \|void\|                                  :ref:\`_validate_bone_names\<class_SkeletonModifier3D_private_method__validate_bone_names\>\`() \|virtual\|
  :ref:\`Skeleton3D\<class_Skeleton3D\>\`   :ref:\`get_skeleton\<class_SkeletonModifier3D_method_get_skeleton\>\`() \|const\|
  ----------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**modification_processed**()
:ref:\`🔗\<class_SkeletonModifier3D_signal_modification_processed\>\`

Notifies when the modification have been finished.

**Note:** If you want to get the modified bone pose by the modifier, you
must use
:ref:\`Skeleton3D.get_bone_pose()\<class_Skeleton3D_method_get_bone_pose\>\`
or
:ref:\`Skeleton3D.get_bone_global_pose()\<class_Skeleton3D_method_get_bone_global_pose\>\`
at the moment this signal is fired.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **BoneAxis**: :ref:\`🔗\<enum_SkeletonModifier3D_BoneAxis\>\`

:ref:\`BoneAxis\<enum_SkeletonModifier3D_BoneAxis\>\`
**BONE_AXIS_PLUS_X** = `0`{.docutils .literal}

Enumerated value for the +X axis.

:ref:\`BoneAxis\<enum_SkeletonModifier3D_BoneAxis\>\`
**BONE_AXIS_MINUS_X** = `1`{.docutils .literal}

Enumerated value for the -X axis.

:ref:\`BoneAxis\<enum_SkeletonModifier3D_BoneAxis\>\`
**BONE_AXIS_PLUS_Y** = `2`{.docutils .literal}

Enumerated value for the +Y axis.

:ref:\`BoneAxis\<enum_SkeletonModifier3D_BoneAxis\>\`
**BONE_AXIS_MINUS_Y** = `3`{.docutils .literal}

Enumerated value for the -Y axis.

:ref:\`BoneAxis\<enum_SkeletonModifier3D_BoneAxis\>\`
**BONE_AXIS_PLUS_Z** = `4`{.docutils .literal}

Enumerated value for the +Z axis.

:ref:\`BoneAxis\<enum_SkeletonModifier3D_BoneAxis\>\`
**BONE_AXIS_MINUS_Z** = `5`{.docutils .literal}

Enumerated value for the -Z axis.

------------------------------------------------------------------------

enum **BoneDirection**:
:ref:\`🔗\<enum_SkeletonModifier3D_BoneDirection\>\`

:ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`
**BONE_DIRECTION_PLUS_X** = `0`{.docutils .literal}

Enumerated value for the +X axis.

:ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`
**BONE_DIRECTION_MINUS_X** = `1`{.docutils .literal}

Enumerated value for the -X axis.

:ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`
**BONE_DIRECTION_PLUS_Y** = `2`{.docutils .literal}

Enumerated value for the +Y axis.

:ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`
**BONE_DIRECTION_MINUS_Y** = `3`{.docutils .literal}

Enumerated value for the -Y axis.

:ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`
**BONE_DIRECTION_PLUS_Z** = `4`{.docutils .literal}

Enumerated value for the +Z axis.

:ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`
**BONE_DIRECTION_MINUS_Z** = `5`{.docutils .literal}

Enumerated value for the -Z axis.

:ref:\`BoneDirection\<enum_SkeletonModifier3D_BoneDirection\>\`
**BONE_DIRECTION_FROM_PARENT** = `6`{.docutils .literal}

Enumerated value for the axis from a parent bone to the child bone.

------------------------------------------------------------------------

enum **SecondaryDirection**:
:ref:\`🔗\<enum_SkeletonModifier3D_SecondaryDirection\>\`

:ref:\`SecondaryDirection\<enum_SkeletonModifier3D_SecondaryDirection\>\`
**SECONDARY_DIRECTION_NONE** = `0`{.docutils .literal}

Enumerated value for the case when the axis is undefined.

:ref:\`SecondaryDirection\<enum_SkeletonModifier3D_SecondaryDirection\>\`
**SECONDARY_DIRECTION_PLUS_X** = `1`{.docutils .literal}

Enumerated value for the +X axis.

:ref:\`SecondaryDirection\<enum_SkeletonModifier3D_SecondaryDirection\>\`
**SECONDARY_DIRECTION_MINUS_X** = `2`{.docutils .literal}

Enumerated value for the -X axis.

:ref:\`SecondaryDirection\<enum_SkeletonModifier3D_SecondaryDirection\>\`
**SECONDARY_DIRECTION_PLUS_Y** = `3`{.docutils .literal}

Enumerated value for the +Y axis.

:ref:\`SecondaryDirection\<enum_SkeletonModifier3D_SecondaryDirection\>\`
**SECONDARY_DIRECTION_MINUS_Y** = `4`{.docutils .literal}

Enumerated value for the -Y axis.

:ref:\`SecondaryDirection\<enum_SkeletonModifier3D_SecondaryDirection\>\`
**SECONDARY_DIRECTION_PLUS_Z** = `5`{.docutils .literal}

Enumerated value for the +Z axis.

:ref:\`SecondaryDirection\<enum_SkeletonModifier3D_SecondaryDirection\>\`
**SECONDARY_DIRECTION_MINUS_Z** = `6`{.docutils .literal}

Enumerated value for the -Z axis.

:ref:\`SecondaryDirection\<enum_SkeletonModifier3D_SecondaryDirection\>\`
**SECONDARY_DIRECTION_CUSTOM** = `7`{.docutils .literal}

Enumerated value for an optional axis.

------------------------------------------------------------------------

enum **RotationAxis**:
:ref:\`🔗\<enum_SkeletonModifier3D_RotationAxis\>\`

:ref:\`RotationAxis\<enum_SkeletonModifier3D_RotationAxis\>\`
**ROTATION_AXIS_X** = `0`{.docutils .literal}

Enumerated value for the rotation of the X axis.

:ref:\`RotationAxis\<enum_SkeletonModifier3D_RotationAxis\>\`
**ROTATION_AXIS_Y** = `1`{.docutils .literal}

Enumerated value for the rotation of the Y axis.

:ref:\`RotationAxis\<enum_SkeletonModifier3D_RotationAxis\>\`
**ROTATION_AXIS_Z** = `2`{.docutils .literal}

Enumerated value for the rotation of the Z axis.

:ref:\`RotationAxis\<enum_SkeletonModifier3D_RotationAxis\>\`
**ROTATION_AXIS_ALL** = `3`{.docutils .literal}

Enumerated value for the unconstrained rotation.

:ref:\`RotationAxis\<enum_SkeletonModifier3D_RotationAxis\>\`
**ROTATION_AXIS_CUSTOM** = `4`{.docutils .literal}

Enumerated value for an optional rotation axis.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **active** = `true`{.docutils .literal}
:ref:\`🔗\<class_SkeletonModifier3D_property_active\>\`

- \|void\| **set_active**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_active**()

If `true`{.docutils .literal}, the **SkeletonModifier3D** will be
processing.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **influence** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_SkeletonModifier3D_property_influence\>\`

- \|void\| **set_influence**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_influence**()

Sets the influence of the modification.

**Note:** This value is used by :ref:\`Skeleton3D\<class_Skeleton3D\>\`
to blend, so the **SkeletonModifier3D** should always apply only 100% of
the result without interpolation.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **_process_modification**() \|virtual\|
:ref:\`🔗\<class_SkeletonModifier3D_private_method__process_modification\>\`

**Deprecated:** Use
:ref:\`_process_modification_with_delta()\<class_SkeletonModifier3D_private_method__process_modification_with_delta\>\`
instead.

Override this virtual method to implement a custom skeleton modifier.
You should do things like get the
:ref:\`Skeleton3D\<class_Skeleton3D\>\`\'s current pose and apply the
pose here.

:ref:\`_process_modification()\<class_SkeletonModifier3D_private_method__process_modification\>\`
must not apply
:ref:\`influence\<class_SkeletonModifier3D_property_influence\>\` to
bone poses because the :ref:\`Skeleton3D\<class_Skeleton3D\>\`
automatically applies influence to all bone poses set by the modifier.

------------------------------------------------------------------------

\|void\| **_process_modification_with_delta**(delta:
:ref:\`float\<class_float\>\`) \|virtual\|
:ref:\`🔗\<class_SkeletonModifier3D_private_method__process_modification_with_delta\>\`

Override this virtual method to implement a custom skeleton modifier.
You should do things like get the
:ref:\`Skeleton3D\<class_Skeleton3D\>\`\'s current pose and apply the
pose here.

:ref:\`_process_modification_with_delta()\<class_SkeletonModifier3D_private_method__process_modification_with_delta\>\`
must not apply
:ref:\`influence\<class_SkeletonModifier3D_property_influence\>\` to
bone poses because the :ref:\`Skeleton3D\<class_Skeleton3D\>\`
automatically applies influence to all bone poses set by the modifier.

`delta`{.docutils .literal} is passed from parent
:ref:\`Skeleton3D\<class_Skeleton3D\>\`. See also
:ref:\`Skeleton3D.advance()\<class_Skeleton3D_method_advance\>\`.

**Note:** This method may be called outside
:ref:\`Node._process()\<class_Node_private_method__process\>\` and
:ref:\`Node._physics_process()\<class_Node_private_method__physics_process\>\`
with `delta`{.docutils .literal} is `0.0`{.docutils .literal}, since the
modification should be processed immediately after initialization of the
:ref:\`Skeleton3D\<class_Skeleton3D\>\`.

------------------------------------------------------------------------

\|void\| **_skeleton_changed**(old_skeleton:
:ref:\`Skeleton3D\<class_Skeleton3D\>\`, new_skeleton:
:ref:\`Skeleton3D\<class_Skeleton3D\>\`) \|virtual\|
:ref:\`🔗\<class_SkeletonModifier3D_private_method__skeleton_changed\>\`

Called when the skeleton is changed.

------------------------------------------------------------------------

\|void\| **_validate_bone_names**() \|virtual\|
:ref:\`🔗\<class_SkeletonModifier3D_private_method__validate_bone_names\>\`

Called when bone names and indices need to be validated, such as when
entering the scene tree or changing skeleton.

------------------------------------------------------------------------

:ref:\`Skeleton3D\<class_Skeleton3D\>\` **get_skeleton**() \|const\|
:ref:\`🔗\<class_SkeletonModifier3D_method_get_skeleton\>\`

Returns the parent :ref:\`Skeleton3D\<class_Skeleton3D\>\` node if it
exists. Otherwise, returns `null`{.docutils .literal}.
:::
:::::::::::
::::::::::::
