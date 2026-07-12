:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#xrserver .section}
[]{#class-xrserver}

# XRServer

**Inherits:** :ref:\`Object\<class_Object\>\`

Server for AR and VR features.

::: {#description .classref-introduction-group .section}
## Description

The AR/VR server is the heart of our Advanced and Virtual Reality
solution and handles all the processing.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`XR documentation index \<../tutorials/xr/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------- ------------------------------------------------------------------------------------- -----------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                 :ref:\`camera_locked_to_origin\<class_XRServer_property_camera_locked_to_origin\>\`   `false`{.docutils .literal}
  :ref:\`XRInterface\<class_XRInterface\>\`   :ref:\`primary_interface\<class_XRServer_property_primary_interface\>\`                
  :ref:\`Transform3D\<class_Transform3D\>\`   :ref:\`world_origin\<class_XRServer_property_world_origin\>\`                         `Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0)`{.docutils .literal}
  :ref:\`float\<class_float\>\`               :ref:\`world_scale\<class_XRServer_property_world_scale\>\`                           `1.0`{.docutils .literal}
  ------------------------------------------- ------------------------------------------------------------------------------------- -----------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                                   :ref:\`add_interface\<class_XRServer_method_add_interface\>\`(interface: :ref:\`XRInterface\<class_XRInterface\>\`)
  \|void\|                                                                   :ref:\`add_tracker\<class_XRServer_method_add_tracker\>\`(tracker: :ref:\`XRTracker\<class_XRTracker\>\`)
  \|void\|                                                                   :ref:\`center_on_hmd\<class_XRServer_method_center_on_hmd\>\`(rotation_mode: :ref:\`RotationMode\<enum_XRServer_RotationMode\>\`, keep_height: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                   :ref:\`clear_reference_frame\<class_XRServer_method_clear_reference_frame\>\`()
  :ref:\`XRInterface\<class_XRInterface\>\`                                  :ref:\`find_interface\<class_XRServer_method_find_interface\>\`(name: :ref:\`String\<class_String\>\`) \|const\|
  :ref:\`Transform3D\<class_Transform3D\>\`                                  :ref:\`get_hmd_transform\<class_XRServer_method_get_hmd_transform\>\`()
  :ref:\`XRInterface\<class_XRInterface\>\`                                  :ref:\`get_interface\<class_XRServer_method_get_interface\>\`(idx: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                                                  :ref:\`get_interface_count\<class_XRServer_method_get_interface_count\>\`() \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]   :ref:\`get_interfaces\<class_XRServer_method_get_interfaces\>\`() \|const\|
  :ref:\`Transform3D\<class_Transform3D\>\`                                  :ref:\`get_reference_frame\<class_XRServer_method_get_reference_frame\>\`() \|const\|
  :ref:\`XRTracker\<class_XRTracker\>\`                                      :ref:\`get_tracker\<class_XRServer_method_get_tracker\>\`(tracker_name: :ref:\`StringName\<class_StringName\>\`) \|const\|
  :ref:\`Dictionary\<class_Dictionary\>\`                                    :ref:\`get_trackers\<class_XRServer_method_get_trackers\>\`(tracker_types: :ref:\`int\<class_int\>\`)
  \|void\|                                                                   :ref:\`remove_interface\<class_XRServer_method_remove_interface\>\`(interface: :ref:\`XRInterface\<class_XRInterface\>\`)
  \|void\|                                                                   :ref:\`remove_tracker\<class_XRServer_method_remove_tracker\>\`(tracker: :ref:\`XRTracker\<class_XRTracker\>\`)
  -------------------------------------------------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**interface_added**(interface_name:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_XRServer_signal_interface_added\>\`

Emitted when a new interface has been added.

------------------------------------------------------------------------

**interface_removed**(interface_name:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_XRServer_signal_interface_removed\>\`

Emitted when an interface is removed.

------------------------------------------------------------------------

**reference_frame_changed**()
:ref:\`🔗\<class_XRServer_signal_reference_frame_changed\>\`

Emitted when the reference frame transform changes.

------------------------------------------------------------------------

**tracker_added**(tracker_name: :ref:\`StringName\<class_StringName\>\`,
type: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_XRServer_signal_tracker_added\>\`

Emitted when a new tracker has been added. If you don\'t use a fixed
number of controllers or if you\'re using
:ref:\`XRAnchor3D\<class_XRAnchor3D\>\`s for an AR solution, it is
important to react to this signal to add the appropriate
:ref:\`XRController3D\<class_XRController3D\>\` or
:ref:\`XRAnchor3D\<class_XRAnchor3D\>\` nodes related to this new
tracker.

------------------------------------------------------------------------

**tracker_removed**(tracker_name:
:ref:\`StringName\<class_StringName\>\`, type:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_XRServer_signal_tracker_removed\>\`

Emitted when a tracker is removed. You should remove any
:ref:\`XRController3D\<class_XRController3D\>\` or
:ref:\`XRAnchor3D\<class_XRAnchor3D\>\` points if applicable. This is
not mandatory, the nodes simply become inactive and will be made active
again when a new tracker becomes available (i.e. a new controller is
switched on that takes the place of the previous one).

------------------------------------------------------------------------

**tracker_updated**(tracker_name:
:ref:\`StringName\<class_StringName\>\`, type:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_XRServer_signal_tracker_updated\>\`

Emitted when an existing tracker has been updated. This can happen if
the user switches controllers.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **TrackerType**: :ref:\`🔗\<enum_XRServer_TrackerType\>\`

:ref:\`TrackerType\<enum_XRServer_TrackerType\>\` **TRACKER_HEAD** =
`1`{.docutils .literal}

The tracker tracks the location of the player\'s head. This is usually a
location centered between the player\'s eyes. Note that for handheld AR
devices this can be the current location of the device.

:ref:\`TrackerType\<enum_XRServer_TrackerType\>\` **TRACKER_CONTROLLER**
= `2`{.docutils .literal}

The tracker tracks the location of a controller.

:ref:\`TrackerType\<enum_XRServer_TrackerType\>\`
**TRACKER_BASESTATION** = `4`{.docutils .literal}

The tracker tracks the location of a base station.

:ref:\`TrackerType\<enum_XRServer_TrackerType\>\` **TRACKER_ANCHOR** =
`8`{.docutils .literal}

The tracker tracks the location and size of an AR anchor.

:ref:\`TrackerType\<enum_XRServer_TrackerType\>\` **TRACKER_HAND** =
`16`{.docutils .literal}

The tracker tracks the location and joints of a hand.

:ref:\`TrackerType\<enum_XRServer_TrackerType\>\` **TRACKER_BODY** =
`32`{.docutils .literal}

The tracker tracks the location and joints of a body.

:ref:\`TrackerType\<enum_XRServer_TrackerType\>\` **TRACKER_FACE** =
`64`{.docutils .literal}

The tracker tracks the expressions of a face.

:ref:\`TrackerType\<enum_XRServer_TrackerType\>\` **TRACKER_ANY_KNOWN**
= `127`{.docutils .literal}

Used internally to filter trackers of any known type.

:ref:\`TrackerType\<enum_XRServer_TrackerType\>\` **TRACKER_UNKNOWN** =
`128`{.docutils .literal}

Used internally if we haven\'t set the tracker type yet.

:ref:\`TrackerType\<enum_XRServer_TrackerType\>\` **TRACKER_ANY** =
`255`{.docutils .literal}

Used internally to select all trackers.

------------------------------------------------------------------------

enum **RotationMode**: :ref:\`🔗\<enum_XRServer_RotationMode\>\`

:ref:\`RotationMode\<enum_XRServer_RotationMode\>\`
**RESET_FULL_ROTATION** = `0`{.docutils .literal}

Fully reset the orientation of the HMD. Regardless of what direction the
user is looking to in the real world. The user will look dead ahead in
the virtual world.

:ref:\`RotationMode\<enum_XRServer_RotationMode\>\`
**RESET_BUT_KEEP_TILT** = `1`{.docutils .literal}

Resets the orientation but keeps the tilt of the device. So if we\'re
looking down, we keep looking down but heading will be reset.

:ref:\`RotationMode\<enum_XRServer_RotationMode\>\`
**DONT_RESET_ROTATION** = `2`{.docutils .literal}

Does not reset the orientation of the HMD, only the position of the
player gets centered.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **camera_locked_to_origin** =
`false`{.docutils .literal}
:ref:\`🔗\<class_XRServer_property_camera_locked_to_origin\>\`

- \|void\| **set_camera_locked_to_origin**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_camera_locked_to_origin**()

If set to `true`{.docutils .literal}, the scene will be rendered as if
the camera is locked to the :ref:\`XROrigin3D\<class_XROrigin3D\>\`.

**Note:** This doesn\'t provide a very comfortable experience for users.
This setting exists for doing benchmarking or automated testing, where
you want to control what is rendered via code.

------------------------------------------------------------------------

:ref:\`XRInterface\<class_XRInterface\>\` **primary_interface**
:ref:\`🔗\<class_XRServer_property_primary_interface\>\`

- \|void\| **set_primary_interface**(value:
  :ref:\`XRInterface\<class_XRInterface\>\`)
- :ref:\`XRInterface\<class_XRInterface\>\` **get_primary_interface**()

The primary :ref:\`XRInterface\<class_XRInterface\>\` currently bound to
the **XRServer**.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\` **world_origin** =
`Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0)`{.docutils .literal}
:ref:\`🔗\<class_XRServer_property_world_origin\>\`

- \|void\| **set_world_origin**(value:
  :ref:\`Transform3D\<class_Transform3D\>\`)
- :ref:\`Transform3D\<class_Transform3D\>\` **get_world_origin**()

The current origin of our tracking space in the virtual world. This is
used by the renderer to properly position the camera with new tracking
data.

**Note:** This property is managed by the current
:ref:\`XROrigin3D\<class_XROrigin3D\>\` node. It is exposed for access
from GDExtensions.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **world_scale** = `1.0`{.docutils
.literal} :ref:\`🔗\<class_XRServer_property_world_scale\>\`

- \|void\| **set_world_scale**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_world_scale**()

The scale of the game world compared to the real world. By default, most
AR/VR platforms assume that 1 game unit corresponds to 1 real world
meter.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_interface**(interface:
:ref:\`XRInterface\<class_XRInterface\>\`)
:ref:\`🔗\<class_XRServer_method_add_interface\>\`

Registers an :ref:\`XRInterface\<class_XRInterface\>\` object.

------------------------------------------------------------------------

\|void\| **add_tracker**(tracker: :ref:\`XRTracker\<class_XRTracker\>\`)
:ref:\`🔗\<class_XRServer_method_add_tracker\>\`

Registers a new :ref:\`XRTracker\<class_XRTracker\>\` that tracks a
physical object.

------------------------------------------------------------------------

\|void\| **center_on_hmd**(rotation_mode:
:ref:\`RotationMode\<enum_XRServer_RotationMode\>\`, keep_height:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_XRServer_method_center_on_hmd\>\`

This is an important function to understand correctly. AR and VR
platforms all handle positioning slightly differently.

For platforms that do not offer spatial tracking, our origin point
`(0, 0, 0)`{.docutils .literal} is the location of our HMD, but you have
little control over the direction the player is facing in the real
world.

For platforms that do offer spatial tracking, our origin point depends
very much on the system. For OpenVR, our origin point is usually the
center of the tracking space, on the ground. For other platforms, it\'s
often the location of the tracking camera.

This method allows you to center your tracker on the location of the
HMD. It will take the current location of the HMD and use that to adjust
all your tracking data; in essence, realigning the real world to your
player\'s current position in the game world.

For this method to produce usable results, tracking information must be
available. This often takes a few frames after starting your game.

You should call this method after a few seconds have passed. For
example, when the user requests a realignment of the display holding a
designated button on a controller for a short period of time, or when
implementing a teleport mechanism.

------------------------------------------------------------------------

\|void\| **clear_reference_frame**()
:ref:\`🔗\<class_XRServer_method_clear_reference_frame\>\`

Clears the reference frame that was set by previous calls to
:ref:\`center_on_hmd()\<class_XRServer_method_center_on_hmd\>\`.

------------------------------------------------------------------------

:ref:\`XRInterface\<class_XRInterface\>\` **find_interface**(name:
:ref:\`String\<class_String\>\`) \|const\|
:ref:\`🔗\<class_XRServer_method_find_interface\>\`

Finds an interface by its `name`{.docutils .literal}. For example, if
your project uses capabilities of an AR/VR platform, you can find the
interface for that platform by name and initialize it.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\` **get_hmd_transform**()
:ref:\`🔗\<class_XRServer_method_get_hmd_transform\>\`

Returns the primary interface\'s transformation.

------------------------------------------------------------------------

:ref:\`XRInterface\<class_XRInterface\>\` **get_interface**(idx:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_XRServer_method_get_interface\>\`

Returns the interface registered at the given `idx`{.docutils .literal}
index in the list of interfaces.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_interface_count**() \|const\|
:ref:\`🔗\<class_XRServer_method_get_interface_count\>\`

Returns the number of interfaces currently registered with the AR/VR
server. If your project supports multiple AR/VR platforms, you can look
through the available interface, and either present the user with a
selection or simply try to initialize each interface and use the first
one that returns `true`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Dictionary\<class_Dictionary\>\`\]
**get_interfaces**() \|const\|
:ref:\`🔗\<class_XRServer_method_get_interfaces\>\`

Returns a list of available interfaces the ID and name of each
interface.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\` **get_reference_frame**()
\|const\| :ref:\`🔗\<class_XRServer_method_get_reference_frame\>\`

Returns the reference frame transform. Mostly used internally and
exposed for GDExtension build interfaces.

------------------------------------------------------------------------

:ref:\`XRTracker\<class_XRTracker\>\` **get_tracker**(tracker_name:
:ref:\`StringName\<class_StringName\>\`) \|const\|
:ref:\`🔗\<class_XRServer_method_get_tracker\>\`

Returns the positional tracker with the given `tracker_name`{.docutils
.literal}.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **get_trackers**(tracker_types:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_XRServer_method_get_trackers\>\`

Returns a dictionary of trackers for `tracker_types`{.docutils
.literal}.

------------------------------------------------------------------------

\|void\| **remove_interface**(interface:
:ref:\`XRInterface\<class_XRInterface\>\`)
:ref:\`🔗\<class_XRServer_method_remove_interface\>\`

Removes this `interface`{.docutils .literal}.

------------------------------------------------------------------------

\|void\| **remove_tracker**(tracker:
:ref:\`XRTracker\<class_XRTracker\>\`)
:ref:\`🔗\<class_XRServer_method_remove_tracker\>\`

Removes this `tracker`{.docutils .literal}.
:::
:::::::::::
::::::::::::
