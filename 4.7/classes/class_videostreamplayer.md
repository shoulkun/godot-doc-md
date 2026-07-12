github_url
:   hide

# VideoStreamPlayer {#class_VideoStreamPlayer}

**Inherits:** [Control](#class_Control) **\<** [CanvasItem](#class_CanvasItem) **\<** [Node](#class_Node) **\<** [Object](#class_Object)

A control used for video playback.

## Description

A control used for playback of [VideoStream](#class_VideoStream) resources.

Supported video formats are [Ogg Theora](https://www.theora.org/) (`.ogv`, [VideoStreamTheora](#class_VideoStreamTheora)) and any format exposed via a GDExtension plugin.

\*\*Warning:\*\* On Web, video playback *will* perform poorly due to missing architecture-specific assembly optimizations.

## Tutorials

- [Playing videos](tutorials/animation/playing_videos.md)

## Properties

## Methods

------------------------------------------------------------------------

## Signals

::: {#class_VideoStreamPlayer_signal_finished}
:::

**finished**() [🔗](#class_VideoStreamPlayer_signal_finished)

Emitted when playback is finished.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_VideoStreamPlayer_property_audio_track}
:::

[int](#class_int) **audio_track** = `0` [🔗](#class_VideoStreamPlayer_property_audio_track)

- void (No return value.) **set_audio_track**(value: [int](#class_int))
- [int](#class_int) **get_audio_track**()

The embedded audio track to play.

------------------------------------------------------------------------

::: {#class_VideoStreamPlayer_property_autoplay}
:::

[bool](#class_bool) **autoplay** = `false` [🔗](#class_VideoStreamPlayer_property_autoplay)

- void (No return value.) **set_autoplay**(value: [bool](#class_bool))
- [bool](#class_bool) **has_autoplay**()

If `true`, playback starts when the scene loads.

------------------------------------------------------------------------

::: {#class_VideoStreamPlayer_property_buffering_msec}
:::

[int](#class_int) **buffering_msec** = `500` [🔗](#class_VideoStreamPlayer_property_buffering_msec)

- void (No return value.) **set_buffering_msec**(value: [int](#class_int))
- [int](#class_int) **get_buffering_msec**()

Amount of time in milliseconds to store in buffer while playing.

------------------------------------------------------------------------

::: {#class_VideoStreamPlayer_property_bus}
:::

[StringName](#class_StringName) **bus** = `&"Master"` [🔗](#class_VideoStreamPlayer_property_bus)

- void (No return value.) **set_bus**(value: [StringName](#class_StringName))
- [StringName](#class_StringName) **get_bus**()

Audio bus to use for sound playback.

------------------------------------------------------------------------

::: {#class_VideoStreamPlayer_property_expand}
:::

[bool](#class_bool) **expand** = `false` [🔗](#class_VideoStreamPlayer_property_expand)

- void (No return value.) **set_expand**(value: [bool](#class_bool))
- [bool](#class_bool) **has_expand**()

If `true`, the video scales to the control size. Otherwise, the control minimum size will be automatically adjusted to match the video stream\'s dimensions.

------------------------------------------------------------------------

::: {#class_VideoStreamPlayer_property_loop}
:::

[bool](#class_bool) **loop** = `false` [🔗](#class_VideoStreamPlayer_property_loop)

- void (No return value.) **set_loop**(value: [bool](#class_bool))
- [bool](#class_bool) **has_loop**()

If `true`, the video restarts when it reaches its end.

------------------------------------------------------------------------

::: {#class_VideoStreamPlayer_property_paused}
:::

[bool](#class_bool) **paused** = `false` [🔗](#class_VideoStreamPlayer_property_paused)

- void (No return value.) **set_paused**(value: [bool](#class_bool))
- [bool](#class_bool) **is_paused**()

If `true`, the video is paused.

------------------------------------------------------------------------

::: {#class_VideoStreamPlayer_property_speed_scale}
:::

[float](#class_float) **speed_scale** = `1.0` [🔗](#class_VideoStreamPlayer_property_speed_scale)

- void (No return value.) **set_speed_scale**(value: [float](#class_float))
- [float](#class_float) **get_speed_scale**()

The stream\'s current speed scale. `1.0` is the normal speed, while `2.0` is double speed and `0.5` is half speed. A speed scale of `0.0` pauses the video, similar to setting [paused](#class_VideoStreamPlayer_property_paused) to `true`.

------------------------------------------------------------------------

::: {#class_VideoStreamPlayer_property_stream}
:::

[VideoStream](#class_VideoStream) **stream** [🔗](#class_VideoStreamPlayer_property_stream)

- void (No return value.) **set_stream**(value: [VideoStream](#class_VideoStream))
- [VideoStream](#class_VideoStream) **get_stream**()

The assigned video stream. See description for supported formats.

------------------------------------------------------------------------

::: {#class_VideoStreamPlayer_property_stream_position}
:::

[float](#class_float) **stream_position** [🔗](#class_VideoStreamPlayer_property_stream_position)

- void (No return value.) **set_stream_position**(value: [float](#class_float))
- [float](#class_float) **get_stream_position**()

The current position of the stream, in seconds.

------------------------------------------------------------------------

::: {#class_VideoStreamPlayer_property_volume}
:::

[float](#class_float) **volume** [🔗](#class_VideoStreamPlayer_property_volume)

- void (No return value.) **set_volume**(value: [float](#class_float))
- [float](#class_float) **get_volume**()

Audio volume as a linear value.

------------------------------------------------------------------------

::: {#class_VideoStreamPlayer_property_volume_db}
:::

[float](#class_float) **volume_db** = `0.0` [🔗](#class_VideoStreamPlayer_property_volume_db)

- void (No return value.) **set_volume_db**(value: [float](#class_float))
- [float](#class_float) **get_volume_db**()

Audio volume in dB.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_VideoStreamPlayer_method_get_stream_length}
:::

[float](#class_float) **get_stream_length**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_VideoStreamPlayer_method_get_stream_length)

The length of the current stream, in seconds.

------------------------------------------------------------------------

::: {#class_VideoStreamPlayer_method_get_stream_name}
:::

[String](#class_String) **get_stream_name**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_VideoStreamPlayer_method_get_stream_name)

Returns the video stream\'s name, or `"<No Stream>"` if no video stream is assigned.

------------------------------------------------------------------------

::: {#class_VideoStreamPlayer_method_get_video_texture}
:::

[Texture2D](#class_Texture2D) **get_video_texture**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_VideoStreamPlayer_method_get_video_texture)

Returns the current frame as a [Texture2D](#class_Texture2D).

------------------------------------------------------------------------

::: {#class_VideoStreamPlayer_method_is_playing}
:::

[bool](#class_bool) **is_playing**() const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_VideoStreamPlayer_method_is_playing)

Returns `true` if the video is playing.

\*\*Note:\*\* The video is still considered playing if paused during playback.

------------------------------------------------------------------------

::: {#class_VideoStreamPlayer_method_play}
:::

void (No return value.) **play**() [🔗](#class_VideoStreamPlayer_method_play)

Starts the video playback from the beginning. If the video is paused, this will not unpause the video.

------------------------------------------------------------------------

::: {#class_VideoStreamPlayer_method_stop}
:::

void (No return value.) **stop**() [🔗](#class_VideoStreamPlayer_method_stop)

Stops the video playback and sets the stream position to 0.

\*\*Note:\*\* Although the stream position will be set to 0, the first frame of the video stream won\'t become the current frame.
