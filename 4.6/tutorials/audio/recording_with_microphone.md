::::: document
+-----------+-----------+
| article_outdated:     |
+-----------+-----------+
|           | True      |
+-----------+-----------+

:::: {#recording-with-microphone .section}
[]{#doc-recording-with-microphone}

# Recording with microphone

Godot supports in-game audio recording for Windows, macOS, Linux,
Android and iOS.

A simple demo is included in the official demo projects and will be used
as support for this tutorial:
[https://github.com/godotengine/godot-demo-projects/tree/master/audio/mic_record](https://github.com/godotengine/godot-demo-projects/tree/master/audio/mic_record){.reference
.external}.

You will need to enable audio input in the :ref:\`Audio \> Driver \>
Enable
Input\<class_ProjectSettings_property_audio/driver/enable_input\>\`
project setting, or you\'ll just get empty audio files.

On iOS and iPadOS, it is also important to set the advanced **Audio \>
General \> iOS \> Session Category** setting to include **Record** or
**Play and Record**.

::: {#the-structure-of-the-demo .section}
## The structure of the demo

The demo consists of a single scene. This scene includes two major
parts: the GUI and the audio.

We will focus on the audio part. In this demo, a bus named
`Record`{.docutils .literal} with the effect `Record`{.docutils
.literal} is created to handle the audio recording. An
`AudioStreamPlayer`{.docutils .literal} named
`AudioStreamRecord`{.docutils .literal} is used for recording.

![](../tutorials/img/record_bus.png) ![](../tutorials/img/record_stream_player.png)

The audio recording is handled by the :ref:\`class_AudioEffectRecord\`
resource which has three methods: :ref:\`get_recording()
\<class_AudioEffectRecord_method_get_recording\>\`,
:ref:\`is_recording_active()
\<class_AudioEffectRecord_method_is_recording_active\>\`, and
:ref:\`set_recording_active()
\<class_AudioEffectRecord_method_set_recording_active\>\`.

At the start of the demo, the recording effect is not active. When the
user presses the `RecordButton`{.docutils .literal}, the effect is
enabled with `set_recording_active(true)`{.docutils .literal}.

On the next button press, as `effect.is_recording_active()`{.docutils
.literal} is `true`{.docutils .literal}, the recorded stream can be
stored into the `recording`{.docutils .literal} variable by calling
`effect.get_recording()`{.docutils .literal}.

To playback the recording, you assign the recording as the stream of the
`AudioStreamPlayer`{.docutils .literal} and call `play()`{.docutils
.literal}.

To save the recording, you call `save_to_wav()`{.docutils .literal} with
the path to a file. In this demo, the path is defined by the user via a
`LineEdit`{.docutils .literal} input box.
:::
::::
:::::
