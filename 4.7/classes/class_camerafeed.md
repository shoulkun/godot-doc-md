github_url
:   hide

# CameraFeed {#class_CameraFeed}

**Inherits:** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

A camera feed gives you access to a single physical camera attached to your device.

## Description

A camera feed gives you access to a single physical camera attached to your device. When enabled, Godot will start capturing frames from the camera which can then be used. See also [CameraServer](#class_CameraServer).

\*\*Note:\*\* Many cameras will return YCbCr images which are split into two textures and need to be combined in a shader. Godot does this automatically for you if you set the environment to show the camera image in the background.

\*\*Note:\*\* This class is currently only implemented on Linux, Android, macOS, and iOS. On other platforms no **CameraFeed**s will be available. To get a **CameraFeed** on iOS, enable [EditorExportPlatformIOS.modules/camera](#class_EditorExportPlatformIOS_property_modules/camera).

## Properties

## Methods

------------------------------------------------------------------------

## Signals

::: {#class_CameraFeed_signal_format_changed}
:::

**format_changed**() [🔗](#class_CameraFeed_signal_format_changed)

Emitted when the format has changed.

------------------------------------------------------------------------

::: {#class_CameraFeed_signal_frame_changed}
:::

**frame_changed**() [🔗](#class_CameraFeed_signal_frame_changed)

Emitted when a new frame is available.

------------------------------------------------------------------------

## Enumerations

::: {#enum_CameraFeed_FeedDataType}
:::

enum **FeedDataType**: [🔗](#enum_CameraFeed_FeedDataType)

::: {#class_CameraFeed_constant_FEED_NOIMAGE}
:::

[FeedDataType](#enum_CameraFeed_FeedDataType) **FEED_NOIMAGE** = `0`

No image set for the feed.

::: {#class_CameraFeed_constant_FEED_RGB}
:::

[FeedDataType](#enum_CameraFeed_FeedDataType) **FEED_RGB** = `1`

Feed supplies RGB images.

::: {#class_CameraFeed_constant_FEED_YCBCR}
:::

[FeedDataType](#enum_CameraFeed_FeedDataType) **FEED_YCBCR** = `2`

Feed supplies YCbCr images that need to be converted to RGB.

::: {#class_CameraFeed_constant_FEED_YCBCR_SEP}
:::

[FeedDataType](#enum_CameraFeed_FeedDataType) **FEED_YCBCR_SEP** = `3`

Feed supplies separate Y and CbCr images that need to be combined and converted to RGB.

::: {#class_CameraFeed_constant_FEED_EXTERNAL}
:::

[FeedDataType](#enum_CameraFeed_FeedDataType) **FEED_EXTERNAL** = `4`

Feed supplies external image.

------------------------------------------------------------------------

::: {#enum_CameraFeed_FeedPosition}
:::

enum **FeedPosition**: [🔗](#enum_CameraFeed_FeedPosition)

::: {#class_CameraFeed_constant_FEED_UNSPECIFIED}
:::

[FeedPosition](#enum_CameraFeed_FeedPosition) **FEED_UNSPECIFIED** = `0`

Unspecified position.

::: {#class_CameraFeed_constant_FEED_FRONT}
:::

[FeedPosition](#enum_CameraFeed_FeedPosition) **FEED_FRONT** = `1`

Camera is mounted at the front of the device.

::: {#class_CameraFeed_constant_FEED_BACK}
:::

[FeedPosition](#enum_CameraFeed_FeedPosition) **FEED_BACK** = `2`

Camera is mounted at the back of the device.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_CameraFeed_property_feed_is_active}
:::

[bool](#class_bool) **feed_is_active** = `false` [🔗](#class_CameraFeed_property_feed_is_active)

- void (No return value.) **set_active**(value: [bool](#class_bool))
- [bool](#class_bool) **is_active**()

If `true`, the feed is active.

------------------------------------------------------------------------

::: {#class_CameraFeed_property_feed_transform}
:::

[Transform2D](#class_Transform2D) **feed_transform** = `Transform2D(1, 0, 0, -1, 0, 1)` [🔗](#class_CameraFeed_property_feed_transform)

- void (No return value.) **set_transform**(value: [Transform2D](#class_Transform2D))
- [Transform2D](#class_Transform2D) **get_transform**()

The transform applied to the camera\'s image.

------------------------------------------------------------------------

::: {#class_CameraFeed_property_formats}
:::

[Array](#class_Array) **formats** = `[]` [🔗](#class_CameraFeed_property_formats)

- [Array](#class_Array) **get_formats**()

Formats supported by the feed. Each entry is a [Dictionary](#class_Dictionary) describing format parameters.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_CameraFeed_private_method__activate_feed}
:::

[bool](#class_bool) **\_activate_feed**() virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_CameraFeed_private_method__activate_feed)

Called when the camera feed is activated.

------------------------------------------------------------------------

::: {#class_CameraFeed_private_method__deactivate_feed}
:::

void (No return value.) **\_deactivate_feed**() virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_CameraFeed_private_method__deactivate_feed)

Called when the camera feed is deactivated.

------------------------------------------------------------------------

::: {#class_CameraFeed_private_method__get_formats}
:::

[Array](#class_Array) **\_get_formats**() virtual (This method should typically be overridden by the user to have any effect.) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_CameraFeed_private_method__get_formats)

Override this method to define supported formats of the camera feed.

------------------------------------------------------------------------

::: {#class_CameraFeed_private_method__set_format}
:::

[bool](#class_bool) **\_set_format**(index: [int](#class_int), parameters: [Dictionary](#class_Dictionary)) virtual (This method should typically be overridden by the user to have any effect.) [🔗](#class_CameraFeed_private_method__set_format)

Override this method to set the format of the camera feed.

------------------------------------------------------------------------

::: {#class_CameraFeed_method_get_datatype}
:::

[FeedDataType](#enum_CameraFeed_FeedDataType) **get_datatype**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_CameraFeed_method_get_datatype)

Returns feed image data type.

------------------------------------------------------------------------

::: {#class_CameraFeed_method_get_id}
:::

[int](#class_int) **get_id**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_CameraFeed_method_get_id)

Returns the unique ID for this feed.

------------------------------------------------------------------------

::: {#class_CameraFeed_method_get_name}
:::

[String](#class_String) **get_name**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_CameraFeed_method_get_name)

Returns the camera\'s name.

------------------------------------------------------------------------

::: {#class_CameraFeed_method_get_position}
:::

[FeedPosition](#enum_CameraFeed_FeedPosition) **get_position**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_CameraFeed_method_get_position)

Returns the position of camera on the device.

------------------------------------------------------------------------

::: {#class_CameraFeed_method_get_texture_tex_id}
:::

[int](#class_int) **get_texture_tex_id**(feed_image_type: [FeedImage](#enum_CameraServer_FeedImage)) [🔗](#class_CameraFeed_method_get_texture_tex_id)

Returns the texture backend ID (usable by some external libraries that need a handle to a texture to write data).

------------------------------------------------------------------------

::: {#class_CameraFeed_method_set_external}
:::

void (No return value.) **set_external**(width: [int](#class_int), height: [int](#class_int)) [🔗](#class_CameraFeed_method_set_external)

Sets the feed as external feed provided by another library.

------------------------------------------------------------------------

::: {#class_CameraFeed_method_set_format}
:::

[bool](#class_bool) **set_format**(index: [int](#class_int), parameters: [Dictionary](#class_Dictionary)) [🔗](#class_CameraFeed_method_set_format)

Sets the feed format parameters for the given `index` in the [formats](#class_CameraFeed_property_formats) array. Returns `true` on success. By default, the YUYV encoded stream is transformed to [FEED_RGB](#class_CameraFeed_constant_FEED_RGB). The YUYV encoded stream output format can be changed by setting `parameters`\'s `output` entry to one of the following:

- `"separate"` will result in [FEED_YCBCR_SEP](#class_CameraFeed_constant_FEED_YCBCR_SEP);
- `"grayscale"` will result in desaturated [FEED_RGB](#class_CameraFeed_constant_FEED_RGB);
- `"copy"` will result in [FEED_YCBCR](#class_CameraFeed_constant_FEED_YCBCR).

------------------------------------------------------------------------

::: {#class_CameraFeed_method_set_name}
:::

void (No return value.) **set_name**(name: [String](#class_String)) [🔗](#class_CameraFeed_method_set_name)

Sets the camera\'s name.

------------------------------------------------------------------------

::: {#class_CameraFeed_method_set_position}
:::

void (No return value.) **set_position**(position: [FeedPosition](#enum_CameraFeed_FeedPosition)) [🔗](#class_CameraFeed_method_set_position)

Sets the position of this camera.

------------------------------------------------------------------------

::: {#class_CameraFeed_method_set_rgb_image}
:::

void (No return value.) **set_rgb_image**(rgb_image: [Image](#class_Image)) [🔗](#class_CameraFeed_method_set_rgb_image)

Sets RGB image for this feed.

------------------------------------------------------------------------

::: {#class_CameraFeed_method_set_ycbcr_image}
:::

void (No return value.) **set_ycbcr_image**(ycbcr_image: [Image](#class_Image)) [🔗](#class_CameraFeed_method_set_ycbcr_image)

Sets YCbCr image for this feed.

------------------------------------------------------------------------

::: {#class_CameraFeed_method_set_ycbcr_images}
:::

void (No return value.) **set_ycbcr_images**(y_image: [Image](#class_Image), cbcr_image: [Image](#class_Image)) [🔗](#class_CameraFeed_method_set_ycbcr_images)

Sets Y and CbCr images for this feed.
