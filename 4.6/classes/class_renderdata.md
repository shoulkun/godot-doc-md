::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#renderdata .section}
[]{#class-renderdata}

# RenderData

**Inherits:** :ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`RenderDataExtension\<class_RenderDataExtension\>\`,
:ref:\`RenderDataRD\<class_RenderDataRD\>\`

Abstract render data object, holds frame data related to rendering a
single frame of a viewport.

::: {#description .classref-introduction-group .section}
## Description

Abstract render data object, exists for the duration of rendering a
single viewport. See also :ref:\`RenderDataRD\<class_RenderDataRD\>\`,
:ref:\`RenderSceneData\<class_RenderSceneData\>\`, and
:ref:\`RenderSceneDataRD\<class_RenderSceneDataRD\>\`.

**Note:** This is an internal rendering server object. Do not
instantiate this class from a script.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- ---------------------------------------------------------------------------------------------------
  :ref:\`RID\<class_RID\>\`                                 :ref:\`get_camera_attributes\<class_RenderData_method_get_camera_attributes\>\`() \|const\|
  :ref:\`RID\<class_RID\>\`                                 :ref:\`get_environment\<class_RenderData_method_get_environment\>\`() \|const\|
  :ref:\`RenderSceneBuffers\<class_RenderSceneBuffers\>\`   :ref:\`get_render_scene_buffers\<class_RenderData_method_get_render_scene_buffers\>\`() \|const\|
  :ref:\`RenderSceneData\<class_RenderSceneData\>\`         :ref:\`get_render_scene_data\<class_RenderData_method_get_render_scene_data\>\`() \|const\|
  --------------------------------------------------------- ---------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`RID\<class_RID\>\` **get_camera_attributes**() \|const\|
:ref:\`🔗\<class_RenderData_method_get_camera_attributes\>\`

Returns the :ref:\`RID\<class_RID\>\` of the camera attributes object in
the :ref:\`RenderingServer\<class_RenderingServer\>\` being used to
render this viewport.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **get_environment**() \|const\|
:ref:\`🔗\<class_RenderData_method_get_environment\>\`

Returns the :ref:\`RID\<class_RID\>\` of the environment object in the
:ref:\`RenderingServer\<class_RenderingServer\>\` being used to render
this viewport.

------------------------------------------------------------------------

:ref:\`RenderSceneBuffers\<class_RenderSceneBuffers\>\`
**get_render_scene_buffers**() \|const\|
:ref:\`🔗\<class_RenderData_method_get_render_scene_buffers\>\`

Returns the :ref:\`RenderSceneBuffers\<class_RenderSceneBuffers\>\`
object managing the scene buffers for rendering this viewport.

------------------------------------------------------------------------

:ref:\`RenderSceneData\<class_RenderSceneData\>\`
**get_render_scene_data**() \|const\|
:ref:\`🔗\<class_RenderData_method_get_render_scene_data\>\`

Returns the :ref:\`RenderSceneData\<class_RenderSceneData\>\` object
managing this frames scene data.
:::
::::::
:::::::
