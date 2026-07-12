::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#xrnode3d .section}
[]{#class-xrnode3d}

# XRNode3D

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`XRAnchor3D\<class_XRAnchor3D\>\`,
:ref:\`XRController3D\<class_XRController3D\>\`

A 3D node that has its position automatically updated by the
:ref:\`XRServer\<class_XRServer\>\`.

::: {#description .classref-introduction-group .section}
## Description

This node can be bound to a specific pose of an
:ref:\`XRPositionalTracker\<class_XRPositionalTracker\>\` and will
automatically have its
:ref:\`Node3D.transform\<class_Node3D_property_transform\>\` updated by
the :ref:\`XRServer\<class_XRServer\>\`. Nodes of this type must be
added as children of the :ref:\`XROrigin3D\<class_XROrigin3D\>\` node.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`XR documentation index \<../tutorials/xr/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------- ------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------
  :ref:\`PhysicsInterpolationMode\<enum_Node_PhysicsInterpolationMode\>\`   physics_interpolation_mode                                                `2`{.docutils .literal} (overrides :ref:\`Node\<class_Node_property_physics_interpolation_mode\>\`)
  :ref:\`StringName\<class_StringName\>\`                                   :ref:\`pose\<class_XRNode3D_property_pose\>\`                             `&"default"`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                               :ref:\`show_when_tracked\<class_XRNode3D_property_show_when_tracked\>\`   `false`{.docutils .literal}
  :ref:\`StringName\<class_StringName\>\`                                   :ref:\`tracker\<class_XRNode3D_property_tracker\>\`                       `&""`{.docutils .literal}
  ------------------------------------------------------------------------- ------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`       :ref:\`get_has_tracking_data\<class_XRNode3D_method_get_has_tracking_data\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`       :ref:\`get_is_active\<class_XRNode3D_method_get_is_active\>\`() \|const\|
  :ref:\`XRPose\<class_XRPose\>\`   :ref:\`get_pose\<class_XRNode3D_method_get_pose\>\`()
  \|void\|                          :ref:\`trigger_haptic_pulse\<class_XRNode3D_method_trigger_haptic_pulse\>\`(action_name: :ref:\`String\<class_String\>\`, frequency: :ref:\`float\<class_float\>\`, amplitude: :ref:\`float\<class_float\>\`, duration_sec: :ref:\`float\<class_float\>\`, delay_sec: :ref:\`float\<class_float\>\`)
  --------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**tracking_changed**(tracking: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_XRNode3D_signal_tracking_changed\>\`

Emitted when the :ref:\`tracker\<class_XRNode3D_property_tracker\>\`
starts or stops receiving updated tracking data for the
:ref:\`pose\<class_XRNode3D_property_pose\>\` being tracked. The
`tracking`{.docutils .literal} argument indicates whether the tracker is
getting updated tracking data.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`StringName\<class_StringName\>\` **pose** =
`&"default"`{.docutils .literal}
:ref:\`🔗\<class_XRNode3D_property_pose\>\`

- \|void\| **set_pose_name**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_pose_name**()

The name of the pose we\'re bound to. Which poses a tracker supports is
not known during design time.

Godot defines number of standard pose names such as `aim`{.docutils
.literal} and `grip`{.docutils .literal} but other may be configured
within a given :ref:\`XRInterface\<class_XRInterface\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **show_when_tracked** = `false`{.docutils
.literal} :ref:\`🔗\<class_XRNode3D_property_show_when_tracked\>\`

- \|void\| **set_show_when_tracked**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_show_when_tracked**()

Enables showing the node when tracking starts, and hiding the node when
tracking is lost.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **tracker** = `&""`{.docutils
.literal} :ref:\`🔗\<class_XRNode3D_property_tracker\>\`

- \|void\| **set_tracker**(value:
  :ref:\`StringName\<class_StringName\>\`)
- :ref:\`StringName\<class_StringName\>\` **get_tracker**()

The name of the tracker we\'re bound to. Which trackers are available is
not known during design time.

Godot defines a number of standard trackers such as
`left_hand`{.docutils .literal} and `right_hand`{.docutils .literal} but
others may be configured within a given
:ref:\`XRInterface\<class_XRInterface\>\`.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **get_has_tracking_data**() \|const\|
:ref:\`🔗\<class_XRNode3D_method_get_has_tracking_data\>\`

Returns `true`{.docutils .literal} if the
:ref:\`tracker\<class_XRNode3D_property_tracker\>\` has current tracking
data for the :ref:\`pose\<class_XRNode3D_property_pose\>\` being
tracked.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_is_active**() \|const\|
:ref:\`🔗\<class_XRNode3D_method_get_is_active\>\`

Returns `true`{.docutils .literal} if the
:ref:\`tracker\<class_XRNode3D_property_tracker\>\` has been registered
and the :ref:\`pose\<class_XRNode3D_property_pose\>\` is being tracked.

------------------------------------------------------------------------

:ref:\`XRPose\<class_XRPose\>\` **get_pose**()
:ref:\`🔗\<class_XRNode3D_method_get_pose\>\`

Returns the :ref:\`XRPose\<class_XRPose\>\` containing the current state
of the pose being tracked. This gives access to additional properties of
this pose.

------------------------------------------------------------------------

\|void\| **trigger_haptic_pulse**(action_name:
:ref:\`String\<class_String\>\`, frequency:
:ref:\`float\<class_float\>\`, amplitude: :ref:\`float\<class_float\>\`,
duration_sec: :ref:\`float\<class_float\>\`, delay_sec:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_XRNode3D_method_trigger_haptic_pulse\>\`

Triggers a haptic pulse on a device associated with this interface.

`action_name`{.docutils .literal} is the name of the action for this
pulse.

`frequency`{.docutils .literal} is the frequency of the pulse, set to
`0.0`{.docutils .literal} to have the system use a default frequency.

`amplitude`{.docutils .literal} is the amplitude of the pulse between
`0.0`{.docutils .literal} and `1.0`{.docutils .literal}.

`duration_sec`{.docutils .literal} is the duration of the pulse in
seconds.

`delay_sec`{.docutils .literal} is a delay in seconds before the pulse
is given.
:::
::::::::::
:::::::::::
