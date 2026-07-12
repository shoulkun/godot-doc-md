:::::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::::: {#enetpacketpeer .section}
[]{#class-enetpacketpeer}

# ENetPacketPeer

**Inherits:** :ref:\`PacketPeer\<class_PacketPeer\>\` **\<**
:ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A wrapper class for an
[ENetPeer](http://enet.bespin.org/group__peer.html){.reference
.external}.

::: {#description .classref-introduction-group .section}
## Description

A PacketPeer implementation representing a peer of an
:ref:\`ENetConnection\<class_ENetConnection\>\`.

This class cannot be instantiated directly but can be retrieved during
:ref:\`ENetConnection.service()\<class_ENetConnection_method_service\>\`
or via
:ref:\`ENetConnection.get_peers()\<class_ENetConnection_method_get_peers\>\`.

**Note:** When exporting to Android, make sure to enable the
`INTERNET`{.docutils .literal} permission in the Android export preset
before exporting the project or using one-click deploy. Otherwise,
network communication of any kind will be blocked by Android.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- [API documentation on the ENet
  website](http://enet.bespin.org/usergroup0.html){.reference .external}
:::

::: {#methods .classref-reftable-group .section}
## Methods

  ----------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                             :ref:\`get_channels\<class_ENetPacketPeer_method_get_channels\>\`() \|const\|
  :ref:\`int\<class_int\>\`                             :ref:\`get_packet_flags\<class_ENetPacketPeer_method_get_packet_flags\>\`() \|const\|
  :ref:\`String\<class_String\>\`                       :ref:\`get_remote_address\<class_ENetPacketPeer_method_get_remote_address\>\`() \|const\|
  :ref:\`int\<class_int\>\`                             :ref:\`get_remote_port\<class_ENetPacketPeer_method_get_remote_port\>\`() \|const\|
  :ref:\`PeerState\<enum_ENetPacketPeer_PeerState\>\`   :ref:\`get_state\<class_ENetPacketPeer_method_get_state\>\`() \|const\|
  :ref:\`float\<class_float\>\`                         :ref:\`get_statistic\<class_ENetPacketPeer_method_get_statistic\>\`(statistic: :ref:\`PeerStatistic\<enum_ENetPacketPeer_PeerStatistic\>\`)
  :ref:\`bool\<class_bool\>\`                           :ref:\`is_active\<class_ENetPacketPeer_method_is_active\>\`() \|const\|
  \|void\|                                              :ref:\`peer_disconnect\<class_ENetPacketPeer_method_peer_disconnect\>\`(data: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                              :ref:\`peer_disconnect_later\<class_ENetPacketPeer_method_peer_disconnect_later\>\`(data: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                              :ref:\`peer_disconnect_now\<class_ENetPacketPeer_method_peer_disconnect_now\>\`(data: :ref:\`int\<class_int\>\` = 0)
  \|void\|                                              :ref:\`ping\<class_ENetPacketPeer_method_ping\>\`()
  \|void\|                                              :ref:\`ping_interval\<class_ENetPacketPeer_method_ping_interval\>\`(ping_interval: :ref:\`int\<class_int\>\`)
  \|void\|                                              :ref:\`reset\<class_ENetPacketPeer_method_reset\>\`()
  :ref:\`Error\<enum_@GlobalScope_Error\>\`            :ref:\`send\<class_ENetPacketPeer_method_send\>\`(channel: :ref:\`int\<class_int\>\`, packet: :ref:\`PackedByteArray\<class_PackedByteArray\>\`, flags: :ref:\`int\<class_int\>\`)
  \|void\|                                              :ref:\`set_timeout\<class_ENetPacketPeer_method_set_timeout\>\`(timeout: :ref:\`int\<class_int\>\`, timeout_min: :ref:\`int\<class_int\>\`, timeout_max: :ref:\`int\<class_int\>\`)
  \|void\|                                              :ref:\`throttle_configure\<class_ENetPacketPeer_method_throttle_configure\>\`(interval: :ref:\`int\<class_int\>\`, acceleration: :ref:\`int\<class_int\>\`, deceleration: :ref:\`int\<class_int\>\`)
  ----------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#enumerations .classref-descriptions-group .section}
## Enumerations

enum **PeerState**: :ref:\`🔗\<enum_ENetPacketPeer_PeerState\>\`

:ref:\`PeerState\<enum_ENetPacketPeer_PeerState\>\`
**STATE_DISCONNECTED** = `0`{.docutils .literal}

The peer is disconnected.

:ref:\`PeerState\<enum_ENetPacketPeer_PeerState\>\` **STATE_CONNECTING**
= `1`{.docutils .literal}

The peer is currently attempting to connect.

:ref:\`PeerState\<enum_ENetPacketPeer_PeerState\>\`
**STATE_ACKNOWLEDGING_CONNECT** = `2`{.docutils .literal}

The peer has acknowledged the connection request.

:ref:\`PeerState\<enum_ENetPacketPeer_PeerState\>\`
**STATE_CONNECTION_PENDING** = `3`{.docutils .literal}

The peer is currently connecting.

:ref:\`PeerState\<enum_ENetPacketPeer_PeerState\>\`
**STATE_CONNECTION_SUCCEEDED** = `4`{.docutils .literal}

The peer has successfully connected, but is not ready to communicate
with yet
(:ref:\`STATE_CONNECTED\<class_ENetPacketPeer_constant_STATE_CONNECTED\>\`).

:ref:\`PeerState\<enum_ENetPacketPeer_PeerState\>\` **STATE_CONNECTED**
= `5`{.docutils .literal}

The peer is currently connected and ready to communicate with.

:ref:\`PeerState\<enum_ENetPacketPeer_PeerState\>\`
**STATE_DISCONNECT_LATER** = `6`{.docutils .literal}

The peer is expected to disconnect after it has no more outgoing packets
to send.

:ref:\`PeerState\<enum_ENetPacketPeer_PeerState\>\`
**STATE_DISCONNECTING** = `7`{.docutils .literal}

The peer is currently disconnecting.

:ref:\`PeerState\<enum_ENetPacketPeer_PeerState\>\`
**STATE_ACKNOWLEDGING_DISCONNECT** = `8`{.docutils .literal}

The peer has acknowledged the disconnection request.

:ref:\`PeerState\<enum_ENetPacketPeer_PeerState\>\` **STATE_ZOMBIE** =
`9`{.docutils .literal}

The peer has lost connection, but is not considered truly disconnected
(as the peer didn\'t acknowledge the disconnection request).

------------------------------------------------------------------------

enum **PeerStatistic**: :ref:\`🔗\<enum_ENetPacketPeer_PeerStatistic\>\`

:ref:\`PeerStatistic\<enum_ENetPacketPeer_PeerStatistic\>\`
**PEER_PACKET_LOSS** = `0`{.docutils .literal}

Mean packet loss of reliable packets as a ratio with respect to the
:ref:\`PACKET_LOSS_SCALE\<class_ENetPacketPeer_constant_PACKET_LOSS_SCALE\>\`.

:ref:\`PeerStatistic\<enum_ENetPacketPeer_PeerStatistic\>\`
**PEER_PACKET_LOSS_VARIANCE** = `1`{.docutils .literal}

Packet loss variance.

:ref:\`PeerStatistic\<enum_ENetPacketPeer_PeerStatistic\>\`
**PEER_PACKET_LOSS_EPOCH** = `2`{.docutils .literal}

The time at which packet loss statistics were last updated (in
milliseconds since the connection started). The interval for packet loss
statistics updates is 10 seconds, and at least one packet must have been
sent since the last statistics update.

:ref:\`PeerStatistic\<enum_ENetPacketPeer_PeerStatistic\>\`
**PEER_ROUND_TRIP_TIME** = `3`{.docutils .literal}

Mean packet round trip time for reliable packets.

:ref:\`PeerStatistic\<enum_ENetPacketPeer_PeerStatistic\>\`
**PEER_ROUND_TRIP_TIME_VARIANCE** = `4`{.docutils .literal}

Variance of the mean round trip time.

:ref:\`PeerStatistic\<enum_ENetPacketPeer_PeerStatistic\>\`
**PEER_LAST_ROUND_TRIP_TIME** = `5`{.docutils .literal}

Last recorded round trip time for a reliable packet.

:ref:\`PeerStatistic\<enum_ENetPacketPeer_PeerStatistic\>\`
**PEER_LAST_ROUND_TRIP_TIME_VARIANCE** = `6`{.docutils .literal}

Variance of the last trip time recorded.

:ref:\`PeerStatistic\<enum_ENetPacketPeer_PeerStatistic\>\`
**PEER_PACKET_THROTTLE** = `7`{.docutils .literal}

The peer\'s current throttle status.

:ref:\`PeerStatistic\<enum_ENetPacketPeer_PeerStatistic\>\`
**PEER_PACKET_THROTTLE_LIMIT** = `8`{.docutils .literal}

The maximum number of unreliable packets that should not be dropped.
This value is always greater than or equal to `1`{.docutils .literal}.
The initial value is equal to
:ref:\`PACKET_THROTTLE_SCALE\<class_ENetPacketPeer_constant_PACKET_THROTTLE_SCALE\>\`.

:ref:\`PeerStatistic\<enum_ENetPacketPeer_PeerStatistic\>\`
**PEER_PACKET_THROTTLE_COUNTER** = `9`{.docutils .literal}

Internal value used to increment the packet throttle counter. The value
is hardcoded to `7`{.docutils .literal} and cannot be changed. You
probably want to look at
:ref:\`PEER_PACKET_THROTTLE_ACCELERATION\<class_ENetPacketPeer_constant_PEER_PACKET_THROTTLE_ACCELERATION\>\`
instead.

:ref:\`PeerStatistic\<enum_ENetPacketPeer_PeerStatistic\>\`
**PEER_PACKET_THROTTLE_EPOCH** = `10`{.docutils .literal}

The time at which throttle statistics were last updated (in milliseconds
since the connection started). The interval for throttle statistics
updates is
:ref:\`PEER_PACKET_THROTTLE_INTERVAL\<class_ENetPacketPeer_constant_PEER_PACKET_THROTTLE_INTERVAL\>\`.

:ref:\`PeerStatistic\<enum_ENetPacketPeer_PeerStatistic\>\`
**PEER_PACKET_THROTTLE_ACCELERATION** = `11`{.docutils .literal}

The throttle\'s acceleration factor. Higher values will make ENet adapt
to fluctuating network conditions faster, causing unrelaible packets to
be sent *more* often. The default value is `2`{.docutils .literal}.

:ref:\`PeerStatistic\<enum_ENetPacketPeer_PeerStatistic\>\`
**PEER_PACKET_THROTTLE_DECELERATION** = `12`{.docutils .literal}

The throttle\'s deceleration factor. Higher values will make ENet adapt
to fluctuating network conditions faster, causing unrelaible packets to
be sent *less* often. The default value is `2`{.docutils .literal}.

:ref:\`PeerStatistic\<enum_ENetPacketPeer_PeerStatistic\>\`
**PEER_PACKET_THROTTLE_INTERVAL** = `13`{.docutils .literal}

The interval over which the lowest mean round trip time should be
measured for use by the throttle mechanism (in milliseconds). The
default value is `5000`{.docutils .literal}.
:::

------------------------------------------------------------------------

::: {#constants .classref-descriptions-group .section}
## Constants

**PACKET_LOSS_SCALE** = `65536`{.docutils .literal}
:ref:\`🔗\<class_ENetPacketPeer_constant_PACKET_LOSS_SCALE\>\`

The reference scale for packet loss. See
:ref:\`get_statistic()\<class_ENetPacketPeer_method_get_statistic\>\`
and
:ref:\`PEER_PACKET_LOSS\<class_ENetPacketPeer_constant_PEER_PACKET_LOSS\>\`.

**PACKET_THROTTLE_SCALE** = `32`{.docutils .literal}
:ref:\`🔗\<class_ENetPacketPeer_constant_PACKET_THROTTLE_SCALE\>\`

The reference value for throttle configuration. The default value is
`32`{.docutils .literal}. See
:ref:\`throttle_configure()\<class_ENetPacketPeer_method_throttle_configure\>\`.

**FLAG_RELIABLE** = `1`{.docutils .literal}
:ref:\`🔗\<class_ENetPacketPeer_constant_FLAG_RELIABLE\>\`

Mark the packet to be sent as reliable.

**FLAG_UNSEQUENCED** = `2`{.docutils .literal}
:ref:\`🔗\<class_ENetPacketPeer_constant_FLAG_UNSEQUENCED\>\`

Mark the packet to be sent unsequenced (unreliable).

**FLAG_UNRELIABLE_FRAGMENT** = `8`{.docutils .literal}
:ref:\`🔗\<class_ENetPacketPeer_constant_FLAG_UNRELIABLE_FRAGMENT\>\`

Mark the packet to be sent unreliable even if the packet is too big and
needs fragmentation (increasing the chance of it being dropped).
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **get_channels**() \|const\|
:ref:\`🔗\<class_ENetPacketPeer_method_get_channels\>\`

Returns the number of channels allocated for communication with peer.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_packet_flags**() \|const\|
:ref:\`🔗\<class_ENetPacketPeer_method_get_packet_flags\>\`

Returns the ENet flags of the next packet in the received queue. See
`FLAG_*`{.docutils .literal} constants for available packet flags. Note
that not all flags are replicated from the sending peer to the receiving
peer.

------------------------------------------------------------------------

:ref:\`String\<class_String\>\` **get_remote_address**() \|const\|
:ref:\`🔗\<class_ENetPacketPeer_method_get_remote_address\>\`

Returns the IP address of this peer.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_remote_port**() \|const\|
:ref:\`🔗\<class_ENetPacketPeer_method_get_remote_port\>\`

Returns the remote port of this peer.

------------------------------------------------------------------------

:ref:\`PeerState\<enum_ENetPacketPeer_PeerState\>\` **get_state**()
\|const\| :ref:\`🔗\<class_ENetPacketPeer_method_get_state\>\`

Returns the current peer state.

------------------------------------------------------------------------

:ref:\`float\<class_float\>\` **get_statistic**(statistic:
:ref:\`PeerStatistic\<enum_ENetPacketPeer_PeerStatistic\>\`)
:ref:\`🔗\<class_ENetPacketPeer_method_get_statistic\>\`

Returns the requested `statistic`{.docutils .literal} for this peer.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_active**() \|const\|
:ref:\`🔗\<class_ENetPacketPeer_method_is_active\>\`

Returns `true`{.docutils .literal} if the peer is currently active (i.e.
the associated :ref:\`ENetConnection\<class_ENetConnection\>\` is still
valid).

------------------------------------------------------------------------

\|void\| **peer_disconnect**(data: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_ENetPacketPeer_method_peer_disconnect\>\`

Request a disconnection from a peer. An
:ref:\`ENetConnection.EVENT_DISCONNECT\<class_ENetConnection_constant_EVENT_DISCONNECT\>\`
will be generated during
:ref:\`ENetConnection.service()\<class_ENetConnection_method_service\>\`
once the disconnection is complete.

------------------------------------------------------------------------

\|void\| **peer_disconnect_later**(data: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_ENetPacketPeer_method_peer_disconnect_later\>\`

Request a disconnection from a peer, but only after all queued outgoing
packets are sent. An
:ref:\`ENetConnection.EVENT_DISCONNECT\<class_ENetConnection_constant_EVENT_DISCONNECT\>\`
will be generated during
:ref:\`ENetConnection.service()\<class_ENetConnection_method_service\>\`
once the disconnection is complete.

------------------------------------------------------------------------

\|void\| **peer_disconnect_now**(data: :ref:\`int\<class_int\>\` = 0)
:ref:\`🔗\<class_ENetPacketPeer_method_peer_disconnect_now\>\`

Force an immediate disconnection from a peer. No
:ref:\`ENetConnection.EVENT_DISCONNECT\<class_ENetConnection_constant_EVENT_DISCONNECT\>\`
will be generated. The foreign peer is not guaranteed to receive the
disconnect notification, and is reset immediately upon return from this
function.

------------------------------------------------------------------------

\|void\| **ping**() :ref:\`🔗\<class_ENetPacketPeer_method_ping\>\`

Sends a ping request to a peer. ENet automatically pings all connected
peers at regular intervals, however, this function may be called to
ensure more frequent ping requests.

------------------------------------------------------------------------

\|void\| **ping_interval**(ping_interval: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ENetPacketPeer_method_ping_interval\>\`

Sets the `ping_interval`{.docutils .literal} in milliseconds at which
pings will be sent to a peer. Pings are used both to monitor the
liveness of the connection and also to dynamically adjust the throttle
during periods of low traffic so that the throttle has reasonable
responsiveness during traffic spikes. The default ping interval is
`500`{.docutils .literal} milliseconds.

------------------------------------------------------------------------

\|void\| **reset**() :ref:\`🔗\<class_ENetPacketPeer_method_reset\>\`

Forcefully disconnects a peer. The foreign host represented by the peer
is not notified of the disconnection and will timeout on its connection
to the local host.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\` **send**(channel:
:ref:\`int\<class_int\>\`, packet:
:ref:\`PackedByteArray\<class_PackedByteArray\>\`, flags:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ENetPacketPeer_method_send\>\`

Queues a `packet`{.docutils .literal} to be sent over the specified
`channel`{.docutils .literal}. See `FLAG_*`{.docutils .literal}
constants for available packet flags.

------------------------------------------------------------------------

\|void\| **set_timeout**(timeout: :ref:\`int\<class_int\>\`,
timeout_min: :ref:\`int\<class_int\>\`, timeout_max:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ENetPacketPeer_method_set_timeout\>\`

Sets the timeout parameters for a peer. The timeout parameters control
how and when a peer will timeout from a failure to acknowledge reliable
traffic. Timeout values are expressed in milliseconds.

The `timeout`{.docutils .literal} is a factor that, multiplied by a
value based on the average round trip time, will determine the timeout
limit for a reliable packet. When that limit is reached, the timeout
will be doubled, and the peer will be disconnected if that limit has
reached `timeout_min`{.docutils .literal}. The `timeout_max`{.docutils
.literal} parameter, on the other hand, defines a fixed timeout for
which any packet must be acknowledged or the peer will be dropped.

------------------------------------------------------------------------

\|void\| **throttle_configure**(interval: :ref:\`int\<class_int\>\`,
acceleration: :ref:\`int\<class_int\>\`, deceleration:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_ENetPacketPeer_method_throttle_configure\>\`

Configures throttle parameter for a peer.

Unreliable packets are dropped by ENet in response to the varying
conditions of the Internet connection to the peer. The throttle
represents a probability that an unreliable packet should not be dropped
and thus sent by ENet to the peer. By measuring fluctuations in round
trip times of reliable packets over the specified `interval`{.docutils
.literal}, ENet will either increase the probability by the amount
specified in the `acceleration`{.docutils .literal} parameter, or
decrease it by the amount specified in the `deceleration`{.docutils
.literal} parameter (both are ratios to
:ref:\`PACKET_THROTTLE_SCALE\<class_ENetPacketPeer_constant_PACKET_THROTTLE_SCALE\>\`).

When the throttle has a value of
:ref:\`PACKET_THROTTLE_SCALE\<class_ENetPacketPeer_constant_PACKET_THROTTLE_SCALE\>\`,
no unreliable packets are dropped by ENet, and so 100% of all unreliable
packets will be sent.

When the throttle has a value of `0`{.docutils .literal}, all unreliable
packets are dropped by ENet, and so 0% of all unreliable packets will be
sent.

Intermediate values for the throttle represent intermediate
probabilities between 0% and 100% of unreliable packets being sent. The
bandwidth limits of the local and foreign hosts are taken into account
to determine a sensible limit for the throttle probability above which
it should not raise even in the best of conditions.
:::
:::::::::
::::::::::
