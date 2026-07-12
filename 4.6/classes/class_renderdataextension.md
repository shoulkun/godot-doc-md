::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#renderdataextension .section}
[]{#class-renderdataextension}

# RenderDataExtension

**Inherits:** :ref:\`RenderData\<class_RenderData\>\` **\<**
:ref:\`Object\<class_Object\>\`

This class allows for a RenderData implementation to be made in
GDExtension.

::: {#description .classref-introduction-group .section}
## Description

This class allows for a RenderData implementation to be made in
GDExtension.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`RID\<class_RID\>\`                                 :ref:\`_get_camera_attributes\<class_RenderDataExtension_private_method__get_camera_attributes\>\`() \|virtual\| \|const\|
  :ref:\`RID\<class_RID\>\`                                 :ref:\`_get_environment\<class_RenderDataExtension_private_method__get_environment\>\`() \|virtual\| \|const\|
  :ref:\`RenderSceneBuffers\<class_RenderSceneBuffers\>\`   :ref:\`_get_render_scene_buffers\<class_RenderDataExtension_private_method__get_render_scene_buffers\>\`() \|virtual\| \|const\|
  :ref:\`RenderSceneData\<class_RenderSceneData\>\`         :ref:\`_get_render_scene_data\<class_RenderDataExtension_private_method__get_render_scene_data\>\`() \|virtual\| \|const\|
  --------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`RID\<class_RID\>\` **_get_camera_attributes**() \|virtual\|
\|const\|
:ref:\`🔗\<class_RenderDataExtension_private_method__get_camera_attributes\>\`

Implement this in GDExtension to return the :ref:\`RID\<class_RID\>\`
for the implementation\'s camera attributes object.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **_get_environment**() \|virtual\| \|const\|
:ref:\`🔗\<class_RenderDataExtension_private_method__get_environment\>\`

Implement this in GDExtension to return the :ref:\`RID\<class_RID\>\` of
the implementation\'s environment object.

------------------------------------------------------------------------

:ref:\`RenderSceneBuffers\<class_RenderSceneBuffers\>\`
**_get_render_scene_buffers**() \|virtual\| \|const\|
:ref:\`🔗\<class_RenderDataExtension_private_method__get_render_scene_buffers\>\`

Implement this in GDExtension to return the implementation\'s
:ref:\`RenderSceneBuffers\<class_RenderSceneBuffers\>\` object.

------------------------------------------------------------------------

:ref:\`RenderSceneData\<class_RenderSceneData\>\`
**_get_render_scene_data**() \|virtual\| \|const\|
:ref:\`🔗\<class_RenderDataExtension_private_method__get_render_scene_data\>\`

Implement this in GDExtension to return the implementation\'s
:ref:\`RenderSceneDataExtension\<class_RenderSceneDataExtension\>\`
object.
:::
::::::
:::::::
