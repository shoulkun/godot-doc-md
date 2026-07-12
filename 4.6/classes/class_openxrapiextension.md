::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#openxrapiextension .section}
[]{#class-openxrapiextension}

# OpenXRAPIExtension

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Makes the OpenXR API available for GDExtension.

::: {#description .classref-introduction-group .section}
## Description

**OpenXRAPIExtension** makes OpenXR available for GDExtension. It
provides the OpenXR API to GDExtension through the
:ref:\`get_instance_proc_addr()\<class_OpenXRAPIExtension_method_get_instance_proc_addr\>\`
method, and the OpenXR instance through
:ref:\`get_instance()\<class_OpenXRAPIExtension_method_get_instance\>\`.

It also provides methods for querying the status of OpenXR
initialization, and helper methods for ease of use of the API with
GDExtension.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [XrResult
  documentation](https://registry.khronos.org/OpenXR/specs/1.0/man/html/XrResult.html){.reference
  .external}
- [XrInstance
  documentation](https://registry.khronos.org/OpenXR/specs/1.0/man/html/XrInstance.html){.reference
  .external}
- [XrSpace
  documentation](https://registry.khronos.org/OpenXR/specs/1.0/man/html/XrSpace.html){.reference
  .external}
- [XrSession
  documentation](https://registry.khronos.org/OpenXR/specs/1.0/man/html/XrSession.html){.reference
  .external}
- [XrSystemId
  documentation](https://registry.khronos.org/OpenXR/specs/1.0/man/html/XrSystemId.html){.reference
  .external}
- [xrBeginSession
  documentation](https://registry.khronos.org/OpenXR/specs/1.0/man/html/xrBeginSession.html){.reference
  .external}
- [XrPosef
  documentation](https://registry.khronos.org/OpenXR/specs/1.0/man/html/XrPosef.html){.reference
  .external}
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                                                                     :ref:\`action_get_handle\<class_OpenXRAPIExtension_method_action_get_handle\>\`(action: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                                      :ref:\`begin_debug_label_region\<class_OpenXRAPIExtension_method_begin_debug_label_region\>\`(label_name: :ref:\`String\<class_String\>\`)
  :ref:\`bool\<class_bool\>\`                                                                   :ref:\`can_render\<class_OpenXRAPIExtension_method_can_render\>\`()
  \|void\|                                                                                      :ref:\`end_debug_label_region\<class_OpenXRAPIExtension_method_end_debug_label_region\>\`()
  :ref:\`RID\<class_RID\>\`                                                                     :ref:\`find_action\<class_OpenXRAPIExtension_method_find_action\>\`(name: :ref:\`String\<class_String\>\`, action_set: :ref:\`RID\<class_RID\>\`)
  :ref:\`String\<class_String\>\`                                                               :ref:\`get_error_string\<class_OpenXRAPIExtension_method_get_error_string\>\`(result: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                                                     :ref:\`get_hand_tracker\<class_OpenXRAPIExtension_method_get_hand_tracker\>\`(hand_index: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                                                     :ref:\`get_instance\<class_OpenXRAPIExtension_method_get_instance\>\`()
  :ref:\`int\<class_int\>\`                                                                     :ref:\`get_instance_proc_addr\<class_OpenXRAPIExtension_method_get_instance_proc_addr\>\`(name: :ref:\`String\<class_String\>\`)
  :ref:\`int\<class_int\>\`                                                                     :ref:\`get_next_frame_time\<class_OpenXRAPIExtension_method_get_next_frame_time\>\`()
  :ref:\`int\<class_int\>\`                                                                     :ref:\`get_openxr_version\<class_OpenXRAPIExtension_method_get_openxr_version\>\`()
  :ref:\`int\<class_int\>\`                                                                     :ref:\`get_play_space\<class_OpenXRAPIExtension_method_get_play_space\>\`()
  :ref:\`int\<class_int\>\`                                                                     :ref:\`get_predicted_display_time\<class_OpenXRAPIExtension_method_get_predicted_display_time\>\`()
  :ref:\`int\<class_int\>\`                                                                     :ref:\`get_projection_layer\<class_OpenXRAPIExtension_method_get_projection_layer\>\`()
  :ref:\`float\<class_float\>\`                                                                 :ref:\`get_render_state_z_far\<class_OpenXRAPIExtension_method_get_render_state_z_far\>\`()
  :ref:\`float\<class_float\>\`                                                                 :ref:\`get_render_state_z_near\<class_OpenXRAPIExtension_method_get_render_state_z_near\>\`()
  :ref:\`int\<class_int\>\`                                                                     :ref:\`get_session\<class_OpenXRAPIExtension_method_get_session\>\`()
  :ref:\`PackedInt64Array\<class_PackedInt64Array\>\`                                           :ref:\`get_supported_swapchain_formats\<class_OpenXRAPIExtension_method_get_supported_swapchain_formats\>\`()
  :ref:\`String\<class_String\>\`                                                               :ref:\`get_swapchain_format_name\<class_OpenXRAPIExtension_method_get_swapchain_format_name\>\`(swapchain_format: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                                                     :ref:\`get_system_id\<class_OpenXRAPIExtension_method_get_system_id\>\`()
  \|void\|                                                                                      :ref:\`insert_debug_label\<class_OpenXRAPIExtension_method_insert_debug_label\>\`(label_name: :ref:\`String\<class_String\>\`)
  :ref:\`OpenXRAlphaBlendModeSupport\<enum_OpenXRAPIExtension_OpenXRAlphaBlendModeSupport\>\`   :ref:\`is_environment_blend_mode_alpha_supported\<class_OpenXRAPIExtension_method_is_environment_blend_mode_alpha_supported\>\`()
  :ref:\`bool\<class_bool\>\`                                                                   :ref:\`is_initialized\<class_OpenXRAPIExtension_method_is_initialized\>\`()
  :ref:\`bool\<class_bool\>\`                                                                   :ref:\`is_running\<class_OpenXRAPIExtension_method_is_running\>\`()
  :ref:\`bool\<class_bool\>\`                                                                   :ref:\`openxr_is_enabled\<class_OpenXRAPIExtension_method_openxr_is_enabled\>\`(check_run_in_editor: :ref:\`bool\<class_bool\>\`) \|static\|
  \|void\|                                                                                      :ref:\`openxr_swapchain_acquire\<class_OpenXRAPIExtension_method_openxr_swapchain_acquire\>\`(swapchain: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                                                     :ref:\`openxr_swapchain_create\<class_OpenXRAPIExtension_method_openxr_swapchain_create\>\`(create_flags: :ref:\`int\<class_int\>\`, usage_flags: :ref:\`int\<class_int\>\`, swapchain_format: :ref:\`int\<class_int\>\`, width: :ref:\`int\<class_int\>\`, height: :ref:\`int\<class_int\>\`, sample_count: :ref:\`int\<class_int\>\`, array_size: :ref:\`int\<class_int\>\`)
  \|void\|                                                                                      :ref:\`openxr_swapchain_free\<class_OpenXRAPIExtension_method_openxr_swapchain_free\>\`(swapchain: :ref:\`int\<class_int\>\`)
  :ref:\`RID\<class_RID\>\`                                                                     :ref:\`openxr_swapchain_get_image\<class_OpenXRAPIExtension_method_openxr_swapchain_get_image\>\`(swapchain: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                                                     :ref:\`openxr_swapchain_get_swapchain\<class_OpenXRAPIExtension_method_openxr_swapchain_get_swapchain\>\`(swapchain: :ref:\`int\<class_int\>\`)
  \|void\|                                                                                      :ref:\`openxr_swapchain_release\<class_OpenXRAPIExtension_method_openxr_swapchain_release\>\`(swapchain: :ref:\`int\<class_int\>\`)
  \|void\|                                                                                      :ref:\`register_composition_layer_provider\<class_OpenXRAPIExtension_method_register_composition_layer_provider\>\`(extension: :ref:\`OpenXRExtensionWrapper\<class_OpenXRExtensionWrapper\>\`)
  \|void\|                                                                                      :ref:\`register_frame_info_extension\<class_OpenXRAPIExtension_method_register_frame_info_extension\>\`(extension: :ref:\`OpenXRExtensionWrapper\<class_OpenXRExtensionWrapper\>\`)
  \|void\|                                                                                      :ref:\`register_projection_views_extension\<class_OpenXRAPIExtension_method_register_projection_views_extension\>\`(extension: :ref:\`OpenXRExtensionWrapper\<class_OpenXRExtensionWrapper\>\`)
  \|void\|                                                                                      :ref:\`set_custom_play_space\<class_OpenXRAPIExtension_method_set_custom_play_space\>\`(space: `const void*`{.docutils .literal})
  \|void\|                                                                                      :ref:\`set_emulate_environment_blend_mode_alpha_blend\<class_OpenXRAPIExtension_method_set_emulate_environment_blend_mode_alpha_blend\>\`(enabled: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                                                      :ref:\`set_object_name\<class_OpenXRAPIExtension_method_set_object_name\>\`(object_type: :ref:\`int\<class_int\>\`, object_handle: :ref:\`int\<class_int\>\`, object_name: :ref:\`String\<class_String\>\`)
  \|void\|                                                                                      :ref:\`set_render_region\<class_OpenXRAPIExtension_method_set_render_region\>\`(render_region: :ref:\`Rect2i\<class_Rect2i\>\`)
  \|void\|                                                                                      :ref:\`set_velocity_depth_texture\<class_OpenXRAPIExtension_method_set_velocity_depth_texture\>\`(render_target: :ref:\`RID\<class_RID\>\`)
  \|void\|                                                                                      :ref:\`set_velocity_target_size\<class_OpenXRAPIExtension_method_set_velocity_target_size\>\`(target_size: :ref:\`Vector2i\<class_Vector2i\>\`)
  \|void\|                                                                                      :ref:\`set_velocity_texture\<class_OpenXRAPIExtension_method_set_velocity_texture\>\`(render_target: :ref:\`RID\<class_RID\>\`)
  :ref:\`Transform3D\<class_Transform3D\>\`                                                     :ref:\`transform_from_pose\<class_OpenXRAPIExtension_method_transform_from_pose\>\`(pose: `const void*`{.docutils .literal})
  \|void\|                                                                                      :ref:\`unregister_composition_layer_provider\<class_OpenXRAPIExtension_method_unregister_composition_layer_provider\>\`(extension: :ref:\`OpenXRExtensionWrapper\<class_OpenXRExtensionWrapper\>\`)
  \|void\|                                                                                      :ref:\`unregister_frame_info_extension\<class_OpenXRAPIExtension_method_unregister_frame_info_extension\>\`(extension: :ref:\`OpenXRExtensionWrapper\<class_OpenXRExtensionWrapper\>\`)
  \|void\|                                                                                      :ref:\`unregister_projection_views_extension\<class_OpenXRAPIExtension_method_unregister_projection_views_extension\>\`(extension: :ref:\`OpenXRExtensionWrapper\<class_OpenXRExtensionWrapper\>\`)
  \|void\|                                                                                      :ref:\`update_main_swapchain_size\<class_OpenXRAPIExtension_method_update_main_swapchain_size\>\`()
  :ref:\`bool\<class_bool\>\`                                                                   :ref:\`xr_result\<class_OpenXRAPIExtension_method_xr_result\>\`(result: :ref:\`int\<class_int\>\`, format: :ref:\`String\<class_String\>\`, args: :ref:\`Array\<class_Array\>\`)
  --------------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **OpenXRAlphaBlendModeSupport**:
:ref:\`🔗\<enum_OpenXRAPIExtension_OpenXRAlphaBlendModeSupport\>\`

:ref:\`OpenXRAlphaBlendModeSupport\<enum_OpenXRAPIExtension_OpenXRAlphaBlendModeSupport\>\`
**OPENXR_ALPHA_BLEND_MODE_SUPPORT_NONE** = `0`{.docutils .literal}

Means that
:ref:\`XRInterface.XR_ENV_BLEND_MODE_ALPHA_BLEND\<class_XRInterface_constant_XR_ENV_BLEND_MODE_ALPHA_BLEND\>\`
isn\'t supported at all.

:ref:\`OpenXRAlphaBlendModeSupport\<enum_OpenXRAPIExtension_OpenXRAlphaBlendModeSupport\>\`
**OPENXR_ALPHA_BLEND_MODE_SUPPORT_REAL** = `1`{.docutils .literal}

Means that
:ref:\`XRInterface.XR_ENV_BLEND_MODE_ALPHA_BLEND\<class_XRInterface_constant_XR_ENV_BLEND_MODE_ALPHA_BLEND\>\`
is really supported.

:ref:\`OpenXRAlphaBlendModeSupport\<enum_OpenXRAPIExtension_OpenXRAlphaBlendModeSupport\>\`
**OPENXR_ALPHA_BLEND_MODE_SUPPORT_EMULATING** = `2`{.docutils .literal}

Means that
:ref:\`XRInterface.XR_ENV_BLEND_MODE_ALPHA_BLEND\<class_XRInterface_constant_XR_ENV_BLEND_MODE_ALPHA_BLEND\>\`
is emulated.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **action_get_handle**(action:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_action_get_handle\>\`

Returns the corresponding `XrAction`{.docutils .literal} OpenXR handle
for the given action RID.

------------------------------------------------------------------------

\|void\| **begin_debug_label_region**(label_name:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_begin_debug_label_region\>\`

Begins a new debug label region, this label will be reported in debug
messages for any calls following this until
:ref:\`end_debug_label_region()\<class_OpenXRAPIExtension_method_end_debug_label_region\>\`
is called. Debug labels can be stacked.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **can_render**()
:ref:\`🔗\<class_OpenXRAPIExtension_method_can_render\>\`

Returns `true`{.docutils .literal} if OpenXR is initialized for
rendering with an XR viewport.

------------------------------------------------------------------------

\|void\| **end_debug_label_region**()
:ref:\`🔗\<class_OpenXRAPIExtension_method_end_debug_label_region\>\`

Marks the end of a debug label region. Removes the latest debug label
region added by calling
:ref:\`begin_debug_label_region()\<class_OpenXRAPIExtension_method_begin_debug_label_region\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **find_action**(name:
:ref:\`String\<class_String\>\`, action_set: :ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_find_action\>\`

Returns the :ref:\`RID\<class_RID\>\` corresponding to an
`Action`{.docutils .literal} of a matching name, optionally limited to a
specified action set.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_error_string**(result:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_get_error_string\>\`

Returns an error string for the given
[XrResult](https://registry.khronos.org/OpenXR/specs/1.0/man/html/XrResult.html){.reference
.external}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_hand_tracker**(hand_index:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_get_hand_tracker\>\`

Returns the corresponding `XRHandTrackerEXT`{.docutils .literal} handle
for the given hand index value.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_instance**()
:ref:\`🔗\<class_OpenXRAPIExtension_method_get_instance\>\`

Returns the
[XrInstance](https://registry.khronos.org/OpenXR/specs/1.0/man/html/XrInstance.html){.reference
.external} created during the initialization of the OpenXR API.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_instance_proc_addr**(name:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_get_instance_proc_addr\>\`

Returns the function pointer of the OpenXR function with the specified
name, cast to an integer. If the function with the given name does not
exist, the method returns `0`{.docutils .literal}.

**Note:** `openxr/util.h`{.docutils .literal} contains utility macros
for acquiring OpenXR functions, e.g.
`GDEXTENSION_INIT_XR_FUNC_V(xrCreateAction)`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_next_frame_time**()
:ref:\`🔗\<class_OpenXRAPIExtension_method_get_next_frame_time\>\`

Returns the predicted display timing for the next frame.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_openxr_version**()
:ref:\`🔗\<class_OpenXRAPIExtension_method_get_openxr_version\>\`

Returns the version of OpenXR that was initialized. Only valid after the
OpenXR instance has been created. See
[XR_MAKE_VERSION](https://registry.khronos.org/OpenXR/specs/1.1/html/xrspec.html#XR_MAKE_VERSION){.reference
.external} for how the version is calculated.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_play_space**()
:ref:\`🔗\<class_OpenXRAPIExtension_method_get_play_space\>\`

Returns the play space, which is an
[XrSpace](https://registry.khronos.org/OpenXR/specs/1.0/man/html/XrSpace.html){.reference
.external} cast to an integer.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_predicted_display_time**()
:ref:\`🔗\<class_OpenXRAPIExtension_method_get_predicted_display_time\>\`

Returns the predicted display timing for the current frame.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_projection_layer**()
:ref:\`🔗\<class_OpenXRAPIExtension_method_get_projection_layer\>\`

Returns a pointer to the render state\'s
`XrCompositionLayerProjection`{.docutils .literal} struct.

**Note:** This method should only be called from the rendering thread.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_render_state_z_far**()
:ref:\`🔗\<class_OpenXRAPIExtension_method_get_render_state_z_far\>\`

Returns the far boundary value of the camera frustum.

**Note:** This is only accessible in the render thread.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_render_state_z_near**()
:ref:\`🔗\<class_OpenXRAPIExtension_method_get_render_state_z_near\>\`

Returns the near boundary value of the camera frustum.

**Note:** This is only accessible in the render thread.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_session**()
:ref:\`🔗\<class_OpenXRAPIExtension_method_get_session\>\`

Returns the OpenXR session, which is an
[XrSession](https://registry.khronos.org/OpenXR/specs/1.0/man/html/XrSession.html){.reference
.external} cast to an integer.

------------------------------------------------------------------------

:ref:\`PackedInt64Array\<class_PackedInt64Array\>\`
**get_supported_swapchain_formats**()
:ref:\`🔗\<class_OpenXRAPIExtension_method_get_supported_swapchain_formats\>\`

Returns an array of supported swapchain formats.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\`
**get_swapchain_format_name**(swapchain_format:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_get_swapchain_format_name\>\`

Returns the name of the specified swapchain format.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_system_id**()
:ref:\`🔗\<class_OpenXRAPIExtension_method_get_system_id\>\`

Returns the ID of the system, which is an
[XrSystemId](https://registry.khronos.org/OpenXR/specs/1.0/man/html/XrSystemId.html){.reference
.external} cast to an integer.

------------------------------------------------------------------------

\|void\| **insert_debug_label**(label_name:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_insert_debug_label\>\`

Inserts a debug label, this label is reported in any debug message
resulting from the OpenXR calls that follows, until any of
:ref:\`begin_debug_label_region()\<class_OpenXRAPIExtension_method_begin_debug_label_region\>\`,
:ref:\`end_debug_label_region()\<class_OpenXRAPIExtension_method_end_debug_label_region\>\`,
or
:ref:\`insert_debug_label()\<class_OpenXRAPIExtension_method_insert_debug_label\>\`
is called.

------------------------------------------------------------------------

:ref:\`OpenXRAlphaBlendModeSupport\<enum_OpenXRAPIExtension_OpenXRAlphaBlendModeSupport\>\`
**is_environment_blend_mode_alpha_supported**()
:ref:\`🔗\<class_OpenXRAPIExtension_method_is_environment_blend_mode_alpha_supported\>\`

Returns
:ref:\`OpenXRAlphaBlendModeSupport\<enum_OpenXRAPIExtension_OpenXRAlphaBlendModeSupport\>\`
denoting if
:ref:\`XRInterface.XR_ENV_BLEND_MODE_ALPHA_BLEND\<class_XRInterface_constant_XR_ENV_BLEND_MODE_ALPHA_BLEND\>\`
is really supported, emulated or not supported at all.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_initialized**()
:ref:\`🔗\<class_OpenXRAPIExtension_method_is_initialized\>\`

Returns `true`{.docutils .literal} if OpenXR is initialized.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_running**()
:ref:\`🔗\<class_OpenXRAPIExtension_method_is_running\>\`

Returns `true`{.docutils .literal} if OpenXR is running
([xrBeginSession](https://registry.khronos.org/OpenXR/specs/1.0/man/html/xrBeginSession.html){.reference
.external} was successfully called and the swapchains were created).

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **openxr_is_enabled**(check_run_in_editor:
:ref:\`bool\<class_bool\>\`) \|static\|
:ref:\`🔗\<class_OpenXRAPIExtension_method_openxr_is_enabled\>\`

Returns `true`{.docutils .literal} if OpenXR is enabled.

------------------------------------------------------------------------

\|void\| **openxr_swapchain_acquire**(swapchain:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_openxr_swapchain_acquire\>\`

Acquires the image of the provided swapchain.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **openxr_swapchain_create**(create_flags:
:ref:\`int\<class_int\>\`, usage_flags: :ref:\`int\<class_int\>\`,
swapchain_format: :ref:\`int\<class_int\>\`, width:
:ref:\`int\<class_int\>\`, height: :ref:\`int\<class_int\>\`,
sample_count: :ref:\`int\<class_int\>\`, array_size:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_openxr_swapchain_create\>\`

Returns a pointer to a new swapchain created using the provided
parameters.

------------------------------------------------------------------------

\|void\| **openxr_swapchain_free**(swapchain: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_openxr_swapchain_free\>\`

Destroys the provided swapchain and frees it from memory.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **openxr_swapchain_get_image**(swapchain:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_openxr_swapchain_get_image\>\`

Returns the RID of the provided swapchain\'s image.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **openxr_swapchain_get_swapchain**(swapchain:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_openxr_swapchain_get_swapchain\>\`

Returns the `XrSwapchain`{.docutils .literal} handle of the provided
swapchain.

------------------------------------------------------------------------

\|void\| **openxr_swapchain_release**(swapchain:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_openxr_swapchain_release\>\`

Releases the image of the provided swapchain.

------------------------------------------------------------------------

\|void\| **register_composition_layer_provider**(extension:
:ref:\`OpenXRExtensionWrapper\<class_OpenXRExtensionWrapper\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_register_composition_layer_provider\>\`

Registers the given extension as a composition layer provider.

**Note:** This cannot be called after the OpenXR session has started.
However, it can be called in
:ref:\`OpenXRExtensionWrapper._on_session_created()\<class_OpenXRExtensionWrapper_private_method__on_session_created\>\`.

------------------------------------------------------------------------

\|void\| **register_frame_info_extension**(extension:
:ref:\`OpenXRExtensionWrapper\<class_OpenXRExtensionWrapper\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_register_frame_info_extension\>\`

Registers the given extension as modifying frame info via the
:ref:\`OpenXRExtensionWrapper._set_frame_wait_info_and_get_next_pointer()\<class_OpenXRExtensionWrapper_private_method__set_frame_wait_info_and_get_next_pointer\>\`,
:ref:\`OpenXRExtensionWrapper._set_view_locate_info_and_get_next_pointer()\<class_OpenXRExtensionWrapper_private_method__set_view_locate_info_and_get_next_pointer\>\`,
or
:ref:\`OpenXRExtensionWrapper._set_frame_end_info_and_get_next_pointer()\<class_OpenXRExtensionWrapper_private_method__set_frame_end_info_and_get_next_pointer\>\`
virtual methods.

**Note:** This cannot be called after the OpenXR session has started.
However, it can be called in
:ref:\`OpenXRExtensionWrapper._on_session_created()\<class_OpenXRExtensionWrapper_private_method__on_session_created\>\`.

------------------------------------------------------------------------

\|void\| **register_projection_views_extension**(extension:
:ref:\`OpenXRExtensionWrapper\<class_OpenXRExtensionWrapper\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_register_projection_views_extension\>\`

Registers the given extension as a provider of additional data
structures to projections views.

**Note:** This cannot be called after the OpenXR session has started.
However, it can be called in
:ref:\`OpenXRExtensionWrapper._on_session_created()\<class_OpenXRExtensionWrapper_private_method__on_session_created\>\`.

------------------------------------------------------------------------

\|void\| **set_custom_play_space**(space: `const void*`{.docutils
.literal})
:ref:\`🔗\<class_OpenXRAPIExtension_method_set_custom_play_space\>\`

Sets the reference space used by OpenXR to the given
[XrSpace](https://registry.khronos.org/OpenXR/specs/1.0/man/html/XrSpace.html){.reference
.external} (cast to a `void *`{.docutils .literal}).

------------------------------------------------------------------------

\|void\| **set_emulate_environment_blend_mode_alpha_blend**(enabled:
:ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_set_emulate_environment_blend_mode_alpha_blend\>\`

If set to `true`{.docutils .literal}, an OpenXR extension is loaded
which is capable of emulating the
:ref:\`XRInterface.XR_ENV_BLEND_MODE_ALPHA_BLEND\<class_XRInterface_constant_XR_ENV_BLEND_MODE_ALPHA_BLEND\>\`
blend mode.

------------------------------------------------------------------------

\|void\| **set_object_name**(object_type: :ref:\`int\<class_int\>\`,
object_handle: :ref:\`int\<class_int\>\`, object_name:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_set_object_name\>\`

Set the object name of an OpenXR object, used for debug output.
`object_type`{.docutils .literal} must be a valid OpenXR
`XrObjectType`{.docutils .literal} enum and `object_handle`{.docutils
.literal} must be a valid OpenXR object handle.

------------------------------------------------------------------------

\|void\| **set_render_region**(render_region:
:ref:\`Rect2i\<class_Rect2i\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_set_render_region\>\`

Sets the render region to `render_region`{.docutils .literal},
overriding the normal render target\'s rect.

------------------------------------------------------------------------

\|void\| **set_velocity_depth_texture**(render_target:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_set_velocity_depth_texture\>\`

Sets the render target of the velocity depth texture.

------------------------------------------------------------------------

\|void\| **set_velocity_target_size**(target_size:
:ref:\`Vector2i\<class_Vector2i\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_set_velocity_target_size\>\`

Sets the target size of the velocity and velocity depth textures.

------------------------------------------------------------------------

\|void\| **set_velocity_texture**(render_target:
:ref:\`RID\<class_RID\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_set_velocity_texture\>\`

Sets the render target of the velocity texture.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\` **transform_from_pose**(pose:
`const void*`{.docutils .literal})
:ref:\`🔗\<class_OpenXRAPIExtension_method_transform_from_pose\>\`

Creates a :ref:\`Transform3D\<class_Transform3D\>\` from an
[XrPosef](https://registry.khronos.org/OpenXR/specs/1.0/man/html/XrPosef.html){.reference
.external}.

------------------------------------------------------------------------

\|void\| **unregister_composition_layer_provider**(extension:
:ref:\`OpenXRExtensionWrapper\<class_OpenXRExtensionWrapper\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_unregister_composition_layer_provider\>\`

Unregisters the given extension as a composition layer provider.

**Note:** This cannot be called while the OpenXR session is still
running.

------------------------------------------------------------------------

\|void\| **unregister_frame_info_extension**(extension:
:ref:\`OpenXRExtensionWrapper\<class_OpenXRExtensionWrapper\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_unregister_frame_info_extension\>\`

Unregisters the given extension as modifying frame info.

**Note:** This cannot be called while the OpenXR session is still
running.

------------------------------------------------------------------------

\|void\| **unregister_projection_views_extension**(extension:
:ref:\`OpenXRExtensionWrapper\<class_OpenXRExtensionWrapper\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_unregister_projection_views_extension\>\`

Unregisters the given extension as a provider of additional data
structures to projections views.

**Note:** This cannot be called while the OpenXR session is still
running.

------------------------------------------------------------------------

\|void\| **update_main_swapchain_size**()
:ref:\`🔗\<class_OpenXRAPIExtension_method_update_main_swapchain_size\>\`

Request the recommended resolution from the OpenXR runtime and update
the main swapchain size if it has changed.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **xr_result**(result:
:ref:\`int\<class_int\>\`, format: :ref:\`String\<class_String\>\`,
args: :ref:\`Array\<class_Array\>\`)
:ref:\`🔗\<class_OpenXRAPIExtension_method_xr_result\>\`

Returns `true`{.docutils .literal} if the provided
[XrResult](https://registry.khronos.org/OpenXR/specs/1.0/man/html/XrResult.html){.reference
.external} (cast to an integer) is successful. Otherwise returns
`false`{.docutils .literal} and prints the
[XrResult](https://registry.khronos.org/OpenXR/specs/1.0/man/html/XrResult.html){.reference
.external} converted to a string, with the specified additional
information.
:::
::::::::
:::::::::
