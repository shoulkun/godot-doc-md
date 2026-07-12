::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#camera3d .section}
[]{#class-camera3d}

# Camera3D

**Inherits:** :ref:\`Node3D\<class_Node3D\>\` **\<**
:ref:\`Node\<class_Node\>\` **\<** :ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`XRCamera3D\<class_XRCamera3D\>\`

Camera node, displays from a point of view.

::: {#description .classref-introduction-group .section}
## Description

**Camera3D** is a special node that displays what is visible from its
current location. Cameras register themselves in the nearest
:ref:\`Viewport\<class_Viewport\>\` node (when ascending the tree). Only
one camera can be active per viewport. If no viewport is available
ascending the tree, the camera will register in the global viewport. In
other words, a camera just provides 3D display capabilities to a
:ref:\`Viewport\<class_Viewport\>\`, and, without one, a scene
registered in that :ref:\`Viewport\<class_Viewport\>\` (or higher
viewports) can\'t be displayed.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [Third Person Shooter (TPS)
  Demo](https://godotengine.org/asset-library/asset/2710){.reference
  .external}
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------------------------------------- ----------------------------------------------------------------------- -------------------------------------
  :ref:\`CameraAttributes\<class_CameraAttributes\>\`         :ref:\`attributes\<class_Camera3D_property_attributes\>\`                
  :ref:\`Compositor\<class_Compositor\>\`                     :ref:\`compositor\<class_Camera3D_property_compositor\>\`                
  :ref:\`int\<class_int\>\`                                   :ref:\`cull_mask\<class_Camera3D_property_cull_mask\>\`                 `1048575`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                                 :ref:\`current\<class_Camera3D_property_current\>\`                     `false`{.docutils .literal}
  :ref:\`DopplerTracking\<enum_Camera3D_DopplerTracking\>\`   :ref:\`doppler_tracking\<class_Camera3D_property_doppler_tracking\>\`   `0`{.docutils .literal}
  :ref:\`Environment\<class_Environment\>\`                   :ref:\`environment\<class_Camera3D_property_environment\>\`              
  :ref:\`float\<class_float\>\`                               :ref:\`far\<class_Camera3D_property_far\>\`                             `4000.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                               :ref:\`fov\<class_Camera3D_property_fov\>\`                             `75.0`{.docutils .literal}
  :ref:\`Vector2\<class_Vector2\>\`                           :ref:\`frustum_offset\<class_Camera3D_property_frustum_offset\>\`       `Vector2(0, 0)`{.docutils .literal}
  :ref:\`float\<class_float\>\`                               :ref:\`h_offset\<class_Camera3D_property_h_offset\>\`                   `0.0`{.docutils .literal}
  :ref:\`KeepAspect\<enum_Camera3D_KeepAspect\>\`             :ref:\`keep_aspect\<class_Camera3D_property_keep_aspect\>\`             `1`{.docutils .literal}
  :ref:\`float\<class_float\>\`                               :ref:\`near\<class_Camera3D_property_near\>\`                           `0.05`{.docutils .literal}
  :ref:\`ProjectionType\<enum_Camera3D_ProjectionType\>\`     :ref:\`projection\<class_Camera3D_property_projection\>\`               `0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                               :ref:\`size\<class_Camera3D_property_size\>\`                           `1.0`{.docutils .literal}
  :ref:\`float\<class_float\>\`                               :ref:\`v_offset\<class_Camera3D_property_v_offset\>\`                   `0.0`{.docutils .literal}
  ----------------------------------------------------------- ----------------------------------------------------------------------- -------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ---------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                         :ref:\`clear_current\<class_Camera3D_method_clear_current\>\`(enable_next: :ref:\`bool\<class_bool\>\` = true)
  :ref:\`Projection\<class_Projection\>\`                          :ref:\`get_camera_projection\<class_Camera3D_method_get_camera_projection\>\`() \|const\|
  :ref:\`RID\<class_RID\>\`                                        :ref:\`get_camera_rid\<class_Camera3D_method_get_camera_rid\>\`() \|const\|
  :ref:\`Transform3D\<class_Transform3D\>\`                        :ref:\`get_camera_transform\<class_Camera3D_method_get_camera_transform\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                      :ref:\`get_cull_mask_value\<class_Camera3D_method_get_cull_mask_value\>\`(layer_number: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`Array\<class_Array\>\`\[:ref:\`Plane\<class_Plane\>\`\]   :ref:\`get_frustum\<class_Camera3D_method_get_frustum\>\`() \|const\|
  :ref:\`RID\<class_RID\>\`                                        :ref:\`get_pyramid_shape_rid\<class_Camera3D_method_get_pyramid_shape_rid\>\`()
  :ref:\`bool\<class_bool\>\`                                      :ref:\`is_position_behind\<class_Camera3D_method_is_position_behind\>\`(world_point: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                                      :ref:\`is_position_in_frustum\<class_Camera3D_method_is_position_in_frustum\>\`(world_point: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  \|void\|                                                         :ref:\`make_current\<class_Camera3D_method_make_current\>\`()
  :ref:\`Vector3\<class_Vector3\>\`                                :ref:\`project_local_ray_normal\<class_Camera3D_method_project_local_ray_normal\>\`(screen_point: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                                :ref:\`project_position\<class_Camera3D_method_project_position\>\`(screen_point: :ref:\`Vector2\<class_Vector2\>\`, z_depth: :ref:\`float\<class_float\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                                :ref:\`project_ray_normal\<class_Camera3D_method_project_ray_normal\>\`(screen_point: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  :ref:\`Vector3\<class_Vector3\>\`                                :ref:\`project_ray_origin\<class_Camera3D_method_project_ray_origin\>\`(screen_point: :ref:\`Vector2\<class_Vector2\>\`) \|const\|
  \|void\|                                                         :ref:\`set_cull_mask_value\<class_Camera3D_method_set_cull_mask_value\>\`(layer_number: :ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
  \|void\|                                                         :ref:\`set_frustum\<class_Camera3D_method_set_frustum\>\`(size: :ref:\`float\<class_float\>\`, offset: :ref:\`Vector2\<class_Vector2\>\`, z_near: :ref:\`float\<class_float\>\`, z_far: :ref:\`float\<class_float\>\`)
  \|void\|                                                         :ref:\`set_orthogonal\<class_Camera3D_method_set_orthogonal\>\`(size: :ref:\`float\<class_float\>\`, z_near: :ref:\`float\<class_float\>\`, z_far: :ref:\`float\<class_float\>\`)
  \|void\|                                                         :ref:\`set_perspective\<class_Camera3D_method_set_perspective\>\`(fov: :ref:\`float\<class_float\>\`, z_near: :ref:\`float\<class_float\>\`, z_far: :ref:\`float\<class_float\>\`)
  :ref:\`Vector2\<class_Vector2\>\`                                :ref:\`unproject_position\<class_Camera3D_method_unproject_position\>\`(world_point: :ref:\`Vector3\<class_Vector3\>\`) \|const\|
  ---------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ProjectionType**: :ref:\`🔗\<enum_Camera3D_ProjectionType\>\`

:ref:\`ProjectionType\<enum_Camera3D_ProjectionType\>\`
**PROJECTION_PERSPECTIVE** = `0`{.docutils .literal}

Perspective projection. Objects on the screen becomes smaller when they
are far away.

:ref:\`ProjectionType\<enum_Camera3D_ProjectionType\>\`
**PROJECTION_ORTHOGONAL** = `1`{.docutils .literal}

Orthogonal projection, also known as orthographic projection. Objects
remain the same size on the screen no matter how far away they are.

:ref:\`ProjectionType\<enum_Camera3D_ProjectionType\>\`
**PROJECTION_FRUSTUM** = `2`{.docutils .literal}

Frustum projection. This mode allows adjusting
:ref:\`frustum_offset\<class_Camera3D_property_frustum_offset\>\` to
create \"tilted frustum\" effects.

------------------------------------------------------------------------

enum **KeepAspect**: :ref:\`🔗\<enum_Camera3D_KeepAspect\>\`

:ref:\`KeepAspect\<enum_Camera3D_KeepAspect\>\` **KEEP_WIDTH** =
`0`{.docutils .literal}

Preserves the horizontal aspect ratio; also known as Vert- scaling. This
is usually the best option for projects running in portrait mode, as
taller aspect ratios will benefit from a wider vertical FOV.

:ref:\`KeepAspect\<enum_Camera3D_KeepAspect\>\` **KEEP_HEIGHT** =
`1`{.docutils .literal}

Preserves the vertical aspect ratio; also known as Hor+ scaling. This is
usually the best option for projects running in landscape mode, as wider
aspect ratios will automatically benefit from a wider horizontal FOV.

------------------------------------------------------------------------

enum **DopplerTracking**: :ref:\`🔗\<enum_Camera3D_DopplerTracking\>\`

:ref:\`DopplerTracking\<enum_Camera3D_DopplerTracking\>\`
**DOPPLER_TRACKING_DISABLED** = `0`{.docutils .literal}

Disables [Doppler
effect](https://en.wikipedia.org/wiki/Doppler_effect){.reference
.external} simulation (default).

:ref:\`DopplerTracking\<enum_Camera3D_DopplerTracking\>\`
**DOPPLER_TRACKING_IDLE_STEP** = `1`{.docutils .literal}

Simulate [Doppler
effect](https://en.wikipedia.org/wiki/Doppler_effect){.reference
.external} by tracking positions of objects that are changed in
`_process`{.docutils .literal}. Changes in the relative velocity of this
camera compared to those objects affect how audio is perceived (changing
the audio\'s
:ref:\`AudioStreamPlayer3D.pitch_scale\<class_AudioStreamPlayer3D_property_pitch_scale\>\`).

:ref:\`DopplerTracking\<enum_Camera3D_DopplerTracking\>\`
**DOPPLER_TRACKING_PHYSICS_STEP** = `2`{.docutils .literal}

Simulate [Doppler
effect](https://en.wikipedia.org/wiki/Doppler_effect){.reference
.external} by tracking positions of objects that are changed in
`_physics_process`{.docutils .literal}. Changes in the relative velocity
of this camera compared to those objects affect how audio is perceived
(changing the audio\'s
:ref:\`AudioStreamPlayer3D.pitch_scale\<class_AudioStreamPlayer3D_property_pitch_scale\>\`).
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`CameraAttributes\<class_CameraAttributes\>\` **attributes**
:ref:\`🔗\<class_Camera3D_property_attributes\>\`

- \|void\| **set_attributes**(value:
  :ref:\`CameraAttributes\<class_CameraAttributes\>\`)
- :ref:\`CameraAttributes\<class_CameraAttributes\>\`
  **get_attributes**()

The :ref:\`CameraAttributes\<class_CameraAttributes\>\` to use for this
camera.

------------------------------------------------------------------------

:ref:\`Compositor\<class_Compositor\>\` **compositor**
:ref:\`🔗\<class_Camera3D_property_compositor\>\`

- \|void\| **set_compositor**(value:
  :ref:\`Compositor\<class_Compositor\>\`)
- :ref:\`Compositor\<class_Compositor\>\` **get_compositor**()

The :ref:\`Compositor\<class_Compositor\>\` to use for this camera.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **cull_mask** = `1048575`{.docutils .literal}
:ref:\`🔗\<class_Camera3D_property_cull_mask\>\`

- \|void\| **set_cull_mask**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_cull_mask**()

The culling mask that describes which
:ref:\`VisualInstance3D.layers\<class_VisualInstance3D_property_layers\>\`
are rendered by this camera. By default, all 20 user-visible layers are
rendered.

**Note:** Since the
:ref:\`cull_mask\<class_Camera3D_property_cull_mask\>\` allows for 32
layers to be stored in total, there are an additional 12 layers that are
only used internally by the engine and aren\'t exposed in the editor.
Setting :ref:\`cull_mask\<class_Camera3D_property_cull_mask\>\` using a
script allows you to toggle those reserved layers, which can be useful
for editor plugins.

To adjust :ref:\`cull_mask\<class_Camera3D_property_cull_mask\>\` more
easily using a script, use
:ref:\`get_cull_mask_value()\<class_Camera3D_method_get_cull_mask_value\>\`
and
:ref:\`set_cull_mask_value()\<class_Camera3D_method_set_cull_mask_value\>\`.

**Note:** :ref:\`VoxelGI\<class_VoxelGI\>\`, SDFGI and
:ref:\`LightmapGI\<class_LightmapGI\>\` will always take all layers into
account to determine what contributes to global illumination. If this is
an issue, set
:ref:\`GeometryInstance3D.gi_mode\<class_GeometryInstance3D_property_gi_mode\>\`
to
:ref:\`GeometryInstance3D.GI_MODE_DISABLED\<class_GeometryInstance3D_constant_GI_MODE_DISABLED\>\`
for meshes and
:ref:\`Light3D.light_bake_mode\<class_Light3D_property_light_bake_mode\>\`
to
:ref:\`Light3D.BAKE_DISABLED\<class_Light3D_constant_BAKE_DISABLED\>\`
for lights to exclude them from global illumination.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **current** = `false`{.docutils .literal}
:ref:\`🔗\<class_Camera3D_property_current\>\`

- \|void\| **set_current**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_current**()

If `true`{.docutils .literal}, the ancestor
:ref:\`Viewport\<class_Viewport\>\` is currently using this camera.

If multiple cameras are in the scene, one will always be made current.
For example, if two **Camera3D** nodes are present in the scene and only
one is current, setting one camera\'s
:ref:\`current\<class_Camera3D_property_current\>\` to `false`{.docutils
.literal} will cause the other camera to be made current.

------------------------------------------------------------------------

:ref:\`DopplerTracking\<enum_Camera3D_DopplerTracking\>\`
**doppler_tracking** = `0`{.docutils .literal}
:ref:\`🔗\<class_Camera3D_property_doppler_tracking\>\`

- \|void\| **set_doppler_tracking**(value:
  :ref:\`DopplerTracking\<enum_Camera3D_DopplerTracking\>\`)
- :ref:\`DopplerTracking\<enum_Camera3D_DopplerTracking\>\`
  **get_doppler_tracking**()

If not
:ref:\`DOPPLER_TRACKING_DISABLED\<class_Camera3D_constant_DOPPLER_TRACKING_DISABLED\>\`,
this camera will simulate the [Doppler
effect](https://en.wikipedia.org/wiki/Doppler_effect){.reference
.external} for objects changed in particular `_process`{.docutils
.literal} methods.

**Note:** The Doppler effect will only be heard on
:ref:\`AudioStreamPlayer3D\<class_AudioStreamPlayer3D\>\`s if
:ref:\`AudioStreamPlayer3D.doppler_tracking\<class_AudioStreamPlayer3D_property_doppler_tracking\>\`
is not set to
:ref:\`AudioStreamPlayer3D.DOPPLER_TRACKING_DISABLED\<class_AudioStreamPlayer3D_constant_DOPPLER_TRACKING_DISABLED\>\`.

------------------------------------------------------------------------

:ref:\`Environment\<class_Environment\>\` **environment**
:ref:\`🔗\<class_Camera3D_property_environment\>\`

- \|void\| **set_environment**(value:
  :ref:\`Environment\<class_Environment\>\`)
- :ref:\`Environment\<class_Environment\>\` **get_environment**()

The :ref:\`Environment\<class_Environment\>\` to use for this camera.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **far** = `4000.0`{.docutils .literal}
:ref:\`🔗\<class_Camera3D_property_far\>\`

- \|void\| **set_far**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_far**()

The distance to the far culling boundary for this camera relative to its
local Z axis. Higher values allow the camera to see further away, while
decreasing :ref:\`far\<class_Camera3D_property_far\>\` can improve
performance if it results in objects being partially or fully culled.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **fov** = `75.0`{.docutils .literal}
:ref:\`🔗\<class_Camera3D_property_fov\>\`

- \|void\| **set_fov**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_fov**()

The camera\'s field of view angle (in degrees). Only applicable in
perspective mode. Since
:ref:\`keep_aspect\<class_Camera3D_property_keep_aspect\>\` locks one
axis, :ref:\`fov\<class_Camera3D_property_fov\>\` sets the other axis\'
field of view angle.

For reference, the default vertical field of view value
(`75.0`{.docutils .literal}) is equivalent to a horizontal FOV of:

- \~91.31 degrees in a 4:3 viewport
- \~101.67 degrees in a 16:10 viewport
- \~107.51 degrees in a 16:9 viewport
- \~121.63 degrees in a 21:9 viewport

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **frustum_offset** =
`Vector2(0, 0)`{.docutils .literal}
:ref:\`🔗\<class_Camera3D_property_frustum_offset\>\`

- \|void\| **set_frustum_offset**(value:
  :ref:\`Vector2\<class_Vector2\>\`)
- :ref:\`Vector2\<class_Vector2\>\` **get_frustum_offset**()

The camera\'s frustum offset. This can be changed from the default to
create \"tilted frustum\" effects such as
[Y-shearing](https://zdoom.org/wiki/Y-shearing){.reference .external}.

**Note:** Only effective if
:ref:\`projection\<class_Camera3D_property_projection\>\` is
:ref:\`PROJECTION_FRUSTUM\<class_Camera3D_constant_PROJECTION_FRUSTUM\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **h_offset** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_Camera3D_property_h_offset\>\`

- \|void\| **set_h_offset**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_h_offset**()

The horizontal (X) offset of the camera viewport.

------------------------------------------------------------------------

:ref:\`KeepAspect\<enum_Camera3D_KeepAspect\>\` **keep_aspect** =
`1`{.docutils .literal}
:ref:\`🔗\<class_Camera3D_property_keep_aspect\>\`

- \|void\| **set_keep_aspect_mode**(value:
  :ref:\`KeepAspect\<enum_Camera3D_KeepAspect\>\`)
- :ref:\`KeepAspect\<enum_Camera3D_KeepAspect\>\`
  **get_keep_aspect_mode**()

The axis to lock during
:ref:\`fov\<class_Camera3D_property_fov\>\`/:ref:\`size\<class_Camera3D_property_size\>\`
adjustments. Can be either
:ref:\`KEEP_WIDTH\<class_Camera3D_constant_KEEP_WIDTH\>\` or
:ref:\`KEEP_HEIGHT\<class_Camera3D_constant_KEEP_HEIGHT\>\`.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **near** = `0.05`{.docutils .literal}
:ref:\`🔗\<class_Camera3D_property_near\>\`

- \|void\| **set_near**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_near**()

The distance to the near culling boundary for this camera relative to
its local Z axis. Lower values allow the camera to see objects more up
close to its origin, at the cost of lower precision across the *entire*
range. Values lower than the default can lead to increased Z-fighting.

------------------------------------------------------------------------

:ref:\`ProjectionType\<enum_Camera3D_ProjectionType\>\` **projection** =
`0`{.docutils .literal}
:ref:\`🔗\<class_Camera3D_property_projection\>\`

- \|void\| **set_projection**(value:
  :ref:\`ProjectionType\<enum_Camera3D_ProjectionType\>\`)
- :ref:\`ProjectionType\<enum_Camera3D_ProjectionType\>\`
  **get_projection**()

The camera\'s projection mode. In
:ref:\`PROJECTION_PERSPECTIVE\<class_Camera3D_constant_PROJECTION_PERSPECTIVE\>\`
mode, objects\' Z distance from the camera\'s local space scales their
perceived size.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **size** = `1.0`{.docutils .literal}
:ref:\`🔗\<class_Camera3D_property_size\>\`

- \|void\| **set_size**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_size**()

The camera\'s size in meters measured as the diameter of the width or
height, depending on
:ref:\`keep_aspect\<class_Camera3D_property_keep_aspect\>\`. Only
applicable in orthogonal and frustum modes.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **v_offset** = `0.0`{.docutils .literal}
:ref:\`🔗\<class_Camera3D_property_v_offset\>\`

- \|void\| **set_v_offset**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_v_offset**()

The vertical (Y) offset of the camera viewport.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **clear_current**(enable_next: :ref:\`bool\<class_bool\>\` =
true) :ref:\`🔗\<class_Camera3D_method_clear_current\>\`

If this is the current camera, remove it from being current. If
`enable_next`{.docutils .literal} is `true`{.docutils .literal}, request
to make the next camera current, if any.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\` **get_camera_projection**()
\|const\| :ref:\`🔗\<class_Camera3D_method_get_camera_projection\>\`

Returns the projection matrix that this camera uses to render to its
associated viewport. The camera must be part of the scene tree to
function.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_camera_rid**() \|const\|
:ref:\`🔗\<class_Camera3D_method_get_camera_rid\>\`

Returns the camera\'s RID from the
:ref:\`RenderingServer\<class_RenderingServer\>\`.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\` **get_camera_transform**()
\|const\| :ref:\`🔗\<class_Camera3D_method_get_camera_transform\>\`

Returns the transform of the camera plus the vertical
(:ref:\`v_offset\<class_Camera3D_property_v_offset\>\`) and horizontal
(:ref:\`h_offset\<class_Camera3D_property_h_offset\>\`) offsets; and any
other adjustments made to the position and orientation of the camera by
subclassed cameras such as :ref:\`XRCamera3D\<class_XRCamera3D\>\`.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **get_cull_mask_value**(layer_number:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_Camera3D_method_get_cull_mask_value\>\`

Returns whether or not the specified layer of the
:ref:\`cull_mask\<class_Camera3D_property_cull_mask\>\` is enabled,
given a `layer_number`{.docutils .literal} between 1 and 20.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`Plane\<class_Plane\>\`\]
**get_frustum**() \|const\|
:ref:\`🔗\<class_Camera3D_method_get_frustum\>\`

Returns the camera\'s frustum planes in world space units as an array of
:ref:\`Plane\<class_Plane\>\`s in the following order: near, far, left,
top, right, bottom. Not to be confused with
:ref:\`frustum_offset\<class_Camera3D_property_frustum_offset\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_pyramid_shape_rid**()
:ref:\`🔗\<class_Camera3D_method_get_pyramid_shape_rid\>\`

Returns the RID of a pyramid shape encompassing the camera\'s view
frustum, ignoring the camera\'s near plane. The tip of the pyramid
represents the position of the camera.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_position_behind**(world_point:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Camera3D_method_is_position_behind\>\`

Returns `true`{.docutils .literal} if the given position is behind the
camera (the blue part of the linked diagram). [See this
diagram](https://raw.githubusercontent.com/godotengine/godot-docs/master/img/camera3d_position_frustum.png){.reference
.external} for an overview of position query methods.

**Note:** A position which returns `false`{.docutils .literal} may still
be outside the camera\'s field of view.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_position_in_frustum**(world_point:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Camera3D_method_is_position_in_frustum\>\`

Returns `true`{.docutils .literal} if the given position is inside the
camera\'s frustum (the green part of the linked diagram). [See this
diagram](https://raw.githubusercontent.com/godotengine/godot-docs/master/img/camera3d_position_frustum.png){.reference
.external} for an overview of position query methods.

------------------------------------------------------------------------

\|void\| **make_current**()
:ref:\`🔗\<class_Camera3D_method_make_current\>\`

Makes this camera the current camera for the
:ref:\`Viewport\<class_Viewport\>\` (see class description). If the
camera node is outside the scene tree, it will attempt to become current
once it\'s added.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\`
**project_local_ray_normal**(screen_point:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Camera3D_method_project_local_ray_normal\>\`

Returns a normal vector from the screen point location directed along
the camera. Orthogonal cameras are normalized. Perspective cameras
account for perspective, screen width/height, etc.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **project_position**(screen_point:
:ref:\`Vector2\<class_Vector2\>\`, z_depth:
:ref:\`float\<class_float\>\`) \|const\|
:ref:\`🔗\<class_Camera3D_method_project_position\>\`

Returns the 3D point in world space that maps to the given 2D coordinate
in the :ref:\`Viewport\<class_Viewport\>\` rectangle on a plane that is
the given `z_depth`{.docutils .literal} distance into the scene away
from the camera.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **project_ray_normal**(screen_point:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Camera3D_method_project_ray_normal\>\`

Returns a normal vector in world space, that is the result of projecting
a point on the :ref:\`Viewport\<class_Viewport\>\` rectangle by the
inverse camera projection. This is useful for casting rays in the form
of (origin, normal) for object intersection or picking.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **project_ray_origin**(screen_point:
:ref:\`Vector2\<class_Vector2\>\`) \|const\|
:ref:\`🔗\<class_Camera3D_method_project_ray_origin\>\`

Returns a 3D position in world space, that is the result of projecting a
point on the :ref:\`Viewport\<class_Viewport\>\` rectangle by the
inverse camera projection. This is useful for casting rays in the form
of (origin, normal) for object intersection or picking.

------------------------------------------------------------------------

\|void\| **set_cull_mask_value**(layer_number:
:ref:\`int\<class_int\>\`, value: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_Camera3D_method_set_cull_mask_value\>\`

Based on `value`{.docutils .literal}, enables or disables the specified
layer in the :ref:\`cull_mask\<class_Camera3D_property_cull_mask\>\`,
given a `layer_number`{.docutils .literal} between 1 and 20.

------------------------------------------------------------------------

\|void\| **set_frustum**(size: :ref:\`float\<class_float\>\`, offset:
:ref:\`Vector2\<class_Vector2\>\`, z_near:
:ref:\`float\<class_float\>\`, z_far: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Camera3D_method_set_frustum\>\`

Sets the camera projection to frustum mode (see
:ref:\`PROJECTION_FRUSTUM\<class_Camera3D_constant_PROJECTION_FRUSTUM\>\`),
by specifying a `size`{.docutils .literal}, an `offset`{.docutils
.literal}, and the `z_near`{.docutils .literal} and `z_far`{.docutils
.literal} clip planes in world space units. See also
:ref:\`frustum_offset\<class_Camera3D_property_frustum_offset\>\`.

------------------------------------------------------------------------

\|void\| **set_orthogonal**(size: :ref:\`float\<class_float\>\`, z_near:
:ref:\`float\<class_float\>\`, z_far: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Camera3D_method_set_orthogonal\>\`

Sets the camera projection to orthogonal mode (see
:ref:\`PROJECTION_ORTHOGONAL\<class_Camera3D_constant_PROJECTION_ORTHOGONAL\>\`),
by specifying a `size`{.docutils .literal}, and the `z_near`{.docutils
.literal} and `z_far`{.docutils .literal} clip planes in world space
units.

As a hint, 3D games that look 2D often use this projection, with
`size`{.docutils .literal} specified in pixels.

------------------------------------------------------------------------

\|void\| **set_perspective**(fov: :ref:\`float\<class_float\>\`, z_near:
:ref:\`float\<class_float\>\`, z_far: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_Camera3D_method_set_perspective\>\`

Sets the camera projection to perspective mode (see
:ref:\`PROJECTION_PERSPECTIVE\<class_Camera3D_constant_PROJECTION_PERSPECTIVE\>\`),
by specifying a `fov`{.docutils .literal} (field of view) angle in
degrees, and the `z_near`{.docutils .literal} and `z_far`{.docutils
.literal} clip planes in world space units.

------------------------------------------------------------------------

:ref:\`Vector2\<class_Vector2\>\` **unproject_position**(world_point:
:ref:\`Vector3\<class_Vector3\>\`) \|const\|
:ref:\`🔗\<class_Camera3D_method_unproject_position\>\`

Returns the 2D coordinate in the :ref:\`Viewport\<class_Viewport\>\`
rectangle that maps to the given 3D point in world space.

**Note:** When using this to position GUI elements over a 3D viewport,
use
:ref:\`is_position_behind()\<class_Camera3D_method_is_position_behind\>\`
to prevent them from appearing if the 3D point is behind the camera:

``` literal-block

# This code block is part of a script that inherits from Node3D.
# `control` is a reference to a node inheriting from Control.
control.visible = not get_viewport().get_camera_3d().is_position_behind(global_transform.origin)
control.position = get_viewport().get_camera_3d().unproject_position(global_transform.origin)
```
:::
::::::::::
:::::::::::
