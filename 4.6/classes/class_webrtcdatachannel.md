:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#webrtcdatachannel .section}
[]{#class-webrtcdatachannel}

# WebRTCDataChannel

**Inherits:** :ref:\`PacketPeer\<class_PacketPeer\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`WebRTCDataChannelExtension\<class_WebRTCDataChannelExtension\>\`

::: {.contribute .docutils .container}
There is currently no description for this class. Please help us by
[contributing
one](https://contributing.godotengine.org/en/latest/documentation/class_reference.html){.reference
.external}!
:::

::: {#properties .classref-reftable-group .section}
## Properties

  -------------------------------------------------------- -------------------------------------------------------------------- -------------------------
  :ref:\`WriteMode\<enum_WebRTCDataChannel_WriteMode\>\`   :ref:\`write_mode\<class_WebRTCDataChannel_property_write_mode\>\`   `1`{.docutils .literal}
  -------------------------------------------------------- -------------------------------------------------------------------- -------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------
  \|void\|                                                       :ref:\`close\<class_WebRTCDataChannel_method_close\>\`()
  :ref:\`int\<class_int\>\`                                      :ref:\`get_buffered_amount\<class_WebRTCDataChannel_method_get_buffered_amount\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                      :ref:\`get_id\<class_WebRTCDataChannel_method_get_id\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                :ref:\`get_label\<class_WebRTCDataChannel_method_get_label\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                      :ref:\`get_max_packet_life_time\<class_WebRTCDataChannel_method_get_max_packet_life_time\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                      :ref:\`get_max_retransmits\<class_WebRTCDataChannel_method_get_max_retransmits\>\`() \|const\|
  :ref:\`String\<class_String\>\`                                :ref:\`get_protocol\<class_WebRTCDataChannel_method_get_protocol\>\`() \|const\|
  :ref:\`ChannelState\<enum_WebRTCDataChannel_ChannelState\>\`   :ref:\`get_ready_state\<class_WebRTCDataChannel_method_get_ready_state\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                    :ref:\`is_negotiated\<class_WebRTCDataChannel_method_is_negotiated\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                    :ref:\`is_ordered\<class_WebRTCDataChannel_method_is_ordered\>\`() \|const\|
  :ref:\`Error\<enum_@GlobalScope_Error\>\`                     :ref:\`poll\<class_WebRTCDataChannel_method_poll\>\`()
  :ref:\`bool\<class_bool\>\`                                    :ref:\`was_string_packet\<class_WebRTCDataChannel_method_was_string_packet\>\`() \|const\|
  -------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **WriteMode**: :ref:\`🔗\<enum_WebRTCDataChannel_WriteMode\>\`

:ref:\`WriteMode\<enum_WebRTCDataChannel_WriteMode\>\`
**WRITE_MODE_TEXT** = `0`{.docutils .literal}

Tells the channel to send data over this channel as text. An external
peer (non-Godot) would receive this as a string.

:ref:\`WriteMode\<enum_WebRTCDataChannel_WriteMode\>\`
**WRITE_MODE_BINARY** = `1`{.docutils .literal}

Tells the channel to send data over this channel as binary. An external
peer (non-Godot) would receive this as array buffer or blob.

------------------------------------------------------------------------

enum **ChannelState**:
:ref:\`🔗\<enum_WebRTCDataChannel_ChannelState\>\`

:ref:\`ChannelState\<enum_WebRTCDataChannel_ChannelState\>\`
**STATE_CONNECTING** = `0`{.docutils .literal}

The channel was created, but it\'s still trying to connect.

:ref:\`ChannelState\<enum_WebRTCDataChannel_ChannelState\>\`
**STATE_OPEN** = `1`{.docutils .literal}

The channel is currently open, and data can flow over it.

:ref:\`ChannelState\<enum_WebRTCDataChannel_ChannelState\>\`
**STATE_CLOSING** = `2`{.docutils .literal}

The channel is being closed, no new messages will be accepted, but those
already in queue will be flushed.

:ref:\`ChannelState\<enum_WebRTCDataChannel_ChannelState\>\`
**STATE_CLOSED** = `3`{.docutils .literal}

The channel was closed, or connection failed.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`WriteMode\<enum_WebRTCDataChannel_WriteMode\>\` **write_mode** =
`1`{.docutils .literal}
:ref:\`🔗\<class_WebRTCDataChannel_property_write_mode\>\`

- \|void\| **set_write_mode**(value:
  :ref:\`WriteMode\<enum_WebRTCDataChannel_WriteMode\>\`)
- :ref:\`WriteMode\<enum_WebRTCDataChannel_WriteMode\>\`
  **get_write_mode**()

The transfer mode to use when sending outgoing packet. Either text or
binary.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **close**() :ref:\`🔗\<class_WebRTCDataChannel_method_close\>\`

Closes this data channel, notifying the other peer.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_buffered_amount**() \|const\|
:ref:\`🔗\<class_WebRTCDataChannel_method_get_buffered_amount\>\`

Returns the number of bytes currently queued to be sent over this
channel.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_id**() \|const\|
:ref:\`🔗\<class_WebRTCDataChannel_method_get_id\>\`

Returns the ID assigned to this channel during creation (or
auto-assigned during negotiation).

If the channel is not negotiated out-of-band the ID will only be
available after the connection is established (will return
`65535`{.docutils .literal} until then).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_label**() \|const\|
:ref:\`🔗\<class_WebRTCDataChannel_method_get_label\>\`

Returns the label assigned to this channel during creation.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_max_packet_life_time**() \|const\|
:ref:\`🔗\<class_WebRTCDataChannel_method_get_max_packet_life_time\>\`

Returns the `maxPacketLifeTime`{.docutils .literal} value assigned to
this channel during creation.

Will be `65535`{.docutils .literal} if not specified.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_max_retransmits**() \|const\|
:ref:\`🔗\<class_WebRTCDataChannel_method_get_max_retransmits\>\`

Returns the `maxRetransmits`{.docutils .literal} value assigned to this
channel during creation.

Will be `65535`{.docutils .literal} if not specified.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_protocol**() \|const\|
:ref:\`🔗\<class_WebRTCDataChannel_method_get_protocol\>\`

Returns the sub-protocol assigned to this channel during creation. An
empty string if not specified.

------------------------------------------------------------------------

:ref:\`ChannelState\<enum_WebRTCDataChannel_ChannelState\>\`
**get_ready_state**() \|const\|
:ref:\`🔗\<class_WebRTCDataChannel_method_get_ready_state\>\`

Returns the current state of this channel.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_negotiated**() \|const\|
:ref:\`🔗\<class_WebRTCDataChannel_method_is_negotiated\>\`

Returns `true`{.docutils .literal} if this channel was created with
out-of-band configuration.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_ordered**() \|const\|
:ref:\`🔗\<class_WebRTCDataChannel_method_is_ordered\>\`

Returns `true`{.docutils .literal} if this channel was created with
ordering enabled (default).

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **poll**()
:ref:\`🔗\<class_WebRTCDataChannel_method_poll\>\`

Reserved, but not used for now.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **was_string_packet**() \|const\|
:ref:\`🔗\<class_WebRTCDataChannel_method_was_string_packet\>\`

Returns `true`{.docutils .literal} if the last received packet was
transferred as text. See
:ref:\`write_mode\<class_WebRTCDataChannel_property_write_mode\>\`.
:::
:::::::::
::::::::::
