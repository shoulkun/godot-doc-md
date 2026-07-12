:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#openxrhand .section}
[]{#class-openxrhand}

# OpenXRHand

**Deprecated:** Use :ref:\`XRHandModifier3D\<class_XRHandModifier3D\>\`
instead.

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

Node supporting hand and finger tracking in OpenXR.

::: {#description .classref-introduction-group .section}
## Description

This node enables OpenXR\'s hand tracking functionality. The node should
be a child node of an :ref:\`XROrigin3D\<class_XROrigin3D\>\` node,
tracking will update its position to the player\'s tracked hand Palm
joint location (the center of the middle finger\'s metacarpal bone).
This node also updates the skeleton of a properly skinned hand or avatar
model.

If the skeleton is a hand (one of the hand bones is the root node of the
skeleton), then the skeleton will be placed relative to the hand palm
location and the hand mesh and skeleton should be children of the
OpenXRHand node.

If the hand bones are part of a full skeleton, then the root of the hand
will keep its location with the assumption that IK is used to position
the hand and arm.

By default the skeleton hand bones are repositioned to match the size of
the tracked hand. To preserve the modeled bone sizes change
:ref:\`bone_update\<class_OpenXRHand_property_bone_update\>\` to apply
rotation only.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------- ------------------------------------------------------------------- --------------------------------------------
  :ref:\`BoneUpdate\<enum_OpenXRHand_BoneUpdate\>\`     :ref:\`bone_update\<class_OpenXRHand_property_bone_update\>\`       `0`{.docutils .literal}
  :ref:\`Hands\<enum_OpenXRHand_Hands\>\`               :ref:\`hand\<class_OpenXRHand_property_hand\>\`                     `0`{.docutils .literal}
  :ref:\`NodePath\<class_NodePath\>\`                   :ref:\`hand_skeleton\<class_OpenXRHand_property_hand_skeleton\>\`   [`NodePath("")`{.docutils .literal}](.pre)
  :ref:\`MotionRange\<enum_OpenXRHand_MotionRange\>\`   :ref:\`motion_range\<class_OpenXRHand_property_motion_range\>\`     `0`{.docutils .literal}
  :ref:\`SkeletonRig\<enum_OpenXRHand_SkeletonRig\>\`   :ref:\`skeleton_rig\<class_OpenXRHand_property_skeleton_rig\>\`     `0`{.docutils .literal}
  ----------------------------------------------------- ------------------------------------------------------------------- --------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Hands**: :ref:\`🔗\<enum_OpenXRHand_Hands\>\`

:ref:\`Hands\<enum_OpenXRHand_Hands\>\` **HAND_LEFT** = `0`{.docutils
.literal}

Tracking the player\'s left hand.

:ref:\`Hands\<enum_OpenXRHand_Hands\>\` **HAND_RIGHT** = `1`{.docutils
.literal}

Tracking the player\'s right hand.

:ref:\`Hands\<enum_OpenXRHand_Hands\>\` **HAND_MAX** = `2`{.docutils
.literal}

Maximum supported hands.

------------------------------------------------------------------------

enum **MotionRange**: :ref:\`🔗\<enum_OpenXRHand_MotionRange\>\`

:ref:\`MotionRange\<enum_OpenXRHand_MotionRange\>\`
**MOTION_RANGE_UNOBSTRUCTED** = `0`{.docutils .literal}

When player grips, hand skeleton will form a full fist.

:ref:\`MotionRange\<enum_OpenXRHand_MotionRange\>\`
**MOTION_RANGE_CONFORM_TO_CONTROLLER** = `1`{.docutils .literal}

When player grips, hand skeleton conforms to the controller the player
is holding.

:ref:\`MotionRange\<enum_OpenXRHand_MotionRange\>\` **MOTION_RANGE_MAX**
= `2`{.docutils .literal}

Maximum supported motion ranges.

------------------------------------------------------------------------

enum **SkeletonRig**: :ref:\`🔗\<enum_OpenXRHand_SkeletonRig\>\`

:ref:\`SkeletonRig\<enum_OpenXRHand_SkeletonRig\>\`
**SKELETON_RIG_OPENXR** = `0`{.docutils .literal}

An OpenXR compliant skeleton.

:ref:\`SkeletonRig\<enum_OpenXRHand_SkeletonRig\>\`
**SKELETON_RIG_HUMANOID** = `1`{.docutils .literal}

A :ref:\`SkeletonProfileHumanoid\<class_SkeletonProfileHumanoid\>\`
compliant skeleton.

:ref:\`SkeletonRig\<enum_OpenXRHand_SkeletonRig\>\` **SKELETON_RIG_MAX**
= `2`{.docutils .literal}

Maximum supported hands.

------------------------------------------------------------------------

enum **BoneUpdate**: :ref:\`🔗\<enum_OpenXRHand_BoneUpdate\>\`

:ref:\`BoneUpdate\<enum_OpenXRHand_BoneUpdate\>\` **BONE_UPDATE_FULL** =
`0`{.docutils .literal}

The skeletons bones are fully updated (both position and rotation) to
match the tracked bones.

:ref:\`BoneUpdate\<enum_OpenXRHand_BoneUpdate\>\`
**BONE_UPDATE_ROTATION_ONLY** = `1`{.docutils .literal}

The skeletons bones are only rotated to align with the tracked bones,
preserving bone length.

:ref:\`BoneUpdate\<enum_OpenXRHand_BoneUpdate\>\` **BONE_UPDATE_MAX** =
`2`{.docutils .literal}

Maximum supported bone update mode.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`BoneUpdate\<enum_OpenXRHand_BoneUpdate\>\` **bone_update** =
`0`{.docutils .literal}
:ref:\`🔗\<class_OpenXRHand_property_bone_update\>\`

- \|void\| **set_bone_update**(value:
  :ref:\`BoneUpdate\<enum_OpenXRHand_BoneUpdate\>\`)
- :ref:\`BoneUpdate\<enum_OpenXRHand_BoneUpdate\>\`
  **get_bone_update**()

Specify the type of updates to perform on the bone.

------------------------------------------------------------------------

:ref:\`Hands\<enum_OpenXRHand_Hands\>\` **hand** = `0`{.docutils
.literal} :ref:\`🔗\<class_OpenXRHand_property_hand\>\`

- \|void\| **set_hand**(value: :ref:\`Hands\<enum_OpenXRHand_Hands\>\`)
- :ref:\`Hands\<enum_OpenXRHand_Hands\>\` **get_hand**()

Specifies whether this node tracks the left or right hand of the player.

------------------------------------------------------------------------

:ref:\`NodePath\<class_NodePath\>\` **hand_skeleton** =
[`NodePath("")`{.docutils .literal}](.pre)
:ref:\`🔗\<class_OpenXRHand_property_hand_skeleton\>\`

- \|void\| **set_hand_skeleton**(value:
  :ref:\`NodePath\<class_NodePath\>\`)
- :ref:\`NodePath\<class_NodePath\>\` **get_hand_skeleton**()

Set a :ref:\`Skeleton3D\<class_Skeleton3D\>\` node for which the pose
positions will be updated.

------------------------------------------------------------------------

:ref:\`MotionRange\<enum_OpenXRHand_MotionRange\>\` **motion_range** =
`0`{.docutils .literal}
:ref:\`🔗\<class_OpenXRHand_property_motion_range\>\`

- \|void\| **set_motion_range**(value:
  :ref:\`MotionRange\<enum_OpenXRHand_MotionRange\>\`)
- :ref:\`MotionRange\<enum_OpenXRHand_MotionRange\>\`
  **get_motion_range**()

Set the motion range (if supported) limiting the hand motion.

------------------------------------------------------------------------

:ref:\`SkeletonRig\<enum_OpenXRHand_SkeletonRig\>\` **skeleton_rig** =
`0`{.docutils .literal}
:ref:\`🔗\<class_OpenXRHand_property_skeleton_rig\>\`

- \|void\| **set_skeleton_rig**(value:
  :ref:\`SkeletonRig\<enum_OpenXRHand_SkeletonRig\>\`)
- :ref:\`SkeletonRig\<enum_OpenXRHand_SkeletonRig\>\`
  **get_skeleton_rig**()

Set the type of skeleton rig the
:ref:\`hand_skeleton\<class_OpenXRHand_property_hand_skeleton\>\` is
compliant with.
:::
:::::::
::::::::
