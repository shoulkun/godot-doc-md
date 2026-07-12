:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#websocketpeer .section}
[]{#class-websocketpeer}

# WebSocketPeer

**Inherits:** :ref:\`PacketPeer\<class_PacketPeer\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A WebSocket connection.

::: {#description .classref-introduction-group .section}
## Description

This class represents WebSocket connection, and can be used as a
WebSocket client ([RFC
6455](https://datatracker.ietf.org/doc/html/rfc6455){.reference
.external}-compliant) or as a remote peer of a WebSocket server.

You can send WebSocket binary frames using
:ref:\`PacketPeer.put_packet()\<class_PacketPeer_method_put_packet\>\`,
and WebSocket text frames using
:ref:\`send()\<class_WebSocketPeer_method_send\>\` (prefer text frames
when interacting with text-based API). You can check the frame type of
the last packet via
:ref:\`was_string_packet()\<class_WebSocketPeer_method_was_string_packet\>\`.

To start a WebSocket client, first call
:ref:\`connect_to_url()\<class_WebSocketPeer_method_connect_to_url\>\`,
then regularly call :ref:\`poll()\<class_WebSocketPeer_method_poll\>\`
(e.g. during :ref:\`Node\<class_Node\>\` process). You can query the
socket state via
:ref:\`get_ready_state()\<class_WebSocketPeer_method_get_ready_state\>\`,
get the number of pending packets using
:ref:\`PacketPeer.get_available_packet_count()\<class_PacketPeer_method_get_available_packet_count\>\`,
and retrieve them via
:ref:\`PacketPeer.get_packet()\<class_PacketPeer_method_get_packet\>\`.

To use the peer as part of a WebSocket server refer to
:ref:\`accept_stream()\<class_WebSocketPeer_method_accept_stream\>\` and
the online tutorial.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------- ------------------------------------------------------------------------------------ -------------------------------------------
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`handshake_headers\<class_WebSocketPeer_property_handshake_headers\>\`         `PackedStringArray()`{.docutils .literal}
  :ref:\`float\<class_float\>\`                           :ref:\`heartbeat_interval\<class_WebSocketPeer_property_heartbeat_interval\>\`       `0.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                               :ref:\`inbound_buffer_size\<class_WebSocketPeer_property_inbound_buffer_size\>\`     `65535`{.docutils .literal}
  :ref:\`int\<class_int\>\`                               :ref:\`max_queued_packets\<class_WebSocketPeer_property_max_queued_packets\>\`       `4096`{.docutils .literal}
  :ref:\`int\<class_int\>\`                               :ref:\`outbound_buffer_size\<class_WebSocketPeer_property_outbound_buffer_size\>\`   `65535`{.docutils .literal}
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`supported_protocols\<class_WebSocketPeer_property_supported_protocols\>\`     `PackedStringArray()`{.docutils .literal}
  ------------------------------------------------------- ------------------------------------------------------------------------------------ -------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`accept_stream\<class_WebSocketPeer_method_accept_stream\>\`(stream: :ref:\`StreamPeer\<class_StreamPeer\>\`)
  \|void\|                                     :ref:\`close\<class_WebSocketPeer_method_close\>\`(code: :ref:\`int\<class_int\>\` = 1000, reason: :ref:\`String\<class_String\>\` = \"\")
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`connect_to_url\<class_WebSocketPeer_method_connect_to_url\>\`(url: :ref:\`String\<class_String\>\`, tls_client_options: :ref:\`TLSOptions\<class_TLSOptions\>\` = null)
  :ref:\`int\<class_int\>\`                    :ref:\`get_close_code\<class_WebSocketPeer_method_get_close_code\>\`() \|const\|
  :ref:\`String\<class_String\>\`              :ref:\`get_close_reason\<class_WebSocketPeer_method_get_close_reason\>\`() \|const\|
  :ref:\`String\<class_String\>\`              :ref:\`get_connected_host\<class_WebSocketPeer_method_get_connected_host\>\`() \|const\|
  :ref:\`int\<class_int\>\`                    :ref:\`get_connected_port\<class_WebSocketPeer_method_get_connected_port\>\`() \|const\|
  :ref:\`int\<class_int\>\`                    :ref:\`get_current_outbound_buffered_amount\<class_WebSocketPeer_method_get_current_outbound_buffered_amount\>\`() \|const\|
  :ref:\`State\<enum_WebSocketPeer_State\>\`   :ref:\`get_ready_state\<class_WebSocketPeer_method_get_ready_state\>\`() \|const\|
  :ref:\`String\<class_String\>\`              :ref:\`get_requested_url\<class_WebSocketPeer_method_get_requested_url\>\`() \|const\|
  :ref:\`String\<class_String\>\`              :ref:\`get_selected_protocol\<class_WebSocketPeer_method_get_selected_protocol\>\`() \|const\|
  \|void\|                                     :ref:\`poll\<class_WebSocketPeer_method_poll\>\`()
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`send\<class_WebSocketPeer_method_send\>\`(message: :ref:\`PackedByteArray\<class_PackedByteArray\>\`, write_mode: :ref:\`WriteMode\<enum_WebSocketPeer_WriteMode\>\` = 1)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`send_text\<class_WebSocketPeer_method_send_text\>\`(message: :ref:\`String\<class_String\>\`)
  \|void\|                                     :ref:\`set_no_delay\<class_WebSocketPeer_method_set_no_delay\>\`(enabled: :ref:\`bool\<class_bool\>\`)
  :ref:\`bool\<class_bool\>\`                  :ref:\`was_string_packet\<class_WebSocketPeer_method_was_string_packet\>\`() \|const\|
  -------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **WriteMode**: :ref:\`🔗\<enum_WebSocketPeer_WriteMode\>\`

:ref:\`WriteMode\<enum_WebSocketPeer_WriteMode\>\` **WRITE_MODE_TEXT** =
`0`{.docutils .literal}

Specifies that WebSockets messages should be transferred as text payload
(only valid UTF-8 is allowed).

:ref:\`WriteMode\<enum_WebSocketPeer_WriteMode\>\` **WRITE_MODE_BINARY**
= `1`{.docutils .literal}

Specifies that WebSockets messages should be transferred as binary
payload (any byte combination is allowed).

------------------------------------------------------------------------

enum **State**: :ref:\`🔗\<enum_WebSocketPeer_State\>\`

:ref:\`State\<enum_WebSocketPeer_State\>\` **STATE_CONNECTING** =
`0`{.docutils .literal}

Socket has been created. The connection is not yet open.

:ref:\`State\<enum_WebSocketPeer_State\>\` **STATE_OPEN** =
`1`{.docutils .literal}

The connection is open and ready to communicate.

:ref:\`State\<enum_WebSocketPeer_State\>\` **STATE_CLOSING** =
`2`{.docutils .literal}

The connection is in the process of closing. This means a close request
has been sent to the remote peer but confirmation has not been received.

:ref:\`State\<enum_WebSocketPeer_State\>\` **STATE_CLOSED** =
`3`{.docutils .literal}

The connection is closed or couldn\'t be opened.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**handshake_headers** = `PackedStringArray()`{.docutils .literal}
:ref:\`🔗\<class_WebSocketPeer_property_handshake_headers\>\`

- \|void\| **set_handshake_headers**(value:
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`)
- :ref:\`PackedStringArray\<class_PackedStringArray\>\`
  **get_handshake_headers**()

The extra HTTP headers to be sent during the WebSocket handshake.

**Note:** Not supported in Web exports due to browsers\' restrictions.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedStringArray\<class_PackedStringArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **heartbeat_interval** = `0.0`{.docutils
.literal} :ref:\`🔗\<class_WebSocketPeer_property_heartbeat_interval\>\`

- \|void\| **set_heartbeat_interval**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_heartbeat_interval**()

The interval (in seconds) at which the peer will automatically send
WebSocket \"ping\" control frames. When set to `0`{.docutils .literal},
no \"ping\" control frames will be sent.

**Note:** Has no effect in Web exports due to browser restrictions.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **inbound_buffer_size** = `65535`{.docutils
.literal}
:ref:\`🔗\<class_WebSocketPeer_property_inbound_buffer_size\>\`

- \|void\| **set_inbound_buffer_size**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_inbound_buffer_size**()

The size of the input buffer in bytes (roughly the maximum amount of
memory that will be allocated for the inbound packets).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_queued_packets** = `4096`{.docutils
.literal} :ref:\`🔗\<class_WebSocketPeer_property_max_queued_packets\>\`

- \|void\| **set_max_queued_packets**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max_queued_packets**()

The maximum amount of packets that will be allowed in the queues (both
inbound and outbound).

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **outbound_buffer_size** = `65535`{.docutils
.literal}
:ref:\`🔗\<class_WebSocketPeer_property_outbound_buffer_size\>\`

- \|void\| **set_outbound_buffer_size**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_outbound_buffer_size**()

The size of the input buffer in bytes (roughly the maximum amount of
memory that will be allocated for the outbound packets).

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**supported_protocols** = `PackedStringArray()`{.docutils .literal}
:ref:\`🔗\<class_WebSocketPeer_property_supported_protocols\>\`

- \|void\| **set_supported_protocols**(value:
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`)
- :ref:\`PackedStringArray\<class_PackedStringArray\>\`
  **get_supported_protocols**()

The WebSocket sub-protocols allowed during the WebSocket handshake.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedStringArray\<class_PackedStringArray\>\` for more details.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Error\<enum_@GlobalScope_Error\>\` **accept_stream**(stream:
:ref:\`StreamPeer\<class_StreamPeer\>\`)
:ref:\`🔗\<class_WebSocketPeer_method_accept_stream\>\`

Accepts a peer connection performing the HTTP handshake as a WebSocket
server. The `stream`{.docutils .literal} must be a valid TCP stream
retrieved via
:ref:\`TCPServer.take_connection()\<class_TCPServer_method_take_connection\>\`,
or a TLS stream accepted via
:ref:\`StreamPeerTLS.accept_stream()\<class_StreamPeerTLS_method_accept_stream\>\`.

**Note:** Not supported in Web exports due to browsers\' restrictions.

------------------------------------------------------------------------

\|void\| **close**(code: :ref:\`int\<class_int\>\` = 1000, reason:
:ref:\`String\<class_String\>\` = \"\")
:ref:\`🔗\<class_WebSocketPeer_method_close\>\`

Closes this WebSocket connection.

`code`{.docutils .literal} is the status code for the closure (see [RFC
6455 section
7.4](https://datatracker.ietf.org/doc/html/rfc6455#section-7.4.1){.reference
.external} for a list of valid status codes). If `code`{.docutils
.literal} is negative, the connection will be closed immediately without
notifying the remote peer.

`reason`{.docutils .literal} is the human-readable reason for closing
the connection. It can be any UTF-8 string that\'s smaller than 123
bytes.

**Note:** To achieve a clean closure, you will need to keep polling
until :ref:\`STATE_CLOSED\<class_WebSocketPeer_constant_STATE_CLOSED\>\`
is reached.

**Note:** The Web export might not support all status codes. Please
refer to browser-specific documentation for more details.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **connect_to_url**(url:
:ref:\`String\<class_String\>\`, tls_client_options:
:ref:\`TLSOptions\<class_TLSOptions\>\` = null)
:ref:\`🔗\<class_WebSocketPeer_method_connect_to_url\>\`

Connects to the given URL. TLS certificates will be verified against the
hostname when connecting using the [`wss://`{.docutils .literal}](.pre)
protocol. You can pass the optional `tls_client_options`{.docutils
.literal} parameter to customize the trusted certification authorities,
or disable the common name verification. See
:ref:\`TLSOptions.client()\<class_TLSOptions_method_client\>\` and
:ref:\`TLSOptions.client_unsafe()\<class_TLSOptions_method_client_unsafe\>\`.

**Note:** This method is non-blocking, and will return
:ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` before the
connection is established as long as the provided parameters are valid
and the peer is not in an invalid state (e.g. already connected).
Regularly call :ref:\`poll()\<class_WebSocketPeer_method_poll\>\` (e.g.
during :ref:\`Node\<class_Node\>\` process) and check the result of
:ref:\`get_ready_state()\<class_WebSocketPeer_method_get_ready_state\>\`
to know whether the connection succeeds or fails.

**Note:** To avoid mixed content warnings or errors in Web, you may have
to use a `url`{.docutils .literal} that starts with [`wss://`{.docutils
.literal}](.pre) (secure) instead of [`ws://`{.docutils
.literal}](.pre). When doing so, make sure to use the fully qualified
domain name that matches the one defined in the server\'s TLS
certificate. Do not connect directly via the IP address for
[`wss://`{.docutils .literal}](.pre) connections, as it won\'t match
with the TLS certificate.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_close_code**() \|const\|
:ref:\`🔗\<class_WebSocketPeer_method_get_close_code\>\`

Returns the received WebSocket close frame status code, or
[`-1`{.docutils .literal}](.pre) when the connection was not cleanly
closed. Only call this method when
:ref:\`get_ready_state()\<class_WebSocketPeer_method_get_ready_state\>\`
returns
:ref:\`STATE_CLOSED\<class_WebSocketPeer_constant_STATE_CLOSED\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_close_reason**() \|const\|
:ref:\`🔗\<class_WebSocketPeer_method_get_close_reason\>\`

Returns the received WebSocket close frame status reason string. Only
call this method when
:ref:\`get_ready_state()\<class_WebSocketPeer_method_get_ready_state\>\`
returns
:ref:\`STATE_CLOSED\<class_WebSocketPeer_constant_STATE_CLOSED\>\`.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_connected_host**() \|const\|
:ref:\`🔗\<class_WebSocketPeer_method_get_connected_host\>\`

Returns the IP address of the connected peer.

**Note:** Not available in the Web export.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_connected_port**() \|const\|
:ref:\`🔗\<class_WebSocketPeer_method_get_connected_port\>\`

Returns the remote port of the connected peer.

**Note:** Not available in the Web export.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_current_outbound_buffered_amount**()
\|const\|
:ref:\`🔗\<class_WebSocketPeer_method_get_current_outbound_buffered_amount\>\`

Returns the current amount of data in the outbound websocket buffer.
**Note:** Web exports use WebSocket.bufferedAmount, while other
platforms use an internal buffer.

------------------------------------------------------------------------

:ref:\`State\<enum_WebSocketPeer_State\>\` **get_ready_state**()
\|const\| :ref:\`🔗\<class_WebSocketPeer_method_get_ready_state\>\`

Returns the ready state of the connection.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_requested_url**() \|const\|
:ref:\`🔗\<class_WebSocketPeer_method_get_requested_url\>\`

Returns the URL requested by this peer. The URL is derived from the
`url`{.docutils .literal} passed to
:ref:\`connect_to_url()\<class_WebSocketPeer_method_connect_to_url\>\`
or from the HTTP headers when acting as server (i.e. when using
:ref:\`accept_stream()\<class_WebSocketPeer_method_accept_stream\>\`).

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_selected_protocol**() \|const\|
:ref:\`🔗\<class_WebSocketPeer_method_get_selected_protocol\>\`

Returns the selected WebSocket sub-protocol for this connection or an
empty string if the sub-protocol has not been selected yet.

------------------------------------------------------------------------

\|void\| **poll**() :ref:\`🔗\<class_WebSocketPeer_method_poll\>\`

Updates the connection state and receive incoming packets. Call this
function regularly to keep it in a clean state.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **send**(message:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`, write_mode:
:ref:\`WriteMode\<enum_WebSocketPeer_WriteMode\>\` = 1)
:ref:\`🔗\<class_WebSocketPeer_method_send\>\`

Sends the given `message`{.docutils .literal} using the desired
`write_mode`{.docutils .literal}. When sending a
:ref:\`String\<class_String\>\`, prefer using
:ref:\`send_text()\<class_WebSocketPeer_method_send_text\>\`.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **send_text**(message:
:ref:\`String\<class_String\>\`)
:ref:\`🔗\<class_WebSocketPeer_method_send_text\>\`

Sends the given `message`{.docutils .literal} using WebSocket text mode.
Prefer this method over
:ref:\`PacketPeer.put_packet()\<class_PacketPeer_method_put_packet\>\`
when interacting with third-party text-based API (e.g. when using
:ref:\`JSON\<class_JSON\>\` formatted messages).

------------------------------------------------------------------------

\|void\| **set_no_delay**(enabled: :ref:\`bool\<class_bool\>\`)
:ref:\`🔗\<class_WebSocketPeer_method_set_no_delay\>\`

Disable Nagle\'s algorithm on the underlying TCP socket (default). See
:ref:\`StreamPeerTCP.set_no_delay()\<class_StreamPeerTCP_method_set_no_delay\>\`
for more information.

**Note:** Not available in the Web export.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **was_string_packet**() \|const\|
:ref:\`🔗\<class_WebSocketPeer_method_was_string_packet\>\`

Returns `true`{.docutils .literal} if the last received packet was sent
as a text payload. See
:ref:\`WriteMode\<enum_WebSocketPeer_WriteMode\>\`.
:::
:::::::::
::::::::::
