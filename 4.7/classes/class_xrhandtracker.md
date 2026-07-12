github_url
:   hide

# XRHandTracker {#class_XRHandTracker}

**Inherits:** [XRPositionalTracker](#class_XRPositionalTracker) **\<** [XRTracker](#class_XRTracker) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

A tracked hand in XR.

## Description

A hand tracking system will create an instance of this object and add it to the [XRServer](#class_XRServer). This tracking system will then obtain skeleton data, convert it to the Godot Humanoid hand skeleton and store this data on the **XRHandTracker** object.

Use [XRHandModifier3D](#class_XRHandModifier3D) to animate a hand mesh using hand tracking data.

## Tutorials

- [XR documentation index](tutorials/xr/index.md)

## Properties

## Methods

------------------------------------------------------------------------

## Enumerations

::: {#enum_XRHandTracker_HandTrackingSource}
:::

enum **HandTrackingSource**: [🔗](#enum_XRHandTracker_HandTrackingSource)

::: {#class_XRHandTracker_constant_HAND_TRACKING_SOURCE_UNKNOWN}
:::

[HandTrackingSource](#enum_XRHandTracker_HandTrackingSource) **HAND_TRACKING_SOURCE_UNKNOWN** = `0`

The source of hand tracking data is unknown.

::: {#class_XRHandTracker_constant_HAND_TRACKING_SOURCE_UNOBSTRUCTED}
:::

[HandTrackingSource](#enum_XRHandTracker_HandTrackingSource) **HAND_TRACKING_SOURCE_UNOBSTRUCTED** = `1`

The source of hand tracking data is unobstructed, meaning that an accurate method of hand tracking is used. These include optical hand tracking, data gloves, etc.

::: {#class_XRHandTracker_constant_HAND_TRACKING_SOURCE_CONTROLLER}
:::

[HandTrackingSource](#enum_XRHandTracker_HandTrackingSource) **HAND_TRACKING_SOURCE_CONTROLLER** = `2`

The source of hand tracking data is a controller, meaning that joint positions are inferred from controller inputs.

::: {#class_XRHandTracker_constant_HAND_TRACKING_SOURCE_NOT_TRACKED}
:::

[HandTrackingSource](#enum_XRHandTracker_HandTrackingSource) **HAND_TRACKING_SOURCE_NOT_TRACKED** = `3`

No hand tracking data is tracked, this either means the hand is obscured, the controller is turned off, or tracking is not supported for the current input type.

::: {#class_XRHandTracker_constant_HAND_TRACKING_SOURCE_MAX}
:::

[HandTrackingSource](#enum_XRHandTracker_HandTrackingSource) **HAND_TRACKING_SOURCE_MAX** = `4`

Represents the size of the [HandTrackingSource](#enum_XRHandTracker_HandTrackingSource) enum.

------------------------------------------------------------------------

::: {#enum_XRHandTracker_HandJoint}
:::

enum **HandJoint**: [🔗](#enum_XRHandTracker_HandJoint)

::: {#class_XRHandTracker_constant_HAND_JOINT_PALM}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_PALM** = `0`

Palm joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_WRIST}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_WRIST** = `1`

Wrist joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_THUMB_METACARPAL}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_THUMB_METACARPAL** = `2`

Thumb metacarpal joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_THUMB_PHALANX_PROXIMAL}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_THUMB_PHALANX_PROXIMAL** = `3`

Thumb phalanx proximal joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_THUMB_PHALANX_DISTAL}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_THUMB_PHALANX_DISTAL** = `4`

Thumb phalanx distal joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_THUMB_TIP}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_THUMB_TIP** = `5`

Thumb tip joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_INDEX_FINGER_METACARPAL}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_INDEX_FINGER_METACARPAL** = `6`

Index finger metacarpal joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_INDEX_FINGER_PHALANX_PROXIMAL}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_INDEX_FINGER_PHALANX_PROXIMAL** = `7`

Index finger phalanx proximal joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_INDEX_FINGER_PHALANX_INTERMEDIATE}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_INDEX_FINGER_PHALANX_INTERMEDIATE** = `8`

Index finger phalanx intermediate joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_INDEX_FINGER_PHALANX_DISTAL}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_INDEX_FINGER_PHALANX_DISTAL** = `9`

Index finger phalanx distal joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_INDEX_FINGER_TIP}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_INDEX_FINGER_TIP** = `10`

Index finger tip joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_MIDDLE_FINGER_METACARPAL}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_MIDDLE_FINGER_METACARPAL** = `11`

Middle finger metacarpal joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_MIDDLE_FINGER_PHALANX_PROXIMAL}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_MIDDLE_FINGER_PHALANX_PROXIMAL** = `12`

Middle finger phalanx proximal joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_MIDDLE_FINGER_PHALANX_INTERMEDIATE}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_MIDDLE_FINGER_PHALANX_INTERMEDIATE** = `13`

Middle finger phalanx intermediate joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_MIDDLE_FINGER_PHALANX_DISTAL}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_MIDDLE_FINGER_PHALANX_DISTAL** = `14`

Middle finger phalanx distal joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_MIDDLE_FINGER_TIP}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_MIDDLE_FINGER_TIP** = `15`

Middle finger tip joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_RING_FINGER_METACARPAL}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_RING_FINGER_METACARPAL** = `16`

Ring finger metacarpal joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_RING_FINGER_PHALANX_PROXIMAL}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_RING_FINGER_PHALANX_PROXIMAL** = `17`

Ring finger phalanx proximal joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_RING_FINGER_PHALANX_INTERMEDIATE}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_RING_FINGER_PHALANX_INTERMEDIATE** = `18`

Ring finger phalanx intermediate joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_RING_FINGER_PHALANX_DISTAL}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_RING_FINGER_PHALANX_DISTAL** = `19`

