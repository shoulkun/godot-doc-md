:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#audiostreamsynchronized .section}
[]{#class-audiostreamsynchronized}

# AudioStreamSynchronized

**Inherits:** :ref:\`AudioStream\<class_AudioStream\>\` **\<**
:ref:\`Resource\<class_Resource\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Stream that can be fitted with sub-streams, which will be played
in-sync.

::: {#description .classref-introduction-group .section}
## Description

This is a stream that can be fitted with sub-streams, which will be
played in-sync. The streams begin at exactly the same time when play is
pressed, and will end when the last of them ends. If one of the
sub-streams loops, then playback will continue.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  --------------------------- ------------------------------------------------------------------------------ -------------------------
  :ref:\`int\<class_int\>\`   :ref:\`stream_count\<class_AudioStreamSynchronized_property_stream_count\>\`   `0`{.docutils .literal}
  --------------------------- ------------------------------------------------------------------------------ -------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`AudioStream\<class_AudioStream\>\`   :ref:\`get_sync_stream\<class_AudioStreamSynchronized_method_get_sync_stream\>\`(stream_index: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`float\<class_float\>\`               :ref:\`get_sync_stream_volume\<class_AudioStreamSynchronized_method_get_sync_stream_volume\>\`(stream_index: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                    :ref:\`set_sync_stream\<class_AudioStreamSynchronized_method_set_sync_stream\>\`(stream_index: :ref:\`int\<class_int\>\`, audio_stream: :ref:\`AudioStream\<class_AudioStream\>\`)
  \|void\|                                    :ref:\`set_sync_stream_volume\<class_AudioStreamSynchronized_method_set_sync_stream_volume\>\`(stream_index: :ref:\`int\<class_int\>\`, volume_db: :ref:\`float\<class_float\>\`)
  ------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**MAX_STREAMS** = `32`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamSynchronized_constant_MAX_STREAMS\>\`

Maximum amount of streams that can be synchronized.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`int\<class_int\>\` **stream_count** = `0`{.docutils .literal}
:ref:\`🔗\<class_AudioStreamSynchronized_property_stream_count\>\`

- \|void\| **set_stream_count**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_stream_count**()

Set the total amount of streams that will be played back synchronized.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`AudioStream\<class_AudioStream\>\`
**get_sync_stream**(stream_index: :ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AudioStreamSynchronized_method_get_sync_stream\>\`

Get one of the synchronized streams, by index.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_sync_stream_volume**(stream_index:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_AudioStreamSynchronized_method_get_sync_stream_volume\>\`

Get the volume of one of the synchronized streams, by index.

------------------------------------------------------------------------

\|void\| **set_sync_stream**(stream_index: :ref:\`int\<class_int\>\`,
audio_stream: :ref:\`AudioStream\<class_AudioStream\>\`)
:ref:\`🔗\<class_AudioStreamSynchronized_method_set_sync_stream\>\`

Set one of the synchronized streams, by index.

------------------------------------------------------------------------

\|void\| **set_sync_stream_volume**(stream_index:
:ref:\`int\<class_int\>\`, volume_db: :ref:\`float\<class_float\>\`)
:ref:\`🔗\<class_AudioStreamSynchronized_method_set_sync_stream_volume\>\`

Set the volume of one of the synchronized streams, by index.
:::
:::::::::
::::::::::
