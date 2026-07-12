:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#videostream .section}
[]{#class-videostream}

# VideoStream

**Inherits:** :ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:** :ref:\`VideoStreamTheora\<class_VideoStreamTheora\>\`

Base resource for video streams.

::: {#description .classref-introduction-group .section}
## Description

Base resource type for all video streams. Classes that derive from
**VideoStream** can all be used as resource types to play back videos in
:ref:\`VideoStreamPlayer\<class_VideoStreamPlayer\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Playing videos \<../tutorials/animation/playing_videos\>\`
- :doc:\`Runtime file loading and saving
  \<../tutorials/io/runtime_file_loading_and_saving\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------------- -------------------------------------------------- --------------------------
  :ref:\`String\<class_String\>\`   :ref:\`file\<class_VideoStream_property_file\>\`   `""`{.docutils .literal}
  --------------------------------- -------------------------------------------------- --------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------
  :ref:\`VideoStreamPlayback\<class_VideoStreamPlayback\>\`   :ref:\`_instantiate_playback\<class_VideoStream_private_method__instantiate_playback\>\`() \|virtual\| \|required\|
  ----------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`String\<class_String\>\` **file** = `""`{.docutils .literal}
:ref:\`🔗\<class_VideoStream_property_file\>\`

- \|void\| **set_file**(value: :ref:\`String\<class_String\>\`)
- :ref:\`String\<class_String\>\` **get_file**()

The video file path or URI that this **VideoStream** resource handles.

For :ref:\`VideoStreamTheora\<class_VideoStreamTheora\>\`, this filename
should be an Ogg Theora video file with the `.ogv`{.docutils .literal}
extension.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`VideoStreamPlayback\<class_VideoStreamPlayback\>\`
**_instantiate_playback**() \|virtual\| \|required\|
:ref:\`🔗\<class_VideoStream_private_method__instantiate_playback\>\`

Called when the video starts playing, to initialize and return a
subclass of :ref:\`VideoStreamPlayback\<class_VideoStreamPlayback\>\`.
:::
:::::::::
::::::::::
