::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#xrpose .section}
[]{#class-xrpose}

# XRPose

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

This object contains all data related to a pose on a tracked object.

::: {#description .classref-introduction-group .section}
## Description

XR runtimes often identify multiple locations on devices such as
controllers that are spatially tracked.

Orientation, location, linear velocity and angular velocity are all
provided for each pose by the XR runtime. This object contains this
state of a pose.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`XR documentation index \<../tutorials/xr/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------------------- --------------------------------------------------------------------------- -----------------------------------------------------------------------
  :ref:\`Vector3\<class_Vector3\>\`                               :ref:\`angular_velocity\<class_XRPose_property_angular_velocity\>\`         `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                     :ref:\`has_tracking_data\<class_XRPose_property_has_tracking_data\>\`       `false`{.docutils .literal}
  :ref:\`Vector3\<class_Vector3\>\`                               :ref:\`linear_velocity\<class_XRPose_property_linear_velocity\>\`           `Vector3(0, 0, 0)`{.docutils .literal}
  :ref:\`StringName\<class_StringName\>\`                         :ref:\`name\<class_XRPose_property_name\>\`                                 `&""`{.docutils .literal}
  :ref:\`TrackingConfidence\<enum_XRPose_TrackingConfidence\>\`   :ref:\`tracking_confidence\<class_XRPose_property_tracking_confidence\>\`   `0`{.docutils .literal}
  :ref:\`Transform3D\<class_Transform3D\>\`                       :ref:\`transform\<class_XRPose_property_transform\>\`                       `Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0)`{.docutils .literal}
  --------------------------------------------------------------- --------------------------------------------------------------------------- -----------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------- -------------------------------------------------------------------------------------------
  :ref:\`Transform3D\<class_Transform3D\>\`   :ref:\`get_adjusted_transform\<class_XRPose_method_get_adjusted_transform\>\`() \|const\|
  ------------------------------------------- -------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **TrackingConfidence**:
:ref:\`🔗\<enum_XRPose_TrackingConfidence\>\`

:ref:\`TrackingConfidence\<enum_XRPose_TrackingConfidence\>\`
**XR_TRACKING_CONFIDENCE_NONE** = `0`{.docutils .literal}

No tracking information is available for this pose.

:ref:\`TrackingConfidence\<enum_XRPose_TrackingConfidence\>\`
**XR_TRACKING_CONFIDENCE_LOW** = `1`{.docutils .literal}

Tracking information may be inaccurate or estimated. For example, with
inside out tracking this would indicate a controller may be (partially)
obscured.

:ref:\`TrackingConfidence\<enum_XRPose_TrackingConfidence\>\`
**XR_TRACKING_CONFIDENCE_HIGH** = `2`{.docutils .literal}

Tracking information is considered accurate and up to date.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`Vector3\<class_Vector3\>\` **angular_velocity** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_XRPose_property_angular_velocity\>\`

- \|void\| **set_angular_velocity**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_angular_velocity**()

The angular velocity for this pose.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **has_tracking_data** = `false`{.docutils
.literal} :ref:\`🔗\<class_XRPose_property_has_tracking_data\>\`

- \|void\| **set_has_tracking_data**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_has_tracking_data**()

If `true`{.docutils .literal} our tracking data is up to date. If
`false`{.docutils .literal} we\'re no longer receiving new tracking data
and our state is whatever that last valid state was.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **linear_velocity** =
`Vector3(0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_XRPose_property_linear_velocity\>\`

- \|void\| **set_linear_velocity**(value:
  :ref:\`Vector3\<class_Vector3\>\`)
- :ref:\`Vector3\<class_Vector3\>\` **get_linear_velocity**()

The linear velocity of this pose.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **name** = `&""`{.docutils
.literal} :ref:\`🔗\<class_XRPose_property_name\>\`

- \|void\| **set_name**(value: :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_name**()

The name of this pose. Usually, this name is derived from an action map
set up by the user. Godot also suggests some pose names that
:ref:\`XRInterface\<class_XRInterface\>\` objects are expected to
implement:

- `root`{.docutils .literal} is the root location, often used for
  tracked objects that do not have further nodes.
- `aim`{.docutils .literal} is the tip of a controller with its
  orientation pointing outwards, often used for raycasts.
- `grip`{.docutils .literal} is the location where the user grips the
  controller.
- `skeleton`{.docutils .literal} is the root location for a hand mesh,
  when using hand tracking and an animated skeleton is supplied by the
  XR runtime.

------------------------------------------------------------------------

:ref:\`TrackingConfidence\<enum_XRPose_TrackingConfidence\>\`
**tracking_confidence** = `0`{.docutils .literal}
:ref:\`🔗\<class_XRPose_property_tracking_confidence\>\`

- \|void\| **set_tracking_confidence**(value:
  :ref:\`TrackingConfidence\<enum_XRPose_TrackingConfidence\>\`)
- :ref:\`TrackingConfidence\<enum_XRPose_TrackingConfidence\>\`
  **get_tracking_confidence**()

The tracking confidence for this pose, provides insight on how accurate
the spatial positioning of this record is.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\` **transform** =
`Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_XRPose_property_transform\>\`

- \|void\| **set_transform**(value:
  :ref:\`Transform3D\<class_Transform3D\>\`)
- :ref:\`Transform3D\<class_Transform3D\>\` **get_transform**()

The transform containing the original and transform as reported by the
XR runtime.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Transform3D\<class_Transform3D\>\` **get_adjusted_transform**()
\|const\| :ref:\`🔗\<class_XRPose_method_get_adjusted_transform\>\`

Returns the :ref:\`transform\<class_XRPose_property_transform\>\` with
world scale and our reference frame applied. This is the transform used
to position :ref:\`XRNode3D\<class_XRNode3D\>\` objects.
:::
::::::::::
:::::::::::
