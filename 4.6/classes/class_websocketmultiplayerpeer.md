::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::: {#websocketmultiplayerpeer .section}
[]{#class-websocketmultiplayerpeer}

# WebSocketMultiplayerPeer

**Inherits:** :ref:\`MultiplayerPeer\<class_MultiplayerPeer\>\` **\<**
:ref:\`PacketPeer\<class_PacketPeer\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

Base class for WebSocket server and client.

::: {#description .classref-introduction-group .section}
## Description

Base class for WebSocket server and client, allowing them to be used as
multiplayer peer for the
:ref:\`MultiplayerAPI\<class_MultiplayerAPI\>\`.

**Note:** When exporting to Android, make sure to enable the
`INTERNET`{.docutils .literal} permission in the Android export preset
before exporting the project or using one-click deploy. Otherwise,
network communication of any kind will be blocked by Android.
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------- ----------------------------------------------------------------------------------------------- -------------------------------------------
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`handshake_headers\<class_WebSocketMultiplayerPeer_property_handshake_headers\>\`         `PackedStringArray()`{.docutils .literal}
  :ref:\`float\<class_float\>\`                           :ref:\`handshake_timeout\<class_WebSocketMultiplayerPeer_property_handshake_timeout\>\`         `3.0`{.docutils .literal}
  :ref:\`int\<class_int\>\`                               :ref:\`inbound_buffer_size\<class_WebSocketMultiplayerPeer_property_inbound_buffer_size\>\`     `65535`{.docutils .literal}
  :ref:\`int\<class_int\>\`                               :ref:\`max_queued_packets\<class_WebSocketMultiplayerPeer_property_max_queued_packets\>\`       `4096`{.docutils .literal}
  :ref:\`int\<class_int\>\`                               :ref:\`outbound_buffer_size\<class_WebSocketMultiplayerPeer_property_outbound_buffer_size\>\`   `65535`{.docutils .literal}
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`   :ref:\`supported_protocols\<class_WebSocketMultiplayerPeer_property_supported_protocols\>\`     `PackedStringArray()`{.docutils .literal}
  ------------------------------------------------------- ----------------------------------------------------------------------------------------------- -------------------------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`Error\<enum_@GlobalScope_Error\>\`      :ref:\`create_client\<class_WebSocketMultiplayerPeer_method_create_client\>\`(url: :ref:\`String\<class_String\>\`, tls_client_options: :ref:\`TLSOptions\<class_TLSOptions\>\` = null)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`      :ref:\`create_server\<class_WebSocketMultiplayerPeer_method_create_server\>\`(port: :ref:\`int\<class_int\>\`, bind_address: :ref:\`String\<class_String\>\` = \"\*\", tls_server_options: :ref:\`TLSOptions\<class_TLSOptions\>\` = null)
  :ref:\`WebSocketPeer\<class_WebSocketPeer\>\`   :ref:\`get_peer\<class_WebSocketMultiplayerPeer_method_get_peer\>\`(peer_id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`String\<class_String\>\`                 :ref:\`get_peer_address\<class_WebSocketMultiplayerPeer_method_get_peer_address\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`int\<class_int\>\`                       :ref:\`get_peer_port\<class_WebSocketMultiplayerPeer_method_get_peer_port\>\`(id: :ref:\`int\<class_int\>\`) \|const\|
  ----------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**handshake_headers** = `PackedStringArray()`{.docutils .literal}
:ref:\`🔗\<class_WebSocketMultiplayerPeer_property_handshake_headers\>\`

- \|void\| **set_handshake_headers**(value:
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`)
- :ref:\`PackedStringArray\<class_PackedStringArray\>\`
  **get_handshake_headers**()

The extra headers to use during handshake. See
:ref:\`WebSocketPeer.handshake_headers\<class_WebSocketPeer_property_handshake_headers\>\`
for more details.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedStringArray\<class_PackedStringArray\>\` for more details.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **handshake_timeout** = `3.0`{.docutils
.literal}
:ref:\`🔗\<class_WebSocketMultiplayerPeer_property_handshake_timeout\>\`

- \|void\| **set_handshake_timeout**(value:
  :ref:\`float\<class_float\>\`)
- :ref:\`float\<class_float\>\` **get_handshake_timeout**()

The maximum time each peer can stay in a connecting state before being
dropped.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **inbound_buffer_size** = `65535`{.docutils
.literal}
:ref:\`🔗\<class_WebSocketMultiplayerPeer_property_inbound_buffer_size\>\`

- \|void\| **set_inbound_buffer_size**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_inbound_buffer_size**()

The inbound buffer size for connected peers. See
:ref:\`WebSocketPeer.inbound_buffer_size\<class_WebSocketPeer_property_inbound_buffer_size\>\`
for more details.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **max_queued_packets** = `4096`{.docutils
.literal}
:ref:\`🔗\<class_WebSocketMultiplayerPeer_property_max_queued_packets\>\`

- \|void\| **set_max_queued_packets**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_max_queued_packets**()

The maximum number of queued packets for connected peers. See
:ref:\`WebSocketPeer.max_queued_packets\<class_WebSocketPeer_property_max_queued_packets\>\`
for more details.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **outbound_buffer_size** = `65535`{.docutils
.literal}
:ref:\`🔗\<class_WebSocketMultiplayerPeer_property_outbound_buffer_size\>\`

- \|void\| **set_outbound_buffer_size**(value:
  :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_outbound_buffer_size**()

The outbound buffer size for connected peers. See
:ref:\`WebSocketPeer.outbound_buffer_size\<class_WebSocketPeer_property_outbound_buffer_size\>\`
for more details.

------------------------------------------------------------------------

:ref:\`PackedStringArray\<class_PackedStringArray\>\`
**supported_protocols** = `PackedStringArray()`{.docutils .literal}
:ref:\`🔗\<class_WebSocketMultiplayerPeer_property_supported_protocols\>\`

- \|void\| **set_supported_protocols**(value:
  :ref:\`PackedStringArray\<class_PackedStringArray\>\`)
- :ref:\`PackedStringArray\<class_PackedStringArray\>\`
  **get_supported_protocols**()

The supported WebSocket sub-protocols. See
:ref:\`WebSocketPeer.supported_protocols\<class_WebSocketPeer_property_supported_protocols\>\`
for more details.

**Note:** The returned array is *copied* and any changes to it will not
update the original property value. See
:ref:\`PackedStringArray\<class_PackedStringArray\>\` for more details.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`Error\<enum_@GlobalScope_Error\>\` **create_client**(url:
:ref:\`String\<class_String\>\`, tls_client_options:
:ref:\`TLSOptions\<class_TLSOptions\>\` = null)
:ref:\`🔗\<class_WebSocketMultiplayerPeer_method_create_client\>\`

Starts a new multiplayer client connecting to the given `url`{.docutils
.literal}. TLS certificates will be verified against the hostname when
connecting using the [`wss://`{.docutils .literal}](.pre) protocol. You
can pass the optional `tls_client_options`{.docutils .literal} parameter
to customize the trusted certification authorities, or disable the
common name verification. See
:ref:\`TLSOptions.client()\<class_TLSOptions_method_client\>\` and
:ref:\`TLSOptions.client_unsafe()\<class_TLSOptions_method_client_unsafe\>\`.

**Note:** It is recommended to specify the scheme part of the URL, i.e.
the `url`{.docutils .literal} should start with either
[`ws://`{.docutils .literal}](.pre) or [`wss://`{.docutils
.literal}](.pre).

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **create_server**(port:
:ref:\`int\<class_int\>\`, bind_address: :ref:\`String\<class_String\>\`
= \"\*\", tls_server_options: :ref:\`TLSOptions\<class_TLSOptions\>\` =
null) :ref:\`🔗\<class_WebSocketMultiplayerPeer_method_create_server\>\`

Starts a new multiplayer server listening on the given `port`{.docutils
.literal}. You can optionally specify a `bind_address`{.docutils
.literal}, and provide valid `tls_server_options`{.docutils .literal} to
use TLS. See
:ref:\`TLSOptions.server()\<class_TLSOptions_method_server\>\`.

------------------------------------------------------------------------

:ref:\`WebSocketPeer\<class_WebSocketPeer\>\` **get_peer**(peer_id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_WebSocketMultiplayerPeer_method_get_peer\>\`

Returns the :ref:\`WebSocketPeer\<class_WebSocketPeer\>\` associated to
the given `peer_id`{.docutils .literal}.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_peer_address**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_WebSocketMultiplayerPeer_method_get_peer_address\>\`

Returns the IP address of the given peer.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_peer_port**(id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_WebSocketMultiplayerPeer_method_get_peer_port\>\`

Returns the remote port of the given peer.
:::
::::::::
:::::::::
