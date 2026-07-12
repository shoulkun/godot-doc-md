github_url
:   hide

# AudioStreamPlaybackInteractive {#class_AudioStreamPlaybackInteractive}

**Inherits:** [AudioStreamPlayback](#class_AudioStreamPlayback) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Playback component of [AudioStreamInteractive](#class_AudioStreamInteractive).

## Description

Playback component of [AudioStreamInteractive](#class_AudioStreamInteractive). Contains functions to change the currently played clip.

## Methods

------------------------------------------------------------------------

## Method Descriptions

::: {#class_AudioStreamPlaybackInteractive_method_get_current_clip_index}
:::

[int](#class_int) **get_current_clip_index**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_AudioStreamPlaybackInteractive_method_get_current_clip_index)

Return the index of the currently playing clip. You can use this to get the name of the currently playing clip with [AudioStreamInteractive.get_clip_name()](#class_AudioStreamInteractive_method_get_clip_name).

\*\*Example:\*\* Get the currently playing clip name from inside an [AudioStreamPlayer](#class_AudioStreamPlayer) node.

``` gdscript
var playing_clip_name = stream.get_clip_name(get_stream_playback().get_current_clip_index())
```

------------------------------------------------------------------------

::: {#class_AudioStreamPlaybackInteractive_method_switch_to_clip}
:::

void (No return value.) **switch_to_clip**(clip_index: [int](#class_int)) [🔗](#class_AudioStreamPlaybackInteractive_method_switch_to_clip)

Switch to a clip (by index).

------------------------------------------------------------------------

::: {#class_AudioStreamPlaybackInteractive_method_switch_to_clip_by_name}
:::

void (No return value.) **switch_to_clip_by_name**(clip_name: [StringName](#class_StringName)) [🔗](#class_AudioStreamPlaybackInteractive_method_switch_to_clip_by_name)

Switch to a clip (by name).
