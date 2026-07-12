github_url
:   hide

# WebSocketMultiplayerPeer {#class_WebSocketMultiplayerPeer}

**Inherits:** [MultiplayerPeer](#class_MultiplayerPeer) **\<** [PacketPeer](#class_PacketPeer) **\<** [RefCounted](#class_RefCounted) **\<** [Object](#class_Object)

Base class for WebSocket server and client.

## Description

Base class for WebSocket server and client, allowing them to be used as multiplayer peer for the [MultiplayerAPI](#class_MultiplayerAPI).

\*\*Note:\*\* When exporting to Android, make sure to enable the `INTERNET` permission in the Android export preset before exporting the project or using one-click deploy. Otherwise, network communication of any kind will be blocked by Android.

## Properties

## Methods

------------------------------------------------------------------------

## Property Descriptions

::: {#class_WebSocketMultiplayerPeer_property_handshake_headers}
:::

[PackedStringArray](#class_PackedStringArray) **handshake_headers** = `PackedStringArray()` [🔗](#class_WebSocketMultiplayerPeer_property_handshake_headers)

- void (No return value.) **set_handshake_headers**(value: [PackedStringArray](#class_PackedStringArray))
- [PackedStringArray](#class_PackedStringArray) **get_handshake_headers**()

The extra headers to use during handshake. See [WebSocketPeer.handshake_headers](#class_WebSocketPeer_property_handshake_headers) for more details.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedStringArray](#class_PackedStringArray) for more details.

------------------------------------------------------------------------

::: {#class_WebSocketMultiplayerPeer_property_handshake_timeout}
:::

[float](#class_float) **handshake_timeout** = `3.0` [🔗](#class_WebSocketMultiplayerPeer_property_handshake_timeout)

- void (No return value.) **set_handshake_timeout**(value: [float](#class_float))
- [float](#class_float) **get_handshake_timeout**()

The maximum time each peer can stay in a connecting state before being dropped.

------------------------------------------------------------------------

::: {#class_WebSocketMultiplayerPeer_property_inbound_buffer_size}
:::

[int](#class_int) **inbound_buffer_size** = `65535` [🔗](#class_WebSocketMultiplayerPeer_property_inbound_buffer_size)

- void (No return value.) **set_inbound_buffer_size**(value: [int](#class_int))
- [int](#class_int) **get_inbound_buffer_size**()

The inbound buffer size for connected peers. See [WebSocketPeer.inbound_buffer_size](#class_WebSocketPeer_property_inbound_buffer_size) for more details.

------------------------------------------------------------------------

::: {#class_WebSocketMultiplayerPeer_property_max_queued_packets}
:::

[int](#class_int) **max_queued_packets** = `4096` [🔗](#class_WebSocketMultiplayerPeer_property_max_queued_packets)

- void (No return value.) **set_max_queued_packets**(value: [int](#class_int))
- [int](#class_int) **get_max_queued_packets**()

The maximum number of queued packets for connected peers. See [WebSocketPeer.max_queued_packets](#class_WebSocketPeer_property_max_queued_packets) for more details.

------------------------------------------------------------------------

::: {#class_WebSocketMultiplayerPeer_property_outbound_buffer_size}
:::

[int](#class_int) **outbound_buffer_size** = `65535` [🔗](#class_WebSocketMultiplayerPeer_property_outbound_buffer_size)

- void (No return value.) **set_outbound_buffer_size**(value: [int](#class_int))
- [int](#class_int) **get_outbound_buffer_size**()

The outbound buffer size for connected peers. See [WebSocketPeer.outbound_buffer_size](#class_WebSocketPeer_property_outbound_buffer_size) for more details.

------------------------------------------------------------------------

::: {#class_WebSocketMultiplayerPeer_property_supported_protocols}
:::

[PackedStringArray](#class_PackedStringArray) **supported_protocols** = `PackedStringArray()` [🔗](#class_WebSocketMultiplayerPeer_property_supported_protocols)

- void (No return value.) **set_supported_protocols**(value: [PackedStringArray](#class_PackedStringArray))
- [PackedStringArray](#class_PackedStringArray) **get_supported_protocols**()

The supported WebSocket sub-protocols. See [WebSocketPeer.supported_protocols](#class_WebSocketPeer_property_supported_protocols) for more details.

**Note:** The returned array is *copied* and any changes to it will not update the original property value. See [PackedStringArray](#class_PackedStringArray) for more details.

------------------------------------------------------------------------

## Method Descriptions

::: {#class_WebSocketMultiplayerPeer_method_create_client}
:::

[Error](#enum_@GlobalScope_Error) **create_client**(url: [String](#class_String), tls_client_options: [TLSOptions](#class_TLSOptions) = null) [🔗](#class_WebSocketMultiplayerPeer_method_create_client)

Starts a new multiplayer client connecting to the given `url`. TLS certificates will be verified against the hostname when connecting using the `wss://` protocol. You can pass the optional `tls_client_options` parameter to customize the trusted certification authorities, or disable the common name verification. See [TLSOptions.client()](#class_TLSOptions_method_client) and [TLSOptions.client_unsafe()](#class_TLSOptions_method_client_unsafe).

\*\*Note:\*\* It is recommended to specify the scheme part of the URL, i.e. the `url` should start with either `ws://` or `wss://`.

------------------------------------------------------------------------

::: {#class_WebSocketMultiplayerPeer_method_create_server}
:::

[Error](#enum_@GlobalScope_Error) **create_server**(port: [int](#class_int), bind_address: [String](#class_String) = \"\*\", tls_server_options: [TLSOptions](#class_TLSOptions) = null) [🔗](#class_WebSocketMultiplayerPeer_method_create_server)

Starts a new multiplayer server listening on the given `port`. You can optionally specify a `bind_address`, and provide valid `tls_server_options` to use TLS. See [TLSOptions.server()](#class_TLSOptions_method_server).

------------------------------------------------------------------------

::: {#class_WebSocketMultiplayerPeer_method_get_peer}
:::

[WebSocketPeer](#class_WebSocketPeer) **get_peer**(peer_id: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_WebSocketMultiplayerPeer_method_get_peer)

Returns the [WebSocketPeer](#class_WebSocketPeer) associated to the given `peer_id`.

------------------------------------------------------------------------

::: {#class_WebSocketMultiplayerPeer_method_get_peer_address}
:::

[String](#class_String) **get_peer_address**(id: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_WebSocketMultiplayerPeer_method_get_peer_address)

Returns the IP address of the given peer.

------------------------------------------------------------------------

::: {#class_WebSocketMultiplayerPeer_method_get_peer_port}
:::

[int](#class_int) **get_peer_port**(id: [int](#class_int)) const (This method has no side effects. It doesn\'t modify any of the instance\'s member variables.) [🔗](#class_WebSocketMultiplayerPeer_method_get_peer_port)

Returns the remote port of the given peer.
