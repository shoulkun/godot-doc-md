::::::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

:::::::::::: {#multiplayerpeer .section}
[]{#class-multiplayerpeer}

# MultiplayerPeer

**Inherits:** :ref:\`PacketPeer\<class_PacketPeer\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

**Inherited By:**
:ref:\`ENetMultiplayerPeer\<class_ENetMultiplayerPeer\>\`,
:ref:\`MultiplayerPeerExtension\<class_MultiplayerPeerExtension\>\`,
:ref:\`OfflineMultiplayerPeer\<class_OfflineMultiplayerPeer\>\`,
:ref:\`WebRTCMultiplayerPeer\<class_WebRTCMultiplayerPeer\>\`,
:ref:\`WebSocketMultiplayerPeer\<class_WebSocketMultiplayerPeer\>\`

Abstract class for specialized :ref:\`PacketPeer\<class_PacketPeer\>\`s
used by the :ref:\`MultiplayerAPI\<class_MultiplayerAPI\>\`.

::: {#description .classref-introduction-group .section}
## Description

Manages the connection with one or more remote peers acting as server or
client and assigning unique IDs to each of them. See also
:ref:\`MultiplayerAPI\<class_MultiplayerAPI\>\`.

**Note:** The :ref:\`MultiplayerAPI\<class_MultiplayerAPI\>\` protocol
is an implementation detail and isn\'t meant to be used by non-Godot
servers. It may change without notice.

**Note:** When exporting to Android, make sure to enable the
`INTERNET`{.docutils .literal} permission in the Android export preset
before exporting the project or using one-click deploy. Otherwise,
network communication of any kind will be blocked by Android.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`High-level multiplayer
  \<../tutorials/networking/high_level_multiplayer\>\`
:::

::: {#properties .classref-reftable-group .section}
## Properties

  ------------------------------------------------------------ ------------------------------------------------------------------------------------------ -----------------------------
  :ref:\`bool\<class_bool\>\`                                  :ref:\`refuse_new_connections\<class_MultiplayerPeer_property_refuse_new_connections\>\`   `false`{.docutils .literal}
  :ref:\`int\<class_int\>\`                                    :ref:\`transfer_channel\<class_MultiplayerPeer_property_transfer_channel\>\`               `0`{.docutils .literal}
  :ref:\`TransferMode\<enum_MultiplayerPeer_TransferMode\>\`   :ref:\`transfer_mode\<class_MultiplayerPeer_property_transfer_mode\>\`                     `2`{.docutils .literal}
  ------------------------------------------------------------ ------------------------------------------------------------------------------------------ -----------------------------
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------
  \|void\|                                                             :ref:\`close\<class_MultiplayerPeer_method_close\>\`()
  \|void\|                                                             :ref:\`disconnect_peer\<class_MultiplayerPeer_method_disconnect_peer\>\`(peer: :ref:\`int\<class_int\>\`, force: :ref:\`bool\<class_bool\>\` = false)
  :ref:\`int\<class_int\>\`                                            :ref:\`generate_unique_id\<class_MultiplayerPeer_method_generate_unique_id\>\`() \|const\|
  :ref:\`ConnectionStatus\<enum_MultiplayerPeer_ConnectionStatus\>\`   :ref:\`get_connection_status\<class_MultiplayerPeer_method_get_connection_status\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                            :ref:\`get_packet_channel\<class_MultiplayerPeer_method_get_packet_channel\>\`() \|const\|
  :ref:\`TransferMode\<enum_MultiplayerPeer_TransferMode\>\`           :ref:\`get_packet_mode\<class_MultiplayerPeer_method_get_packet_mode\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                            :ref:\`get_packet_peer\<class_MultiplayerPeer_method_get_packet_peer\>\`() \|const\|
  :ref:\`int\<class_int\>\`                                            :ref:\`get_unique_id\<class_MultiplayerPeer_method_get_unique_id\>\`() \|const\|
  :ref:\`bool\<class_bool\>\`                                          :ref:\`is_server_relay_supported\<class_MultiplayerPeer_method_is_server_relay_supported\>\`() \|const\|
  \|void\|                                                             :ref:\`poll\<class_MultiplayerPeer_method_poll\>\`()
  \|void\|                                                             :ref:\`set_target_peer\<class_MultiplayerPeer_method_set_target_peer\>\`(id: :ref:\`int\<class_int\>\`)
  -------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#signals .classref-descriptions-group .section}
## Signals

**peer_connected**(id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_MultiplayerPeer_signal_peer_connected\>\`

Emitted when a remote peer connects.

------------------------------------------------------------------------

**peer_disconnected**(id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_MultiplayerPeer_signal_peer_disconnected\>\`

Emitted when a remote peer has disconnected.
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **ConnectionStatus**:
:ref:\`🔗\<enum_MultiplayerPeer_ConnectionStatus\>\`

:ref:\`ConnectionStatus\<enum_MultiplayerPeer_ConnectionStatus\>\`
**CONNECTION_DISCONNECTED** = `0`{.docutils .literal}

The MultiplayerPeer is disconnected.

:ref:\`ConnectionStatus\<enum_MultiplayerPeer_ConnectionStatus\>\`
**CONNECTION_CONNECTING** = `1`{.docutils .literal}

The MultiplayerPeer is currently connecting to a server.

:ref:\`ConnectionStatus\<enum_MultiplayerPeer_ConnectionStatus\>\`
**CONNECTION_CONNECTED** = `2`{.docutils .literal}

This MultiplayerPeer is connected.

------------------------------------------------------------------------

enum **TransferMode**: :ref:\`🔗\<enum_MultiplayerPeer_TransferMode\>\`

:ref:\`TransferMode\<enum_MultiplayerPeer_TransferMode\>\`
**TRANSFER_MODE_UNRELIABLE** = `0`{.docutils .literal}

Packets are not acknowledged, no resend attempts are made for lost
packets. Packets may arrive in any order. Potentially faster than
:ref:\`TRANSFER_MODE_UNRELIABLE_ORDERED\<class_MultiplayerPeer_constant_TRANSFER_MODE_UNRELIABLE_ORDERED\>\`.
Use for non-critical data, and always consider whether the order
matters.

:ref:\`TransferMode\<enum_MultiplayerPeer_TransferMode\>\`
**TRANSFER_MODE_UNRELIABLE_ORDERED** = `1`{.docutils .literal}

Packets are not acknowledged, no resend attempts are made for lost
packets. Packets are received in the order they were sent in.
Potentially faster than
:ref:\`TRANSFER_MODE_RELIABLE\<class_MultiplayerPeer_constant_TRANSFER_MODE_RELIABLE\>\`.
Use for non-critical data or data that would be outdated if received
late due to resend attempt(s) anyway, for example movement and
positional data.

:ref:\`TransferMode\<enum_MultiplayerPeer_TransferMode\>\`
**TRANSFER_MODE_RELIABLE** = `2`{.docutils .literal}

Packets must be received and resend attempts should be made until the
packets are acknowledged. Packets must be received in the order they
were sent in. Most reliable transfer mode, but potentially the slowest
due to the overhead. Use for critical data that must be transmitted and
arrive in order, for example an ability being triggered or a chat
message. Consider carefully if the information really is critical, and
use sparingly.
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**TARGET_PEER_BROADCAST** = `0`{.docutils .literal}
:ref:\`🔗\<class_MultiplayerPeer_constant_TARGET_PEER_BROADCAST\>\`

Packets are sent to all connected peers.

**TARGET_PEER_SERVER** = `1`{.docutils .literal}
:ref:\`🔗\<class_MultiplayerPeer_constant_TARGET_PEER_SERVER\>\`

Packets are sent to the remote peer acting as server.
:::

------------------------------------------------------------------------

::: {#property-descriptions .classref-descriptions-group .section}
## Property Descriptions

:ref:\`bool\<class_bool\>\` **refuse_new_connections** =
`false`{.docutils .literal}
:ref:\`🔗\<class_MultiplayerPeer_property_refuse_new_connections\>\`

- \|void\| **set_refuse_new_connections**(value:
  :ref:\`bool\<class_bool\>\`)
- :ref:\`bool\<class_bool\>\` **is_refusing_new_connections**()

If `true`{.docutils .literal}, this **MultiplayerPeer** refuses new
connections.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **transfer_channel** = `0`{.docutils .literal}
:ref:\`🔗\<class_MultiplayerPeer_property_transfer_channel\>\`

- \|void\| **set_transfer_channel**(value: :ref:\`int\<class_int\>\`)
- :ref:\`int\<class_int\>\` **get_transfer_channel**()

The channel to use to send packets. Many network APIs such as ENet and
WebRTC allow the creation of multiple independent channels which
behaves, in a way, like separate connections. This means that reliable
data will only block delivery of other packets on that channel, and
ordering will only be in respect to the channel the packet is being sent
on. Using different channels to send **different and independent** state
updates is a common way to optimize network usage and decrease latency
in fast-paced games.

**Note:** The default channel (`0`{.docutils .literal}) actually works
as 3 separate channels (one for each
:ref:\`TransferMode\<enum_MultiplayerPeer_TransferMode\>\`) so that
:ref:\`TRANSFER_MODE_RELIABLE\<class_MultiplayerPeer_constant_TRANSFER_MODE_RELIABLE\>\`
and
:ref:\`TRANSFER_MODE_UNRELIABLE_ORDERED\<class_MultiplayerPeer_constant_TRANSFER_MODE_UNRELIABLE_ORDERED\>\`
does not interact with each other by default. Refer to the specific
network API documentation (e.g. ENet or WebRTC) to learn how to set up
channels correctly.

------------------------------------------------------------------------

:ref:\`TransferMode\<enum_MultiplayerPeer_TransferMode\>\`
**transfer_mode** = `2`{.docutils .literal}
:ref:\`🔗\<class_MultiplayerPeer_property_transfer_mode\>\`

- \|void\| **set_transfer_mode**(value:
  :ref:\`TransferMode\<enum_MultiplayerPeer_TransferMode\>\`)
- :ref:\`TransferMode\<enum_MultiplayerPeer_TransferMode\>\`
  **get_transfer_mode**()

The manner in which to send packets to the target peer. See the
:ref:\`set_target_peer()\<class_MultiplayerPeer_method_set_target_peer\>\`
method.
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **close**() :ref:\`🔗\<class_MultiplayerPeer_method_close\>\`

Immediately close the multiplayer peer returning to the state
:ref:\`CONNECTION_DISCONNECTED\<class_MultiplayerPeer_constant_CONNECTION_DISCONNECTED\>\`.
Connected peers will be dropped without emitting
:ref:\`peer_disconnected\<class_MultiplayerPeer_signal_peer_disconnected\>\`.

------------------------------------------------------------------------

\|void\| **disconnect_peer**(peer: :ref:\`int\<class_int\>\`, force:
:ref:\`bool\<class_bool\>\` = false)
:ref:\`🔗\<class_MultiplayerPeer_method_disconnect_peer\>\`

Disconnects the given `peer`{.docutils .literal} from this host. If
`force`{.docutils .literal} is `true`{.docutils .literal} the
:ref:\`peer_disconnected\<class_MultiplayerPeer_signal_peer_disconnected\>\`
signal will not be emitted for this peer.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **generate_unique_id**() \|const\|
:ref:\`🔗\<class_MultiplayerPeer_method_generate_unique_id\>\`

Returns a randomly generated integer that can be used as a network
unique ID.

------------------------------------------------------------------------

:ref:\`ConnectionStatus\<enum_MultiplayerPeer_ConnectionStatus\>\`
**get_connection_status**() \|const\|
:ref:\`🔗\<class_MultiplayerPeer_method_get_connection_status\>\`

Returns the current state of the connection.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_packet_channel**() \|const\|
:ref:\`🔗\<class_MultiplayerPeer_method_get_packet_channel\>\`

Returns the channel over which the next available packet was received.
See
:ref:\`PacketPeer.get_available_packet_count()\<class_PacketPeer_method_get_available_packet_count\>\`.

------------------------------------------------------------------------

:ref:\`TransferMode\<enum_MultiplayerPeer_TransferMode\>\`
**get_packet_mode**() \|const\|
:ref:\`🔗\<class_MultiplayerPeer_method_get_packet_mode\>\`

Returns the transfer mode the remote peer used to send the next
available packet. See
:ref:\`PacketPeer.get_available_packet_count()\<class_PacketPeer_method_get_available_packet_count\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_packet_peer**() \|const\|
:ref:\`🔗\<class_MultiplayerPeer_method_get_packet_peer\>\`

Returns the ID of the **MultiplayerPeer** who sent the next available
packet. See
:ref:\`PacketPeer.get_available_packet_count()\<class_PacketPeer_method_get_available_packet_count\>\`.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_unique_id**() \|const\|
:ref:\`🔗\<class_MultiplayerPeer_method_get_unique_id\>\`

Returns the ID of this **MultiplayerPeer**.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_server_relay_supported**() \|const\|
:ref:\`🔗\<class_MultiplayerPeer_method_is_server_relay_supported\>\`

Returns `true`{.docutils .literal} if the server can act as a relay in
the current configuration. That is, if the higher level
:ref:\`MultiplayerAPI\<class_MultiplayerAPI\>\` should notify connected
clients of other peers, and implement a relay protocol to allow
communication between them.

------------------------------------------------------------------------

\|void\| **poll**() :ref:\`🔗\<class_MultiplayerPeer_method_poll\>\`

Waits up to 1 second to receive a new network event.

------------------------------------------------------------------------

\|void\| **set_target_peer**(id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_MultiplayerPeer_method_set_target_peer\>\`

Sets the peer to which packets will be sent.

The `id`{.docutils .literal} can be one of:
:ref:\`TARGET_PEER_BROADCAST\<class_MultiplayerPeer_constant_TARGET_PEER_BROADCAST\>\`
to send to all connected peers,
:ref:\`TARGET_PEER_SERVER\<class_MultiplayerPeer_constant_TARGET_PEER_SERVER\>\`
to send to the peer acting as server, a valid peer ID to send to that
specific peer, a negative peer ID to send to all peers except that one.
By default, the target peer is
:ref:\`TARGET_PEER_BROADCAST\<class_MultiplayerPeer_constant_TARGET_PEER_BROADCAST\>\`.
:::
::::::::::::
:::::::::::::
