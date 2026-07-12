::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#camerafeed .section}
[]{#class-camerafeed}

# CameraFeed

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A camera feed gives you access to a single physical camera attached to
your device.

::: {#description .classref-introduction-group .section}
## Description

A camera feed gives you access to a single physical camera attached to
your device. When enabled, Godot will start capturing frames from the
camera which can then be used. See also
:ref:\`CameraServer\<class_CameraServer\>\`.

**Note:** Many cameras will return YCbCr images which are split into two
textures and need to be combined in a shader. Godot does this
automatically for you if you set the environment to show the camera
image in the background.

**Note:** This class is currently only implemented on Linux, Android,
macOS, and iOS. On other platforms no **CameraFeed**s will be available.
To get a **CameraFeed** on iOS, the camera plugin from
[godot-ios-plugins](https://github.com/godotengine/godot-ios-plugins){.reference
.external} is required.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------- --------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                 :ref:\`feed_is_active\<class_CameraFeed_property_feed_is_active\>\`   `false`{.docutils .literal}
  :ref:\`Transform2D\<class_Transform2D\>\`   :ref:\`feed_transform\<class_CameraFeed_property_feed_transform\>\`   `Transform2D(1, 0, 0, `{.docutils .literal}[`-1,`{.docutils .literal}](.pre)` 0, 1)`{.docutils .literal}
  :ref:\`Array\<class_Array\>\`               :ref:\`formats\<class_CameraFeed_property_formats\>\`                 `[]`{.docutils .literal}
  ------------------------------------------- --------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                             :ref:\`_activate_feed\<class_CameraFeed_private_method__activate_feed\>\`() \|virtual\|
  \|void\|                                                :ref:\`_deactivate_feed\<class_CameraFeed_private_method__deactivate_feed\>\`() \|virtual\|
  :ref:\`FeedDataType\<enum_CameraFeed_FeedDataType\>\`   :ref:\`get_datatype\<class_CameraFeed_method_get_datatype\>\`() \|const\|
  :ref:\`int\<class_int\>\`                               :ref:\`get_id\<class_CameraFeed_method_get_id\>\`() \|const\|
  :ref:\`String\<class_String\>\`                         :ref:\`get_name\<class_CameraFeed_method_get_name\>\`() \|const\|
  :ref:\`FeedPosition\<enum_CameraFeed_FeedPosition\>\`   :ref:\`get_position\<class_CameraFeed_method_get_position\>\`() \|const\|
  :ref:\`int\<class_int\>\`                               :ref:\`get_texture_tex_id\<class_CameraFeed_method_get_texture_tex_id\>\`(feed_image_type: :ref:\`FeedImage\<enum_CameraServer_FeedImage\>\`)
  \|void\|                                                :ref:\`set_external\<class_CameraFeed_method_set_external\>\`(width: :ref:\`int\<class_int\>\`, height: :ref:\`int\<class_int\>\`)
  :ref:\`bool\<class_bool\>\`                             :ref:\`set_format\<class_CameraFeed_method_set_format\>\`(index: :ref:\`int\<class_int\>\`, parameters: :ref:\`Dictionary\<class_Dictionary\>\`)
  \|void\|                                                :ref:\`set_name\<class_CameraFeed_method_set_name\>\`(name: :ref:\`String\<class_String\>\`)
  \|void\|                                                :ref:\`set_position\<class_CameraFeed_method_set_position\>\`(position: :ref:\`FeedPosition\<enum_CameraFeed_FeedPosition\>\`)
  \|void\|                                                :ref:\`set_rgb_image\<class_CameraFeed_method_set_rgb_image\>\`(rgb_image: :ref:\`Image\<class_Image\>\`)
  \|void\|                                                :ref:\`set_ycbcr_image\<class_CameraFeed_method_set_ycbcr_image\>\`(ycbcr_image: :ref:\`Image\<class_Image\>\`)
  \|void\|                                                :ref:\`set_ycbcr_images\<class_CameraFeed_method_set_ycbcr_images\>\`(y_image: :ref:\`Image\<class_Image\>\`, cbcr_image: :ref:\`Image\<class_Image\>\`)
  ------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**format_changed**()
:ref:\`🔗\<class_CameraFeed_signal_format_changed\>\`

Emitted when the format has changed.

------------------------------------------------------------------------

**frame_changed**() :ref:\`🔗\<class_CameraFeed_signal_frame_changed\>\`

Emitted when a new frame is available.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **FeedDataType**: :ref:\`🔗\<enum_CameraFeed_FeedDataType\>\`

:ref:\`FeedDataType\<enum_CameraFeed_FeedDataType\>\` **FEED_NOIMAGE** =
`0`{.docutils .literal}

No image set for the feed.

:ref:\`FeedDataType\<enum_CameraFeed_FeedDataType\>\` **FEED_RGB** =
`1`{.docutils .literal}

Feed supplies RGB images.

:ref:\`FeedDataType\<enum_CameraFeed_FeedDataType\>\` **FEED_YCBCR** =
`2`{.docutils .literal}

Feed supplies YCbCr images that need to be converted to RGB.

:ref:\`FeedDataType\<enum_CameraFeed_FeedDataType\>\` **FEED_YCBCR_SEP**
= `3`{.docutils .literal}

Feed supplies separate Y and CbCr images that need to be combined and
converted to RGB.

:ref:\`FeedDataType\<enum_CameraFeed_FeedDataType\>\` **FEED_EXTERNAL**
= `4`{.docutils .literal}

Feed supplies external image.

------------------------------------------------------------------------

enum **FeedPosition**: :ref:\`🔗\<enum_CameraFeed_FeedPosition\>\`

:ref:\`FeedPosition\<enum_CameraFeed_FeedPosition\>\`
**FEED_UNSPECIFIED** = `0`{.docutils .literal}

Unspecified position.

:ref:\`FeedPosition\<enum_CameraFeed_FeedPosition\>\` **FEED_FRONT** =
`1`{.docutils .literal}

Camera is mounted at the front of the device.

:ref:\`FeedPosition\<enum_CameraFeed_FeedPosition\>\` **FEED_BACK** =
`2`{.docutils .literal}

Camera is mounted at the back of the device.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **feed_is_active** = `false`{.docutils
.literal} :ref:\`🔗\<class_CameraFeed_property_feed_is_active\>\`

- \|void\| **set_active**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_active**()

If `true`{.docutils .literal}, the feed is active.

------------------------------------------------------------------------

:ref:\`Transform2D\<class_Transform2D\>\` **feed_transform** =
`Transform2D(1, 0, 0, `{.docutils .literal}[`-1,`{.docutils
.literal}](.pre)` 0, 1)`{.docutils .literal}
:ref:\`🔗\<class_CameraFeed_property_feed_transform\>\`

- \|void\| **set_transform**(value:
  :ref:\`Transform2D\<class_Transform2D\>\`)
- :ref:\`Transform2D\<class_Transform2D\>\` **get_transform**()

The transform applied to the camera\'s image.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\` **formats** = `[]`{.docutils .literal}
:ref:\`🔗\<class_CameraFeed_property_formats\>\`

- :ref:\`Array\<class_Array\>\` **get_formats**()

Formats supported by the feed. Each entry is a
:ref:\`Dictionary\<class_Dictionary\>\` describing format parameters.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **_activate_feed**() \|virtual\|
:ref:\`🔗\<class_CameraFeed_private_method__activate_feed\>\`

Called when the camera feed is activated.

------------------------------------------------------------------------

\|void\| **_deactivate_feed**() \|virtual\|
:ref:\`🔗\<class_CameraFeed_private_method__deactivate_feed\>\`

Called when the camera feed is deactivated.

------------------------------------------------------------------------

:ref:\`FeedDataType\<enum_CameraFeed_FeedDataType\>\` **get_datatype**()
\|const\| :ref:\`🔗\<class_CameraFeed_method_get_datatype\>\`

Returns feed image data type.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_id**() \|const\|
:ref:\`🔗\<class_CameraFeed_method_get_id\>\`

Returns the unique ID for this feed.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_name**() \|const\|
:ref:\`🔗\<class_CameraFeed_method_get_name\>\`

Returns the camera\'s name.

------------------------------------------------------------------------

:ref:\`FeedPosition\<enum_CameraFeed_FeedPosition\>\` **get_position**()
\|const\| :ref:\`🔗\<class_CameraFeed_method_get_position\>\`

Returns the position of camera on the device.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_texture_tex_id**(feed_image_type:
:ref:\`FeedImage\<enum_CameraServer_FeedImage\>\`)
:ref:\`🔗\<class_CameraFeed_method_get_texture_tex_id\>\`

Returns the texture backend ID (usable by some external libraries that
need a handle to a texture to write data).

------------------------------------------------------------------------

\|void\| **set_external**(width: :ref:\`int\<class_int\>\`, height:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_CameraFeed_method_set_external\>\`

Sets the feed as external feed provided by another library.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **set_format**(index:
:ref:\`int\<class_int\>\`, parameters:
:ref:\`Dictionary\<class_Dictionary\>\`)
:ref:\`🔗\<class_CameraFeed_method_set_format\>\`

Sets the feed format parameters for the given `index`{.docutils
.literal} in the :ref:\`formats\<class_CameraFeed_property_formats\>\`
array. Returns `true`{.docutils .literal} on success. By default, the
YUYV encoded stream is transformed to
:ref:\`FEED_RGB\<class_CameraFeed_constant_FEED_RGB\>\`. The YUYV
encoded stream output format can be changed by setting
`parameters`{.docutils .literal}\'s `output`{.docutils .literal} entry
to one of the following:

- `"separate"`{.docutils .literal} will result in
  :ref:\`FEED_YCBCR_SEP\<class_CameraFeed_constant_FEED_YCBCR_SEP\>\`;
- `"grayscale"`{.docutils .literal} will result in desaturated
  :ref:\`FEED_RGB\<class_CameraFeed_constant_FEED_RGB\>\`;
- `"copy"`{.docutils .literal} will result in
  :ref:\`FEED_YCBCR\<class_CameraFeed_constant_FEED_YCBCR\>\`.

------------------------------------------------------------------------

\|void\| **set_name**(name: :ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_CameraFeed_method_set_name\>\`

Sets the camera\'s name.

------------------------------------------------------------------------

\|void\| **set_position**(position:
:ref:\`FeedPosition\<enum_CameraFeed_FeedPosition\>\`)
:ref:\`🔗\<class_CameraFeed_method_set_position\>\`

Sets the position of this camera.

------------------------------------------------------------------------

\|void\| **set_rgb_image**(rgb_image: :ref:\`Image\<class_Image\>\`)
:ref:\`🔗\<class_CameraFeed_method_set_rgb_image\>\`

Sets RGB image for this feed.

------------------------------------------------------------------------

\|void\| **set_ycbcr_image**(ycbcr_image: :ref:\`Image\<class_Image\>\`)
:ref:\`🔗\<class_CameraFeed_method_set_ycbcr_image\>\`

Sets YCbCr image for this feed.

------------------------------------------------------------------------

\|void\| **set_ycbcr_images**(y_image: :ref:\`Image\<class_Image\>\`,
cbcr_image: :ref:\`Image\<class_Image\>\`)
:ref:\`🔗\<class_CameraFeed_method_set_ycbcr_images\>\`

Sets Y and CbCr images for this feed.
:::
::::::::::
:::::::::::
