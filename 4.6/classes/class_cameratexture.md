::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#cameratexture .section}
[]{#class-cameratexture}

# CameraTexture

**Inherits:** :ref:\`Texture2D\<class_Texture2D\>\` **\<**
:ref:\`Texture\<class_Texture\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Texture provided by a :ref:\`CameraFeed\<class_CameraFeed\>\`.

::: {#description .classref-introduction-group .section}
## Description

This texture gives access to the camera texture provided by a
:ref:\`CameraFeed\<class_CameraFeed\>\`.

**Note:** Many cameras supply YCbCr images which need to be converted in
a shader.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------------------------- ---------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                           :ref:\`camera_feed_id\<class_CameraTexture_property_camera_feed_id\>\`       `0`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                         :ref:\`camera_is_active\<class_CameraTexture_property_camera_is_active\>\`   `false`{.docutils .literal}
  :ref:\`bool\<class_bool\>\`                         resource_local_to_scene                                                      `false`{.docutils .literal} (overrides :ref:\`Resource\<class_Resource_property_resource_local_to_scene\>\`)
  :ref:\`FeedImage\<enum_CameraServer_FeedImage\>\`   :ref:\`which_feed\<class_CameraTexture_property_which_feed\>\`               `0`{.docutils .literal}
  --------------------------------------------------- ---------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **camera_feed_id** = `0`{.docutils .literal}
:ref:\`🔗\<class_CameraTexture_property_camera_feed_id\>\`

- \|void\| **set_camera_feed_id**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_camera_feed_id**()

The ID of the :ref:\`CameraFeed\<class_CameraFeed\>\` for which we want
to display the image.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **camera_is_active** = `false`{.docutils
.literal} :ref:\`🔗\<class_CameraTexture_property_camera_is_active\>\`

- \|void\| **set_camera_active**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **get_camera_active**()

Convenience property that gives access to the active property of the
:ref:\`CameraFeed\<class_CameraFeed\>\`.

------------------------------------------------------------------------

:ref:\`FeedImage\<enum_CameraServer_FeedImage\>\` **which_feed** =
`0`{.docutils .literal}
:ref:\`🔗\<class_CameraTexture_property_which_feed\>\`

- \|void\| **set_which_feed**(value:
  :ref:\`FeedImage\<enum_CameraServer_FeedImage\>\`)
- :ref:\`FeedImage\<enum_CameraServer_FeedImage\>\` **get_which_feed**()

Which image within the :ref:\`CameraFeed\<class_CameraFeed\>\` we want
access to, important if the camera image is split in a Y and CbCr
component.
:::
::::::
:::::::
