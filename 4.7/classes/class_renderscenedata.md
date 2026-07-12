github_url
:   hide

# RenderSceneData {#class_RenderSceneData}

**Inherits:** [Object](#class_Object)

**Inherited By:** [RenderSceneDataExtension](#class_RenderSceneDataExtension), [RenderSceneDataRD](#class_RenderSceneDataRD)

Abstract render data object, holds scene data related to rendering a single frame of a viewport.

## Description

Abstract scene data object, exists for the duration of rendering a single viewport. See also [RenderSceneDataRD](#class_RenderSceneDataRD), [RenderData](#class_RenderData), and [RenderDataRD](#class_RenderDataRD).

\*\*Note:\*\* This is an internal rendering server object. Do not instantiate this class from a script.

## Methods

------------------------------------------------------------------------

## Method Descriptions

::: {#class_RenderSceneData_method_get_cam_projection}
:::

[Projection](#class_Projection) **get_cam_projection**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RenderSceneData_method_get_cam_projection)

Returns the camera projection used to render this frame.

\*\*Note:\*\* If more than one view is rendered, this will return a combined projection.

------------------------------------------------------------------------

::: {#class_RenderSceneData_method_get_cam_transform}
:::

[Transform3D](#class_Transform3D) **get_cam_transform**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RenderSceneData_method_get_cam_transform)

Returns the camera transform used to render this frame.

\*\*Note:\*\* If more than one view is rendered, this will return a centered transform.

------------------------------------------------------------------------

::: {#class_RenderSceneData_method_get_uniform_buffer}
:::

[RID](#class_RID) **get_uniform_buffer**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RenderSceneData_method_get_uniform_buffer)

Return the [RID](#class_RID) of the uniform buffer containing the scene data as a UBO.

------------------------------------------------------------------------

::: {#class_RenderSceneData_method_get_view_count}
:::

[int](#class_int) **get_view_count**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RenderSceneData_method_get_view_count)

Returns the number of views being rendered.

------------------------------------------------------------------------

::: {#class_RenderSceneData_method_get_view_eye_offset}
:::

[Vector3](#class_Vector3) **get_view_eye_offset**(view: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RenderSceneData_method_get_view_eye_offset)

Returns the eye offset per view used to render this frame. This is the offset between our camera transform and the eye transform.

------------------------------------------------------------------------

::: {#class_RenderSceneData_method_get_view_projection}
:::

[Projection](#class_Projection) **get_view_projection**(view: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_RenderSceneData_method_get_view_projection)

Returns the view projection per view used to render this frame.

\*\*Note:\*\* If a single view is rendered, this returns the camera projection. If more than one view is rendered, this will return a projection for the given view including the eye offset.
