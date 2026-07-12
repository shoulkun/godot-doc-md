::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#xrhandtracker .section}
[]{#class-xrhandtracker}

# XRHandTracker

**Inherits:** :ref:\`XRPositionalTracker\<class_XRPositionalTracker\>\`
**\<** :ref:\`XRTracker\<class_XRTracker\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A tracked hand in XR.

::: {#description .classref-introduction-group .section}
## Description

A hand tracking system will create an instance of this object and add it
to the :ref:\`XRServer\<class_XRServer\>\`. This tracking system will
then obtain skeleton data, convert it to the Godot Humanoid hand
skeleton and store this data on the **XRHandTracker** object.

Use :ref:\`XRHandModifier3D\<class_XRHandModifier3D\>\` to animate a
hand mesh using hand tracking data.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`XR documentation index \<../tutorials/xr/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ---------------------------------------------------------------------- ------------------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------------------
  :ref:\`TrackerHand\<enum_XRPositionalTracker_TrackerHand\>\`           hand                                                                                 `1`{.docutils .literal} (overrides :ref:\`XRPositionalTracker\<class_XRPositionalTracker_property_hand\>\`)
  :ref:\`HandTrackingSource\<enum_XRHandTracker_HandTrackingSource\>\`   :ref:\`hand_tracking_source\<class_XRHandTracker_property_hand_tracking_source\>\`   `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                            :ref:\`has_tracking_data\<class_XRHandTracker_property_has_tracking_data\>\`         `false`{.docutils .literal}
  :ref:\`TrackerType\<enum_XRServer_TrackerType\>\`                      type                                                                                 `16`{.docutils .literal} (overrides :ref:\`XRTracker\<class_XRTracker_property_type\>\`)
  ---------------------------------------------------------------------- ------------------------------------------------------------------------------------ -------------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------------------------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Vector3\<class_Vector3\>\`                                              :ref:\`get_hand_joint_angular_velocity\<class_XRHandTracker_method_get_hand_joint_angular_velocity\>\`(joint: :ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`) \|const\|
  \|bitfield\|\[:ref:\`HandJointFlags\<enum_XRHandTracker_HandJointFlags\>\`\]   :ref:\`get_hand_joint_flags\<class_XRHandTracker_method_get_hand_joint_flags\>\`(joint: :ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                                              :ref:\`get_hand_joint_linear_velocity\<class_XRHandTracker_method_get_hand_joint_linear_velocity\>\`(joint: :ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`) \|const\|
  :ref:\`float\<class_float\>\`                                                  :ref:\`get_hand_joint_radius\<class_XRHandTracker_method_get_hand_joint_radius\>\`(joint: :ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`) \|const\|
  :ref:\`Transform3D\<class_Transform3D\>\`                                      :ref:\`get_hand_joint_transform\<class_XRHandTracker_method_get_hand_joint_transform\>\`(joint: :ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`) \|const\|
  \|void\|                                                                       :ref:\`set_hand_joint_angular_velocity\<class_XRHandTracker_method_set_hand_joint_angular_velocity\>\`(joint: :ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`, angular_velocity: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                       :ref:\`set_hand_joint_flags\<class_XRHandTracker_method_set_hand_joint_flags\>\`(joint: :ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`, flags: \|bitfield\|\[:ref:\`HandJointFlags\<enum_XRHandTracker_HandJointFlags\>\`\])
  \|void\|                                                                       :ref:\`set_hand_joint_linear_velocity\<class_XRHandTracker_method_set_hand_joint_linear_velocity\>\`(joint: :ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`, linear_velocity: :ref:\`Vector3\<class_Vector3\>\`)
  \|void\|                                                                       :ref:\`set_hand_joint_radius\<class_XRHandTracker_method_set_hand_joint_radius\>\`(joint: :ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`, radius: :ref:\`float\<class_float\>\`)
  \|void\|                                                                       :ref:\`set_hand_joint_transform\<class_XRHandTracker_method_set_hand_joint_transform\>\`(joint: :ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`, transform: :ref:\`Transform3D\<class_Transform3D\>\`)
  ------------------------------------------------------------------------------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **HandTrackingSource**:
:ref:\`🔗\<enum_XRHandTracker_HandTrackingSource\>\`

:ref:\`HandTrackingSource\<enum_XRHandTracker_HandTrackingSource\>\`
**HAND_TRACKING_SOURCE_UNKNOWN** = `0`{.docutils .literal}

The source of hand tracking data is unknown.

:ref:\`HandTrackingSource\<enum_XRHandTracker_HandTrackingSource\>\`
**HAND_TRACKING_SOURCE_UNOBSTRUCTED** = `1`{.docutils .literal}

The source of hand tracking data is unobstructed, meaning that an
accurate method of hand tracking is used. These include optical hand
tracking, data gloves, etc.

:ref:\`HandTrackingSource\<enum_XRHandTracker_HandTrackingSource\>\`
**HAND_TRACKING_SOURCE_CONTROLLER** = `2`{.docutils .literal}

The source of hand tracking data is a controller, meaning that joint
positions are inferred from controller inputs.

:ref:\`HandTrackingSource\<enum_XRHandTracker_HandTrackingSource\>\`
**HAND_TRACKING_SOURCE_NOT_TRACKED** = `3`{.docutils .literal}

No hand tracking data is tracked, this either means the hand is
obscured, the controller is turned off, or tracking is not supported for
the current input type.

:ref:\`HandTrackingSource\<enum_XRHandTracker_HandTrackingSource\>\`
**HAND_TRACKING_SOURCE_MAX** = `4`{.docutils .literal}

Represents the size of the
:ref:\`HandTrackingSource\<enum_XRHandTracker_HandTrackingSource\>\`
enum.

------------------------------------------------------------------------

enum **HandJoint**: :ref:\`🔗\<enum_XRHandTracker_HandJoint\>\`

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\` **HAND_JOINT_PALM** =
`0`{.docutils .literal}

Palm joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\` **HAND_JOINT_WRIST**
= `1`{.docutils .literal}

Wrist joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_THUMB_METACARPAL** = `2`{.docutils .literal}

Thumb metacarpal joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_THUMB_PHALANX_PROXIMAL** = `3`{.docutils .literal}

Thumb phalanx proximal joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_THUMB_PHALANX_DISTAL** = `4`{.docutils .literal}

Thumb phalanx distal joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_THUMB_TIP** = `5`{.docutils .literal}

Thumb tip joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_INDEX_FINGER_METACARPAL** = `6`{.docutils .literal}

Index finger metacarpal joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_INDEX_FINGER_PHALANX_PROXIMAL** = `7`{.docutils .literal}

Index finger phalanx proximal joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_INDEX_FINGER_PHALANX_INTERMEDIATE** = `8`{.docutils
.literal}

Index finger phalanx intermediate joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_INDEX_FINGER_PHALANX_DISTAL** = `9`{.docutils .literal}

Index finger phalanx distal joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_INDEX_FINGER_TIP** = `10`{.docutils .literal}

Index finger tip joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_MIDDLE_FINGER_METACARPAL** = `11`{.docutils .literal}

Middle finger metacarpal joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_MIDDLE_FINGER_PHALANX_PROXIMAL** = `12`{.docutils .literal}

Middle finger phalanx proximal joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_MIDDLE_FINGER_PHALANX_INTERMEDIATE** = `13`{.docutils
.literal}

Middle finger phalanx intermediate joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_MIDDLE_FINGER_PHALANX_DISTAL** = `14`{.docutils .literal}

Middle finger phalanx distal joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_MIDDLE_FINGER_TIP** = `15`{.docutils .literal}

Middle finger tip joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_RING_FINGER_METACARPAL** = `16`{.docutils .literal}

Ring finger metacarpal joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_RING_FINGER_PHALANX_PROXIMAL** = `17`{.docutils .literal}

Ring finger phalanx proximal joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_RING_FINGER_PHALANX_INTERMEDIATE** = `18`{.docutils
.literal}

Ring finger phalanx intermediate joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_RING_FINGER_PHALANX_DISTAL** = `19`{.docutils .literal}

Ring finger phalanx distal joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_RING_FINGER_TIP** = `20`{.docutils .literal}

Ring finger tip joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_PINKY_FINGER_METACARPAL** = `21`{.docutils .literal}

Pinky finger metacarpal joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_PINKY_FINGER_PHALANX_PROXIMAL** = `22`{.docutils .literal}

Pinky finger phalanx proximal joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_PINKY_FINGER_PHALANX_INTERMEDIATE** = `23`{.docutils
.literal}

Pinky finger phalanx intermediate joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_PINKY_FINGER_PHALANX_DISTAL** = `24`{.docutils .literal}

Pinky finger phalanx distal joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`
**HAND_JOINT_PINKY_FINGER_TIP** = `25`{.docutils .literal}

Pinky finger tip joint.

:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\` **HAND_JOINT_MAX** =
`26`{.docutils .literal}

Represents the size of the
:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\` enum.

------------------------------------------------------------------------

flags **HandJointFlags**:
:ref:\`🔗\<enum_XRHandTracker_HandJointFlags\>\`

:ref:\`HandJointFlags\<enum_XRHandTracker_HandJointFlags\>\`
**HAND_JOINT_FLAG_ORIENTATION_VALID** = `1`{.docutils .literal}

The hand joint\'s orientation data is valid.

:ref:\`HandJointFlags\<enum_XRHandTracker_HandJointFlags\>\`
**HAND_JOINT_FLAG_ORIENTATION_TRACKED** = `2`{.docutils .literal}

The hand joint\'s orientation is actively tracked. May not be set if
tracking has been temporarily lost.

:ref:\`HandJointFlags\<enum_XRHandTracker_HandJointFlags\>\`
**HAND_JOINT_FLAG_POSITION_VALID** = `4`{.docutils .literal}

The hand joint\'s position data is valid.

:ref:\`HandJointFlags\<enum_XRHandTracker_HandJointFlags\>\`
**HAND_JOINT_FLAG_POSITION_TRACKED** = `8`{.docutils .literal}

The hand joint\'s position is actively tracked. May not be set if
tracking has been temporarily lost.

:ref:\`HandJointFlags\<enum_XRHandTracker_HandJointFlags\>\`
**HAND_JOINT_FLAG_LINEAR_VELOCITY_VALID** = `16`{.docutils .literal}

The hand joint\'s linear velocity data is valid.

:ref:\`HandJointFlags\<enum_XRHandTracker_HandJointFlags\>\`
**HAND_JOINT_FLAG_ANGULAR_VELOCITY_VALID** = `32`{.docutils .literal}

The hand joint\'s angular velocity data is valid.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`HandTrackingSource\<enum_XRHandTracker_HandTrackingSource\>\`
**hand_tracking_source** = `0`{.docutils .literal}
:ref:\`🔗\<class_XRHandTracker_property_hand_tracking_source\>\`

- \|void\| **set_hand_tracking_source**(value:
  :ref:\`HandTrackingSource\<enum_XRHandTracker_HandTrackingSource\>\`)
- :ref:\`HandTrackingSource\<enum_XRHandTracker_HandTrackingSource\>\`
  **get_hand_tracking_source**()

The source of the hand tracking data.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_tracking_data** = `false`{.docutils
.literal} :ref:\`🔗\<class_XRHandTracker_property_has_tracking_data\>\`

- \|void\| **set_has_tracking_data**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_has_tracking_data**()

If `true`{.docutils .literal}, the hand tracking data is valid.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Vector3\<class_Vector3\>\`
**get_hand_joint_angular_velocity**(joint:
:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`) \|const\|
:ref:\`🔗\<class_XRHandTracker_method_get_hand_joint_angular_velocity\>\`

Returns the angular velocity for the given hand joint.

------------------------------------------------------------------------

\|bitfield\|\[:ref:\`HandJointFlags\<enum_XRHandTracker_HandJointFlags\>\`\]
**get_hand_joint_flags**(joint:
:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`) \|const\|
:ref:\`🔗\<class_XRHandTracker_method_get_hand_joint_flags\>\`

Returns flags about the validity of the tracking data for the given hand
joint.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\`
**get_hand_joint_linear_velocity**(joint:
:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`) \|const\|
:ref:\`🔗\<class_XRHandTracker_method_get_hand_joint_linear_velocity\>\`

Returns the linear velocity for the given hand joint.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_hand_joint_radius**(joint:
:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`) \|const\|
:ref:\`🔗\<class_XRHandTracker_method_get_hand_joint_radius\>\`

Returns the radius of the given hand joint.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\`
**get_hand_joint_transform**(joint:
:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`) \|const\|
:ref:\`🔗\<class_XRHandTracker_method_get_hand_joint_transform\>\`

Returns the transform for the given hand joint.

------------------------------------------------------------------------

\|void\| **set_hand_joint_angular_velocity**(joint:
:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`, angular_velocity:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_XRHandTracker_method_set_hand_joint_angular_velocity\>\`

Sets the angular velocity for the given hand joint.

------------------------------------------------------------------------

\|void\| **set_hand_joint_flags**(joint:
:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`, flags:
\|bitfield\|\[:ref:\`HandJointFlags\<enum_XRHandTracker_HandJointFlags\>\`\])
:ref:\`🔗\<class_XRHandTracker_method_set_hand_joint_flags\>\`

Sets flags about the validity of the tracking data for the given hand
joint.

------------------------------------------------------------------------

\|void\| **set_hand_joint_linear_velocity**(joint:
:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`, linear_velocity:
:ref:\`Vector3\<class_Vector3\>\`)
:ref:\`🔗\<class_XRHandTracker_method_set_hand_joint_linear_velocity\>\`

Sets the linear velocity for the given hand joint.

------------------------------------------------------------------------

\|void\| **set_hand_joint_radius**(joint:
:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`, radius:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_XRHandTracker_method_set_hand_joint_radius\>\`

Sets the radius of the given hand joint.

------------------------------------------------------------------------

\|void\| **set_hand_joint_transform**(joint:
:ref:\`HandJoint\<enum_XRHandTracker_HandJoint\>\`, transform:
:ref:\`Transform3D\<class_Transform3D\>\`)
:ref:\`🔗\<class_XRHandTracker_method_set_hand_joint_transform\>\`

Sets the transform for the given hand joint.
:::
::::::::::
:::::::::::
