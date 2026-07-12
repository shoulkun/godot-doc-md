github_url
:   hide

# XRInterfaceExtension {#class_XRInterfaceExtension}

**Inherits:** [XRInterface](#class_XRInterface) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Base class for XR interface extensions (plugins).

## Description

External XR interface plugins should inherit from this class.

## Tutorials

- [XR documentation index](tutorials/xr/index.md)

## Methods

------------------------------------------------------------------------

## Method Descriptions

::: {#class_XRInterfaceExtension_private_method__end_frame}
:::

void (No return value.) **\_end_frame**() virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__end_frame)

Called if interface is active and queues have been submitted.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_anchor_detection_is_enabled}
:::

[bool](#class_bool) **\_get_anchor_detection_is_enabled**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRInterfaceExtension_private_method__get_anchor_detection_is_enabled)

Return `true` if anchor detection is enabled for this interface.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_camera_feed_id}
:::

[int](#class_int) **\_get_camera_feed_id**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRInterfaceExtension_private_method__get_camera_feed_id)

Returns the camera feed ID for the [CameraFeed](#class_CameraFeed) registered with the [CameraServer](#class_CameraServer) that should be presented as the background on an AR capable device (if applicable).

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_camera_transform}
:::

[Transform3D](#class_Transform3D) **\_get_camera_transform**() virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__get_camera_transform)

Returns the [Transform3D](#class_Transform3D) that positions the [XRCamera3D](#class_XRCamera3D) in the world.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_capabilities}
:::

[int](#class_int) **\_get_capabilities**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRInterfaceExtension_private_method__get_capabilities)

Returns the capabilities of this interface.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_color_texture}
:::

[RID](#class_RID) **\_get_color_texture**() virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__get_color_texture)

Return color texture into which to render (if applicable).

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_depth_texture}
:::

[RID](#class_RID) **\_get_depth_texture**() virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__get_depth_texture)

Return depth texture into which to render (if applicable).

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_name}
:::

[StringName](#class_StringName) **\_get_name**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRInterfaceExtension_private_method__get_name)

Returns the name of this interface.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_play_area}
:::

[PackedVector3Array](#class_PackedVector3Array) **\_get_play_area**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRInterfaceExtension_private_method__get_play_area)

Returns a [PackedVector3Array](#class_PackedVector3Array) that represents the play areas boundaries (if applicable).

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_play_area_mode}
:::

[PlayAreaMode](#enum_XRInterface_PlayAreaMode) **\_get_play_area_mode**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRInterfaceExtension_private_method__get_play_area_mode)

Returns the play area mode that sets up our play area.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_projection_for_view}
:::

[PackedFloat64Array](#class_PackedFloat64Array) **\_get_projection_for_view**(view: [int](#class_int), aspect: [float](#class_float), z_near: [float](#class_float), z_far: [float](#class_float)) virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__get_projection_for_view)

Returns the projection matrix for the given view as a [PackedFloat64Array](#class_PackedFloat64Array).

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_render_target_size}
:::

[Vector2](#class_Vector2) **\_get_render_target_size**() virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__get_render_target_size)

Returns the size of our render target for this interface, this overrides the size of the [Viewport](#class_Viewport) marked as the xr viewport.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_suggested_pose_names}
:::

[PackedStringArray](#class_PackedStringArray) **\_get_suggested_pose_names**(tracker_name: [StringName](#class_StringName)) virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRInterfaceExtension_private_method__get_suggested_pose_names)

Returns a [PackedStringArray](#class_PackedStringArray) with pose names configured by this interface. Note that user configuration can override this list.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_suggested_tracker_names}
:::

[PackedStringArray](#class_PackedStringArray) **\_get_suggested_tracker_names**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRInterfaceExtension_private_method__get_suggested_tracker_names)

Returns a [PackedStringArray](#class_PackedStringArray) with tracker names configured by this interface. Note that user configuration can override this list.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_system_info}
:::

[Dictionary](#class_Dictionary) **\_get_system_info**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRInterfaceExtension_private_method__get_system_info)

Returns a [Dictionary](#class_Dictionary) with system information related to this interface.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_tracking_status}
:::

[TrackingStatus](#enum_XRInterface_TrackingStatus) **\_get_tracking_status**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRInterfaceExtension_private_method__get_tracking_status)

Returns the current status of our tracking.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_transform_for_view}
:::

[Transform3D](#class_Transform3D) **\_get_transform_for_view**(view: [int](#class_int), cam_transform: [Transform3D](#class_Transform3D)) virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__get_transform_for_view)

Returns a [Transform3D](#class_Transform3D) for a given view.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_velocity_texture}
:::

[RID](#class_RID) **\_get_velocity_texture**() virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__get_velocity_texture)

Return velocity texture into which to render (if applicable).

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_view_count}
:::

[int](#class_int) **\_get_view_count**() virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__get_view_count)

Returns the number of views this interface requires, 1 for mono, 2 for stereoscopic.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_vrs_texture}
:::

[RID](#class_RID) **\_get_vrs_texture**() virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__get_vrs_texture)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__get_vrs_texture_format}
:::

[VRSTextureFormat](#enum_XRInterface_VRSTextureFormat) **\_get_vrs_texture_format**() virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__get_vrs_texture_format)

Returns the format of the texture returned by [\_get_vrs_texture()](#class_XRInterfaceExtension_private_method__get_vrs_texture).

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__initialize}
:::

[bool](#class_bool) **\_initialize**() virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__initialize)

Initializes the interface, returns `true` on success.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__is_initialized}
:::

[bool](#class_bool) **\_is_initialized**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRInterfaceExtension_private_method__is_initialized)

Returns `true` if this interface has been initialized.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__post_draw_viewport}
:::

void (No return value.) **\_post_draw_viewport**(render_target: [RID](#class_RID), screen_rect: [Rect2](#class_Rect2)) virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__post_draw_viewport)

Called after the XR [Viewport](#class_Viewport) draw logic has completed.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__pre_draw_viewport}
:::

[bool](#class_bool) **\_pre_draw_viewport**(render_target: [RID](#class_RID)) virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__pre_draw_viewport)

Called if this is our primary **XRInterfaceExtension** before we start processing a [Viewport](#class_Viewport) for every active XR [Viewport](#class_Viewport), returns `true` if that viewport should be rendered. An XR interface may return `false` if the user has taken off their headset and we can pause rendering.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__pre_render}
:::

void (No return value.) **\_pre_render**() virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__pre_render)

Called if this **XRInterfaceExtension** is active before rendering starts. Most XR interfaces will sync tracking at this point in time.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__process}
:::

void (No return value.) **\_process**() virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__process)

Called if this **XRInterfaceExtension** is active before our physics and game process is called. Most XR interfaces will update its [XRPositionalTracker](#class_XRPositionalTracker)s at this point in time.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__set_anchor_detection_is_enabled}
:::

void (No return value.) **\_set_anchor_detection_is_enabled**(enabled: [bool](#class_bool)) virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__set_anchor_detection_is_enabled)

Enables anchor detection on this interface if supported.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__set_play_area_mode}
:::

[bool](#class_bool) **\_set_play_area_mode**(mode: [PlayAreaMode](#enum_XRInterface_PlayAreaMode)) virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRInterfaceExtension_private_method__set_play_area_mode)

Set the play area mode for this interface.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__supports_play_area_mode}
:::

[bool](#class_bool) **\_supports_play_area_mode**(mode: [PlayAreaMode](#enum_XRInterface_PlayAreaMode)) virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_XRInterfaceExtension_private_method__supports_play_area_mode)

Returns `true` if this interface supports this play area mode.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__trigger_haptic_pulse}
:::

void (No return value.) **\_trigger_haptic_pulse**(action_name: [String](#class_String), tracker_name: [StringName](#class_StringName), frequency: [float](#class_float), amplitude: [float](#class_float), duration_sec: [float](#class_float), delay_sec: [float](#class_float)) virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__trigger_haptic_pulse)

Triggers a haptic pulse to be emitted on the specified tracker.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_private_method__uninitialize}
:::

void (No return value.) **\_uninitialize**() virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_XRInterfaceExtension_private_method__uninitialize)

Uninitialize the interface.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_method_add_blit}
:::

void (No return value.) **add_blit**(render_target: [RID](#class_RID), src_rect: [Rect2](#class_Rect2), dst_rect: [Rect2i](#class_Rect2i), use_layer: [bool](#class_bool), layer: [int](#class_int), apply_lens_distortion: [bool](#class_bool), eye_center: [Vector2](#class_Vector2), k1: [float](#class_float), k2: [float](#class_float), upscale: [float](#class_float), aspect_ratio: [float](#class_float)) [🔗](#class_XRInterfaceExtension_method_add_blit)

Blits our render results to screen optionally applying lens distortion. This can only be called while processing `_commit_views`.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_method_get_color_texture}
:::

[RID](#class_RID) **get_color_texture**() [🔗](#class_XRInterfaceExtension_method_get_color_texture)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_method_get_depth_texture}
:::

[RID](#class_RID) **get_depth_texture**() [🔗](#class_XRInterfaceExtension_method_get_depth_texture)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_method_get_render_target_texture}
:::

[RID](#class_RID) **get_render_target_texture**(render_target: [RID](#class_RID)) [🔗](#class_XRInterfaceExtension_method_get_render_target_texture)

Returns a valid [RID](#class_RID) for a texture to which we should render the current frame if supported by the interface.

------------------------------------------------------------------------

::: {#class_XRInterfaceExtension_method_get_velocity_texture}
:::

[RID](#class_RID) **get_velocity_texture**() [🔗](#class_XRInterfaceExtension_method_get_velocity_texture)

::: {.container .contribute}
There is currently no description for this method. Please help us by [contributing one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html)!
:::
