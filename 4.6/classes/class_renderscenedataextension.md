::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#renderscenedataextension .section}
[]{#class-renderscenedataextension}

# RenderSceneDataExtension

**Inherits:** :ref:\`RenderSceneData\<class_RenderSceneData\>\` **\<**
:ref:\`Object\<class_Object\>\`

This class allows for a RenderSceneData implementation to be made in
GDExtension.

::: {#description .classref-introduction-group .section}
## Description

This class allows for a RenderSceneData implementation to be made in
GDExtension.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Projection\<class_Projection\>\`     :ref:\`_get_cam_projection\<class_RenderSceneDataExtension_private_method__get_cam_projection\>\`() \|virtual\| \|const\|
  :ref:\`Transform3D\<class_Transform3D\>\`   :ref:\`_get_cam_transform\<class_RenderSceneDataExtension_private_method__get_cam_transform\>\`() \|virtual\| \|const\|
  :ref:\`RID\<class_RID\>\`                   :ref:\`_get_uniform_buffer\<class_RenderSceneDataExtension_private_method__get_uniform_buffer\>\`() \|virtual\| \|const\|
  :ref:\`int\<class_int\>\`                   :ref:\`_get_view_count\<class_RenderSceneDataExtension_private_method__get_view_count\>\`() \|virtual\| \|const\|
  :ref:\`Vector3\<class_Vector3\>\`           :ref:\`_get_view_eye_offset\<class_RenderSceneDataExtension_private_method__get_view_eye_offset\>\`(view: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  :ref:\`Projection\<class_Projection\>\`     :ref:\`_get_view_projection\<class_RenderSceneDataExtension_private_method__get_view_projection\>\`(view: :ref:\`int\<class_int\>\`) \|virtual\| \|const\|
  ------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Projection\<class_Projection\>\` **_get_cam_projection**()
\|virtual\| \|const\|
:ref:\`🔗\<class_RenderSceneDataExtension_private_method__get_cam_projection\>\`

Implement this in GDExtension to return the camera
:ref:\`Projection\<class_Projection\>\`.

------------------------------------------------------------------------

:ref:\`Transform3D\<class_Transform3D\>\` **_get_cam_transform**()
\|virtual\| \|const\|
:ref:\`🔗\<class_RenderSceneDataExtension_private_method__get_cam_transform\>\`

Implement this in GDExtension to return the camera
:ref:\`Transform3D\<class_Transform3D\>\`.

------------------------------------------------------------------------

:ref:\`RID\<class_RID\>\` **_get_uniform_buffer**() \|virtual\|
\|const\|
:ref:\`🔗\<class_RenderSceneDataExtension_private_method__get_uniform_buffer\>\`

Implement this in GDExtension to return the :ref:\`RID\<class_RID\>\` of
the uniform buffer containing the scene data as a UBO.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **_get_view_count**() \|virtual\| \|const\|
:ref:\`🔗\<class_RenderSceneDataExtension_private_method__get_view_count\>\`

Implement this in GDExtension to return the view count.

------------------------------------------------------------------------

:ref:\`Vector3\<class_Vector3\>\` **_get_view_eye_offset**(view:
:ref:\`int\<class_int\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_RenderSceneDataExtension_private_method__get_view_eye_offset\>\`

Implement this in GDExtension to return the eye offset for the given
`view`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`Projection\<class_Projection\>\` **_get_view_projection**(view:
:ref:\`int\<class_int\>\`) \|virtual\| \|const\|
:ref:\`🔗\<class_RenderSceneDataExtension_private_method__get_view_projection\>\`

Implement this in GDExtension to return the view
:ref:\`Projection\<class_Projection\>\` for the given `view`{.docutils
.literal}.
:::
::::::
:::::::
