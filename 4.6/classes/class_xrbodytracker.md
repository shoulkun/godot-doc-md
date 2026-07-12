::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#xrbodytracker .section}
[]{#class-xrbodytracker}

# XRBodyTracker

**Experimental:** This class may be changed or removed in future
versions.

**Inherits:** :ref:\`XRPositionalTracker\<class_XRPositionalTracker\>\`
**\<** :ref:\`XRTracker\<class_XRTracker\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A tracked body in XR.

::: {#description .classref-introduction-group .section}
## Description

A body tracking system will create an instance of this object and add it
to the :ref:\`XRServer\<class_XRServer\>\`. This tracking system will
then obtain skeleton data, convert it to the Godot Humanoid skeleton and
store this data on the **XRBodyTracker** object.

Use :ref:\`XRBodyModifier3D\<class_XRBodyModifier3D\>\` to animate a
body mesh using body tracking data.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`XR documentation index \<../tutorials/xr/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------------------- ------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------
  \|bitfield\|\[:ref:\`BodyFlags\<enum_XRBodyTracker_BodyFlags\>\`\]   :ref:\`body_flags\<class_XRBodyTracker_property_body_flags\>\`                 `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                          :ref:\`has_tracking_data\<class_XRBodyTracker_property_has_tracking_data\>\`   `false`{.docutils .literal}
  :ref:\`TrackerType\<enum_XRServer_TrackerType\>\`                    type                                                                           `32`{.docutils .literal} (overrides :ref:\`XRTracker\<class_XRTracker_property_type\>\`)
  -------------------------------------------------------------------- ------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|bitfield\|\[:ref:\`JointFlags\<enum_XRBodyTracker_JointFlags\>\`\]   :ref:\`get_joint_flags\<class_XRBodyTracker_method_get_joint_flags\>\`(joint: :ref:\`Joint\<enum_XRBodyTracker_Joint\>\`) \|const\|
  :ref:\`Transform3D\<class_Transform3D\>\`                              :ref:\`get_joint_transform\<class_XRBodyTracker_method_get_joint_transform\>\`(joint: :ref:\`Joint\<enum_XRBodyTracker_Joint\>\`) \|const\|
  \|void\|                                                               :ref:\`set_joint_flags\<class_XRBodyTracker_method_set_joint_flags\>\`(joint: :ref:\`Joint\<enum_XRBodyTracker_Joint\>\`, flags: \|bitfield\|\[:ref:\`JointFlags\<enum_XRBodyTracker_JointFlags\>\`\])
  \|void\|                                                               :ref:\`set_joint_transform\<class_XRBodyTracker_method_set_joint_transform\>\`(joint: :ref:\`Joint\<enum_XRBodyTracker_Joint\>\`, transform: :ref:\`Transform3D\<class_Transform3D\>\`)
  ---------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

flags **BodyFlags**: :ref:\`🔗\<enum_XRBodyTracker_BodyFlags\>\`

:ref:\`BodyFlags\<enum_XRBodyTracker_BodyFlags\>\`
**BODY_FLAG_UPPER_BODY_SUPPORTED** = `1`{.docutils .literal}

Upper body tracking supported.

:ref:\`BodyFlags\<enum_XRBodyTracker_BodyFlags\>\`
**BODY_FLAG_LOWER_BODY_SUPPORTED** = `2`{.docutils .literal}

Lower body tracking supported.

:ref:\`BodyFlags\<enum_XRBodyTracker_BodyFlags\>\`
**BODY_FLAG_HANDS_SUPPORTED** = `4`{.docutils .literal}

Hand tracking supported.

------------------------------------------------------------------------

enum **Joint**: :ref:\`🔗\<enum_XRBodyTracker_Joint\>\`

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_ROOT** =
`0`{.docutils .literal}

Root joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_HIPS** =
`1`{.docutils .literal}

Hips joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_SPINE** =
`2`{.docutils .literal}

Spine joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_CHEST** =
`3`{.docutils .literal}

Chest joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_UPPER_CHEST** =
`4`{.docutils .literal}

Upper chest joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_NECK** =
`5`{.docutils .literal}

Neck joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_HEAD** =
`6`{.docutils .literal}

Head joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_HEAD_TIP** =
`7`{.docutils .literal}

Head tip joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_LEFT_SHOULDER** =
`8`{.docutils .literal}

Left shoulder joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_LEFT_UPPER_ARM** =
`9`{.docutils .literal}

Left upper arm joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_LEFT_LOWER_ARM** =
`10`{.docutils .literal}

Left lower arm joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_RIGHT_SHOULDER** =
`11`{.docutils .literal}

Right shoulder joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_RIGHT_UPPER_ARM** =
`12`{.docutils .literal}

Right upper arm joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_RIGHT_LOWER_ARM** =
`13`{.docutils .literal}

Right lower arm joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_LEFT_UPPER_LEG** =
`14`{.docutils .literal}

Left upper leg joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_LEFT_LOWER_LEG** =
`15`{.docutils .literal}

Left lower leg joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_LEFT_FOOT** =
`16`{.docutils .literal}

Left foot joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_LEFT_TOES** =
`17`{.docutils .literal}

Left toes joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_RIGHT_UPPER_LEG** =
`18`{.docutils .literal}

Right upper leg joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_RIGHT_LOWER_LEG** =
`19`{.docutils .literal}

Right lower leg joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_RIGHT_FOOT** =
`20`{.docutils .literal}

Right foot joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_RIGHT_TOES** =
`21`{.docutils .literal}

Right toes joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_LEFT_HAND** =
`22`{.docutils .literal}

Left hand joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_LEFT_PALM** =
`23`{.docutils .literal}

Left palm joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_LEFT_WRIST** =
`24`{.docutils .literal}

Left wrist joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_THUMB_METACARPAL** = `25`{.docutils .literal}

Left thumb metacarpal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_THUMB_PHALANX_PROXIMAL** = `26`{.docutils .literal}

Left thumb phalanx proximal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_THUMB_PHALANX_DISTAL** = `27`{.docutils .literal}

Left thumb phalanx distal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_LEFT_THUMB_TIP** =
`28`{.docutils .literal}

Left thumb tip joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_INDEX_FINGER_METACARPAL** = `29`{.docutils .literal}

Left index finger metacarpal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_INDEX_FINGER_PHALANX_PROXIMAL** = `30`{.docutils .literal}

Left index finger phalanx proximal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_INDEX_FINGER_PHALANX_INTERMEDIATE** = `31`{.docutils
.literal}

Left index finger phalanx intermediate joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_INDEX_FINGER_PHALANX_DISTAL** = `32`{.docutils .literal}

Left index finger phalanx distal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_INDEX_FINGER_TIP** = `33`{.docutils .literal}

Left index finger tip joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_MIDDLE_FINGER_METACARPAL** = `34`{.docutils .literal}

Left middle finger metacarpal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_MIDDLE_FINGER_PHALANX_PROXIMAL** = `35`{.docutils .literal}

Left middle finger phalanx proximal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_MIDDLE_FINGER_PHALANX_INTERMEDIATE** = `36`{.docutils
.literal}

Left middle finger phalanx intermediate joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_MIDDLE_FINGER_PHALANX_DISTAL** = `37`{.docutils .literal}

Left middle finger phalanx distal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_MIDDLE_FINGER_TIP** = `38`{.docutils .literal}

Left middle finger tip joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_RING_FINGER_METACARPAL** = `39`{.docutils .literal}

Left ring finger metacarpal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_RING_FINGER_PHALANX_PROXIMAL** = `40`{.docutils .literal}

Left ring finger phalanx proximal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_RING_FINGER_PHALANX_INTERMEDIATE** = `41`{.docutils
.literal}

Left ring finger phalanx intermediate joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_RING_FINGER_PHALANX_DISTAL** = `42`{.docutils .literal}

Left ring finger phalanx distal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_RING_FINGER_TIP** = `43`{.docutils .literal}

Left ring finger tip joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_PINKY_FINGER_METACARPAL** = `44`{.docutils .literal}

Left pinky finger metacarpal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_PINKY_FINGER_PHALANX_PROXIMAL** = `45`{.docutils .literal}

Left pinky finger phalanx proximal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_PINKY_FINGER_PHALANX_INTERMEDIATE** = `46`{.docutils
.literal}

Left pinky finger phalanx intermediate joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_PINKY_FINGER_PHALANX_DISTAL** = `47`{.docutils .literal}

Left pinky finger phalanx distal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_LEFT_PINKY_FINGER_TIP** = `48`{.docutils .literal}

Left pinky finger tip joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_RIGHT_HAND** =
`49`{.docutils .literal}

Right hand joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_RIGHT_PALM** =
`50`{.docutils .literal}

Right palm joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_RIGHT_WRIST** =
`51`{.docutils .literal}

Right wrist joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_THUMB_METACARPAL** = `52`{.docutils .literal}

Right thumb metacarpal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_THUMB_PHALANX_PROXIMAL** = `53`{.docutils .literal}

Right thumb phalanx proximal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_THUMB_PHALANX_DISTAL** = `54`{.docutils .literal}

Right thumb phalanx distal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_RIGHT_THUMB_TIP** =
`55`{.docutils .literal}

Right thumb tip joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_INDEX_FINGER_METACARPAL** = `56`{.docutils .literal}

Right index finger metacarpal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_INDEX_FINGER_PHALANX_PROXIMAL** = `57`{.docutils .literal}

Right index finger phalanx proximal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_INDEX_FINGER_PHALANX_INTERMEDIATE** = `58`{.docutils
.literal}

Right index finger phalanx intermediate joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_INDEX_FINGER_PHALANX_DISTAL** = `59`{.docutils .literal}

Right index finger phalanx distal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_INDEX_FINGER_TIP** = `60`{.docutils .literal}

Right index finger tip joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_MIDDLE_FINGER_METACARPAL** = `61`{.docutils .literal}

Right middle finger metacarpal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_MIDDLE_FINGER_PHALANX_PROXIMAL** = `62`{.docutils
.literal}

Right middle finger phalanx proximal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_MIDDLE_FINGER_PHALANX_INTERMEDIATE** = `63`{.docutils
.literal}

Right middle finger phalanx intermediate joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_MIDDLE_FINGER_PHALANX_DISTAL** = `64`{.docutils .literal}

Right middle finger phalanx distal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_MIDDLE_FINGER_TIP** = `65`{.docutils .literal}

Right middle finger tip joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_RING_FINGER_METACARPAL** = `66`{.docutils .literal}

Right ring finger metacarpal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_RING_FINGER_PHALANX_PROXIMAL** = `67`{.docutils .literal}

Right ring finger phalanx proximal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_RING_FINGER_PHALANX_INTERMEDIATE** = `68`{.docutils
.literal}

Right ring finger phalanx intermediate joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_RING_FINGER_PHALANX_DISTAL** = `69`{.docutils .literal}

Right ring finger phalanx distal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_RING_FINGER_TIP** = `70`{.docutils .literal}

Right ring finger tip joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_PINKY_FINGER_METACARPAL** = `71`{.docutils .literal}

Right pinky finger metacarpal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_PINKY_FINGER_PHALANX_PROXIMAL** = `72`{.docutils .literal}

Right pinky finger phalanx proximal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_PINKY_FINGER_PHALANX_INTERMEDIATE** = `73`{.docutils
.literal}

Right pinky finger phalanx intermediate joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_PINKY_FINGER_PHALANX_DISTAL** = `74`{.docutils .literal}

Right pinky finger phalanx distal joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
**JOINT_RIGHT_PINKY_FINGER_TIP** = `75`{.docutils .literal}

Right pinky finger tip joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_LOWER_CHEST** =
`76`{.docutils .literal}

Lower chest joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_LEFT_SCAPULA** =
`77`{.docutils .literal}

Left scapula joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_LEFT_WRIST_TWIST** =
`78`{.docutils .literal}

Left wrist twist joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_RIGHT_SCAPULA** =
`79`{.docutils .literal}

Right scapula joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_RIGHT_WRIST_TWIST** =
`80`{.docutils .literal}

Right wrist twist joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_LEFT_FOOT_TWIST** =
`81`{.docutils .literal}

Left foot twist joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_LEFT_HEEL** =
`82`{.docutils .literal}

Left heel joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_LEFT_MIDDLE_FOOT** =
`83`{.docutils .literal}

Left middle foot joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_RIGHT_FOOT_TWIST** =
`84`{.docutils .literal}

Right foot twist joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_RIGHT_HEEL** =
`85`{.docutils .literal}

Right heel joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_RIGHT_MIDDLE_FOOT** =
`86`{.docutils .literal}

Right middle foot joint.

:ref:\`Joint\<enum_XRBodyTracker_Joint\>\` **JOINT_MAX** =
`87`{.docutils .literal}

Represents the size of the :ref:\`Joint\<enum_XRBodyTracker_Joint\>\`
enum.

------------------------------------------------------------------------

flags **JointFlags**: :ref:\`🔗\<enum_XRBodyTracker_JointFlags\>\`

:ref:\`JointFlags\<enum_XRBodyTracker_JointFlags\>\`
**JOINT_FLAG_ORIENTATION_VALID** = `1`{.docutils .literal}

The joint\'s orientation data is valid.

:ref:\`JointFlags\<enum_XRBodyTracker_JointFlags\>\`
**JOINT_FLAG_ORIENTATION_TRACKED** = `2`{.docutils .literal}

The joint\'s orientation is actively tracked. May not be set if tracking
has been temporarily lost.

:ref:\`JointFlags\<enum_XRBodyTracker_JointFlags\>\`
**JOINT_FLAG_POSITION_VALID** = `4`{.docutils .literal}

The joint\'s position data is valid.

:ref:\`JointFlags\<enum_XRBodyTracker_JointFlags\>\`
**JOINT_FLAG_POSITION_TRACKED** = `8`{.docutils .literal}

The joint\'s position is actively tracked. May not be set if tracking
has been temporarily lost.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

\|bitfield\|\[:ref:\`BodyFlags\<enum_XRBodyTracker_BodyFlags\>\`\]
**body_flags** = `0`{.docutils .literal}
:ref:\`🔗\<class_XRBodyTracker_property_body_flags\>\`

- \|void\| **set_body_flags**(value:
  \|bitfield\|\[:ref:\`BodyFlags\<enum_XRBodyTracker_BodyFlags\>\`\])
- \|bitfield\|\[:ref:\`BodyFlags\<enum_XRBodyTracker_BodyFlags\>\`\]
  **get_body_flags**()

The type of body tracking data captured.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_tracking_data** = `false`{.docutils
.literal} :ref:\`🔗\<class_XRBodyTracker_property_has_tracking_data\>\`

- \|void\| **set_has_tracking_data**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_has_tracking_data**()

If `true`{.docutils .literal}, the body tracking data is valid.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|bitfield\|\[:ref:\`JointFlags\<enum_XRBodyTracker_JointFlags\>\`\]
**get_joint_flags**(joint: :ref:\`Joint\<enum_XRBodyTracker_Joint\>\`)
\|const\| :ref:\`🔗\<class_XRBodyTracker_method_get_joint_flags\>\`

Returns flags about the validity of the tracking data for the given body
joint.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\` **get_joint_transform**(joint:
:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`) \|const\|
:ref:\`🔗\<class_XRBodyTracker_method_get_joint_transform\>\`

Returns the transform for the given body joint.

------------------------------------------------------------------------

\|void\| **set_joint_flags**(joint:
:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`, flags:
\|bitfield\|\[:ref:\`JointFlags\<enum_XRBodyTracker_JointFlags\>\`\])
:ref:\`🔗\<class_XRBodyTracker_method_set_joint_flags\>\`

Sets flags about the validity of the tracking data for the given body
joint.

------------------------------------------------------------------------

\|void\| **set_joint_transform**(joint:
:ref:\`Joint\<enum_XRBodyTracker_Joint\>\`, transform:
:ref:\`Transform3D\<class_Transform3D\>\`)
:ref:\`🔗\<class_XRBodyTracker_method_set_joint_transform\>\`

Sets the transform for the given body joint.
:::
::::::::::
:::::::::::