Ring finger phalanx distal joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_RING_FINGER_TIP}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_RING_FINGER_TIP** = `20`

Ring finger tip joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_PINKY_FINGER_METACARPAL}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_PINKY_FINGER_METACARPAL** = `21`

Pinky finger metacarpal joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_PINKY_FINGER_PHALANX_PROXIMAL}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_PINKY_FINGER_PHALANX_PROXIMAL** = `22`

Pinky finger phalanx proximal joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_PINKY_FINGER_PHALANX_INTERMEDIATE}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_PINKY_FINGER_PHALANX_INTERMEDIATE** = `23`

Pinky finger phalanx intermediate joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_PINKY_FINGER_PHALANX_DISTAL}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_PINKY_FINGER_PHALANX_DISTAL** = `24`

Pinky finger phalanx distal joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_PINKY_FINGER_TIP}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_PINKY_FINGER_TIP** = `25`

Pinky finger tip joint.

::: {#class_XRHandTracker_constant_HAND_JOINT_MAX}
:::

[HandJoint](#enum_XRHandTracker_HandJoint) **HAND_JOINT_MAX** = `26`

Represents the size of the [HandJoint](#enum_XRHandTracker_HandJoint) enum.

------------------------------------------------------------------------

::: {#enum_XRHandTracker_HandJointFlags}
:::

flags **HandJointFlags**: [🔗](#enum_XRHandTracker_HandJointFlags)

::: {#class_XRHandTracker_constant_HAND_JOINT_FLAG_ORIENTATION_VALID}
:::

[HandJointFlags](#enum_XRHandTracker_HandJointFlags) **HAND_JOINT_FLAG_ORIENTATION_VALID** = `1`

The hand joint\'s orientation data is valid.

::: {#class_XRHandTracker_constant_HAND_JOINT_FLAG_ORIENTATION_TRACKED}
:::

[HandJointFlags](#enum_XRHandTracker_HandJointFlags) **HAND_JOINT_FLAG_ORIENTATION_TRACKED** = `2`

The hand joint\'s orientation is actively tracked. May not be set if tracking has been temporarily lost.

::: {#class_XRHandTracker_constant_HAND_JOINT_FLAG_POSITION_VALID}
:::

[HandJointFlags](#enum_XRHandTracker_HandJointFlags) **HAND_JOINT_FLAG_POSITION_VALID** = `4`

The hand joint\'s position data is valid.

::: {#class_XRHandTracker_constant_HAND_JOINT_FLAG_POSITION_TRACKED}
:::

[HandJointFlags](#enum_XRHandTracker_HandJointFlags) **HAND_JOINT_FLAG_POSITION_TRACKED** = `8`

The hand joint\'s position is actively tracked. May not be set if tracking has been temporarily lost.

::: {#class_XRHandTracker_constant_HAND_JOINT_FLAG_LINEAR_VELOCITY_VALID}
:::

[HandJointFlags](#enum_XRHandTracker_HandJointFlags) **HAND_JOINT_FLAG_LINEAR_VELOCITY_VALID** = `16`

The hand joint\'s linear velocity data is valid.

::: {#class_XRHandTracker_constant_HAND_JOINT_FLAG_ANGULAR_VELOCITY_VALID}
:::

[HandJointFlags](#enum_XRHandTracker_HandJointFlags) **HAND_JOINT_FLAG_ANGULAR_VELOCITY_VALID** = `32`

The hand joint\'s angular velocity data is valid.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_XRHandTracker_property_hand_tracking_source}
:::

[HandTrackingSource](#enum_XRHandTracker_HandTrackingSource) **hand_tracking_source** = `0` [🔗](#class_XRHandTracker_property_hand_tracking_source)

- void (No return value.) **set_hand_tracking_source**(value: [HandTrackingSource](#enum_XRHandTracker_HandTrackingSource))
- [HandTrackingSource](#enum_XRHandTracker_HandTrackingSource) **get_hand_tracking_source**()

The source of the hand tracking data.

------------------------------------------------------------------------

::: {#class_XRHandTracker_property_has_tracking_data}
:::

[bool](#class_bool) **has_tracking_data** = `false` [🔗](#class_XRHandTracker_property_has_tracking_data)

- void (No return value.) **set_has_tracking_data**(value: [bool](#class_bool))
- [bool](#class_bool) **get_has_tracking_data**()

If `true`, the hand tracking data is valid.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_XRHandTracker_method_get_hand_joint_angular_velocity}
:::

[Vector3](#class_Vector3) **get_hand_joint_angular_velocity**(joint: [HandJoint](#enum_XRHandTracker_HandJoint)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRHandTracker_method_get_hand_joint_angular_velocity)

Returns the angular velocity for the given hand joint.

------------------------------------------------------------------------

::: {#class_XRHandTracker_method_get_hand_joint_flags}
:::

BitField (This value is an integer composed as a bitmask of the following flags.)\[[HandJointFlags](#enum_XRHandTracker_HandJointFlags)\] **get_hand_joint_flags**(joint: [HandJoint](#enum_XRHandTracker_HandJoint)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRHandTracker_method_get_hand_joint_flags)

Returns flags about the validity of the tracking data for the given hand joint.

------------------------------------------------------------------------

::: {#class_XRHandTracker_method_get_hand_joint_linear_velocity}
:::

[Vector3](#class_Vector3) **get_hand_joint_linear_velocity**(joint: [HandJoint](#enum_XRHandTracker_HandJoint)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRHandTracker_method_get_hand_joint_linear_velocity)

Returns the linear velocity for the given hand joint.

------------------------------------------------------------------------

::: {#class_XRHandTracker_method_get_hand_joint_radius}
:::

[float](#class_float) **get_hand_joint_radius**(joint: [HandJoint](#enum_XRHandTracker_HandJoint)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRHandTracker_method_get_hand_joint_radius)

Returns the radius of the given hand joint.

------------------------------------------------------------------------

::: {#class_XRHandTracker_method_get_hand_joint_transform}
:::

[Transform3D](#class_Transform3D) **get_hand_joint_transform**(joint: [HandJoint](#enum_XRHandTracker_HandJoint)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRHandTracker_method_get_hand_joint_transform)

Returns the transform for the given hand joint.

------------------------------------------------------------------------

::: {#class_XRHandTracker_method_set_hand_joint_angular_velocity}
:::

void (No return value.) **set_hand_joint_angular_velocity**(joint: [HandJoint](#enum_XRHandTracker_HandJoint), angular_velocity: [Vector3](#class_Vector3)) [🔗](#class_XRHandTracker_method_set_hand_joint_angular_velocity)

Sets the angular velocity for the given hand joint.

------------------------------------------------------------------------

::: {#class_XRHandTracker_method_set_hand_joint_flags}
:::

void (No return value.) **set_hand_joint_flags**(joint: [HandJoint](#enum_XRHandTracker_HandJoint), flags: BitField (This value is an integer composed as a bitmask of the following flags.)\[[HandJointFlags](#enum_XRHandTracker_HandJointFlags)\]) [🔗](#class_XRHandTracker_method_set_hand_joint_flags)

Sets flags about the validity of the tracking data for the given hand joint.

------------------------------------------------------------------------

::: {#class_XRHandTracker_method_set_hand_joint_linear_velocity}
:::

void (No return value.) **set_hand_joint_linear_velocity**(joint: [HandJoint](#enum_XRHandTracker_HandJoint), linear_velocity: [Vector3](#class_Vector3)) [🔗](#class_XRHandTracker_method_set_hand_joint_linear_velocity)

Sets the linear velocity for the given hand joint.

------------------------------------------------------------------------

::: {#class_XRHandTracker_method_set_hand_joint_radius}
:::

void (No return value.) **set_hand_joint_radius**(joint: [HandJoint](#enum_XRHandTracker_HandJoint), radius: [float](#class_float)) [🔗](#class_XRHandTracker_method_set_hand_joint_radius)

Sets the radius of the given hand joint.

------------------------------------------------------------------------

::: {#class_XRHandTracker_method_set_hand_joint_transform}
:::

void (No return value.) **set_hand_joint_transform**(joint: [HandJoint](#enum_XRHandTracker_HandJoint), transform: [Transform3D](#class_Transform3D)) [🔗](#class_XRHandTracker_method_set_hand_joint_transform)

Sets the transform for the given hand joint.
