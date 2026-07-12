:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#audioeffectcapture .section}
[]{#class-audioeffectcapture}

# AudioEffectCapture

**Inherits:** :ref:\`AudioEffect\<class_AudioEffect\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Captures audio from an audio bus in real-time.

::: {#description .classref-introduction-group .section}
## Description

AudioEffectCapture is an AudioEffect which copies all audio frames from
the attached audio effect bus into its internal ring buffer.

Application code should consume these audio frames from this ring buffer
using
:ref:\`get_buffer()\<class_AudioEffectCapture_method_get_buffer\>\` and
process it as needed, for example to capture data from an
:ref:\`AudioStreamMicrophone\<class_AudioStreamMicrophone\>\`, implement
application-defined effects, or to transmit audio over the network. When
capturing audio data from a microphone, the format of the samples will
be stereo 32-bit floating-point PCM.

Unlike :ref:\`AudioEffectRecord\<class_AudioEffectRecord\>\`, this
effect only returns the raw audio samples instead of encoding them into
an :ref:\`AudioStream\<class_AudioStream\>\`.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Audio buses \<../tutorials/audio/audio_buses\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------- --------------------------------------------------------------------------- ---------------------------
  :ref:\`float\<class_float\>\`   :ref:\`buffer_length\<class_AudioEffectCapture_property_buffer_length\>\`   `0.1`{.docutils .literal}
  ------------------------------- --------------------------------------------------------------------------- ---------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  --------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------
  :ref:\`bool\<class_bool\>\`                               :ref:\`can_get_buffer\<class_AudioEffectCapture_method_can_get_buffer\>\`(frames: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                                  :ref:\`clear_buffer\<class_AudioEffectCapture_method_clear_buffer\>\`()
  :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`   :ref:\`get_buffer\<class_AudioEffectCapture_method_get_buffer\>\`(frames: :ref:\`int\<class_int\>\`)
  :ref:\`int\<class_int\>\`                                 :ref:\`get_buffer_length_frames\<class_AudioEffectCapture_method_get_buffer_length_frames\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`get_discarded_frames\<class_AudioEffectCapture_method_get_discarded_frames\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`get_frames_available\<class_AudioEffectCapture_method_get_frames_available\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                 :ref:\`get_pushed_frames\<class_AudioEffectCapture_method_get_pushed_frames\>\`() \|const\|
  --------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`float\<class_float\>\` **buffer_length** = `0.1`{.docutils
.literal} :ref:\`🔗\<class_AudioEffectCapture_property_buffer_length\>\`

- \|void\| **set_buffer_length**(value: :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_buffer_length**()

Length of the internal ring buffer, in seconds. Setting the buffer
length will have no effect if already initialized.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`bool\<class_bool\>\` **can_get_buffer**(frames:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AudioEffectCapture_method_can_get_buffer\>\`

Returns `true`{.docutils .literal} if at least `frames`{.docutils
.literal} audio frames are available to read in the internal ring
buffer.

------------------------------------------------------------------------

\|void\| **clear_buffer**()
:ref:\`🔗\<class_AudioEffectCapture_method_clear_buffer\>\`

Clears the internal ring buffer.

**Note:** Calling this during a capture can cause the loss of samples
which causes popping in the playback.

------------------------------------------------------------------------

:ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
**get_buffer**(frames: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_AudioEffectCapture_method_get_buffer\>\`

Gets the next `frames`{.docutils .literal} audio samples from the
internal ring buffer.

Returns a :ref:\`PackedVector2Array\<class_PackedVector2Array\>\`
containing exactly `frames`{.docutils .literal} audio samples if
available, or an empty
:ref:\`PackedVector2Array\<class_PackedVector2Array\>\` if insufficient
data was available.

The samples are signed floating-point PCM between [`-1`{.docutils
.literal}](.pre) and `1`{.docutils .literal}. You will have to scale
them if you want to use them as 8 or 16-bit integer samples.
(`v = 0x7fff * `{.docutils .literal}[`samples[0].x`{.docutils
.literal}]{.pre})

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_buffer_length_frames**() \|const\|
:ref:\`🔗\<class_AudioEffectCapture_method_get_buffer_length_frames\>\`

Returns the total size of the internal ring buffer in frames.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_discarded_frames**() \|const\|
:ref:\`🔗\<class_AudioEffectCapture_method_get_discarded_frames\>\`

Returns the number of audio frames discarded from the audio bus due to
full buffer.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_frames_available**() \|const\|
:ref:\`🔗\<class_AudioEffectCapture_method_get_frames_available\>\`

Returns the number of frames available to read using
:ref:\`get_buffer()\<class_AudioEffectCapture_method_get_buffer\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_pushed_frames**() \|const\|
:ref:\`🔗\<class_AudioEffectCapture_method_get_pushed_frames\>\`

Returns the number of audio frames inserted from the audio bus.
:::
:::::::::
::::::::::
