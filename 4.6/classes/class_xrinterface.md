:::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::::: {#xrinterface .section}
[]{#class-xrinterface}

# XRInterface

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`MobileVRInterface\<class_MobileVRInterface\>\`,
:ref:\`OpenXRInterface\<class_OpenXRInterface\>\`,
:ref:\`WebXRInterface\<class_WebXRInterface\>\`,
:ref:\`XRInterfaceExtension\<class_XRInterfaceExtension\>\`

Base class for an XR interface implementation.

::: {#description .classref-introduction-group .section}
## Description

This class needs to be implemented to make an AR or VR platform
available to Godot and these should be implemented as C++ modules or
GDExtension modules. Part of the interface is exposed to GDScript so you
can detect, enable and configure an AR or VR platform.

Interfaces should be written in such a way that simply enabling them
will give us a working setup. You can query the available interfaces
through :ref:\`XRServer\<class_XRServer\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`XR documentation index \<../tutorials/xr/index\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------ -----------------------------
  :ref:\`bool\<class_bool\>\`                                              :ref:\`ar_is_anchor_detection_enabled\<class_XRInterface_property_ar_is_anchor_detection_enabled\>\`   `false`{.docutils .literal}
  :ref:\`EnvironmentBlendMode\<enum_XRInterface_EnvironmentBlendMode\>\`   :ref:\`environment_blend_mode\<class_XRInterface_property_environment_blend_mode\>\`                   `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                              :ref:\`interface_is_primary\<class_XRInterface_property_interface_is_primary\>\`                       `false`{.docutils .literal}
  :ref:\`PlayAreaMode\<enum_XRInterface_PlayAreaMode\>\`                   :ref:\`xr_play_area_mode\<class_XRInterface_property_xr_play_area_mode\>\`                             `0`{.docutils .literal}
  ------------------------------------------------------------------------ ------------------------------------------------------------------------------------------------------ -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                                    :ref:\`get_camera_feed_id\<class_XRInterface_method_get_camera_feed_id\>\`()
  :ref:\`int\<class_int\>\`                                    :ref:\`get_capabilities\<class_XRInterface_method_get_capabilities\>\`() \|const\|
  :ref:\`StringName\<class_StringName\>\`                      :ref:\`get_name\<class_XRInterface_method_get_name\>\`() \|const\|
  :ref:\`PackedVector3Array\<class_PackedVector3Array\>\`      :ref:\`get_play_area\<class_XRInterface_method_get_play_area\>\`() \|const\|
  :ref:\`Projection\<class_Projection\>\`                      :ref:\`get_projection_for_view\<class_XRInterface_method_get_projection_for_view\>\`(view: :ref:\`int\<class_int\>\`, aspect: :ref:\`float\<class_float\>\`, near: :ref:\`float\<class_float\>\`, far: :ref:\`float\<class_float\>\`)
  :ref:\`Vector2\<class_Vector2\>\`                            :ref:\`get_render_target_size\<class_XRInterface_method_get_render_target_size\>\`()
  :ref:\`Array\<class_Array\>\`                                :ref:\`get_supported_environment_blend_modes\<class_XRInterface_method_get_supported_environment_blend_modes\>\`()
  :ref:\`Dictionary\<class_Dictionary\>\`                      :ref:\`get_system_info\<class_XRInterface_method_get_system_info\>\`()
  :ref:\`TrackingStatus\<enum_XRInterface_TrackingStatus\>\`   :ref:\`get_tracking_status\<class_XRInterface_method_get_tracking_status\>\`() \|const\|
  :ref:\`Transform3D\<class_Transform3D\>\`                    :ref:\`get_transform_for_view\<class_XRInterface_method_get_transform_for_view\>\`(view: :ref:\`int\<class_int\>\`, cam_transform: :ref:\`Transform3D\<class_Transform3D\>\`)
  :ref:\`int\<class_int\>\`                                    :ref:\`get_view_count\<class_XRInterface_method_get_view_count\>\`()
  :ref:\`bool\<class_bool\>\`                                  :ref:\`initialize\<class_XRInterface_method_initialize\>\`()
  :ref:\`bool\<class_bool\>\`                                  :ref:\`is_initialized\<class_XRInterface_method_is_initialized\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                  :ref:\`is_passthrough_enabled\<class_XRInterface_method_is_passthrough_enabled\>\`()
  :ref:\`bool\<class_bool\>\`                                  :ref:\`is_passthrough_supported\<class_XRInterface_method_is_passthrough_supported\>\`()
  :ref:\`bool\<class_bool\>\`                                  :ref:\`set_environment_blend_mode\<class_XRInterface_method_set_environment_blend_mode\>\`(mode: :ref:\`EnvironmentBlendMode\<enum_XRInterface_EnvironmentBlendMode\>\`)
  :ref:\`bool\<class_bool\>\`                                  :ref:\`set_play_area_mode\<class_XRInterface_method_set_play_area_mode\>\`(mode: :ref:\`PlayAreaMode\<enum_XRInterface_PlayAreaMode\>\`)
  :ref:\`bool\<class_bool\>\`                                  :ref:\`start_passthrough\<class_XRInterface_method_start_passthrough\>\`()
  \|void\|                                                     :ref:\`stop_passthrough\<class_XRInterface_method_stop_passthrough\>\`()
  :ref:\`bool\<class_bool\>\`                                  :ref:\`supports_play_area_mode\<class_XRInterface_method_supports_play_area_mode\>\`(mode: :ref:\`PlayAreaMode\<enum_XRInterface_PlayAreaMode\>\`)
  \|void\|                                                     :ref:\`trigger_haptic_pulse\<class_XRInterface_method_trigger_haptic_pulse\>\`(action_name: :ref:\`String\<class_String\>\`, tracker_name: :ref:\`StringName\<class_StringName\>\`, frequency: :ref:\`float\<class_float\>\`, amplitude: :ref:\`float\<class_float\>\`, duration_sec: :ref:\`float\<class_float\>\`, delay_sec: :ref:\`float\<class_float\>\`)
  \|void\|                                                     :ref:\`uninitialize\<class_XRInterface_method_uninitialize\>\`()
  ------------------------------------------------------------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**play_area_changed**(mode: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_XRInterface_signal_play_area_changed\>\`

Emitted when the play area is changed. This can be a result of the
player resetting the boundary or entering a new play area, the player
changing the play area mode, the world scale changing or the player
resetting their headset orientation.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **Capabilities**: :ref:\`🔗\<enum_XRInterface_Capabilities\>\`

:ref:\`Capabilities\<enum_XRInterface_Capabilities\>\` **XR_NONE** =
`0`{.docutils .literal}

No XR capabilities.

:ref:\`Capabilities\<enum_XRInterface_Capabilities\>\` **XR_MONO** =
`1`{.docutils .literal}

This interface can work with normal rendering output (non-HMD based AR).

:ref:\`Capabilities\<enum_XRInterface_Capabilities\>\` **XR_STEREO** =
`2`{.docutils .literal}

This interface supports stereoscopic rendering.

:ref:\`Capabilities\<enum_XRInterface_Capabilities\>\` **XR_QUAD** =
`4`{.docutils .literal}

This interface supports quad rendering (not yet supported by Godot).

:ref:\`Capabilities\<enum_XRInterface_Capabilities\>\` **XR_VR** =
`8`{.docutils .literal}

This interface supports VR.

:ref:\`Capabilities\<enum_XRInterface_Capabilities\>\` **XR_AR** =
`16`{.docutils .literal}

This interface supports AR (video background and real world tracking).

:ref:\`Capabilities\<enum_XRInterface_Capabilities\>\` **XR_EXTERNAL** =
`32`{.docutils .literal}

This interface outputs to an external device. If the main viewport is
used, the on screen output is an unmodified buffer of either the left or
right eye (stretched if the viewport size is not changed to the same
aspect ratio of
:ref:\`get_render_target_size()\<class_XRInterface_method_get_render_target_size\>\`).
Using a separate viewport node frees up the main viewport for other
purposes.

------------------------------------------------------------------------

enum **TrackingStatus**: :ref:\`🔗\<enum_XRInterface_TrackingStatus\>\`

:ref:\`TrackingStatus\<enum_XRInterface_TrackingStatus\>\`
**XR_NORMAL_TRACKING** = `0`{.docutils .literal}

Tracking is behaving as expected.

:ref:\`TrackingStatus\<enum_XRInterface_TrackingStatus\>\`
**XR_EXCESSIVE_MOTION** = `1`{.docutils .literal}

Tracking is hindered by excessive motion (the player is moving faster
than tracking can keep up).

:ref:\`TrackingStatus\<enum_XRInterface_TrackingStatus\>\`
**XR_INSUFFICIENT_FEATURES** = `2`{.docutils .literal}

Tracking is hindered by insufficient features, it\'s too dark (for
camera-based tracking), player is blocked, etc.

:ref:\`TrackingStatus\<enum_XRInterface_TrackingStatus\>\`
**XR_UNKNOWN_TRACKING** = `3`{.docutils .literal}

We don\'t know the status of the tracking or this interface does not
provide feedback.

:ref:\`TrackingStatus\<enum_XRInterface_TrackingStatus\>\`
**XR_NOT_TRACKING** = `4`{.docutils .literal}

Tracking is not functional (camera not plugged in or obscured,
lighthouses turned off, etc.).

------------------------------------------------------------------------

enum **PlayAreaMode**: :ref:\`🔗\<enum_XRInterface_PlayAreaMode\>\`

:ref:\`PlayAreaMode\<enum_XRInterface_PlayAreaMode\>\`
**XR_PLAY_AREA_UNKNOWN** = `0`{.docutils .literal}

Play area mode not set or not available.

:ref:\`PlayAreaMode\<enum_XRInterface_PlayAreaMode\>\`
**XR_PLAY_AREA_3DOF** = `1`{.docutils .literal}

Play area only supports orientation tracking, no positional tracking,
area will center around player.

:ref:\`PlayAreaMode\<enum_XRInterface_PlayAreaMode\>\`
**XR_PLAY_AREA_SITTING** = `2`{.docutils .literal}

Player is in seated position, limited positional tracking, fixed
guardian around player.

:ref:\`PlayAreaMode\<enum_XRInterface_PlayAreaMode\>\`
**XR_PLAY_AREA_ROOMSCALE** = `3`{.docutils .literal}

Player is free to move around, full positional tracking.

:ref:\`PlayAreaMode\<enum_XRInterface_PlayAreaMode\>\`
**XR_PLAY_AREA_STAGE** = `4`{.docutils .literal}

Same as
:ref:\`XR_PLAY_AREA_ROOMSCALE\<class_XRInterface_constant_XR_PLAY_AREA_ROOMSCALE\>\`
but origin point is fixed to the center of the physical space. In this
mode, system-level recentering may be disabled, requiring the use of
:ref:\`XRServer.center_on_hmd()\<class_XRServer_method_center_on_hmd\>\`.

:ref:\`PlayAreaMode\<enum_XRInterface_PlayAreaMode\>\`
**XR_PLAY_AREA_CUSTOM** = `2147483647`{.docutils .literal}

Custom play area set by a GDExtension.

------------------------------------------------------------------------

enum **EnvironmentBlendMode**:
:ref:\`🔗\<enum_XRInterface_EnvironmentBlendMode\>\`

:ref:\`EnvironmentBlendMode\<enum_XRInterface_EnvironmentBlendMode\>\`
**XR_ENV_BLEND_MODE_OPAQUE** = `0`{.docutils .literal}

Opaque blend mode. This is typically used for VR devices.

:ref:\`EnvironmentBlendMode\<enum_XRInterface_EnvironmentBlendMode\>\`
**XR_ENV_BLEND_MODE_ADDITIVE** = `1`{.docutils .literal}

Additive blend mode. This is typically used for AR devices or VR devices
with passthrough.

:ref:\`EnvironmentBlendMode\<enum_XRInterface_EnvironmentBlendMode\>\`
**XR_ENV_BLEND_MODE_ALPHA_BLEND** = `2`{.docutils .literal}

Alpha blend mode. This is typically used for AR or VR devices with
passthrough capabilities. The alpha channel controls how much of the
passthrough is visible. Alpha of 0.0 means the passthrough is visible
and this pixel works in ADDITIVE mode. Alpha of 1.0 means that the
passthrough is not visible and this pixel works in OPAQUE mode.

------------------------------------------------------------------------

enum **VRSTextureFormat**:
:ref:\`🔗\<enum_XRInterface_VRSTextureFormat\>\`

:ref:\`VRSTextureFormat\<enum_XRInterface_VRSTextureFormat\>\`
**XR_VRS_TEXTURE_FORMAT_UNIFIED** = `0`{.docutils .literal}

The texture format is the same as returned by
:ref:\`XRVRS.make_vrs_texture()\<class_XRVRS_method_make_vrs_texture\>\`.

:ref:\`VRSTextureFormat\<enum_XRInterface_VRSTextureFormat\>\`
**XR_VRS_TEXTURE_FORMAT_FRAGMENT_SHADING_RATE** = `1`{.docutils
.literal}

The texture format is the same as expected by the Vulkan
`VK_KHR_fragment_shading_rate`{.docutils .literal} extension.

:ref:\`VRSTextureFormat\<enum_XRInterface_VRSTextureFormat\>\`
**XR_VRS_TEXTURE_FORMAT_FRAGMENT_DENSITY_MAP** = `2`{.docutils .literal}

The texture format is the same as expected by the Vulkan
`VK_EXT_fragment_density_map`{.docutils .literal} extension.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **ar_is_anchor_detection_enabled** =
`false`{.docutils .literal}
:ref:\`🔗\<class_XRInterface_property_ar_is_anchor_detection_enabled\>\`

- \|void\| **set_anchor_detection_is_enabled**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_anchor_detection_is_enabled**()

On an AR interface, `true`{.docutils .literal} if anchor detection is
enabled.

------------------------------------------------------------------------

:ref:\`EnvironmentBlendMode\<enum_XRInterface_EnvironmentBlendMode\>\`
**environment_blend_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_XRInterface_property_environment_blend_mode\>\`

- :ref:\`bool\<class_bool\>\` **set_environment_blend_mode**(mode:
  :ref:\`EnvironmentBlendMode\<enum_XRInterface_EnvironmentBlendMode\>\`)
- :ref:\`EnvironmentBlendMode\<enum_XRInterface_EnvironmentBlendMode\>\`
  **get_environment_blend_mode**()

Specify how XR should blend in the environment. This is specific to
certain AR and passthrough devices where camera images are blended in by
the XR compositor.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **interface_is_primary** = `false`{.docutils
.literal} :ref:\`🔗\<class_XRInterface_property_interface_is_primary\>\`

- \|void\| **set_primary**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_primary**()

`true`{.docutils .literal} if this is the primary interface.

------------------------------------------------------------------------

:ref:\`PlayAreaMode\<enum_XRInterface_PlayAreaMode\>\`
**xr_play_area_mode** = `0`{.docutils .literal}
:ref:\`🔗\<class_XRInterface_property_xr_play_area_mode\>\`

- :ref:\`bool\<class_bool\>\` **set_play_area_mode**(mode:
  :ref:\`PlayAreaMode\<enum_XRInterface_PlayAreaMode\>\`)
- :ref:\`PlayAreaMode\<enum_XRInterface_PlayAreaMode\>\`
  **get_play_area_mode**()

The play area mode for this interface.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **get_camera_feed_id**()
:ref:\`🔗\<class_XRInterface_method_get_camera_feed_id\>\`

If this is an AR interface that requires displaying a camera feed as the
background, this method returns the feed ID in the
:ref:\`CameraServer\<class_CameraServer\>\` for this interface.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_capabilities**() \|const\|
:ref:\`🔗\<class_XRInterface_method_get_capabilities\>\`

Returns a combination of
:ref:\`Capabilities\<enum_XRInterface_Capabilities\>\` flags providing
information about the capabilities of this interface.

------------------------------------------------------------------------

:ref:\`StringName\<class_StringName\>\` **get_name**() \|const\|
:ref:\`🔗\<class_XRInterface_method_get_name\>\`

Returns the name of this interface (`"OpenXR"`{.docutils .literal},
`"OpenVR"`{.docutils .literal}, `"OpenHMD"`{.docutils .literal},
`"ARKit"`{.docutils .literal}, etc.).

------------------------------------------------------------------------

:ref:\`PackedVector3Array\<class_PackedVector3Array\>\`
**get_play_area**() \|const\|
:ref:\`🔗\<class_XRInterface_method_get_play_area\>\`

Returns an array of vectors that represent the physical play area mapped
to the virtual space around the :ref:\`XROrigin3D\<class_XROrigin3D\>\`
point. The points form a convex polygon that can be used to react to or
visualize the play area. This returns an empty array if this feature is
not supported or if the information is not yet available.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\`
**get_projection_for_view**(view: :ref:\`int\<class_int\>\`, aspect:
:ref:\`float\<class_float\>\`, near: :ref:\`float\<class_float\>\`, far:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_XRInterface_method_get_projection_for_view\>\`

Returns the projection matrix for a view/eye.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **get_render_target_size**()
:ref:\`🔗\<class_XRInterface_method_get_render_target_size\>\`

Returns the resolution at which we should render our intermediate
results before things like lens distortion are applied by the VR
platform.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`
**get_supported_environment_blend_modes**()
:ref:\`🔗\<class_XRInterface_method_get_supported_environment_blend_modes\>\`

Returns the an array of supported environment blend modes, see
:ref:\`EnvironmentBlendMode\<enum_XRInterface_EnvironmentBlendMode\>\`.

------------------------------------------------------------------------

:ref:\`Dictionary\<class_Dictionary\>\` **get_system_info**()
:ref:\`🔗\<class_XRInterface_method_get_system_info\>\`

Returns a :ref:\`Dictionary\<class_Dictionary\>\` with extra system
info. Interfaces are expected to return `XRRuntimeName`{.docutils
.literal} and `XRRuntimeVersion`{.docutils .literal} providing info
about the used XR runtime. Additional entries may be provided specific
to an interface.

**Note:**This information may only be available after
:ref:\`initialize()\<class_XRInterface_method_initialize\>\` was
successfully called.

------------------------------------------------------------------------

:ref:\`TrackingStatus\<enum_XRInterface_TrackingStatus\>\`
**get_tracking_status**() \|const\|
:ref:\`🔗\<class_XRInterface_method_get_tracking_status\>\`

If supported, returns the status of our tracking. This will allow you to
provide feedback to the user whether there are issues with positional
tracking.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\`
**get_transform_for_view**(view: :ref:\`int\<class_int\>\`,
cam_transform: :ref:\`Transform3D\<class_Transform3D\>\`)
:ref:\`🔗\<class_XRInterface_method_get_transform_for_view\>\`

Returns the transform for a view/eye.

`view`{.docutils .literal} is the view/eye index.

`cam_transform`{.docutils .literal} is the transform that maps device
coordinates to scene coordinates, typically the
:ref:\`Node3D.global_transform\<class_Node3D_property_global_transform\>\`
of the current XROrigin3D.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_view_count**()
:ref:\`🔗\<class_XRInterface_method_get_view_count\>\`

Returns the number of views that need to be rendered for this device. 1
for Monoscopic, 2 for Stereoscopic.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **initialize**()
:ref:\`🔗\<class_XRInterface_method_initialize\>\`

Call this to initialize this interface. The first interface that is
initialized is identified as the primary interface and it will be used
for rendering output.

After initializing the interface you want to use you then need to enable
the AR/VR mode of a viewport and rendering should commence.

**Note:** You must enable the XR mode on the main viewport for any
device that uses the main output of Godot, such as for mobile VR.

If you do this for a platform that handles its own output (such as
OpenVR) Godot will show just one eye without distortion on screen.
Alternatively, you can add a separate viewport node to your scene and
enable AR/VR on that viewport. It will be used to output to the HMD,
leaving you free to do anything you like in the main window, such as
using a separate camera as a spectator camera or rendering something
completely different.

While currently not used, you can activate additional interfaces. You
may wish to do this if you want to track controllers from other
platforms. However, at this point in time only one interface can render
to an HMD.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_initialized**() \|const\|
:ref:\`🔗\<class_XRInterface_method_is_initialized\>\`

Returns `true`{.docutils .literal} if this interface has been
initialized.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_passthrough_enabled**()
:ref:\`🔗\<class_XRInterface_method_is_passthrough_enabled\>\`

**Deprecated:** Check if
:ref:\`environment_blend_mode\<class_XRInterface_property_environment_blend_mode\>\`
is
:ref:\`XR_ENV_BLEND_MODE_ALPHA_BLEND\<class_XRInterface_constant_XR_ENV_BLEND_MODE_ALPHA_BLEND\>\`,
instead.

Returns `true`{.docutils .literal} if passthrough is enabled.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_passthrough_supported**()
:ref:\`🔗\<class_XRInterface_method_is_passthrough_supported\>\`

**Deprecated:** Check that
:ref:\`XR_ENV_BLEND_MODE_ALPHA_BLEND\<class_XRInterface_constant_XR_ENV_BLEND_MODE_ALPHA_BLEND\>\`
is supported using
:ref:\`get_supported_environment_blend_modes()\<class_XRInterface_method_get_supported_environment_blend_modes\>\`,
instead.

Returns `true`{.docutils .literal} if this interface supports
passthrough.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **set_environment_blend_mode**(mode:
:ref:\`EnvironmentBlendMode\<enum_XRInterface_EnvironmentBlendMode\>\`)
:ref:\`🔗\<class_XRInterface_method_set_environment_blend_mode\>\`

Sets the active environment blend mode.

`mode`{.docutils .literal} is the environment blend mode starting with
the next frame.

**Note:** Not all runtimes support all environment blend modes, so it is
important to check this at startup. For example:

``` literal-block

func _ready():
    var xr_interface = XRServer.find_interface("OpenXR")
    if xr_interface and xr_interface.is_initialized():
        var vp = get_viewport()
        vp.use_xr = true
        var acceptable_modes = [XRInterface.XR_ENV_BLEND_MODE_OPAQUE, XRInterface.XR_ENV_BLEND_MODE_ADDITIVE]
        var modes = xr_interface.get_supported_environment_blend_modes()
        for mode in acceptable_modes:
            if mode in modes:
                xr_interface.set_environment_blend_mode(mode)
                break
```

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **set_play_area_mode**(mode:
:ref:\`PlayAreaMode\<enum_XRInterface_PlayAreaMode\>\`)
:ref:\`🔗\<class_XRInterface_method_set_play_area_mode\>\`

Sets the active play area mode, will return `false`{.docutils .literal}
if the mode can\'t be used with this interface.

**Note:** Changing this after the interface has already been initialized
can be jarring for the player, so it\'s recommended to recenter on the
HMD with
:ref:\`XRServer.center_on_hmd()\<class_XRServer_method_center_on_hmd\>\`
(if switching to
:ref:\`XR_PLAY_AREA_STAGE\<class_XRInterface_constant_XR_PLAY_AREA_STAGE\>\`)
or make the switch during a scene change.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **start_passthrough**()
:ref:\`🔗\<class_XRInterface_method_start_passthrough\>\`

**Deprecated:** Set the
:ref:\`environment_blend_mode\<class_XRInterface_property_environment_blend_mode\>\`
to
:ref:\`XR_ENV_BLEND_MODE_ALPHA_BLEND\<class_XRInterface_constant_XR_ENV_BLEND_MODE_ALPHA_BLEND\>\`,
instead.

Starts passthrough, will return `false`{.docutils .literal} if
passthrough couldn\'t be started.

**Note:** The viewport used for XR must have a transparent background,
otherwise passthrough may not properly render.

------------------------------------------------------------------------

\|void\| **stop_passthrough**()
:ref:\`🔗\<class_XRInterface_method_stop_passthrough\>\`

**Deprecated:** Set the
:ref:\`environment_blend_mode\<class_XRInterface_property_environment_blend_mode\>\`
to
:ref:\`XR_ENV_BLEND_MODE_OPAQUE\<class_XRInterface_constant_XR_ENV_BLEND_MODE_OPAQUE\>\`,
instead.

Stops passthrough.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **supports_play_area_mode**(mode:
:ref:\`PlayAreaMode\<enum_XRInterface_PlayAreaMode\>\`)
:ref:\`🔗\<class_XRInterface_method_supports_play_area_mode\>\`

Call this to find out if a given play area mode is supported by this
interface.

------------------------------------------------------------------------

\|void\| **trigger_haptic_pulse**(action_name:
:ref:\`String\<class_String\>\`, tracker_name:
:ref:\`StringName\<class_StringName\>\`, frequency:
:ref:\`float\<class_float\>\`, amplitude: :ref:\`float\<class_float\>\`,
duration_sec: :ref:\`float\<class_float\>\`, delay_sec:
:ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_XRInterface_method_trigger_haptic_pulse\>\`

Triggers a haptic pulse on a device associated with this interface.

`action_name`{.docutils .literal} is the name of the action for this
pulse.

`tracker_name`{.docutils .literal} is optional and can be used to direct
the pulse to a specific device provided that device is bound to this
haptic.

`frequency`{.docutils .literal} is the frequency of the pulse, set to
`0.0`{.docutils .literal} to have the system use a default frequency.

`amplitude`{.docutils .literal} is the amplitude of the pulse between
`0.0`{.docutils .literal} and `1.0`{.docutils .literal}.

`duration_sec`{.docutils .literal} is the duration of the pulse in
seconds.

`delay_sec`{.docutils .literal} is a delay in seconds before the pulse
is given.

------------------------------------------------------------------------

\|void\| **uninitialize**()
:ref:\`🔗\<class_XRInterface_method_uninitialize\>\`

Turns the interface off.
:::
:::::::::::
::::::::::::
