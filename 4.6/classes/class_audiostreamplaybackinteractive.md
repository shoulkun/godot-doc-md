::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#audiostreamplaybackinteractive .section}
[]{#class-audiostreamplaybackinteractive}

# AudioStreamPlaybackInteractive

**Inherits:** :ref:\`AudioStreamPlayback\<class_AudioStreamPlayback\>\`
**\<** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Playback component of
:ref:\`AudioStreamInteractive\<class_AudioStreamInteractive\>\`.

::: {#description .classref-introduction-group .section}
## Description

Playback component of
:ref:\`AudioStreamInteractive\<class_AudioStreamInteractive\>\`.
Contains functions to change the currently played clip.
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`   :ref:\`get_current_clip_index\<class_AudioStreamPlaybackInteractive_method_get_current_clip_index\>\`() \|const\|
  \|void\|                    :ref:\`switch_to_clip\<class_AudioStreamPlaybackInteractive_method_switch_to_clip\>\`(clip_index: :ref:\`int\<class_int\>\`)
  \|void\|                    :ref:\`switch_to_clip_by_name\<class_AudioStreamPlaybackInteractive_method_switch_to_clip_by_name\>\`(clip_name: :ref:\`StringName\<class_StringName\>\`)
  --------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **get_current_clip_index**() \|const\|
:ref:\`🔗\<class_AudioStreamPlaybackInteractive_method_get_current_clip_index\>\`

Return the index of the currently playing clip. You can use this to get
the name of the currently playing clip with
:ref:\`AudioStreamInteractive.get_clip_name()\<class_AudioStreamInteractive_method_get_clip_name\>\`.

**Example:** Get the currently playing clip name from inside an
:ref:\`AudioStreamPlayer\<class_AudioStreamPlayer\>\` node.

------------------------------------------------------------------------

\|void\| **switch_to_clip**(clip_index: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_AudioStreamPlaybackInteractive_method_switch_to_clip\>\`

Switch to a clip (by index).

------------------------------------------------------------------------

\|void\| **switch_to_clip_by_name**(clip_name:
:ref:\`StringName\<class_StringName\>\`)
:ref:\`🔗\<class_AudioStreamPlaybackInteractive_method_switch_to_clip_by_name\>\`

Switch to a clip (by name).
:::
::::::
:::::::
