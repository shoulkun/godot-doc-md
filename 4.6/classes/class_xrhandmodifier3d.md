::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#xrhandmodifier3d .section}
[]{#class-xrhandmodifier3d}

# XRHandModifier3D

**Inherits:** :ref:\`SkeletonModifier3D\<class_SkeletonModifier3D\>\`
**\<** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

A node for driving hand meshes from
:ref:\`XRHandTracker\<class_XRHandTracker\>\` data.

::: {#description .classref-introduction-group .section}
## Description

This node uses hand tracking data from an
:ref:\`XRHandTracker\<class_XRHandTracker\>\` to pose the skeleton of a
hand mesh.

Positioning of hands is performed by creating an
:ref:\`XRNode3D\<class_XRNode3D\>\` ancestor of the hand mesh driven by
the same :ref:\`XRHandTracker\<class_XRHandTracker\>\`.

The hand tracking position-data is scaled by
:ref:\`Skeleton3D.motion_scale\<class_Skeleton3D_property_motion_scale\>\`
when applied to the skeleton, which can be used to adjust the tracked
hand to match the scale of the hand model.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`XR documentation index \<../tutorials/xr/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------- ----------------------------------------------------------------------- ----------------------------------------------------------
  :ref:\`BoneUpdate\<enum_XRHandModifier3D_BoneUpdate\>\`   :ref:\`bone_update\<class_XRHandModifier3D_property_bone_update\>\`     `0`{.docutils .literal}
  :ref:\`StringName\<class_StringName\>\`                   :ref:\`hand_tracker\<class_XRHandModifier3D_property_hand_tracker\>\`   [`&"/user/hand_tracker/left"`{.docutils .literal}](.pre)
  --------------------------------------------------------- ----------------------------------------------------------------------- ----------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **BoneUpdate**: :ref:\`🔗\<enum_XRHandModifier3D_BoneUpdate\>\`

:ref:\`BoneUpdate\<enum_XRHandModifier3D_BoneUpdate\>\`
**BONE_UPDATE_FULL** = `0`{.docutils .literal}

The skeleton\'s bones are fully updated (both position and rotation) to
match the tracked bones.

:ref:\`BoneUpdate\<enum_XRHandModifier3D_BoneUpdate\>\`
**BONE_UPDATE_ROTATION_ONLY** = `1`{.docutils .literal}

The skeleton\'s bones are only rotated to align with the tracked bones,
preserving bone length.

:ref:\`BoneUpdate\<enum_XRHandModifier3D_BoneUpdate\>\`
**BONE_UPDATE_MAX** = `2`{.docutils .literal}

Represents the size of the
:ref:\`BoneUpdate\<enum_XRHandModifier3D_BoneUpdate\>\` enum.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`BoneUpdate\<enum_XRHandModifier3D_BoneUpdate\>\` **bone_update**
= `0`{.docutils .literal}
:ref:\`🔗\<class_XRHandModifier3D_property_bone_update\>\`

- \|void\| **set_bone_update**(value:
  :ref:\`BoneUpdate\<enum_XRHandModifier3D_BoneUpdate\>\`)
- :ref:\`BoneUpdate\<enum_XRHandModifier3D_BoneUpdate\>\`
  **get_bone_update**()

Specifies the type of updates to perform on the bones.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **hand_tracker** =
[`&"/user/hand_tracker/left"`{.docutils .literal}](.pre)
:ref:\`🔗\<class_XRHandModifier3D_property_hand_tracker\>\`

- \|void\| **set_hand_tracker**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_hand_tracker**()

The name of the :ref:\`XRHandTracker\<class_XRHandTracker\>\` registered
with :ref:\`XRServer\<class_XRServer\>\` to obtain the hand tracking
data from.
:::
::::::::
:::::::::
