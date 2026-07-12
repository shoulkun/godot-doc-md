github_url
:   hide

::: {.meta keywords="sound, sfx"}
:::

# AudioStreamPlayer2D {#class_AudioStreamPlayer2D}

**Inherits:** [Node2D](#class_Node2D) **\<** [CanvasItem](#class_CanvasItem) **\<** [Node](#class_Node) **\<** [Object](#class_Object)

Plays positional sound in 2D space.

## Description

Plays audio that is attenuated with distance to the listener.

By default, audio is heard from the screen center. This can be changed by adding an [AudioListener2D](#class_AudioListener2D) node to the scene and enabling it by calling [AudioListener2D.make_current()](#class_AudioListener2D_method_make_current) on it.

See also [AudioStreamPlayer](#class_AudioStreamPlayer) to play a sound non-positionally.

\*\*Note:\*\* Hiding an **AudioStreamPlayer2D** node does not disable its audio output. To temporarily disable an **AudioStreamPlayer2D**\'s audio output, set [volume_db](#class_AudioStreamPlayer2D_property_volume_db) to a very low value like `-100` (which isn\'t audible to human hearing).

## Tutorials

- [Audio streams](tutorials/audio/audio_streams.md)

## Properties

## Methods

------------------------------------------------------------------------

## Signals

::: {#class_AudioStreamPlayer2D_signal_finished}
:::

**finished**() [🔗](#class_AudioStreamPlayer2D_signal_finished)

Emitted when the audio stops playing.

------------------------------------------------------------------------

## Property Descriptions

::: {#class_AudioStreamPlayer2D_property_area_mask}
:::

[int](#class_int) **area_mask** = `0` [🔗](#class_AudioStreamPlayer2D_property_area_mask)

- void (No return value.) **set_area_mask**(value: [int](#class_int))
- [int](#class_int) **get_area_mask**()

Determines which [Area2D](#class_Area2D) layers affect the sound for reverb and audio bus effects. Areas can be used to redirect [AudioStream](#class_AudioStream)s so that they play in a certain audio bus. An example of how you might use this is making a \"water\" area so that sounds played in the water are redirected through an audio bus to make them sound like they are being played underwater.

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_property_attenuation}
:::

[float](#class_float) **attenuation** = `1.0` [🔗](#class_AudioStreamPlayer2D_property_attenuation)

- void (No return value.) **set_attenuation**(value: [float](#class_float))
- [float](#class_float) **get_attenuation**()

The volume is attenuated over distance with this as an exponent.

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_property_autoplay}
:::

[bool](#class_bool) **autoplay** = `false` [🔗](#class_AudioStreamPlayer2D_property_autoplay)

- void (No return value.) **set_autoplay**(value: [bool](#class_bool))
- [bool](#class_bool) **is_autoplay_enabled**()

If `true`, audio plays when added to scene tree.

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_property_bus}
:::

[StringName](#class_StringName) **bus** = `&"Master"` [🔗](#class_AudioStreamPlayer2D_property_bus)

- void (No return value.) **set_bus**(value: [StringName](#class_StringName))
- [StringName](#class_StringName) **get_bus**()

Bus on which this audio is playing.

\*\*Note:\*\* When setting this property, keep in mind that no validation is performed to see if the given name matches an existing bus. This is because audio bus layouts might be loaded after this property is set. If this given name can\'t be resolved at runtime, it will fall back to `"Master"`.

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_property_max_distance}
:::

[float](#class_float) **max_distance** = `2000.0` [🔗](#class_AudioStreamPlayer2D_property_max_distance)

- void (No return value.) **set_max_distance**(value: [float](#class_float))
- [float](#class_float) **get_max_distance**()

Maximum distance from which audio is still hearable.

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_property_max_polyphony}
:::

[int](#class_int) **max_polyphony** = `1` [🔗](#class_AudioStreamPlayer2D_property_max_polyphony)

- void (No return value.) **set_max_polyphony**(value: [int](#class_int))
- [int](#class_int) **get_max_polyphony**()

The maximum number of sounds this node can play at the same time. Playing additional sounds after this value is reached will cut off the oldest sounds.

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_property_panning_strength}
:::

[float](#class_float) **panning_strength** = `1.0` [🔗](#class_AudioStreamPlayer2D_property_panning_strength)

- void (No return value.) **set_panning_strength**(value: [float](#class_float))
- [float](#class_float) **get_panning_strength**()

Scales the panning strength for this node by multiplying the base [ProjectSettings.audio/general/2d_panning_strength](#class_ProjectSettings_property_audio/general/2d_panning_strength) with this factor. Higher values will pan audio from left to right more dramatically than lower values.

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_property_pitch_scale}
:::

[float](#class_float) **pitch_scale** = `1.0` [🔗](#class_AudioStreamPlayer2D_property_pitch_scale)

- void (No return value.) **set_pitch_scale**(value: [float](#class_float))
- [float](#class_float) **get_pitch_scale**()

The pitch and the tempo of the audio, as a multiplier of the audio sample\'s sample rate.

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_property_playback_type}
:::

[PlaybackType](#enum_AudioServer_PlaybackType) **playback_type** = `0` [🔗](#class_AudioStreamPlayer2D_property_playback_type)

- void (No return value.) **set_playback_type**(value: [PlaybackType](#enum_AudioServer_PlaybackType))
- [PlaybackType](#enum_AudioServer_PlaybackType) **get_playback_type**()

**Experimental:** This property may be changed or removed in future versions.

The playback type of the stream player. If set other than to the default value, it will force that playback type.

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_property_playing}
:::

[bool](#class_bool) **playing** = `false` [🔗](#class_AudioStreamPlayer2D_property_playing)

- void (No return value.) **set_playing**(value: [bool](#class_bool))
- [bool](#class_bool) **is_playing**()

If `true`, audio is playing or is queued to be played (see [play()](#class_AudioStreamPlayer2D_method_play)).

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_property_stream}
:::

[AudioStream](#class_AudioStream) **stream** [🔗](#class_AudioStreamPlayer2D_property_stream)

- void (No return value.) **set_stream**(value: [AudioStream](#class_AudioStream))
- [AudioStream](#class_AudioStream) **get_stream**()

The [AudioStream](#class_AudioStream) object to be played.

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_property_stream_paused}
:::

[bool](#class_bool) **stream_paused** = `false` [🔗](#class_AudioStreamPlayer2D_property_stream_paused)

- void (No return value.) **set_stream_paused**(value: [bool](#class_bool))
- [bool](#class_bool) **get_stream_paused**()

If `true`, the playback is paused. You can resume it by setting [stream_paused](#class_AudioStreamPlayer2D_property_stream_paused) to `false`.

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_property_volume_db}
:::

[float](#class_float) **volume_db** = `0.0` [🔗](#class_AudioStreamPlayer2D_property_volume_db)

- void (No return value.) **set_volume_db**(value: [float](#class_float))
- [float](#class_float) **get_volume_db**()

Base volume before attenuation, in decibels.

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_property_volume_linear}
:::

[float](#class_float) **volume_linear** [🔗](#class_AudioStreamPlayer2D_property_volume_linear)

- void (No return value.) **set_volume_linear**(value: [float](#class_float))
- [float](#class_float) **get_volume_linear**()

Base volume before attenuation, as a linear value.

\*\*Note:\*\* This member modifies [volume_db](#class_AudioStreamPlayer2D_property_volume_db) for convenience. The returned value is equivalent to the result of [\@GlobalScope.db_to_linear()](#class_@GlobalScope_method_db_to_linear) on [volume_db](#class_AudioStreamPlayer2D_property_volume_db). Setting this member is equivalent to setting [volume_db](#class_AudioStreamPlayer2D_property_volume_db) to the result of [\@GlobalScope.linear_to_db()](#class_@GlobalScope_method_linear_to_db) on a value.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_AudioStreamPlayer2D_method_get_playback_position}
:::

[float](#class_float) **get_playback_position**() [🔗](#class_AudioStreamPlayer2D_method_get_playback_position)

Returns the position in the [AudioStream](#class_AudioStream).

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_method_get_stream_playback}
:::

[AudioStreamPlayback](#class_AudioStreamPlayback) **get_stream_playback**() [🔗](#class_AudioStreamPlayer2D_method_get_stream_playback)

Returns the [AudioStreamPlayback](#class_AudioStreamPlayback) object associated with this **AudioStreamPlayer2D**.

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_method_has_stream_playback}
:::

[bool](#class_bool) **has_stream_playback**() [🔗](#class_AudioStreamPlayer2D_method_has_stream_playback)

Returns whether the [AudioStreamPlayer](#class_AudioStreamPlayer) can return the [AudioStreamPlayback](#class_AudioStreamPlayback) object or not.

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_method_play}
:::

void (No return value.) **play**(from_position: [float](#class_float) = 0.0) [🔗](#class_AudioStreamPlayer2D_method_play)

Queues the audio to play on the next physics frame, from the given position `from_position`, in seconds.

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_method_seek}
:::

void (No return value.) **seek**(to_position: [float](#class_float)) [🔗](#class_AudioStreamPlayer2D_method_seek)

Sets the position from which audio will be played, in seconds.

------------------------------------------------------------------------

::: {#class_AudioStreamPlayer2D_method_stop}
:::

void (No return value.) **stop**() [🔗](#class_AudioStreamPlayer2D_method_stop)

Stops the audio.
