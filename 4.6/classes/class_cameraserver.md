::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::: {#cameraserver .section}
[]{#class-cameraserver}

# CameraServer

**Inherits:** :ref:\`Object\<class_Object\>\`

Server keeping track of different cameras accessible in Godot.

::: {#description .classref-introduction-group .section}
## Description

The **CameraServer** keeps track of different cameras accessible in
Godot. These are external cameras such as webcams or the cameras on your
phone.

It is notably used to provide AR modules with a video feed from the
camera.

**Note:** This class is currently only implemented on Linux, Android,
macOS, and iOS. On other platforms no
:ref:\`CameraFeed\<class_CameraFeed\>\`s will be available. To get a
:ref:\`CameraFeed\<class_CameraFeed\>\` on iOS, the camera plugin from
[godot-ios-plugins](https://github.com/godotengine/godot-ios-plugins){.reference
.external} is required.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ----------------------------- --------------------------------------------------------------------------- -----------------------------
  :ref:\`bool\<class_bool\>\`   :ref:\`monitoring_feeds\<class_CameraServer_property_monitoring_feeds\>\`   `false`{.docutils .literal}
  ----------------------------- --------------------------------------------------------------------------- -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------
  \|void\|                                                                   :ref:\`add_feed\<class_CameraServer_method_add_feed\>\`(feed: :ref:\`CameraFeed\<class_CameraFeed\>\`)
  :ref:\`Array\<class_Array\>\`\[:ref:\`CameraFeed\<class_CameraFeed\>\`\]   :ref:\`feeds\<class_CameraServer_method_feeds\>\`()
  :ref:\`CameraFeed\<class_CameraFeed\>\`                                    :ref:\`get_feed\<class_CameraServer_method_get_feed\>\`(index: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                                  :ref:\`get_feed_count\<class_CameraServer_method_get_feed_count\>\`()
  \|void\|                                                                   :ref:\`remove_feed\<class_CameraServer_method_remove_feed\>\`(feed: :ref:\`CameraFeed\<class_CameraFeed\>\`)
  -------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**camera_feed_added**(id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_CameraServer_signal_camera_feed_added\>\`

Emitted when a :ref:\`CameraFeed\<class_CameraFeed\>\` is added (e.g. a
webcam is plugged in).

------------------------------------------------------------------------

**camera_feed_removed**(id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_CameraServer_signal_camera_feed_removed\>\`

Emitted when a :ref:\`CameraFeed\<class_CameraFeed\>\` is removed (e.g.
a webcam is unplugged).

------------------------------------------------------------------------

**camera_feeds_updated**()
:ref:\`🔗\<class_CameraServer_signal_camera_feeds_updated\>\`

Emitted when camera feeds are updated.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **FeedImage**: :ref:\`🔗\<enum_CameraServer_FeedImage\>\`

:ref:\`FeedImage\<enum_CameraServer_FeedImage\>\` **FEED_RGBA_IMAGE** =
`0`{.docutils .literal}

The RGBA camera image.

:ref:\`FeedImage\<enum_CameraServer_FeedImage\>\` **FEED_YCBCR_IMAGE** =
`0`{.docutils .literal}

The [YCbCr](https://en.wikipedia.org/wiki/YCbCr){.reference .external}
camera image.

:ref:\`FeedImage\<enum_CameraServer_FeedImage\>\` **FEED_Y_IMAGE** =
`0`{.docutils .literal}

The Y component camera image.

:ref:\`FeedImage\<enum_CameraServer_FeedImage\>\` **FEED_CBCR_IMAGE** =
`1`{.docutils .literal}

The CbCr component camera image.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **monitoring_feeds** = `false`{.docutils
.literal} :ref:\`🔗\<class_CameraServer_property_monitoring_feeds\>\`

- \|void\| **set_monitoring_feeds**(value: :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_monitoring_feeds**()

If `true`{.docutils .literal}, the server is actively monitoring
available camera feeds.

This has a performance cost, so only set it to `true`{.docutils
.literal} when you\'re actively accessing the camera.

**Note:** After setting it to `true`{.docutils .literal}, you can
receive updated camera feeds through the
:ref:\`camera_feeds_updated\<class_CameraServer_signal_camera_feeds_updated\>\`
signal.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **add_feed**(feed: :ref:\`CameraFeed\<class_CameraFeed\>\`)
:ref:\`🔗\<class_CameraServer_method_add_feed\>\`

Adds the camera `feed`{.docutils .literal} to the camera server.

------------------------------------------------------------------------

:ref:\`Array\<class_Array\>\`\[:ref:\`CameraFeed\<class_CameraFeed\>\`\]
**feeds**() :ref:\`🔗\<class_CameraServer_method_feeds\>\`

Returns an array of :ref:\`CameraFeed\<class_CameraFeed\>\`s.

------------------------------------------------------------------------

:ref:\`CameraFeed\<class_CameraFeed\>\` **get_feed**(index:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_CameraServer_method_get_feed\>\`

Returns the :ref:\`CameraFeed\<class_CameraFeed\>\` corresponding to the
camera with the given `index`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_feed_count**()
:ref:\`🔗\<class_CameraServer_method_get_feed_count\>\`

Returns the number of :ref:\`CameraFeed\<class_CameraFeed\>\`s
registered.

------------------------------------------------------------------------

\|void\| **remove_feed**(feed: :ref:\`CameraFeed\<class_CameraFeed\>\`)
:ref:\`🔗\<class_CameraServer_method_remove_feed\>\`

Removes the specified camera `feed`{.docutils .literal}.
:::
::::::::::
:::::::::::
