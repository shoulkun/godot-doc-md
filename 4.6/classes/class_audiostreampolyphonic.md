::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::: {#audiostreampolyphonic .section}
[]{#class-audiostreampolyphonic}

# AudioStreamPolyphonic

**Inherits:** :ref:\`AudioStream\<class_AudioStream\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

AudioStream that lets the user play custom streams at any time from
code, simultaneously using a single player.

::: {#description .classref-introduction-group .section}
## Description

AudioStream that lets the user play custom streams at any time from
code, simultaneously using a single player.

Playback control is done via the
:ref:\`AudioStreamPlaybackPolyphonic\<class_AudioStreamPlaybackPolyphonic\>\`
instance set inside the player, which can be obtained via
:ref:\`AudioStreamPlayer.get_stream_playback()\<class_AudioStreamPlayer_method_get_stream_playback\>\`,
:ref:\`AudioStreamPlayer2D.get_stream_playback()\<class_AudioStreamPlayer2D_method_get_stream_playback\>\`
or
:ref:\`AudioStreamPlayer3D.get_stream_playback()\<class_AudioStreamPlayer3D_method_get_stream_playback\>\`
methods. Obtaining the playback instance is only valid after the
`stream`{.docutils .literal} property is set as an
**AudioStreamPolyphonic** in those players.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- ---------------------------------------------------------------------- --------------------------
  :ref:\`int\<class_int\>\`   :ref:\`polyphony\<class_AudioStreamPolyphonic_property_polyphony\>\`   `32`{.docutils .literal}
  --------------------------- ---------------------------------------------------------------------- --------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **polyphony** = `32`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamPolyphonic_property_polyphony\>\`

- \|void\| **set_polyphony**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_polyphony**()

Maximum amount of simultaneous streams that can be played.
:::
::::::
:::::::
